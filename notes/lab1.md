# Lab 1 notes

## Setup

- Run: `node --env-file=coding-harness/.env coding-harness/src/loop.ts`
- Windows: Ctrl+D and Ctrl+Z don't exit. They get sent to the model as a prompt.
- Ctrl+C exits, but the conversation is lost.
- To save the conversation, pipe the prompt in:
  `"<prompt>" | node --env-file=coding-harness/.env coding-harness/src/loop.ts 2> conversation.json`
- Read `conversation.json`:
  `Get-Content conversation.json -Raw | ConvertFrom-Json | ForEach-Object { "===== $($_.role) ====="; $_.content }`

## Part 1

### Step 3: What isn't printed

The tool result. Line 81 prints replies. Lines 86-87 run the tool and push the result into `conversation`, but never print it.

### Step 5: Roles

| Message | `role` |
|---|---|
| System prompt | `system` |
| My prompt | `user` |
| Tool call | `assistant` |
| Tool result | `user` |
| Answer | `assistant` |

- Tool results go in as `user` messages, wrapped in `tool_result(...)`.
- Tool calls are plain text. A regex finds them (line 48).

### Step 6: Requests

Two, one per `assistant` message.

1. `[system, user]` → tool call
2. `[system, user, tool call, tool result]` → answer

The model has no memory. It only knows the README because request 2 resends it.

### Step 8: Where is the conversation after the failed read?

Gone. It only lived in the `conversation` array in memory. `readFile` threw (line 28), nothing caught it, and the process died before line 98 could save it.

### Problems Part 2 fixes

1. The conversation only reaches disk at exit.
2. A failed tool call crashes the agent.

## Part 2

### Step 1: Session log

- Messages enter `conversation` in 4 places: system prompt, my prompt, reply, tool result.
- `record()` pushes and appends one JSON line to `session.jsonl`. It replaces every `conversation.push`.
- `appendFileSync`, so each line is on disk before the next line of code runs.
- The model copies its own history. One badly formatted tool call, and later replies copy it.
- Provider Relace sometimes returns `content: null` with the answer only in `reasoning` (3 of 6 replays). Skipped with `provider: { ignore: ["Relace"] }`.

- Tool results print in the terminal, cut at 300 chars. The log keeps the full text.
- The model sometimes writes a fake tool result after its tool call. The harness ignores it and runs the real tool.

Test 1: passed.

### Step 2: Failures as feedback

| Failure | Threw at |
|---|---|
| Tool throws (missing file) | `tool(input)` |
| Unknown tool | `tools[name]` is undefined, so calling it throws |
| Invalid JSON args | `JSON.parse` |

- All three are in `extractToolCall`. One `try`/`catch` there turns any of them into `tool_result("error: ...")`.
- Unknown tool throws its own message (`unknown tool: search`). The built-in one ("tool is not a function") tells the model nothing.
- The model fixed invalid JSON on its own, so that case was tested with a faked reply.

Test 2: passed. Agent kept running, answer said the file doesn't exist, log has the `ENOENT` error as a tool result.

## Part 3

### Environment in the system prompt

- The system prompt is ours: the `systemPrompt` string in `loop.ts`, sent as the first message. OpenRouter adds nothing.
- Added an `<environment>` block with date, OS and git status, filled in at startup.
- Date: `new Date().toDateString()`, local time.
- OS: `version()` from `node:os`, e.g. `Windows 11 Enterprise`.
- Git: `git rev-parse --is-inside-work-tree`. Works in subfolders too, unlike checking for `.git`.
- Values are fixed at startup. A session past midnight keeps the old date.

Test: `What is the date today, and which operating system do I use?` answered with no tool call.

## Questions
