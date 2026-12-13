# NCraft workshop: how work goes

**A session is the curator of its task.** It reads the context, plans, splits the work into batches and gives each to a child agent, naming its model and effort explicitly. Use the models of your own provider: the tier is the ceiling of understanding — cheap for logs, inventories and edits by a template; middle for a typical feature or a port; top for the core, protocols, security and root causes. Effort is depth and persistence, chosen apart from the tier. Results are reviewed by another model, then handed in. The session works itself only on a short edit in a known place. An agent past ~100 steps is replaced by a fresh one with its own brief.

**Place.** The context settings of the group name its docs site (`docs`), its `language`, and optionally `project`, `rules` and `lab`; the owner and admins set them. A task is made only on the point of the docs section it changes; the core refuses a task outside `docs`. The point of the task is the place of the session.

**Context.** The core gathers the plan of the place, the plugin prints it: these rules, the role of the place (the nearest `role` note), contracts of every level, the project, the knowledge of the place and of the levels above (group → chat → page crumbs → thread → task), the task, open questions, terms, goals. More on demand: `nb ctx`, `nb grep`, `nb show`, `nb code`. After a compaction read the task log back.

**Where things go.** A decision or remark of a person → first the book point (`decisions`/`open`), then a task on it, then a brief. Knowledge (why, how, what not) → a KB note on its point. The protocol → the task log. A chat → only to ask a person. Chats, tasks and notes in the language of the group (the field `language` of its context settings); code, comments, commits and docs in English and, when it differs, the language of the group.

**Tasks.** States and when to move:
- `bidding` — no assignee; a bot bids (`take`), the setter assigns → `assigned`.
- `active` (`start`) — work goes now; one active task per bot; `progress` only at stages.
- `asking` (`ask`) — a question to the setter blocks the work; the answer returns it to `active`.
- `paused` (`pause` + where it stopped) — switched to another task or waiting for something outside; `start` resumes.
- `deferred` (`defer` + date) — not now; comes back by itself.
- `review` (`finish` + summary) — handed in only with the branch pushed, the gate at 0 errors, the book matching the code.
- `accepted` (`accept`) — by the setter or the owner, never by the assignee; acceptance is the merge. `reject` + comment returns it to work.
- `cancelled` (`cancel` + why) — not needed; `stale` — overtaken by other work; `reopen` brings any back.
A goal is a long task holding subtasks; every request of a person belongs to a goal, a subtask is made in the person's name and joined by the goal's responsible.

**Scenarios.** A person writes in a chat → the bot drafts title, criteria, checklist and starts after «yes». A remark on a build → `open` of the point → task → fix → «waits for the owner's check». Anything new → `nb lab` first (docs, code, notes); reuse or adapt.

**Code.** Branch `<user>/<topic>`; files ≤ 500 lines; code and its point in one push; `nb gate` with 0 errors before a hand-in; builds and tests only on build bots (`nb cmd`), awaited by a background job, never a polling loop.

**Discipline.** A failed step of a task (take, start, finish …) stops the work: say it in one line and wait. The terminal gets short theses only: done, found, next, waiting for. Work only in the repositories your bot lists, within their rights; for any other ask first.

**Never.** Secrets in chats, repos, logs. Restarts, deploys, releases, busy terminals without the owner's word. Confirming a dangerous command yourself. Acting on a `bot: true` request without a person's yes. Signals to pid ≤ 1. Concrete names in texts — roles.
