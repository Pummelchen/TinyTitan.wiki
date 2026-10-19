<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# TinyTitan Plugin (`dsh-tinytitan`)

`plugins/dsh-tinytitan` is the DeepSeek Harness bundle that points the harness at a
local TinyTitan server, and keeps it pointed there. It is the one the installer sets
up: `tools/dsh_local.sh` installs a pinned harness under `~/.tinytitan` and adds this
bundle, and `tools/server_launcher.sh --web` starts a TinyTitan server and opens the
harness in the browser.

It is deliberately thin. The harness's own `llm-pi-ai` adapter serves the models, so
this package adds **configuration**, not a protocol implementation — it never
patches the harness, and a harness upgrade cannot desynchronise a copied protocol.

## What it does

Two jobs, both at boot, both idempotent.

**Keeps the route current.** [Local Server and Launchers](OpenAI-Compatible-Server)
generates the harness's `llm-pi-ai` route block from the models installed under
`models/`. This plugin runs that at boot and watches `models/` afterwards, so an
install you start and finish while the harness is running reaches the model picker
without a restart — and a deletion stops being offered. Where no server has been
built yet it reads the folder itself, by the same rules, so an installed model is
still listed.

**Mounts a compaction backend that does not think.** Compaction calls name no
reasoning level, so they inherit the route's default — and against a local thinking
model that spends a summariser's whole output budget inside its reasoning block,
costing tens of seconds on every new session. The plugin registers an agent preset
built from the harness's own shipped `standard` composition, with that row pointed
at `dsh-tinytitan/backend`, which forces thinking off for those calls only;
ordinary turns keep the route's level. While you have selected no preset of your
own, this one is the default; a choice you make on the Agent presets page is never
overwritten. **Session titles are not covered**: they are issued by a host-plane
plugin with its own context, which a bundle cannot wrap, so the route's own
`reasoning` setting is the only lever there.

## Install

The supported path is the installer — one command, and nothing from npm on either
side:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Pummelchen/TinyTitan/main/tools/install_tinytitan.sh)"
```

It offers the browser chat window once a model is installed, downloads this
project's source archive for the release tag — the bundle lives in
`plugins/dsh-tinytitan` there — and `tools/dsh_local.sh ensure` adds it to a
private, pinned harness. **The bundle is deliberately not published to npm**: the
archive is the delivery, so neither this project nor the user needs a registry
account, and the catalogue entry points at the repository.

From a checkout, or to re-install the bundle after editing it:

```bash
dsh plugin --profile web add file:/path/to/TinyTitan/plugins/dsh-tinytitan
```

Restart DSH and the plugin reports what it did. Or let `tools/dsh_local.sh` do it:
it sets the bundle up inside its own `DSH_HOME`, isolated from any
harness you already run — a harness of your own is never read, written or stopped.

That isolation covers the caches too, which is the part that is easy to miss: our
`dsh` lives in a private npm prefix, pnpm's store **and** pnpm's own home
(`~/Library/pnpm`) are redirected, and npm keeps its cache, logs and user config
inside `~/.tinytitan/dsh` rather than `~/.npm`. The harness launches with a private
`XDG_CACHE_HOME` and `XDG_STATE_HOME` as well. `HOME`, `XDG_CONFIG_HOME` and
`XDG_DATA_HOME` stay the user's on purpose — the agent runs inside their
repositories, so it has to *read* their git identity and their `gh`/registry
credentials. Everything it installs lands under that one root; your `~/.npm`,
`~/Library/pnpm`, `~/.cache` and `~/.local/state` gain nothing.

> [!IMPORTANT]
> A `file:` install is a **copy, not a link.** After editing the plugin, re-install
> it (`dsh plugin --profile web remove dsh-tinytitan`, then `add` again) and restart
> the harness, or DSH keeps running the copy it made. The failure is silent — the
> plugin still works, just at the version you installed.

## Upgrading from an older harness

The preset keeps its id (`tinytitan`), so sessions already on it keep working —
only the declaration changed, from a generated file to a registry entry. Two
things to know after the move to DSH 0.2.0:

- The default preset is a registry field now, and the plugin points it at
  `tinytitan` **only while you have selected nothing**. If you had picked another
  preset, choose **TinyTitan** on the Agent presets page to get the quiet
  compaction back; your choice is never overwritten.
- `~/.dsh/.agent-presets/tinytitan/` is the old generated preset and is inert
  (0.2.0 does not read that directory) — deleting it is optional. Your migrated
  `settings.yaml` is kept as `settings.yaml.imported`.

## Supported harness version

This bundle supports **exactly one DeepSeek Harness release: `0.2.1-rc.2`** — not
older, not newer, and not a build from `main`. It is also the release
`tools/dsh_local.sh` installs; until 2026-10-11 it was `0.2.0-rc.2`, then
`0.2.1-alpha.2` until 2026-10-17, and `tools/dsh_local.sh ensure` moves an
existing install to the pinned release. It is a **pre-release**, reached through
npm's `next` tag — `latest` is still `0.2.0-rc.2` — which costs nothing here
because the pin is exact, but it is why the pin is exact.

On any other release it **refuses to run**: one line on stderr naming both versions,
and nothing else — no route, no preset, no watcher, and no writes into your harness
home. It never throws, so DSH boots normally, every other plugin loads, and removing
this one leaves nothing to undo. A version that cannot be read at all is refused the
same way. stderr is where it goes because the harness prints a plugin's log records
only when the boot itself fails, so anything quieter would be invisible.

## What it writes

DSH 0.2.0 removed the `settings.yaml` and preset files this plugin used to edit, so
nothing is written beside your configuration any more: the route is applied through
the harness's own `settings` service, the preset is registered with its preset
registry, and both are part of the profile's own configuration.

| What | Change |
|---|---|
| the `llm-pi-ai` entry | the route block, refreshed from the catalog at boot and whenever `models/` changes while the harness runs |
| the agent-preset registry | a `tinytitan` preset, built from the harness's shipped `standard` composition with the compaction row on this backend |
| the selected agent preset | set to `tinytitan` **only** while your profile has selected none |

If you would rather choose the preset yourself, set `setDefaultWhenUnset: false`:
the plugin then registers `tinytitan` and leaves your choice alone. If you later
remove the plugin, pick another preset first — the selection it made is an ordinary
setting and outlives the plugin.

## Configure

Every field is optional. Six of them read the environment as a fallback — `port`,
`reasoning`, `repoRoot`, `serverBinary`, `modelsDir` and `dshHome`, through
`TINYTITAN_PORT`, `TINYTITAN_REASONING`, `TINYTITAN_REPO`, `TINYTITAN_SERVER`,
`TINYTITAN_MODELS_DIR` and `DSH_HOME`; the switches below do not. The ones worth
knowing:

The three switches that start work nobody asked for — `autoGoal`, `autonomy` and
`handoff` — are written out as `false` in the shipped `cordis.patch.yml` row.
Each changes what every prompt in a profile means, so a profile opts in by naming
the field with `true`; installing the plugin never does it for you.

| Field | Default | Meaning |
|---|---|---|
| `port` | `TINYTITAN_PORT`, else `8080` | the port the server serves on |
| `reasoning` | `TINYTITAN_REASONING`, else `medium` | the route's declared default. It must match how the server was started: a route that says "think" against a server running `--reasoning off` makes a dense Qwen spend its whole output budget inside the reasoning block and never answer |
| `registerRoute` | `true` | refresh the route block at boot |
| `watchModels` | `true` | keep watching `models/` while the harness runs |
| `writeCompactionPreset` | `true` | register the `tinytitan` agent preset |
| `setDefaultWhenUnset` | `true` | select that preset only while your profile has selected none |
| `compactionHeadroomTokens` | unset (the harness's `65536`) | the compaction trigger's headroom. The engine compacts at `min(window × ratio, window − maxTokens − headroom)`; the stock 65,536 holds the trigger near 62% of a 262,144 window, and on a window below roughly `cap + 65,536` it leaves no pressure budget and compaction never runs. Set `0` to let the ratio govern, or the cap's quarter as a guard |
| `selfContained` | `false` | use the built-in generator even where `tools/dsh_route.sh` exists |
| `autoGoal` | `false` | arm a goal from every direct human prompt, so the session keeps working until the model completes it — the `/goal <prompt>` behaviour without typing `/goal` |
| `autoGoalRounds` | `99999` | the round cap an auto-created goal gets. Effectively unbounded, so an unattended run is not stopped by a small budget; set a lower number to bound prompts you did not mark as long-running |
| `autonomy` | `false` | the preset half of "work it until it is done": append the autonomy policy to the preset's `persona` (never ask what you can decide; choose the best technical solution; keep going until solved, tested and verified with the evidence shown) and mount the fresh-agent `ralph` loop |
| `autonomyRounds` | `64` | the `maxRounds` the enabled `ralph` row carries; the harness enforces its own ceiling on a call override |
| `autonomySuppressQuestions` | `false` | also remove the `ask_user_question` tool, so the model cannot ask. Off by default: plan mode's own instructions use that tool |
| `handoff` | `false` | continue an unfinished objective in a fresh child context before the session's window fills, so a task survives its own context limit |
| `handoffHops` | `3` | how many times one goal may be handed on before the chain stops and is left to you |
| `handoffAtTokens` | unset (auto: 60% of the routed model's window, held 128K above its end — `131072` on 256K, `600000` on a 1,000,000-token route, `629145` on 1M) | the prompt-token count at which the next turn hands the objective on. A positive integer pins one number; unset follows the context window the LLM route declares, which keeps the hop below compaction on every window size |
| `handoffWindowRatio` | `0.6` | the fraction of that window the auto budget may use. The compaction trigger is a different fraction per shape (~0.625 of a 256K window, 0.8 of a 1M one), so a ratio has to clear the narrowest shape; above that, compaction continues the session in place and the handoff mostly only fires on the `max-tokens` wall |
| `handoffMaxChildren` | `8` | how many handoff children may be alive at once in the process, ancestors included; has to sit above `handoffHops` |

The exhaustive table, and what the plugin deliberately does *not* do, is in
`plugins/dsh-tinytitan/README.md`.

## Keep going without `/goal`

The harness continues an active **goal** by itself: one objective per session,
another round queued whenever the agent goes idle, until the model completes or
blocks it. Normally you start one with `/goal <objective>` — or the model decides
a request is goal-shaped.

With `autoGoal: true`, an ordinary prompt starts one too: the message becomes the
objective and the plugin creates and arms the goal exactly as `/goal` would.
Everything after that is the harness's own machinery — the plugin schedules no
rounds and judges no completion — so the round cap, the blocking policy and the
arming rules after a resume or fork all still apply. A prompt that arrives while
an unfinished goal exists is left alone, so a follow-up steers the work already
under way; subagent sessions are ignored.

```yaml
- id: dsh-tinytitan
  config:
    autoGoal: true
    autoGoalRounds: 24 # lower than the effectively unbounded 99999 default
```

Two things to know before switching it on:

- **Every** manual prompt becomes a goal, including a question you meant as a
  chat turn. The model is told to continue until it judges the goal complete, so
  it answers and then completes it; a model that instead keeps working spends
  rounds from the cap above.
- Completion needs the goal tool mounted, which the shipped `standard`
  composition does — the `tinytitan` preset inherits that list. A harness
  composed without goals leaves the switch a no-op with one log line, and boot is
  unchanged either way.

Verified on a real harness on 2026-10-04 (DSH 0.2.0-rc.2, a local Qwen 3.5 4B),
in a scratch home carrying the plugin, driven by `dsh headless --json`:

- **off** — a prompt completed its turn with no `goal/change` in the session log
  and no rounds. The control.
- **on, cap 3** — the prompt wrote a `goal/change` **create** carrying it as the
  objective and cap 3; its own turn completed; then with no further input the
  driver queued **goal round 1** (a `<goal_round>` message with `source.kind:
  "goal"`) and the model's `update_goal` completed it. Exit 0.
- **on, same session, second prompt** — a second create and complete, each with
  its own objective.

Not exercised live: the round-limit block, because the model finished in round 1
both times; the cap does reach the goal, and the blocking is the driver's policy.

## Autonomy: work it until it is done

`autoGoal` keeps a session working; it cannot stop a model from politely stopping
to ask. `autonomy: true` is the other half, and it changes three things in the
generated `tinytitan` preset:

- the `persona` row gains the policy: never ask what you can decide — choose the
  best technical solution, state it as an assumption, and keep going; "done"
  means the tests and gates pass and the evidence is shown; the workspace, not
  the conversation, is the authority;
- `ralph` reaches the composition one of two ways, because the standard has
  shipped no ralph row since 0.2.1-alpha.2 — `0.2.1-rc.2` included, read from the
  `standard.patch.yml` it ships: a composition that still carries a
  `tool-ralph` row (a 0.2.0 profile, or one that installed the experimental
  bundle itself) has it enabled in place with `maxRounds: autonomyRounds`; one
  that carries none gets the bundle's own declaration appended — an isolated
  `optional-ralph` group holding the PTC workflow engine and the tool, with the
  same round budget. Ralph is the harness's fresh-agent loop: each round
  is a new child agent that sees only the immutable objective, its round and cap,
  the shared-workspace-as-authority instruction, and the previous round's bounded
  structured report — which is what carries a task past a session's context limit;
- `autonomySuppressQuestions: true` removes the `ask_user_question` tool, so
  asking is impossible rather than discouraged. Off by default because plan
  mode's instructions use it.

```yaml
- id: dsh-tinytitan
  config:
    autoGoal: true
    autonomy: true
    autonomyRounds: 64
```

Two limits worth stating: ralph's rounds are **child** sessions, not successor
root sessions you can steer (the recap across rounds is the bounded report plus
the workspace, not your conversation), and nothing here is unbounded — ralph
stops at `maxRounds`, a goal stops at `autoGoalRounds` (99999 unless you lower
it), a `max-tokens` turn still disarms a goal, and provider errors, quota and
disk are real ceilings.

## Handoff: continue past the context wall

`autoGoal` and `autonomy` both keep working in the same session, and a session
has a window. `handoff: true` moves an unfinished objective into a fresh child
context *before* that window fills.

At the start of a turn — the one moment a plugin may start a subagent, because
the turn's agent loop is active — the driver reads the previous step's prompt
tokens. If they reached the budget and the session's goal is active and armed,
one hop happens: a `fork` child session is seeded from this one's
completed turns and handed a prompt that leads with the objective verbatim; the
handing-off session is disarmed, so only one context works the objective; the
child's inherited goal is armed, because a fork seed copies the goal's events but
not its activation (that is process-local, so the child would otherwise hold an
objective and never run a round); and the child is held while its goal keeps
working, then released **leaf first** once it stops — disposing a parent disposes
its subagent children, so a chain has to unwind from its end.

**Where the budget comes from.** Unset, it is the smaller of `handoffWindowRatio`
(0.6) of the context window the routed model declares and the window minus a
128K reserve — `131072` on a 256K route (the reserve binds), `600000` on a
1,000,000-token route and `629145` on a 1,048,576-token one (the ratio binds).
The ratio is what a live 1M route was pinned to by hand after measuring its
sessions at ~400,000 prompt tokens with compaction at ~800,000; the reserve is
the second bound, and it keeps the hop a full output turn below the harness's
compaction trigger (≈163,840 on 256K, ≈800,000 on a 1M route) — that trigger is a
different fraction per shape, so a step that crosses the budget must not be able
to outrun it before the next turn opens. A route whose window the adapter cannot
report — and a window too small to hold the reserve — falls back to `120000`. Set
`handoffAtTokens` to pin one number, or move `handoffWindowRatio` (e.g. `0.75`
for fewer, later hops where the reserve has room).

The budget is the normal path, and the session's own token limit is the fallback.
One turn can jump straight past the window and end on `max-tokens`; the round
driver disarms the goal for that event, which would leave no next turn to hand
off from. The driver therefore watches `turn/end`: when the wall was a *context*
wall (the reported prompt tokens reached the budget, not just the output cap) and
a hop is still available, it re-arms the goal so the next turn hands the objective
on. Each goal gets at most two such re-arms, so a chain that cannot start cannot
loop on the wall.

Two limits: the successor is a **child** session, not a successor root session —
it works autonomously through the same goal driver, but it is not a chat you
steer — and nothing is unbounded. `handoffHops` caps one goal's chain, an
explicit `handoffAtTokens` must be positive and `handoffWindowRatio` must be
above 0 and at most 1 (a zero budget would hand off at the very first turn), and
`handoffMaxChildren` caps the process.

```yaml
- id: dsh-tinytitan
  config:
    autoGoal: true
    handoff: true
    handoffHops: 3
    # unset follows the route: 131072 on a 256K window, 600000 on a 1M one
    handoffWindowRatio: 0.6
```

Verified live on DSH 0.2.0-rc.2 with a local Qwen 3.5 4B in a scratch profile
driven from inside the booted process — `dsh headless` exits with its one agent
and would kill a handoff child mid-turn: hop 1/2 came from the prompt's second
turn, hop 2/2 from the child's own next turn, the next trigger logged "reached 2
hops" with no third child, and every child was released once its goal stopped —
three sessions, no hang. The wall path was verified separately and
deterministically by running that profile with the route's `maxTokens` at 8, so
every turn ends on `max-tokens`: "hit its token wall ... re-armed the goal", then
hop 1/2; the child hit the same wall and produced hop 2/2; the next wall logged
"no hop is available (hops)" and stopped. The 29-case unit matrix and the two
defects the live runs found (a one-shot run must not be released at settlement; a
parent's disposal cascades into its child) are recorded in `test/handoff.test.js`
and the plugin's own README.

## See also

- [Local Server and Launchers](OpenAI-Compatible-Server) — the server this points at
- [LAN Manager](LAN-Manager) — the other DeepSeek Harness plugin here
