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

Next: rerun Test 1. Then one log file per session, and print tool results in the terminal.

## Questions
