# OccupySaaS Discord Agent Roster (Review Package)

This document is the pre-invite review package for bringing the **7 sovereign
specialist agent bots** into the OccupySaaS Discord server alongside **Aither**.
The machine-readable policy lives right beside it in
[discord-agent-roster.yaml](discord-agent-roster.yaml).

Nothing is invited automatically. Server managers can review every permission,
default role scope, and quiet-mode guardrail below — and choose to invite all 7,
start with a smaller engineering wave, or skip any bot entirely.

---

## Why split Aither into single-purpose bots

Right now, adding new domain workflows to a single bot bloats Aither's slash
command menu and forces one permission/role scope to cover everything from casual
Q&A to code reviews and release drafting.

Splitting into focused bots gives the server four practical advantages:

1. **Cleaner `/` menu** — Specialist bots mount zero collective/community plugin
   packs, so commands are not duplicated across 8 bots. Aither stays lightweight
   for general triage and community Q&A.
2. **Per-lane role scoping** — You can keep Aither's `/ask` open to `@everyone`,
   scope **Demiurge** to `Builder` / `Contributor` / `Maintainer`, and keep
   **Hera** restricted to `Maintainer` / `Moderator`.
3. **Clearer identity in threads** — When someone asks `@Lyra` to verify a spec
   or `@Vera` to draft a changelog, everyone in the thread immediately sees which
   specialist answered.
4. **Opt-in rollout** — You can invite only the bots OccupySaaS wants (for
   example, Wave 1: **Demiurge**, **Lyra**, **Vera**, **Atlas**) and leave
   creative/outreach bots (**Iris**, **Hera**, **Saga**) for later or omit them.

---

## Quiet-mode & safety guarantees

These bots are pre-configured so they do **not** drop into Discord like a nuclear
bomb:

- **Mention-only & slash-only.** Every bot stays completely silent unless
  explicitly `@mentioned`, invoked with a `/` command, or DMed.
- **Zero unsolicited broadcasts.** No scheduled posts, no welcome blasts, no
  auto-commenting on random messages.
- **Zero voice auto-joins.** `CONNECT` and `SPEAK` are not even in the OAuth2
  permissions integer; no bot can enter a voice channel uninvited.
- **Zero server-wide pings.** All bot replies send `allowed_mentions: {"parse": []}`,
  so no bot can ever trigger `@everyone`, `@here`, or role pings.
- **Short public replies by default.** Any public-channel answer over **700
  characters** posts a 1–3 sentence summary in-channel and sends the full answer
  to the asker via DM (or a reply thread if DMs are closed). Callers can still
  explicitly ask for `full` or `detailed` when they want the whole text inline.
- **Instant, durable channel mute.** Anyone in a channel or thread can say
  `@<Bot> mute` or `@<Bot> be quiet`. The mute persists across restarts until
  that member or a server manager says `@<Bot> unmute`.
- **Per-bot reply visibility & member ignores.** Server managers can switch any
  bot's default reply visibility (`public`, `private`, or `bot_channel`) with
  `/settings visibility`, and moderators can mute a specific member from a bot
  using `/aither-ignore` / `/aither-unignore`.
- **Bring your own model (optional).** Every bot supports `/model setup` if
  OccupySaaS ever prefers pointing a bot at its own OpenAI-compatible endpoint.

---

## Least-privilege Discord permissions (`277025508416`)

Every OAuth2 invite link below requests the exact same least-privilege chat
permissions integer **`277025508416`** (`scope=bot applications.commands`):

| Permission | Bit | Value | Why it is requested |
|---|---:|---:|---|
| Add Reactions | `1 << 6` | `64` | Acknowledge requests or status with reactions |
| View Channels | `1 << 10` | `1024` | Read channels where the bot is explicitly allowed |
| Send Messages | `1 << 11` | `2048` | Reply when `@mentioned` or invoked via `/` commands |
| Embed Links | `1 << 14` | `16384` | Render structured cards and linked citations |
| Attach Files | `1 << 15` | `32768` | Attach diffs, diagrams, specs, or visual assets |
| Read Message History | `1 << 16` | `65536` | Read surrounding thread context when asked |
| Use Application Commands | `1 << 31` | `2147483648` | Handle scoped slash commands |
| Send Messages in Threads | `1 << 38` | `274877906944` | Answer inside threads without cluttering main channels |

**Explicitly excluded (never requested):** `Administrator`, `Manage Server`,
`Manage Channels`, `Manage Roles`, `Manage Webhooks`, `Manage Messages`,
`Kick Members`, `Ban Members`, `Timeout Members`, `Mention Everyone`,
`Create Public Threads`, `Manage Threads`, `Connect`, and `Speak`.

> Note: Aither also works on the minimal 4-permission baseline (`84992`: View
> Channels, Send Messages, Embed Links, Read Message History) if you prefer not
> to touch Aither's existing grant.

---

## Roster & least-privilege OAuth2 invite links

All application IDs below are public Discord client IDs (zero tokens or secrets).
Discord lets you select the destination server and review every checkbox before
authorizing.

| Bot | Wave | Focused Specialty | Application ID | Default Allowed Roles (beyond `/status`) | OAuth2 Invite Link (`permissions=277025508416`) |
|---|---|---|---|---|---|
| **Aither** *(already in server)* | Existing | General coordinator, community Q&A, onboarding triage | `1470273764708057120` | `/ask`: `@everyone`; `/artifact`, `/share`: `Verified`, `Contributor`, `Maintainer` | [Authorize Aither](https://discord.com/oauth2/authorize?client_id=1470273764708057120&scope=bot%20applications.commands&permissions=277025508416) |
| **Demiurge** | Wave 1 | Code implementation, debugging, refactoring, tests | `1566440918687547504` | `Contributor`, `Maintainer`, `Builder` | [Invite Demiurge](https://discord.com/oauth2/authorize?client_id=1566440918687547504&scope=bot%20applications.commands&permissions=277025508416) |
| **Lyra** | Wave 1 | Deep research, public-spec verification, cited synthesis | `1566440984055910523` | `Verified`, `Contributor`, `Maintainer`, `Researcher` | [Invite Lyra](https://discord.com/oauth2/authorize?client_id=1566440984055910523&scope=bot%20applications.commands&permissions=277025508416) |
| **Vera** | Wave 1 | Docs, READMEs, ADRs, specs, runbooks, release notes | `1566441256521957506` | `Contributor`, `Maintainer` | [Invite Vera](https://discord.com/oauth2/authorize?client_id=1566441256521957506&scope=bot%20applications.commands&permissions=277025508416) |
| **Atlas** | Wave 1 | Architecture review, roadmaps, task decomposition | `1566440848521035867` | `Maintainer`, `Lead`, `Contributor` | [Invite Atlas](https://discord.com/oauth2/authorize?client_id=1566440848521035867&scope=bot%20applications.commands&permissions=277025508416) |
| **Iris** | Wave 2 | Diagrams, UI/product visuals, image & media assets | `1566441056130830486` | `Verified`, `Contributor`, `Creator` | [Invite Iris](https://discord.com/oauth2/authorize?client_id=1566441056130830486&scope=bot%20applications.commands&permissions=277025508416) |
| **Hera** | Wave 2 | Release announcements & outreach drafts (on-demand only) | `1566441305481941032` | `Maintainer`, `Moderator` | [Invite Hera](https://discord.com/oauth2/authorize?client_id=1566441305481941032&scope=bot%20applications.commands&permissions=277025508416) |
| **Saga** | Wave 2 | Creative writing, storytelling, optional community lore | `1566441150565585007` | `Verified`, `Saga`, `Member` | [Invite Saga](https://discord.com/oauth2/authorize?client_id=1566441150565585007&scope=bot%20applications.commands&permissions=277025508416) |

---

## Role-based command scoping (fail-closed)

Every bot enforces the same central role gate before running any slash command:

1. **Server managers are never locked out.** Anyone holding Discord's
   `Manage Server` or `Administrator` permission always passes, including
   `/command-role` administration.
2. **Deterministic precedence:**
   `Live /command-role server override` > `Guild-specific YAML rule` >
   `Default YAML rule` (and within each layer, an exact command like `status`
   beats the bot wildcard `*`).
3. **Fail-closed on mismatch.** If a rule restricts a command and the caller
   does not hold one of the allowed role names (matched case-insensitively) or
   role IDs, the bot refuses with a private ephemeral message naming the
   required role(s).

### Baseline role mapping

| Scope | Command(s) | Default Allowed Roles |
|---|---|---|
| All 8 bots (`*`) | `/status`, `/card`, `/people` | `@everyone` |
| All 8 bots (`*`) | `/settings`, `/command-role`, `/model`, `/selfhost` | Server managers (`admin` / `Manage Server`) |
| All 8 bots (`*`) | `/aither-ignore`, `/aither-unignore` | Moderators (`Manage Server` or `Moderate Members`) |
| **Aither** | `/ask` | `@everyone` |
| **Aither** | `/artifact`, `/share` | `Verified`, `Contributor`, `Maintainer` |
| **Atlas** | `*` (all non-status commands) | `Maintainer`, `Lead`, `Contributor` |
| **Demiurge** | `*` (all non-status commands) | `Contributor`, `Maintainer`, `Builder` |
| **Hera** | `*` (all non-status commands) | `Maintainer`, `Moderator` |
| **Iris** | `*` (all non-status commands) | `Verified`, `Contributor`, `Creator` |
| **Lyra** | `*` (all non-status commands) | `Verified`, `Contributor`, `Maintainer`, `Researcher` |
| **Saga** | `*` (all non-status commands) | `Verified`, `Saga`, `Member` |
| **Vera** | `*` (all non-status commands) | `Contributor`, `Maintainer` |

OccupySaaS's existing role names (`Maintainer`, `Contributor`, `Builder`,
`Reviewer`, `Spec writer`) work directly — either by updating
[discord-agent-roster.yaml](discord-agent-roster.yaml) in this PR or live in
Discord below.

---

## Adjusting allowed roles live in Discord (3 commands)

Any server manager (`Manage Server`) can tighten, widen, or inspect any bot's
command permissions in real time without editing YAML or restarting anything:

1. **Restrict or open a command (or `*` for the whole bot):**
   `/command-role set command:<name|*> role:<@Role>` or
   `/command-role set command:<name|*> roles:Builder, Contributor, Maintainer`
   *(use `roles:@everyone` to open a command to all members)*.
2. **Remove a live server override (fall back to the YAML baseline):**
   `/command-role clear command:<name|*>`
3. **Inspect all active live overrides and baseline rules for that bot:**
   `/command-role list`

**Quick examples (run on the target bot):**

- Lock all of Demiurge to OccupySaaS Builders and Maintainers:
  `/command-role set command:* roles:Builder, Maintainer`
- Keep Demiurge's `/status` open to everyone while everything else stays scoped:
  `/command-role set command:status roles:@everyone`
- Remove the custom override on `/ask`:
  `/command-role clear command:ask`

---

## Review checklist for Tom

- [ ] Confirm which bots to bring in first (Wave 1 only, all 7, or a custom subset).
- [ ] Confirm or edit default role names in [discord-agent-roster.yaml](discord-agent-roster.yaml) to match the exact roles in the OccupySaaS Discord server.
- [ ] Decide whether any bot should default to `private` or `bot_channel` reply visibility via `/settings visibility` once invited.
