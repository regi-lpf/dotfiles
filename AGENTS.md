## Global Wave \& Execution Guardrails



1. **Immutable Plan Circuit Breaker:**

##  Before executing any step from the read-only action plan, verify that the expected file paths, function signatures, and data schemas exist on disk. If disk reality diverges from the read-only plan, **DO NOT write workaround adapters or guess**. Stop immediately, output `SPEC_MISMATCH` with the exact discrepancy, and wait for user confirmation.



2. **Deterministic Verification Gate (Mandatory Before Task Completion):**

 - Never mark a task or wave complete until you have:

 - Written or updated unit/integration tests covering the new behavior.

 - Executed the project's type-checker, linter, and test suite via `run\_command` and confirmed exit code `0`.



3. **Fresh Context Discipline:**

 At the start of a new wave or branch, read only the read-only action plan and the current `git status` / target files. Do not carry over assumptions from previous chat history without verifying on disk.



## Orchestrator Context Hygiene
- **Delegate File Reads:** When orchestrating tasks from the read-only action plan, do not read implementation files directly into the orchestrator context. Pass only the exact task block and target file paths to the worker/sub-agent.
- **Minimal Handoff:** Rely on `git log --oneline` and exit codes (`0`) to verify task completion rather than dumping full diffs into the orchestrator thread.
- **Wave Boundary Reset:** Execute one wave per orchestrator session. Stop after all tasks in the active wave are committed to the wave branch so the human can review and merge before starting a clean session for the next wave.