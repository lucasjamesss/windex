# Windex

Windex turns a rough prompt (typed in a hurry, dictated, full of typos) into a clear prompt for a coding agent. It questions the request before you send it, then opens Claude Code or Codex with the result. Cleaning runs on the `claude`, `codex` or `gemini` CLI you already have.

## Why

Coding agents read your repository on their own. What they cannot see is what you meant: the reason for the change, decisions made outside the repo, how much scope you want, and how to tell when the work is done. A rushed or dictated prompt usually leaves those out, and the agent fills the gaps with guesses.

Windex rewrites the prompt so those parts are stated, lists the assumptions it made, and asks a few questions with defaults so you can correct them before the agent starts.

## Example

Rough prompt, as dictated:

```text
um the footer on the about page has the wrong year its says 2024 should just be current year automaticly
```

Windex asks two questions first. Enter accepts the suggested answer:

- Anything in the footer to leave alone? Suggested: only change the year.
- Should the year ever show a range, like 2021-2026? Suggested: current year only.

Cleaned prompt:

```markdown
The footer on the About page shows a hard-coded "2024". Make it render the current year automatically, wherever that footer is shared. Keep the change minimal. When done, tell me which file changed and how you checked the rendered year.

## Assumptions
- (low) The year is hard-coded in one shared footer component.

## How to work
- Be straight with me, not agreeable. If my approach is wrong, risky or over-complicated, say so and suggest better before building it. Do not flatter or agree just to please.
- Do not guess. If something material is unclear and the repo cannot answer it, ask me before building. If it is minor, state your assumption in one line and continue.
- Check facts against the actual code, docs or output before claiming them. Say "I don't know" or "I could not verify this" when that is the case.
```

The first paragraph comes from the model, so its wording varies between runs. Windex adds the `## Assumptions` and `## How to work` sections itself.

Medium and large tasks get more: Context, Task, Constraints and Done when sections, a short critique (risks, a simpler option, whether it is the right task), up to three `[Windex suggestion]` lines you can drop, and 6 to 8 questions. Full examples are in [`prompts/examples.md`](prompts/examples.md).

## Requirements

- macOS or Linux. Windows is not supported (Windex uses `/bin/sh` and `/usr/bin/which`).
- Node.js 20 or later. There are no npm dependencies.
- At least one of Claude Code (`claude`), Codex CLI (`codex`) or Gemini CLI (`gemini`), installed and signed in. If none works, an offline rule-based cleaner still runs.
- Claude Code or Codex to send the prompt to.

Windex does not record audio. To dictate, use your system's dictation (for example macOS Dictation) in the terminal.

## Install

```sh
git clone https://github.com/lucasjamesss/windex.git
cd windex
npm link          # or: ln -s "$PWD/bin/windex.js" ~/.local/bin/windex
windex doctor     # lists the engines, agents and memory folders Windex can find
```

Windex is not published to npm.

### Claude Code skill

From the `windex` folder:

```sh
mkdir -p ~/.claude/skills
ln -s "$PWD/integrations/skill" ~/.claude/skills/windex
```

Then, in Claude Code: `/windex <rough prompt>`

### Codex skill

From the `windex` folder:

```sh
mkdir -p ~/.agents/skills
ln -s "$PWD/integrations/skill" ~/.agents/skills/windex
```

Then, in Codex: `$windex <rough prompt>` (type `$` to pick a skill, or `/skills` to list them).

The skill calls the `windex` command, so install that first. The agent runs Windex, asks you its questions, shows the cleaned prompt and waits for your approval. It then records the final text with `windex mark` and does the task in the same session.

## Usage

```sh
cd my-project
windex                              # type or dictate; press Enter on an empty line to finish
windex "the footer year is wrong"   # prompt as an argument
windex --clip                       # clean what is on the clipboard
pbpaste | windex                    # prompt on stdin: prints the cleaned prompt, no review
windex -p "..."                     # print the cleaned prompt only (for scripts)
windex -p --json "..."              # print the full result as JSON
```

Review keys:

| key | action |
| --- | --- |
| `Enter` | open the agent in this folder with the prompt (also copied to the clipboard) |
| `t` | switch between Claude Code and Codex |
| `d` | drop a `[Windex suggestion]` line |
| `e` | edit in `$VISUAL` or `$EDITOR` |
| `r` | revise: type a note ("shorter", "add a migration step") and Windex rewrites |
| `c` | copy to the clipboard and quit (for a session you already have open) |
| `q` | quit without sending |

When the agent session ends, Windex asks for a 1 to 5 rating, and a short note if you give 3 or less. Press Enter to skip.

Options:

```
-t, --target claude|codex   agent to send to (default: last used, then config)
-e, --engine NAME           use only this cleaning engine: claude, codex, gemini or offline
-C, --dir PATH              project directory (default: current)
    --no-questions          skip the questions
    --no-memory             do not read memory folders
```

Commands:

```
windex history [n]          recent runs
windex rate <1-5> [note]    rate the last sent prompt
windex learn                rebuild the style profile now
windex profile [edit]       show or edit the learned rules
windex doctor               check engines, agents, memory and learning stats
windex mark <id>            record the final text (on stdin) of a printed prompt; used by the skill
```

## How it works

1. **Context (local, no model).** Git branch and recent commit subjects, the stack from `package.json`, check commands (test, lint, typecheck and build scripts, Makefile targets, pytest, ruff, cargo, go), file paths that match words in your prompt, and `CLAUDE.md` / `AGENTS.md`, read so the prompt does not repeat them. Windex also picks the most relevant notes from your memory folders.
2. **Cleaning (one model call).** The first engine that works gets the system prompt in [`prompts/cleaner.md`](prompts/cleaner.md) and the examples in [`prompts/examples.md`](prompts/examples.md). The rules follow Anthropic's and OpenAI's published guidance for coding agents: outcome first, context the agent cannot find itself, constraints with reasons, a checkable "done when", and a length that fits the task. Background: [`docs/prompt-structure.md`](docs/prompt-structure.md).
3. **Critique.** The model also returns ranked assumptions, a critique (risks, a simpler option, whether this is the right task) and suggestions. Windex renders them in code ([`src/extras.js`](src/extras.js)) as `## Assumptions`, `## Windex critique` and `## Suggestions`. Strong suggestions are added as `[Windex suggestion]` lines you can drop. The critique never blocks sending.
4. **Questions.** Small tasks get 1 or 2, medium and large tasks 6 to 8. Each has a default the draft already uses, so you can press Enter through all of them. If you change an answer, Windex rewrites the prompt.
5. **Standing rules.** Windex appends a `## How to work` section: three rules on every prompt (push back, do not guess, check facts), research-first rules for medium and large build, design and refactor work, and a list of places to find examples when the task involves 3D, WebGL or animation. Each group can be turned off with `principles` in the config ([`src/principles.js`](src/principles.js)).
6. **Pasted logs and code.** Fenced code blocks and runs of three or more log-like lines are taken out before the model sees the prompt, replaced with placeholders, and put back afterwards in `<error_log>` or `<code>` tags, unchanged apart from masked secrets.
7. **Learning.** Every run is logged to `~/.windex/history.jsonl`: the rough prompt, Windex's version, what you sent and your rating. Past prompts you edited or rated 4 or 5 are fed back as examples when they match the new prompt. Every 8 sent prompts, a background `windex learn` turns your edits and ratings into `~/.windex/profile.md`, up to 15 rules the cleaner follows.

### goldfish (optional)

[goldfish](https://github.com/lucasjamesss/goldfish) is a memory MCP server for coding agents, by the same author. When `~/.goldfish/memory` exists, Windex reads those notes as memory and asks the model for a `## Look up first` section: up to four goldfish lookups for the agent to run before it starts. Set `"goldfish": false` in the config to turn the lookups off, or `true` to force them on. The notes are still read as memory while the folder is in `memoryDirs`.

Without goldfish, any folder of markdown files with `name` and `description` frontmatter works as memory (`memoryDirs`). By default Windex also reads Claude Code's auto-memory for the current project and for your home folder.

### pond (optional)

[pond](https://github.com/lucasjamesss/pond) is a local bank of vetted repos, techniques and lessons for coding agents, by the same author. Build prompts carry one standing line: if a `pond_search` tool is available, search it before building and save new finds with `pond_save`. Agents without pond skip it. Turn it off with `"principles": { "research": false }`, which also drops the other research lines.

## Engines

Tried in order until one works. Change the order in the config, or force one with `-e`.

| engine | runs | notes |
| --- | --- | --- |
| `claude` | `claude -p` | Default model `sonnet`. `ANTHROPIC_API_KEY` is removed for this call, so the CLI uses your Claude subscription login rather than API billing. |
| `codex` | `codex exec` | Picks a small model from Codex's local model list unless you set `codex.model`. |
| `gemini` | `gemini -p` | Needs `GEMINI_API_KEY` or `GOOGLE_API_KEY`, from the environment or from `gemini.envFile` (default `~/.config/secrets/gemini.env`). |
| `offline` | nothing | Typo and dictation clean-up plus basic structure, and one or two generic questions. |

Engines run from Windex's own work folder (`~/.windex/work`), so your project's `CLAUDE.md` or `AGENTS.md` is not loaded into the cleaning call. The `claude` engine runs with no tools and no MCP servers; the `codex` engine runs read-only.

## Config

`~/.windex/config.json` overrides any default in [`src/config.js`](src/config.js). For example:

```json
{
  "target": "claude",
  "engines": ["claude", "gemini", "offline"],
  "claude": { "model": "haiku" },
  "memoryDirs": ["~/notes/agent-memory", "{claude:cwd}"],
  "goldfish": false,
  "principles": { "research": false },
  "learnEvery": 5
}
```

`{claude:cwd}` is Claude Code's auto-memory folder for the current project and `{claude:home}` the one for your home folder. Set `WINDEX_HOME` to keep Windex's files somewhere other than `~/.windex`.

## Data and privacy

- Windex keeps what it records in `~/.windex`: config, history (rough prompts as typed, cleaned and sent versions, answers, ratings, project path) and the learned profile. Nothing there leaves your machine except as described below.
- A cleaning call sends this to the engine, and so to that engine's provider (Anthropic, OpenAI or Google): the system prompt, your rough prompt, a repo summary (project path, branch, recent commit subjects, top-level names, matching file paths, check commands), the first 2,500 characters of each `CLAUDE.md` / `AGENTS.md`, the selected memory notes, up to two of your past prompts as examples, and your learned profile. With goldfish on, it also sends the name and description of every memory note.
- `windex learn` sends up to 30 recent history entries to the engine.
- Before anything is sent, common secret formats are masked: Stripe, OpenAI, Anthropic, GitHub, AWS, Slack and Google keys, JWTs, Bearer tokens, private key blocks, and `password=`-style assignments. This is pattern matching, not a guarantee. History on disk is not masked.

## Limits

- The result is only as good as the model behind the engine. The offline cleaner fixes typos and adds structure, but it cannot work out what you meant.
- The engines drive the `claude`, `codex` and `gemini` CLIs with their current flags. If a CLI changes its flags, that engine fails and Windex falls back to the next one.
- Windex calls no API itself. Each engine uses whatever its CLI is signed in with: `codex` or `gemini` signed in with an API key bills that key.
- Each clean is one model call, so there is a wait before the review screen. A changed answer or a revision is another call.
- Memory matching is keyword overlap, not semantic search.
- Learning only sees runs that end in a send: `Enter`, `c`, or `windex mark` from the skill.

## Development

```sh
npm test       # node:test, no dependencies
npm run lint   # syntax check
```

CI runs both on Node 20, 22 and 24.

## License

[MIT](LICENSE)
