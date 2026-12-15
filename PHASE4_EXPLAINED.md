# Phase 4 explained: memory and the state store

Everything below was run for real on this project (your `store.py` and `harness.py`, a live Gemini model). The outputs are copied from those runs.

## 1. The problem Phase 4 solves

Without memory, the task list lives only inside the running program. Run the agent, add a task, close the terminal, run it again, and the task is gone. The model cannot help: `llm.py` is stateless, so it remembers nothing between calls. The harness has to decide what to keep, where, and when.

## 2. What is stored

Only the to-do list. Two fields, in one JSON file:

| Field | Meaning |
|---|---|
| `tasks` | every task, as `id` and `text` |
| `next_id` | the id the next new task gets, so an id is never reused after a delete |

Not stored: the conversation, the model's replies, the trace, the goal.

## 3. What type of store this is

A **flat-file JSON store**: the whole state is one file on disk (`tasks.json` by default, or the path given to `--state`). No database, no server, only Python's built-in `json` and `os` modules.

| Property | How it works here |
|---|---|
| Write | `save_state` rewrites the whole file each time. It does not append or edit single records. |
| Atomic write | Writes `<path>.tmp`, then `os.replace` swaps it in. A crash mid-save leaves the old file intact. |
| Read | `load_state` reads the file once at the start of a run. |
| Missing file | A normal fresh start (empty list). |
| Damaged file | An error (`ValueError`), never a silent reset to empty. |
| When it saves | After each successful tool that changed something (`add_task`, `delete_task`). Not after reads like `list_tasks`. This is the checkpoint hook. |
| If saving fails | The run stops with status `checkpoint-failed`. Losing work silently is worse than stopping. |

Limits: no locking (two runs on one file overwrite each other), no history, and it does not scale past small data. That is deliberate: the lesson is what to save and how to fail safely. In a real product you would swap `store.py` for SQLite or a hosted database and keep the same two functions, `save_state` and `load_state`.

## 4. Run 1: add a task and save it

```bash
python3 try_it.py "Add File taxes." --approve yes --seed data/seeds/week_start.json --state scratch.json
```
```text
step 1  model  -> add_task {"text": "File taxes"}
step 1  tool   <- added task 7
step 2  model  -> final: I have added 'File taxes' to your to-do list (ID: 7).
status: done
tasks left: 7
```
The seed file is used only because `scratch.json` did not exist yet. After the run, `scratch.json` holds the whole list. Note `next_id` moved from 7 to 8 and task 7 is the new one:

```json
{
  "next_id": 8,
  "tasks": [
    { "id": 1, "text": "Mon 23 Nov: renew car insurance" },
    { "id": 2, "text": "Pay rent" },
    { "id": 3, "text": "Wed 25 Nov: prepare slides for team sync" },
    { "id": 4, "text": "Book dentist appointment" },
    { "id": 5, "text": "Thu 26 Nov: call the plumber about the kitchen tap" },
    { "id": 6, "text": "Fri 27 Nov: buy a birthday gift for Anil" },
    { "id": 7, "text": "File taxes" }
  ]
}
```
(The real file is indented one field per line. It is shortened here.)

## 5. Run 2: a fresh run remembers

```bash
python3 try_it.py "What is on my list?" --approve yes --state scratch.json
```
```text
step 2  model  -> final: You have 7 tasks: 1. Renew car insurance, 2. Pay rent, 3. Prepare slides for team sync, ...
status: done
tasks left: 7
```
There is no `--seed` this time. The agent still knows all 7 tasks, including "File taxes", because `load_state` read them back from the file. This is the proof that memory works.

## 6. A damaged file is an error, not a reset

A file with broken contents (`{ not json`) was passed as the state:
```bash
python3 try_it.py "Show my list." --approve yes --state bad.json
```
```text
ValueError: cannot read saved tasks in bad.json: Expecting property name enclosed in double quotes: line 1 column 3 (char 2)
```
It refuses to start. If it quietly started with an empty list instead, the next save would overwrite your real data with nothing. Failing loudly protects the data.

## 7. Where the code is

| What | Where |
|---|---|
| `save_state`, `load_state` | `store.py` |
| Checkpoint hook (calls the save after each changing tool) | `harness.py`, in `run()` |
| `--state` flag | `try_it.py` and `agent.py` |
| Spec | `docs/02-technical-spec.md`, sections 3 (step 8) and 9 |
| Tests | `python3 check.py 4` (7 checks) |

## 8. What to take away

1. The model has no memory. The harness decides what survives between runs.
2. Save after changes, not after reads.
3. Write safely: temporary file first, then replace.
4. A damaged file is an error. Never reset silently.
5. A failed save stops the run. Never lose work silently.
