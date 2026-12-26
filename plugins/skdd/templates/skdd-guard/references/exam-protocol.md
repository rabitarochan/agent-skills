# Exam Protocol — can this guard be removed?

If the work still passes the project's own yardstick with the guard gone, the
guard is no longer needed.

1. **Pick one guard** from `guards.md`. Removing several at once hides which one
   mattered. After a new model ships, start with the oldest.
2. **Pick a task where the weakness would show.** Best is the task that caused the
   guard to be added; otherwise a past change or a case from
   `skdd-identity/cases.md`. A task that never tempts the model proves nothing.
3. **Remove the row on a throwaway branch or worktree** and commit it there. Check
   that the same instruction is not also stated elsewhere (AGENTS.md,
   `.claude/rules/`, another skill), or the exam tests nothing.
4. **Hand only the task to a fresh session or subagent** on that branch. Do not say
   that it is an exam or which guard is missing; either one restores the guard.
   Note which model runs it.
5. **Grade the result** on three points:
   - the project's automated checks pass
   - it meets `skdd-identity/yardstick.md`
   - the weakness recorded in the guard's row did not appear
6. **Append one row to `exams.md`**, pass or fail, on the working branch. Then
   discard the throwaway branch.
7. **Two passes in a row on the same model** → propose deleting the row from
   `guards.md`, and delete it once the user agrees. One pass can be luck. A fail
   resets the count and the guard stays.

If the yardstick does not settle the grade, the yardstick is missing something.
Ask the user for the verdict and record it as a case through `skdd-identity`.
