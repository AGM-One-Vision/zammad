---
owner: group:default/dto
last_reviewed: 2026-12-04
---

# Deploy & operate

Infrastructure is owned by DevOps (`group:default/devops` in the service
catalog). The Terraform lives in `AGM-One-Vision/agm-infrastructure`:
`environments/prod/zammad.tf` (instance, compose file, ALB, ECR),
`zammad-alerts.tf` (alarms) and `zammad-maintenance.tf` (nightly maintenance).
Runbooks live in `AGM-One-Vision/agm-infra-notes/runbooks/` (`zammad.md`,
`zammad-restore.md`, `zammad-architecture.md`).

## Environments

| Branch | Environment | Image | Host | URL |
|---|---|---|---|---|
| `feature/editor-highlight-textalign` (tip `fedf5211`) | Production | `zammad-agm:7.0.1-editor-extras-v3` in ECR repo `zammad-agm`, built and pushed by hand on 2026-06-30 | EC2 `zammad-prod` (`r6i.large`, eu-central-1, private subnet) | <https://helpdesk.agmegypt.com> |
| `develop` | None. Holds only the DevHub catalog and these docs on top of upstream. | – | – | – |
| – | Development / staging | Not applicable: there is no dev or staging environment. The service catalog lists this as finding Z7 ("development happens on prod"). | – | – |

Production has run on AWS since 2026-06-30. Before that it ran on an
on-premises server that is now decommissioned. Do not use any old notes that
point at that server.

TODO(owner): confirm that the running image is still
`zammad-agm:7.0.1-editor-extras-v3` built from `fedf5211`, and record its ECR
image digest here.

## CI/CD stages

There is **no pipeline** for the AGM image. The service catalog audit
(2026-11-09) scores it 0 of 9 CI/CD stages.

| Stage | Today |
|---|---|
| Build | By hand (`docker build`), on a machine of the engineer's choice. |
| Test | None run for the AGM image. |
| Image scan | None for the AGM image. |
| Push | By hand to ECR repo `zammad-agm`. |
| Deploy | By hand: edit the compose file on the host over SSM, then `docker compose pull` and `up -d`. |
| Verify / rollback | By hand. |

The workflows in `.github/workflows/` (`ci.yaml`, `docker-ci.yaml`,
`docker-release.yaml`, `packager.io.yaml`) come from upstream. They run in
this fork on upstream triggers. They do not build or push the AGM image. The
last scheduled `docker-release` run on `develop` (2026-07-07) failed.

## How to deploy

This is the manual procedure that matches how the current image was built.
Agree a change window first: Zammad is tier Critical, 24/7.

1. **Build the image** from the production branch. Use an immutable tag that
   includes the commit:

    ```sh
    git switch feature/editor-highlight-textalign
    git pull
    SHA=$(git rev-parse HEAD)
    docker build --build-arg COMMIT_SHA=$SHA -t zammad-agm:<version>-agm-${SHA:0:8} .
    ```

    The `Dockerfile` refuses to build without `COMMIT_SHA`, and appends the
    first 8 characters of it to `VERSION`.

2. **Check the frontend assets were built.** Without the AGM Dockerfile fix the
   build "succeeds" but ships almost no frontend files:

    ```sh
    docker run --rm --entrypoint sh zammad-agm:<tag> -c 'find /opt/zammad/public/assets/frontend -type f | wc -l'
    ```

    Expect hundreds of files (about 565 were seen for 7.0.1), not 3.

3. **Push** the image to the ECR repo `zammad-agm`. Get the repository URL
   from the Terraform output `zammad_ecr_url` (in `environments/prod`); the
   registry is the part before the first `/`:

    ```sh
    REPO=<value of terraform output zammad_ecr_url>
    aws ecr get-login-password --region eu-central-1 \
      | docker login --username AWS --password-stdin "${REPO%%/*}"
    docker tag zammad-agm:<tag> "$REPO:<tag>"
    docker push "$REPO:<tag>"
    ```

    TODO(owner): who is allowed to push to `zammad-agm`?
4. **Change the tag in the compose file on the host** (the six `zammad-*`
   services). Also record the new tag in Terraform
   (`environments/prod/zammad.tf`, the compose block inside
   `aws_instance.zammad` `user_data`) through a DevOps pull request, so a
   rebuilt instance gets the same image. That resource ignores `user_data`
   changes (`lifecycle { ignore_changes = [ami, user_data] }`), so a
   `terraform apply` does **not** change the running host. Do not remove that
   setting without DevOps: the database lives on the instance's root volume.
5. **Roll out** over SSM Session Manager on the instance. The compose file is
   `/opt/zammad/docker-compose.yml`. Run `docker compose ls` first and check
   that the project `zammad` points there (the audit records Terraform drift,
   Z8):

    ```sh
    docker compose ls
    cd /opt/zammad
    docker compose pull
    docker compose up -d
    ```

    `zammad-init` runs database migrations on start.
6. **Re-apply the 4 GB memory caps.** `docker compose up -d` recreates the
   containers without the per-container limits that the nightly maintenance
   window sets. Re-apply them at once (or run the maintenance window's task on
   demand):

    ```sh
    docker update --memory 4g --memory-swap 4g \
      zammad-zammad-railsserver-1 zammad-zammad-scheduler-1 zammad-zammad-websocket-1
    ```

7. **Verify:** log in at <https://helpdesk.agmegypt.com>. Check that the
   editor buttons are there and that a Reporting download works. Check that
   the ALB target group is healthy and that no alarm fires.

The compose path comes from Terraform, which writes
`/opt/zammad/docker-compose.yml`; the container names `zammad-zammad-*-1`
used by the maintenance window match a compose project in that directory. One
comment in `zammad-maintenance.tf` names
`/home/ubuntu/zammad-docker-compose/`, so always confirm with
`docker compose ls`.

## Rollback

- **Image only (no data change):** set the previous image tag back in
  `/opt/zammad/docker-compose.yml` (confirm with `docker compose ls`), run
  `docker compose up -d`, then re-apply the memory caps:

    ```sh
    docker update --memory 4g --memory-swap 4g \
      zammad-zammad-railsserver-1 zammad-zammad-scheduler-1 zammad-zammad-websocket-1
    ```

    Keep the previous image in ECR until the new one has run cleanly. This is
    safe only if the new version did not run database migrations that the old
    code cannot read.
- **After migrations, or data damage:** restore from backup.
    - AWS Backup takes a daily AMI of the instance (plan
      `agm-connect-prod-zammad-daily`, kept 30 days). The accepted data-loss
      window (RPO) is 24 hours. Follow
      `agm-infra-notes/runbooks/zammad-restore.md` (about 30 to 45 minutes).
    - The `zammad-backup` container also writes a daily `pg_dump` at 03:00
      Cairo time into the `zammad-backup` volume, kept 10 days.
- Before a risky change, start an on-demand AWS Backup job so the restore point
  is fresh.

## When an alarm fires

All alarms go to SNS `zammad-prod-alerts`, then through the shared
`agm-cloudwatch-teams` forwarder to Microsoft Teams. The CloudWatch dashboard
is `Zammad-Health`. Each alarm's description links a section in
`agm-infra-notes/runbooks/zammad.md`.

The table lists the 9 alarms defined in Terraform (`zammad-alerts.tf`). The
2026-11-09 audit counts 14 host alarms: some exist outside Terraform
(drift, see the internal audit, Z10).

| Alarm | Means | First action |
|---|---|---|
| `zammad-prod-alb-unhealthy` | The ALB has no healthy Zammad target. The helpdesk is down. | SSM into the instance, run `docker ps` and check `zammad-nginx` and `zammad-railsserver`. Restart failed containers. |
| `zammad-prod-ec2-impaired` | The instance status check failed (OS hang, out of memory). | The alarm reboots the instance automatically. Check that it came back, then look for the cause (memory). |
| `zammad-prod-mem-warn` (80%, 15 min) / `zammad-prod-mem-critical` (90%) | Memory pressure. A hang can follow within minutes. | Run `docker stats` to find the container using the most memory and restart it. At critical, reboot before SSM stops responding. |
| `zammad-prod-disk-warn` (85%) / `zammad-prod-disk-critical` (92%) | Root disk filling up, often Docker JSON logs or dumps. | Truncate the largest `/var/lib/docker/containers/*/*-json.log` files. Check the `zammad-backup` volume size. |
| `zammad-prod-alb-5xx-rate` | Users get server errors. | Read the Rails and nginx logs. Often database connection saturation or an Elasticsearch timeout. |
| `zammad-prod-alb-latency-p95` (> 2 s, 15 min) | Users feel slowness. | Correlate with the memory alarms. Check Elasticsearch and slow database queries. |
| `zammad-prod-ebs-io-saturation` | Disk I/O is backing up (gp3 queue length). | Check `docker system df` and `iostat`. Consider more IOPS. |

**Nightly maintenance:** the SSM maintenance window `zammad-prod-ruby-recycle`
runs at 03:00 Africa/Cairo every day. It sets a 4 GB memory limit on the
`railsserver`, `scheduler` and `websocket` containers, then restarts them to
free Ruby memory. Expect under 30 seconds of slowness. Its logs go to the
CloudWatch log group `/ssm/zammad-prod/maintenance`.

**Failures no alarm sees** (service catalog audit, 2026-11-09):

- Z1: the scheduler container was killed for using too much memory (OOM) 61
  times in 17 days, at its 4 GB cap.
- Z2: `TransactionJob` fails permanently about 85 times an hour
  (`NameError: wrong constant name`), so triggers and notifications are
  skipped.
- Z4: there is no alarm on container OOM or on failed jobs.

If agents report that "tickets do not trigger" or "nobody got notified", check
these first. Also check [Known gaps](reference.md#known-gaps): agent
notifications are switched off on purpose at the moment.

## When email stops working

Email problems are the most frequent Zammad incident at AGM. The alarms above
do not see them: the host and containers stay healthy while one mailbox fails.
Most causes sit in Microsoft 365 (Entra ID), not in Zammad. Use this section to
find which mailbox is failing, why, and who has to act.

### How email flows

- **Inbound.** Each Microsoft 365 mailbox is a Zammad email channel. The
  `zammad-scheduler` container signs in to it over IMAP with OAuth (XOAUTH2)
  about once a minute, reads the **Inbox** folder only and deletes each message
  after import. A healthy mailbox therefore has an empty or near-empty Inbox; a
  growing Inbox means the channel is stuck. Mail that Exchange puts in **Junk**
  never becomes a ticket.
- **Outbound.** An agent reply is sent over SMTP (`smtp.office365.com:587`,
  OAuth) as the sending address of the ticket's group (**Manage → Groups**, field
  "Email"). If that mailbox cannot sign in, every reply from those groups fails.
- **Automated London Cab emails** (bad trip ratings, lateness alerts) are not
  sent by Zammad. The London Cab app sends them through Mandrill
  (`spf.mandrillapp.com` is in the sender domain's SPF record). They reach
  Zammad as ordinary inbound mail in the `london.cab@sixt.com.eg` mailbox, where
  trigger #27 "Bad Rating Routing" moves them to **LC Complaint**.
- **Agent notifications** are switched off on purpose. See
  [Known gaps](reference.md#changes-outside-the-repo).

All Microsoft 365 channels use one Entra ID app registration, and Zammad keeps
that app's client secret in **one** record shared by every channel. A problem
with the app breaks all channels at once; a problem with one account breaks
only that channel.

| Channel | Mailbox | Group it feeds | State (2026-12-04) |
|---|---|---|---|
| 5 | `londoncab.complaints@aboughalymotors.com` | LC Complaint | Active |
| 8 | `london.cab@sixt.com.eg` | LC Emails | Active. Also receives the automated bad-rating emails. |
| 12 | `support@londoncabegypt.com` | LC Emails | Active, **failing** since 2026-12-01 (see [Incident history](#incident-history)). Sending address of LC Emails, LC Phone, LC Trip Rating, LC WhatsApp, LC Facebook and LC Instagram. |
| 13 | `booking@londoncabegypt.com` | LC Emails | Active |
| 6, 7 | `cd@` / `coaching.deduction@aboughalymotors.com` | Driver Coaching and Deduction | Disabled on 2026-10-11: the Entra accounts are disabled and the group is retired. |
| 10, 11 | `drivers@` / `info@londoncabegypt.com` | LC Driver Support / LC Internal Emails | Disabled: they pointed at an old cPanel mail host that no longer answers. |
| 1, 2 | (notification channels) | – | 1 disabled, 2 is a `sendmail` stand-in. See Known gaps. |

Check the live state before trusting this table: it changes.

### Access you need

| What | Gives you | Who grants it |
|---|---|---|
| Zammad **Admin** role on <https://helpdesk.agmegypt.com> | **Channels → Email** and **Channels → Microsoft 365** (status and last error per channel), **System → Monitoring**, re-authorising a channel | A Zammad admin (DTO) |
| A Zammad API token with admin permissions (created under your profile → **Token Access** once you are an admin) | The API checks below | You, after you have the role |
| Read access to the private repos `agm-infra-notes` (runbooks) and `agm-infrastructure` (Terraform) | Host runbooks, Terraform for the instance and alarms | DevOps |
| AWS: CloudWatch read (dashboard, log groups `/aws/ec2/zammad-prod` and `/ssm/zammad-prod/maintenance`, alarms) and SSM Session Manager on the Zammad instance | Container logs, `docker ps`, restarts | DevOps, through a GLPI request |
| Entra ID sign-in logs and Identity Protection (risky users) | The real reason behind an `AADSTS` error | Infrastructure team (Microsoft 365 admins). Usually you ask them through GLPI rather than hold this access yourself. |

You never need a mailbox password except to re-authorise a channel, and then
the Infrastructure team gives it to the person doing it directly, not in a
chat or a ticket.

### Triage

1. **Which channel?** Open **Channels → Microsoft 365** (or **Channels → Email**)
   and read the status and last error of each channel, or call the API:

    ```sh
    curl -s -H "Authorization: Token token=$ZAMMAD_TOKEN" \
      https://helpdesk.agmegypt.com/api/v1/channels_email
    ```

    In `assets.Channel`, each channel has `status_in`, `status_out`,
    `last_log_in`, `last_log_out` and `preferences.last_fetch`. A healthy
    channel shows `ok` and a `last_fetch` within the last minute or two.
    `GET /api/v1/monitoring/health_check` lists every failing channel in one
    message.
2. **"Customers did not get our reply."** Open the ticket. A reply that failed
   shows a delivery warning on the article. Over the API, read
   `GET /api/v1/ticket_articles/by_ticket/<ticket id>`: a failed article has
   `preferences.delivery_status = "fail"`, the error in
   `preferences.delivery_status_message` and `preferences.delivery_retry = 4`.
   Zammad tries 4 times and then **gives up: it does not resend after the
   mailbox is fixed.** List every failed reply (for example all agent `email`
   articles with `delivery_status = "fail"` since the outage started) and give
   the list to the team lead so agents resend them.
3. **"Emails are not arriving."** Check `status_in` of the channel for that
   address. If all channels are `ok`, the mail probably never reached the
   Inbox: ask the Infrastructure team to run an Exchange message trace and to
   check the mailbox's Junk folder. Domains that keep landing in Junk can be
   added to the trusted list.
4. **Which mailbox did a ticket come in through?** `GET /api/v1/tickets/<id>`
   returns `preferences.channel_id`.
5. **"Bad ratings (or other automated emails) stopped."** Count the tickets
   per day, for example a search for `title:"Bad Rate"`. If they stop at a
   point in time while channel 8 is `ok`, and the people on the emails' own
   To list did not get them either, the sender stopped, not Zammad. See
   [Mandrill](#mandrill).

### Errors and what to do

| Error in `last_log_in` / `last_log_out` or on an article | Meaning | Who acts | Then |
|---|---|---|---|
| `AADSTS7000222` (client secret keys are expired) on **every** channel | The app registration's client secret expired. | Infrastructure team creates a new secret (ask for a long validity). | Paste the new secret **value** (not its ID) once, in the Microsoft 365 app settings in Zammad: it is shared by all channels. |
| `AADSTS53011` (user blocked due to risk) | Entra ID Protection flagged the account as risky (for example after a password-spray attack) and blocks its sign-ins. | Infrastructure team: **Risky users** → reset the password, revoke sessions, then confirm safe or dismiss the risk. | [Re-authorise the channel](#re-authorise-a-microsoft-365-channel). |
| `AADSTS50076` (you must use multi-factor authentication) | A Conditional Access or risk policy now asks this account for MFA, which a background service cannot do. | Infrastructure team: find the policy in the sign-in log and exclude the service mailbox, or fix the risk. | If the error changes to `AADSTS53011`, the account is risk-blocked: see that row. |
| `AADSTS50173` or `invalid_grant` after a password reset | The stored sign-in (refresh token) was revoked. | You (Zammad admin). | Re-authorise the channel. |
| `AADSTS50057` (user account is disabled) | The mailbox's Entra account is disabled. | Business owner decides: re-enable it, or retire the mailbox. | If retired, disable the channel so it stops failing. |
| `Smtp: Connection reset by peer - 'smtp.office365.com'` on a single article | Short network or Microsoft-side failure. | Nobody, if it is isolated. | Check the article reached `delivery_status` other than `fail`; resend if it did not. |
| `Net::OpenTimeout` to the old cPanel host | A channel still points at the retired mail host. | Zammad admin. | Keep it disabled, or move the mailbox to Microsoft 365. |
| `No email address found for group` (HTTP 500 when an agent replies) | The group has no sending address. | Zammad admin. | Set **Manage → Groups → Email** for that group. |

### Re-authorise a Microsoft 365 channel

Needed after a password reset, a revoked session, or a risk block is cleared.

1. Get the mailbox password from the Infrastructure team, directly.
2. Sign in to Zammad as an admin, open **Channels → Microsoft 365** and
   re-authenticate the channel (it opens
   `/api/v1/external_credentials/microsoft365/link_account?channel_id=<id>`).
   Sign in to Microsoft **as the mailbox**, not as yourself.
3. The wizard then asks three things. Answer carefully:
    - **Destination group:** keep the group the channel already feeds.
    - **Sending address:** it offers "Change to <the mailbox address>". **Do
      not accept** unless you mean it: it changes the outbound sender of the
      whole group (for example LC Emails would stop sending as
      `support@londoncabegypt.com`).
    - **Archive emails:** choose **Skip**. Archiving imports the old mail as
      closed tickets without notifications.
4. Check `status_in` / `status_out` return to `ok`. A backlog imports in
   batches of about 100 messages with a few minutes between them.
5. If the team forwarded stuck emails by hand during the outage, the originals
   now arrive as duplicates: merge them into the forwarded tickets.
6. Send the team lead the list of replies that failed during the outage (see
   [Triage](#triage), step 2).

### Mandrill

Mandrill (Mailchimp Transactional) sends the London Cab app's automated
emails and emails from other AGM systems (Master Data notifications, the
E-Invoice Gateway). It is not part of Zammad and Zammad cannot see its state.

- When the account runs out of credits, sending stops. It has happened as an
  abrupt stop (2026-09-17) and as a tail-off to zero over a few days
  (2026-09-28 to 2026-10-02, probably while the hourly limit was throttled).
  It happened again from 2026-11-30.
- Mandrill accepts every message with `250 queued` even when it will not
  deliver it. A `250` is not proof of delivery.
- After credits are added, check that the hourly sending limit is back to
  normal, or the emails only trickle.

The automated London Cab emails show `info@londoncabegypt.com` as the sender,
but they are not sent from that mailbox: the London Cab app hands them to
Mandrill. Mandrill uses its own bounce address as the envelope sender, so SPF
is checked against `mandrillapp.com`, and its `londoncabegypt.com` DKIM
signature makes DMARC pass. When these emails stop, look at Mandrill and the
app, not at the `info@` mailbox or the domain's SPF record.

TODO(owner): who owns the Mandrill account and its billing, and is there a
low-credit alert?

### Incident history

| Dates | What users saw | Cause | Fix |
|---|---|---|---|
| 2026-09-17 → 2026-09-20 | Bad-rating and lateness emails stopped. | Mandrill out of credits. | Credits bought. |
| 2026-09-28 → 2026-10-04 | Same, tailing off. | Mandrill account (credits or hourly limit). | Not recorded. |
| 2026-10-11 | No outbound email; inbound queued. | App client secret expired (`AADSTS7000222`). | New secret (2-year validity), pasted once. |
| 2026-11-03 → 2026-11-04 | No email collected from `london.cab@`; bad ratings missing. | Account blocked by Entra ID Protection (`AADSTS53011`). | Password reset and risk remediated; channel 8 re-authorised; 257 emails imported; duplicates merged. |
| 2026-11-08 | "Zammad does not receive external email". | Not an outage: genuine mail was landing in the mailbox's Junk folder. | Sender domains added to the trusted list. |
| 2026-11-30 → open | Bad-rating and lateness emails missing in Zammad and in recipients' inboxes (last ones 2026-11-30). | Mandrill-sent mail stopped; Master Data and E-Invoice Gateway emails stopped at the same time. | Open. |
| 2026-12-01 → open | Agent replies not reaching customers; no mail collected from `support@`. | `support@` sign-in refused: first MFA required (`AADSTS50076`), then risk-blocked (`AADSTS53011`). | Open: Infrastructure team to remediate, then re-authorise channel 12 and resend failed replies. |

## Upgrading

Production is built from an upstream `develop` snapshot plus AGM commits. It
is not built from an upstream release. To take a new upstream version without
losing the AGM changes:

1. **Pick a target.** Prefer an upstream release tag (for example `7.2.3`) over
   `develop`. Read `BREAKING_CHANGES.md` and `CHANGELOG.md` for the range.
2. **Create a new branch from the tag** and keep the old branch for rollback:

    ```sh
    git fetch https://github.com/zammad/zammad.git tag <tag> --no-tags
    git switch -c agm/<tag>-editor-extras <tag>
    ```

3. **Re-apply only the AGM commits that are still needed.** Cherry-pick them in
   this order:
    - `e841ae0333`: desktop editor (Highlight and TextAlign; `package.json`,
      `pnpm-lock.yaml`, `extensions.ts`, `useEditorActions.ts`);
    - `21c24f9c31`, `bbba735826`, `3b5edb8b80`, `a886c1f03f`: classic editor
      bubble menu;
    - `05ebf2ea21`: Dockerfile rake binstub, if the target still uses
      `bundle exec rake assets:precompile`.

    **Do not** re-apply `fedf5211b9` (report URL). Upstream merged the same fix
    as `ea91c4e58a`, which is in 7.1.0 and later.
4. **Known traps:**
    - `pnpm-lock.yaml` will conflict. Re-add the two tiptap packages and run
      `pnpm install` to regenerate the lockfile; do not hand-merge it.
    - AGM pins `@tiptap/extension-highlight` and `@tiptap/extension-text-align`
      at `3.19.0`, while the other tiptap packages are at `3.22.5`. Align
      them to the target's tiptap version.
    - Upstream declined the editor change (PR #6106) because a new editor is
      coming. When upstream replaces the editor, these commits will not apply.
      Ask the business whether the new editor covers the need.
    - Moving from the current `7.1.x` develop snapshot to a release tag can
      run database migrations. Take an on-demand backup first.
5. **Build, check and deploy** as in [How to deploy](#how-to-deploy), with a
   new immutable tag.
6. **Test** login, reply with the new toolbar buttons (desktop and classic
   views), Reporting download, email fetching, a phone call through the 3CX
   bridge and search.
7. **Update these docs** and the AGM changes table.

TODO(owner): decide whether `develop` in this fork should be synced with
upstream, or whether the production branch should become the default branch so
DevHub shows the code that runs.
