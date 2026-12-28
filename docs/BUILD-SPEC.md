# Mod build spec

The conventions the plugin in this repo follows: a Claude Code plugin made of function hooks (a "mod"). The rules were worked out on Claude Code 2.1.287; one that has changed since names the version. The coworker itself needs 2.1.288. Its design notes are in `docs/coworker.md`.

## Repo layout

```
clawdagotchi/
  .claude-plugin/marketplace.json  the marketplace (clawdagotchi): one entry per plugin
  shared/statusline-bus.ts         the status bus contract (segments, the reserve, the vitals); vendored into each plugin that uses it
  statusline/statusline.sh         the status line (the statusLine command); suites in statusline/tests/, a gallery in samples.sh
  scripts/tui-capture.py           drives a real interactive session in a pty and saves its screen (text + PNG): the check for anything a mod draws
  scripts/vendor-shared.sh         copies shared/*.ts into plugins/<p>/hooks/lib/ (--check: fail on drift)
  scripts/worktree-safety.py       fails a plugin whose validate output shows a tool.call hook that can match Bash (rule 7a)
  scripts/check-all.sh             vendor parity and the status line suites, then validate --strict, the worktree-safety check, the frame contract and plugin test for every plugin
  docs/                            the design notes (coworker.md), this spec and the README's pictures (media/)
  plugins/<name>/                  one plugin per mod
    .claude-plugin/plugin.json     name, version, description, author, userConfig
    hooks/hooks.json               { "description": "...", "modules": ["./register.tsx"] }
    hooks/register.tsx             the hooks module (all code that touches $ lives here)
    hooks/lib/*.ts                 pure helpers (no $); statusline-bus.ts is vendored, never edit it in place
    types/index.d.ts               the plugin's $.state values
    scripts/, assets/frames/       the coworker's frame contract (frames.json), its generator (make-frames.py) and the PNGs
    tests/*.test.ts                claude plugin test suites (the coworker's tests/test_frames.py runs under Python's unittest)
    README.md                      what it does, commands, options, limits, tested Claude Code version
```

Marketplace: each plugin is an entry in `.claude-plugin/marketplace.json` with `source: "./plugins/<name>"`, installed as `<name>@clawdagotchi`. Build and test a change in the working tree, loaded with `--plugin-dir plugins/<name>`, before it reaches an installed copy.

## Reference material

- The exact API declarations. The engine writes them into `plugins/<name>/.claude-plugin/types/` when the plugin loads with `--plugin-dir` (gitignored). Grep them for the name at hand (`'tool.call'`, `export type ToolCallResult`, `AgentInfo`, `PromptOrigin`, `AskOptions`, `PluginRegisterInput`, `UserConfig`) and read the declaration. They win over every page when they disagree.
- The [official mods documentation](https://code.claude.com/docs/en/plugins/mods/overview), above all its [reference](https://code.claude.com/docs/en/plugins/mods/reference), and the built-in plugin-authoring skill, whose long form covers userConfig, `$.state` contracts and tests.

## Hard rules from the platform (validate fails or the mod misbehaves otherwise)

1. Spell every API call in full in the hooks module: `$.store.get(...)`. Never assign, destructure or index `$`. `$` may be passed only to a function declared at top level of the SAME file; passing it to an imported function fails validation. So every function that touches `$` lives in the hooks module (`hooks/register.tsx` here); `hooks/lib/` holds pure code.
2. Event names in `on()` are string literals. Do not shadow `on` inside `register`.
3. Imports: relative files inside the plugin only, plus the bare `claude-code` (types and helpers such as `atom`) and `claude-code/testing` in tests. ES modules, top-level `import` declarations only.
4. A hook's own running time is capped: 40 s since Claude Code 2.1.339, 10 s before ([limits](https://code.claude.com/docs/en/plugins/mods/reference#limits)). Time awaiting `next` or a `$` call does not count, except a wait on `$.clock.sleep` and, seen on 2.1.322, on `$.clock.now`; `$.clock.after` and `$.clock.every` return at once and their timers run outside any hook's budget. On 2.1.322 a hook still unsettled 5 s after its time ran out was an overrun, and two overruns in a row by one mod ended the shared worker in that mod's name, rejecting every hook in flight. A host that stalls is enough for that when a hook waits on `$.clock.now`, so a hot hook must not: one that needs the time asks for it, returns, and does the rest after (`void`), or leaves it to a timer. mize-coworker follows this since 0.6.1. Keep hot paths short: on a tool event the plugin runs no process, reads no file and calls no model.
5. All mods share one worker. A hook that throws is skipped and logged; after three crashes it cannot trace to one mod, Claude Code unloads every mod that is not built in, until `/reload-plugins`. So every hook and timer body catches what it calls.
6. Never rewrite a tool call's input: in auto mode such a call is denied (`a hook changed this call's input after the model wrote it`).
7. Do not hook `tool.check`: what Claude may do is not this plugin's business. A hook on a tool event returns what `next(e)` returned.
7a. **Never register a `tool.call` hook whose matcher could match Bash** (no matcher, a RegExp matcher such as `/^mcp__/` or `/^(?!Bash$)/`, or `'Bash'`). In 2.1.287 that makes every Bash call in a worktree-isolated Agent or Workflow subagent fail with "The working-directory isolation context for this agent was lost ... Refusing to run it", even for a pure pass-through hook (verified 2026-10-01 with probe mods). The coworker listens to `classic.PreToolUse`, `classic.PostToolUse` and `classic.PostToolUseFailure` instead, which are safe. So is `tool.call` with an exact tool name, or an array of them, that excludes Bash. `scripts/check-all.sh` fails a plugin whose validate output shows an unsafe `tool.call` hook.
8. Command names: letters, digits, `_`, `-`, at most 64 chars, and no collision with a built-in or another plugin's command (a collision throws in `session.start` and aborts the rest of that hook). Prefix with the plugin's own word (`/coworker` here). Check `claude --help` and the built-in command list if unsure.
9. `$.fs.write` replaces a file non-atomically; the two files the coworker writes are one line each. It keeps nothing in `$.store`.

## House rules

- Commands that change what the person at the keyboard sees (`/coworker off`, `on`, `demo`) are slash commands whose `command.run` hook checks `e.origin.kind === 'composer'` (the person pressed Enter). Any other origin (a plugin, the SDK, the bridge, the model through a tool) is refused with a one-line reason. The model can never flip such a switch by typing a token, a file flag or an env var.
- The plugin adds nothing to the model's context: no advice, no nudges, no reports.
- Plain text in UI and messages, no emojis.
- It reads two files, the default reserve and the session's vitals, and never a shell profile or a credential.

## Testing and verification

Give a mod a status command that answers any origin, without a model turn, with text that starts with the plugin name (the engine adds the `<plugin>: ` prefix): `/coworker` here. Against each new Claude Code release, re-run `scripts/check-all.sh`, the type check and a live session.

1. `claude plugin validate --strict plugins/<name>` passes (author is set, so no author warning).
2. `cd plugins/<name> && claude plugin test` passes, with tests that cover each behavior, both where it applies and where it must not.
3. Type-check: load the plugin once so the engine writes `.claude-plugin/types/` (e.g. `claude -p --plugin-dir plugins/<name> --model sonnet "/<your-status-command>"` from a scratch cwd), then `tsc -p plugins/<name> --noEmit`. Fix type errors in your code. `.claude-plugin/types/` and the generated `tsconfig.json` are build output; do not commit them.
4. Live smoke test in a real headless session: `claude -p --plugin-dir plugins/<name> --model sonnet "<prompt>"` from a scratch directory, plus one run that goes through a subagent (ask the model to use the Agent tool). `$.ui.*` drawing does not run under `-p`, so anything a mod draws needs an interactive session as well: `scripts/tui-capture.py`, and a real terminal for pictures.
5. Record in the plugin's README the Claude Code version it was tested on and what was checked live.

## Working in this repo

- Edit shared helpers in `shared/`, then run `scripts/vendor-shared.sh`; never edit a vendored copy in `hooks/lib/`. A change to the bus format changes the status line and its suite (`statusline/tests/test-statusline.sh`) with it.
- `scripts/check-all.sh` passes before a change lands.
