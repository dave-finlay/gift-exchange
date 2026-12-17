# Gift exchange: design

A small, invite-only web app for running gift exchanges: everyone in a
group is secretly assigned one other person to buy a gift for. It's the
successor to an earlier command-line script, and the vehicle for an
experiment in automated security (dependency updates, CVE scanning,
rebuilds and redeploys).

It's meant to be self-hosted. A technically minded person can fork the
repository and run a private exchange site for their family, friends or
community, quickly and cheaply, and change it to suit their group. That's
what sets it apart from the established free services.

Status: working app, not yet deployed, as of 2026-10-19.

## Goals

- **Double-blind.** Each person learns only who they're buying for. The
  organizer doesn't learn the assignments, and doesn't have to run the
  draw or send the emails.
- **Rules.** People in the same household never get each other. The
  organizer can add other exclusions, force a pairing ("Bob wants
  Carol"), and avoid repeating recent years' pairings.
- **Test mode.** Check the rules ahead of time without making the real
  draw.
- **Friendly emails** with the organizer's message, signed with their name.
- **Free, no ads, no unrelated email.**
- **Invite-only.** The operator invites people they know; they create a
  login and run their own exchanges. Participants need no account.
- **Easy to self-host and fork.** One small server, low running costs,
  clear setup instructions, and nothing specific to one family or group
  in the code.

## Architecture (decided)

| Area | Decision |
|---|---|
| Hosting | One Hetzner cloud server (ARM, Germany or Finland) |
| Runtime | Docker Compose: the official Caddy image plus the app image |
| HTTPS | Caddy, with Let's Encrypt certificates (P-384 keys) renewed automatically |
| App | Django 5.2 LTS under gunicorn (2–3 sync workers), dependencies managed with `uv` (`uv.lock`), base image `python:3.13-slim` (or `python:3.13-alpine`: see below) |
| Database | SQLite in WAL mode, with a busy timeout and Django's `"transaction_mode": "IMMEDIATE"` |
| Backups | Backblaze B2 (Amsterdam). Layer 1: Litestream continuous replication, in its own container, with a one-off restore container before the app starts. Layer 2: a nightly `sqlite3 .backup`, encrypted with `age` (the server holds only the public key), in a separate bucket with 30-day Object Lock and a write-only key. 30-day retention. A weekly automated restore test reports to healthchecks.io. |
| Secrets | Master copies in KeePassXC. A script on the Mac reads them with `keepassxc-cli` and installs them over SSH into `/etc/gift-exchange/secrets/` (root-owned, readable only by the container's user). Each service gets its own folder (`secrets/app/`), mounted read-only at `/run/secrets`, never as environment variables. (Compose `secrets` would need each file named in `compose.yaml`; the email provider's files depend on the provider.) CI never sees production secrets. |
| Email | An email provider's HTTPS API, via `django-anymail`: Mailjet by default (EU-based, with a free tier, and the only one tried so far), or any other provider Anymail supports, chosen with `EMAIL_PROVIDER`. Emails carry a private link, not the assignment. Every message turns off link and open tracking, so the provider doesn't rewrite private links to go through its servers, or record when each person opens the email and clicks. A provider that can't turn tracking off per message (Brevo, Amazon SES, Resend, Scaleway) is refused by Anymail, so its emails fail. That's opinionated: a setting to allow tracking could come later, if someone needs one of those. (Brevo was the first choice, but it turns tracking off only for a whole account, on request, so it was dropped before the first real send.) Emails come from the site's address as "Organizer via Gift Exchange", with Reply-To set to the organizer. Without the provider's secret files, development saves each email as a .eml file in `data/emails`. |
| Domain | The operator's own domain, with DNS at Cloudflare |
| Sign-in | Organizers: password (Argon2id), lockout after repeated failures (`django-axes`), optional two-factor codes. Invitation links are single use, expire after about 7 days, and are stored hashed. Only staff (the site's operator) can invite, for now. The new link is shown once, for the operator to send; emailing it comes with the email work. Plain Django sign-in views; two-factor codes come later, with `django-otp`. |
| Admin | Django admin, not public: Caddy answers 404. Operators use `django-admin` commands on the server instead. Reaching it through an SSH tunnel may come later. |
| CI | GitHub Actions: ruff (lint, formatting) and pytest on every push to `main` and every pull request; read-only permissions; actions pinned to commit SHAs. Dependabot: weekly grouped updates for uv and GitHub Actions, plus immediate security updates. GitHub security features: CodeQL (Python and Actions), secret scanning with push protection, private vulnerability reporting. Rulesets on `main`: CI's `test` job must pass (repository admins can still push directly), and no force-pushes or deletion. Dependabot's pull requests merge automatically once CI passes (a small workflow turns on GitHub's auto-merge), including new builds of the base images at the same tag, except major updates, which wait for review. Dependabot stays within `pyproject.toml`'s version ranges (`lockfile-only`) and on Python 3.13 images, so moving to a new Django or Python version is a decision, not an automatic update (#12 and #13 did both by themselves, and were reverted). A merge made that way doesn't trigger workflows on `main`, because it's made with the workflow's own token, so the image build and deploy will need a GitHub App token or another trigger. Dependabot was chosen over Renovate to start with, because it needs no app installed; revisit when image digests come in. A cooldown (waiting a few days before taking a new release) is on hold for now. |
| Local development | OrbStack |
| JavaScript | Our own JavaScript is welcome wherever it makes pages nicer. The risk to guard against is someone else's script running in our pages, so: no inline scripts (the Content-Security-Policy allows only `script-src 'self'`, which blocks injected script even if escaping ever fails); no third-party scripts (analytics, widgets, CDNs), since a compromised one could read assignments; core actions keep working without JavaScript, above all on the participant page, which opens in email apps' built-in browsers; and no npm build step unless it's really needed (if one comes, its packages join the dependency scanning). |

Static files are served by the app itself, with WhiteNoise: they're
collected into the image when it's built, with a hash of their contents in
their names, so browsers cache them for good. (Rather than Caddy serving
them from a volume shared with the app, which would have to be refreshed
on every release.)

Still open: Cloudflare proxy in front (optional).

**The image** (`Dockerfile`): two stages on `python:3.13-slim`, both
pinned by digest. The first installs the locked dependencies and the app
with `uv` and collects the static files; the second copies in just the
result, so uv and the source aren't in the image. It runs as an
unprivileged user (uid 10001), with the database in the `/data` volume and
secrets in `/run/secrets`. `deploy/start.sh` runs the migrations, then
gunicorn, with no access log (participants' links carry tokens) and no
control socket. It's built for ARM only, the server's architecture, on
GitHub's ARM runners.

The second stage also runs `apt-get upgrade`, since Debian's security
fixes reach its repository days or weeks before the base image is
rebuilt with them. CI builds that stage without its cache, so every
build, daily included, has the newest fixes, and its SBOM records which
versions. That trades away part of reproducibility: rebuilding a commit
later can give newer packages. But images aren't rebuilt for a release
(the release is the image `main` built for that commit, kept by digest),
and pinning fixed versions (tried until #68) broke whenever Debian
replaced one, since its repository keeps only the newest.

**The Alpine image** (`Dockerfile.alpine`) is the same, on
`python:3.13-alpine`: musl rather than glibc, and fewer packages, so a
smaller image with less to scan. The dependencies with compiled parts
(`cryptography`, `argon2-cffi`) come as wheels built for musl, so nothing
is compiled. It runs `apk upgrade` as it's built, since Alpine's fixes
reach its repository before the base image is rebuilt, and Alpine keeps
only the newest version of each package (so it's upgraded rather than
pinned, as with Debian). It's published alongside the Debian image, with `-alpine` on
each tag, so the two can be compared (findings especially), and a site
can run either. Fewer findings isn't only fewer packages: Debian's
security tracker lists every CVE that touches a package, including ones
it won't fix, while Alpine's database mostly lists vulnerabilities that
have a fix.

**Image CI** (`.github/workflows/image.yml`), on every pull request, on
`main`, and daily, for each image (Debian and Alpine):

1. Build the image.
2. Start it with throwaway secrets and check it serves pages and static
   files. Then start it behind Caddy with `deploy/compose.yaml`, as on the
   server, and run `deploy/check.sh` (below).
3. Scan it with grype. A fixable high or critical vulnerability fails the
   run; unfixed ones don't, since nothing can be done about them yet but
   wait. Every finding goes to the Security tab, each image's under its
   own category (`grype`, `grype-alpine`).
4. Except for pull requests: publish it to GitHub's container registry as
   `main` and `sha-<commit>` (`main-alpine` and `sha-<commit>-alpine`
   for the Alpine image), with two signed attestations stored with
   it: its build provenance (the commit and workflow run that built it)
   and its SBOM (SPDX, from syft). `gh attestation verify` checks them.

The daily run catches newly reported vulnerabilities in an unchanged
image, and publishes what Dependabot merged (its merges don't start
workflows). Dependabot also updates the base images' digests weekly.

**Running it** (`deploy/`): `compose.yaml` runs the app and Caddy. Only
Caddy is reachable from outside (ports 80 and 443). Both containers have
read-only file systems, apart from their volumes, drop all Linux
capabilities (Caddy keeps the one for binding ports 80 and 443), and
can't gain privileges. The app's health check asks for the sign-in page;
Caddy starts once the app is healthy. The `Caddyfile` sets HSTS, keeps
the admin site private, and logs requests with participants' tokens
replaced. `check.sh` checks a running site from its server: HTTPS, the
redirect from plain HTTP, headers, the admin site, static files, the log,
and that a client can't choose the address used for sign-in lockouts.
`install-secrets.sh` copies secrets from KeePassXC to the server.
Dependabot updates Caddy's digest weekly.

**Releases** (`.github/workflows/release.yml`) start from a version tag,
such as `v0.9.0`, on a commit whose image `main` has already published.
The tag must match the version in `pyproject.toml`. Nothing is rebuilt:
the release is that image (`sha-<commit>`), scanned again, then tagged
with the version (`0.9.0`), so what's released is exactly what was
checked. syft makes its SBOM (SPDX), which is attached to the GitHub
release and, signed with GitHub's attestations, stored with the image
(`gh attestation verify` checks it).

## Configuration

Everyone who self-hosts runs the same code and the same container image.
Anything specific to one installation comes from configuration at deploy
time, never from the code or the image. Tests use `example.org`.

**Site settings** aren't secret. They live in one file on the server,
`/etc/gift-exchange/site.env`, passed to the containers as environment
variables. The repository has a commented `site.env.example`.

| Setting | Example | Used by |
|---|---|---|
| `SITE_DOMAIN` | `giftexchange.org` | Caddy's site address (`{$SITE_DOMAIN}` in the Caddyfile), Django's `ALLOWED_HOSTS` and `CSRF_TRUSTED_ORIGINS`, links in emails |
| `EXTRA_DOMAINS` | `kriskindle.example` | Optional: more domains for the same site, separated by spaces (Caddy reads the same file, and needs spaces). Links (in pages and emails) use the domain the request came in on, which must be one of the site's domains, so a group can use the name that suits it. Caddy serves them all, with a certificate for each. |
| `SITE_NAME` | `Gift Exchange` | Page titles, email subjects and signatures |
| `EMAIL_PROVIDER` | `mailjet` | The email provider: any provider Anymail supports, by the name of its Anymail backend (`mailjet`, the default, `postmark`, `mailgun`, `sparkpost`, …) |
| `EMAIL_FROM` | `Gift Exchange <hello@giftexchange.org>` | Sender of all emails; must be on a domain verified with the email provider |
| `OPERATOR_NAME`, `OPERATOR_EMAIL` | | The privacy note and the contact address shown to users |
| `TIME_ZONE` | `Europe/Dublin` | Default for dates; organizers can set their own |
| `LITESTREAM_BUCKET`, `BACKUP_BUCKET`, `B2_ENDPOINT` | | Backups |
| Size limits | | Optional overrides of the defaults in "Size limits" |

**Secrets** stay separate, as files under `/etc/gift-exchange/secrets/`,
one folder per service (see the Secrets row above). The rule of
thumb: if leaking it would matter, it's a secret file; otherwise it can
go in `site.env`.

| Secret file | Contents |
|---|---|
| `django_secret_key` | Django's `SECRET_KEY`. Any further lines are older keys, kept as `SECRET_KEY_FALLBACKS` while rotating. |
| `assignment_keys` | Fernet keys for encrypting assignments, newest first. The first encrypts; all of them decrypt. |
| `anymail_webhook_secret` | Optional: `user:password`, which the email provider sends with its reports on each email (bounces and so on). It's part of the webhook address given to the provider. Without it, those reports aren't received. |
| `<provider>_…` | The email provider's Anymail settings, one file each, named after the setting in lower case: `mailjet_api_key` and `mailjet_secret_key` for Mailjet's `MAILJET_API_KEY` and `MAILJET_SECRET_KEY` |

Each file holds one value per line, newest first. With `DJANGO_DEBUG=1`
(development and tests), missing files fall back to fixed development
values; in production they're an error.

**Self-hosting documentation** is part of the product:
[SELF-HOSTING.md](SELF-HOSTING.md) covers what's needed, the email
provider's DNS records, the server, `site.env`, the secrets, and starting
and upgrading. Backing up and restoring come with backups.

## Data model

```
User (organizer) ──< Invitation
   │
   ├──< Exchange ──< Participant ──── Assignment (receiver encrypted)
   │       │             └──< EmailLog
   │       └── circle (optional while a draft)
   │
   └──< Circle ──< Household
           ├──< Person ─── household (optional)
           └──< Rule   (giver Person → receiver Person, EXCLUDE | REQUIRE,
                        standing or for one exchange)
AuditEvent
```

A **gift exchange** is the main thing: organizers come to create one, so
the home page leads with it. A **circle** is the lasting group of people
it's for ("the Smith family"): people, households and standing rules,
reused from one gift exchange to the next. An **exchange** is one event ("Christmas 2026"): who takes
part this time, one-off rules, the draw and the emails. The model is
`Circle` rather than `Group` to avoid clashing with Django's
`auth.Group`.

| Model | Main fields | Notes |
|---|---|---|
| User | email (sign-in name), display_name, password (Argon2id), is_staff | Custom user model from the start. 2FA devices come from `django-otp`. |
| Invitation | email, token_hash, invited_by, created_at, expires_at, accepted_at, revoked_at | Single use; only the hash of the token is stored |
| Circle | owner (User), name, created_at | One owner for now; co-organizers maybe later |
| Household | circle, name | Members never give to each other, in either direction |
| Person | circle, name, email, household (nullable) | Name unique within the circle. Email not unique, so a child can share a parent's address. |
| Rule | circle, exchange (null means standing), giver, receiver, kind (EXCLUDE or REQUIRE), note | One direction each; the UI's "both ways" makes two rules |
| Exchange | owner, circle (optional while a draft), name, gift_date (optional while a draft), draw_date (optional, shown to participants), budget, note (the message with the draw), join_note (the message in the "Are you in?" email), status, confirm_first (default false), avoid_repeats, allow_mutual (default false), single_loop (default false), drawn_at, sent_at, archived_at | `avoid_repeats` is the number of previous exchanges in the circle whose pairings to avoid. `allow_mutual` allows A→B together with B→A. `single_loop` makes the draw one loop through everyone (A→B→C→…→A); when it's on, `allow_mutual` has no effect. |
| Participant | exchange, person, link_rotated_at, response (pending, in, declined), responded_at, gift_status (not_yet, bought, sent), gift_status_at, revealed_at, withdraw_requested_at, withdrawn_at, created_at | Who takes part in this exchange; the private link points here |
| GiftIdea | participant, text (up to 280 characters), created_at, updated_at | Ideas for yourself, seen only by your giver. Up to 10 per participant; deleted at archive. |
| Assignment | giver (Participant, unique), receiver_ciphertext, created_at, updated_at | See "Assignment secrecy" |
| EmailLog | participant, kind (join, assignment, reassignment, removed, reminder, called_off), sent_at, provider_message_id, status (sent, delivered, bounced, blocked, complaint, unsubscribed, failed) | Never stores email bodies. "Failed" means the provider refused the email when it was sent. The rest come later, from the provider's reports through Anymail's webhook (`/anymail/<provider>/tracking/`, which exists only once `anymail_webhook_secret` is installed): delivered, bounced (the provider has given up), blocked (it won't send to that address, after an earlier bounce, unsubscribe or spam complaint) complaint (marked as spam) and unsubscribed (they clicked the unsubscribe link some providers add, such as Mailjet on its free plan). A problem is never replaced by "delivered". The progress page shows problems, and "✓ Email delivered" once the provider reports it, so organizers can tell an email that arrived from one with no news yet; the send-again page explains problems. |
| AuditEvent | actor, action, target, created_at, ip | Sign-ins, invitations, draws, sends, rule changes, withdrawals, admin actions |

### Rules

- **Allowed pairing.** Giver G may get receiver R only if all of these
  hold:
  - G ≠ R;
  - they're not in the same household;
  - no EXCLUDE rule applies to G→R, either standing or for this exchange;
  - G→R didn't happen in the circle's last `avoid_repeats` exchanges.
- **Forced pairings.** A REQUIRE rule fixes G→R. It's rejected if it
  conflicts with the same-household or EXCLUDE rules, or with another
  REQUIRE rule that has the same giver or the same receiver. With mutual
  pairs off, REQUIRE rules A→B and B→A are rejected together. A forced
  pairing wins over avoiding recent pairings: rejecting it would tell the
  organizer who gave to whom last time. Forced pairings involving someone
  who isn't taking part are ignored.
- **Structure.** By default no mutual pairs are allowed (if A gives to B,
  B doesn't give to A). Optionally the draw must be a single loop.

### Exchange lifecycle

`Draft` → `Joining` → `Sent` → `Archived`

- **Draft:** edit participants and rules, run test mode.
- **Joining** (only if `confirm_first`, which is off by default: many
  groups have agreed beforehand and just want the draw; it suits looser
  groups, where the email is the first they hear of it): "you're in" emails have gone out.
  Participants confirm or decline, and add gift ideas. These emails also
  confirm that addresses work. Before drawing, the organizer decides
  whether to include or leave out anyone who hasn't responded. Without
  `confirm_first`, the exchange goes straight from Draft to Sent.
- **Draw and send** is one action, started manually by the organizer
  after a confirmation page. The organizer can't see the draw, so a
  separate "drawn but not sent" stage would add nothing. Once the draw
  is made, the rules are locked.
- **Sent:** assignment emails have gone out. People can still withdraw,
  and late joiners can be added (see below).
- **Archived:** about 60 days after the gift date. See "Retention".

### Assignment secrecy

- Only the receiver is encrypted. It's stored as
  `MultiFernet.encrypt("exchange_id:giver_id:receiver_id")`. The IDs are
  checked when decrypting, so an encrypted value can't be copied to a
  different row.
- One module decrypts (`secrecy.py`), and only two places use it:
  showing a participant their own assignment, reached through their
  private link; and the draw, which needs recent pairings for
  `avoid_repeats` and the current draw for repairs. Neither shows the
  result to the organizer. Organizer pages and the admin site never
  decrypt. A test checks which modules import `secrecy.py`.
- The database can't enforce "each person receives exactly once" because
  receivers are encrypted. The draw checks that the whole result is a
  valid assignment before encrypting, and saves it in one transaction.
- The draw uses `secrets.SystemRandom`. Seeds are never logged or stored.
- Private links carry the participant's ID and a version, signed with the
  site's secret key (`links.py`); nothing about them is stored. So every
  email to a participant (the first, the draw, reminders) can carry the
  same working link. "Get a new link" changes the version
  (`link_rotated_at`), so old forwarded links stop working. (Earlier
  plan: random tokens stored hashed, but then a link could never be sent
  again.) Anyone with the secret key could make links, but they could
  also forge sessions, so it's no extra exposure.

### Matching algorithm

The allowed pairings form a directed graph with an arrow G→R for every
allowed pairing. A valid draw is a perfect matching from givers to
receivers using only allowed arrows. On top of that, there must be no
mutual pairs (unless `allow_mutual`), or the draw must be a single loop
(if `single_loop`).

The code is a pure Python module (`matching.py`) with no Django and no
dependencies. Up to 50 participants.

1. **Feasibility.** Run maximum bipartite matching (augmenting paths).
   - If there's no perfect matching, use Hall's theorem to explain why:
     find the set of k givers who between them can only give to fewer than
     k people, e.g. "Alice, Bob, Erin and Grace can only give to Carol,
     Dan and Frank between them".
   - Re-check with each type of rule relaxed to suggest fixes, e.g. "it
     would work if repeats were avoided for 1 year instead of 2".
   - If the structure settings add constraints, a perfect matching is
     necessary but not sufficient. A randomized backtracking search with
     pruning and a time limit then finds a valid draw, or explains the
     failure, e.g. "every possible draw has Carol and Dan giving to each
     other". For a single loop (a Hamiltonian cycle, NP-complete in
     general), a timeout gives "couldn't find a single loop with these
     rules".
2. **Fair draw.** Every valid draw should be equally likely.
   - Rejection sampling: fix the forced pairings, shuffle the remaining
     receivers with `secrets.SystemRandom` (Fisher–Yates), and accept if
     every rule and structure setting holds. For a single loop, shuffle a
     cyclic order of the participants instead. This is exactly uniform.
   - Fallback after about 2 seconds: start from a valid draw found by the
     search, then randomize it with a long sequence of random swaps that
     keep it valid (a Markov chain whose steady state is uniform). This is
     approximately uniform; record which method was used, and warn in
     test mode.
   - Validate the complete result before encrypting and saving it.
3. **Test mode.** Run about 1,000 fair practice draws and count how often
   each giver gets each receiver. This works for every setting. Nothing is
   saved.
4. **Repairs** (withdrawals and late joiners). Search for the smallest
   change that keeps every rule and structure setting: change 1 existing
   giver, then 2, then 3, otherwise offer a full redraw. Among equally
   small changes, choose at random. (Without the structure settings this is the
   classic assignment problem, solvable exactly by the Hungarian algorithm,
   but a small bounded search handles every setting with one method.)

Tests use Hypothesis, a property-based testing library (needed for tests
only), to generate random groups and rules. They check that:

- every draw is valid;
- "impossible" agrees with a brute-force check for small groups;
- repairs are minimal;
- a statistical test on a tiny group shows every valid draw coming up
  equally often.

### Test mode

- It reports whether a valid draw exists, and explains why if not. It
  saves nothing.
- From the practice draws, it shows how predictable each person's
  assignment is. It warns when the rules come close to revealing the
  result, e.g. "with these rules, Alice gets Dan in 85% of draws", or
  "Alice can only ever get Dan".
- It warns when the draw would only be approximately uniform.
- Details (`checks.py`): 1,000 practice draws. "Very predictable" means
  one receiver in at least 75% of them. Givers with a forced pairing are
  left out, since that's predictable on purpose. When no draw is
  possible, it suggests what to change; "avoid fewer previous exchanges"
  only when recent pairings exist.
- Names can hint at who gave to whom in recent exchanges (the rules
  avoid those pairings), so the "Show details" warning says so.
- Setup can change only while the exchange is a Draft. People added to
  a circle join its draft gift exchanges (ticked), since those are still
  being set up; gift exchanges that have started don't change.

### Organizer screens

Responsive. Setup is probably done on a laptop and checking progress on
a phone, so both have to work. The organizer's own assignment arrives
by email like everyone else's, and never appears on organizer screens.

1. **Home.** Leads with **Create a gift exchange**, then the organizer's
   gift exchanges (ended ones last). Actions on a gift exchange start
   here: each card shows its circle, status ("Draft", "Asking who's in",
   "Drawn", "Ended"), date and progress ("5 of 7 in", "3 of 7 have
   looked · 2 gifts bought"), and a button for the next step: **Draw and
   send** (or **Send "Are you in?"**, then **Draw and send**), then **End
   gift exchange**. Each opens a summary page (see below). Tapping a
   card opens the gift exchange. Then their circles, and "New circle".
   Swiping a gift exchange or a circle left leads to its delete
   confirmation.
2. **Circle page.**
   - The circle's name (blank at creation means "My Circle"), renamed
     with the pencil next to it. Delete circle, after a confirmation
     page (see "Delete gift exchange" below for what happens to its gift
     exchanges). On the home page, swiping a circle left also leads to
     that confirmation.
   - People are grouped by household: add, edit, delete. (There's no
     "inactive" state: to leave someone out of one gift exchange, untick
     them there.)
     Deleting asks for confirmation, and isn't allowed while the person
     is in a gift exchange that has started (that's a withdrawal).
     Tapping a person's row edits them; swiping it left deletes (via the
     confirmation page). Swiping left anywhere else on the page goes home.
   - **Paste a list:** lines of `Name, email`, like the old script's
     file.
   - Standing rules, offered as "both ways" or one way.
   - "Used by", linking to the gift exchanges that use the circle.
3. **Gift exchange page.** "Create a gift exchange" makes a draft named
   "My Gift Exchange" straight away and opens this page. While it's a
   draft, it's a data entry form: one page with sections, not a wizard,
   and one **Save** (and Cancel) at the bottom, both going home. "Add a
   rule" and "Check the rules" save the form first, so nothing typed is
   lost. Once it's under way, tapping the card shows its **progress**
   instead (see the dashboard below). Sections:
   - **Who's it for?** Choose one of the organizer's circles, or create
     a new one (which opens the circle page to add people; its "Used by"
     line links back). Once chosen, the circle is shown as a card with
     some of its people's names; tapping it opens the circle to edit
     them. The circle can't be changed afterwards (too unusual to offer).
   - the name, renamed with the pencil next to it at any stage
     (participants see the new name on their page);
   - basics (gift date, draw date, budget) and two messages: one in the
     draw email (also shown on everyone's page), one in the optional "Are
     you in?" email. Messages allow `*bold*`, `_italic_`, `~~crossed
     out~~`, https links and paragraphs; everything else, HTML included,
     is shown as typed (`markup.py`). **Preview emails** shows each email
     exactly as it will be sent, addressed to one of the people taking
     part. Emails end with the organizer's name, then a small "Sent with
     Gift Exchange" line.
   - who's in (everyone in the circle ticked by default);
   - rules for this exchange (with an optional private note, e.g. the
     reason for a forced pairing);
   - settings (avoid repeats, allow mutual pairs, single loop, confirm
     first);
   - **Check the rules** (test mode). By default it shows only counts,
     e.g. "1 person's assignment is very predictable". Names are behind
     "Show details", with a warning that this may reveal likely
     assignments, including the organizer's own if they take part.
   - The main button: "Send 'you're in' emails", or "Draw and send" when
     `confirm_first` is off.
   - Delete gift exchange, after a confirmation page. If it's under way,
     that calls it off: the page offers (ticked by default) a short "called
     off" email, with no link, to everyone still in it. Deleting a circle
     does the same for its gift exchanges under way, deletes its ended
     ones, and keeps its drafts (without a circle).
   **Summary pages**, before anything is sent: who gets an email (names
   and addresses), anything missing or a rules problem, the email itself
   (the preview, shown in the page), then the button to go ahead, or
   Cancel. **End gift exchange** has one too: everyone's link then says
   it has ended, nobody is emailed, and its pairings still count for
   "avoid repeats".
4. **Exchange dashboard** (the progress page, once under way; so far it
   lists each person's answer, whether they've looked, gift status, and
   failed emails and requests to be taken out).
   - A banner for withdrawal requests.
   - One row per participant: response, email status (with bounces
     flagged), revealed or not, and gift status.
   - **Send again** on each row, for anyone with something to look at:
     their latest email ("Are you in?" or the draw), to that person only.
     The page shows their address, editable to fix a wrong one, and a
     "Give them a new link" box, so the old link stops working (for a
     forwarded email). Changing the address always gives a new link,
     since the old one went somewhere else.
   - Reminders to a filtered group (no response yet, or not bought yet),
     with a cap on how often they can be sent.
   - "Add a late joiner", "Draw and send" (during Joining), and "End
     exchange now".
5. **Withdrawal review.** "Remove Erin? 1 other person will get a new
   assignment email." It shows only the number of people affected. The
   organizer can also remove someone directly.

Later: scheduled automatic draw on `draw_date`; co-organizers; a message
to everyone.

### Participant page

Mobile-first and one column, because most people open it from an email on
a phone. Plain wording. Works without JavaScript (the site's own small
scripts only add conveniences, like swiping); no third-party scripts or
fonts; strict Content-Security-Policy.

**Getting in.** The private link is the participant's only identity.

- Opening the link changes nothing. Email security scanners open links
  automatically, so a visit doesn't count as "viewed", and nothing is
  single-use.
- On the first visit, the app swaps the token for a session cookie
  limited to that participant, and redirects to a clean URL. The session
  remembers the link's version, so a new link also shuts out browsers
  that opened an old one.
- Every page sets `Referrer-Policy: same-origin`, so URLs are never sent
  to other sites, and `noindex`. Not `no-referrer`: with it, browsers send
  `Origin: null` on form posts, which fails Django's CSRF check. Caddy's
  access logs are set up not to record the token.
- When people share an email address, each still gets their own email and
  link, and the subject names them ("For Frank: …").

**What it shows**, by exchange status:

| Status | Page |
|---|---|
| Joining | "Bob has added you to *Christmas 2026*." Buttons: "I'm in" and "Not this time". Add gift ideas for yourself. Shows the draw date. |
| Sent | The main page (below) |
| After gift_date | "Hope you enjoyed it!" Ideas and status are still visible. |
| Archived | Only "This exchange has ended". |

**Main page**, top to bottom:

1. The exchange name, the circle, the organizer, the gift date with a
   countdown, and the budget.
2. "You're buying for…" with a **Tap to reveal** button. Revealing is a
   button press (a form POST), never just opening the page. It also
   protects against someone glancing at the screen. Once revealed, it
   shows the receiver's gift ideas.
3. Your gift status: not yet, bought, sent. Only the organizer sees it,
   for each person, which reveals nothing about who they're buying for.
   Receivers see nothing about their incoming gift.
4. Your own gift ideas (only your giver sees them): add, edit, delete.
   Text is escaped. Only `https://` links are made clickable, with
   `rel="noopener nofollow"`.
5. The organizer's note.
6. Who's taking part (names only).
7. "Shared your link by mistake?" Emails them a new link, and the old one
   stops working, for anyone who has it; this browser stays signed in.
   Anyone holding the old link can press it, but the new link goes only
   to the participant's own address. At most 5 emails per participant a
   day, so it can't flood an inbox. (Lost the email? The organizer sends
   it again.)

**Undecided:** whether participants can ask to be taken out after the
draw ("Can't take part anymore?"), which would ask the organizer, who
confirms before the withdrawal repair runs (never instantly, because of
forwarded links and accidental taps). It stays off until withdrawals
are decided. The data model keeps `withdraw_requested_at` for it.

**Later:** anonymous questions from giver to receiver ("What size are
you?"). **Not planned:** postal addresses, because they're the most
sensitive data the app could hold.

### Someone withdraws after the emails go out

When participant P withdraws, let G be P's giver and R be P's receiver.
The repair search (see "Matching algorithm") finds the smallest valid
change:

1. **Simple fix.** If G→R is allowed, G now gives to R. Only G gets a new
   email, and P's assignment is deleted. With a single loop, this keeps the
   loop intact.
2. **Swaps.** Otherwise, change one or two more givers, e.g. G gives to Y
   and X gives to R. This includes the case where G and P were giving to
   each other, so that R = G. Only the changed givers get new emails.
3. **Full redraw.** If nothing smaller works, offer a full redraw, which
   emails everyone.

The organizer is told only how many people will be re-notified, never who.
P gets a short "you've been removed" email. Each withdrawal is recorded as
an AuditEvent.

### Someone joins after the emails go out

This is the reverse of a withdrawal. The organizer adds new participant N
(from the circle, or a new person). The repair search picks an existing
pairing X→Y such that X→N and N→Y are both allowed. Then X gives to N,
and N gives to Y. Only X gets a new email; N gets a normal assignment
email. With a single loop, this keeps the loop intact. If no such
pairing exists, search for larger changes as for withdrawals.

### Retention

- **At archive time** (about 60 days after the gift date): private links
  stop working, and gift ideas, statuses and email logs are deleted.
- **Encrypted assignments** are kept only as long as needed for
  `avoid_repeats`, then deleted.
- **Circles and people** are kept until the organizer deletes them. A
  circle unused for 2 years is deleted after a warning email.
- **Deleting an account** deletes everything it owns.
- **Backups** expire within 30 days, so deleted data is gone everywhere
  within 30 days.

### Size limits

These are settings, checked in forms and in the draw:

- up to 5 circles per user;
- up to 50 people per circle;
- up to 10 gift exchanges per user that haven't ended, drafts included;
- up to 4 exchanges per circle per year;
- a daily cap on emails per exchange.

## Next

- Withdrawals and late joiners (the repair), and reminders.
- Done: sign-in, invitations, circles, gift exchange setup with test
  mode, "Are you in?" and "Draw and send" emails, the participant page
  (answer, gift ideas, tap to reveal, gift status, asking to be taken
  out), a progress list for the organizer, ending and calling off gift
  exchanges, sending an email again, new links, a real send through
  Mailjet, and the provider's reports of bounces, blocks and spam
  complaints.
- Deployment. Done: the Compose file and Caddyfile, the secrets script,
  the site check, and the self-hosting guide. Still to do: the server
  itself, backups, and redeploying when a new image is published.
