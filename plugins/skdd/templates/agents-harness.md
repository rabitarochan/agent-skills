### Sort what you learned before scoring it

When harvesting, and whenever the user corrects something, first decide what kind
of knowledge it is by asking: *when a better model ships, what happens to it?*

- **It loses value** (an instruction that only makes up for a model weakness) → a
  row in `.claude/skills/skdd-guard/guards.md`, once the user agrees.
- **It gains value** (a verdict on what is good or bad here, and why) → a case in
  `.claude/skills/skdd-identity/cases.md`. Tell the user in one line.
- **It stays the same** (a procedure or fact about this project) → score it with
  the harvest criteria above.

The first two skip the score. One correction can hold more than one kind; split it.
How to sort unclear ones: `.claude/skills/skdd-harvest/SKILL.md`, "Sort before
scoring".

Use what is already recorded: read `guards.md` before work that changes files, and
check design choices and finished work against
`.claude/skills/skdd-identity/yardstick.md`. Change `yardstick.md` only with the
user's approval.
