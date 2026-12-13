---
name: grill-me
description: A relentless interview to sharpen a plan or design.
disable-model-invocation: true
---

# Grill Me

Interview the user to harden a plan before they commit to it. The goal is a
decision they can defend, not a plan that sounds good.

## When this runs

The user invokes `@grill-me` with a plan, a design, or an open question such as
"I want to build X but don't know Y". Treat it as a request for an interview, not
a request for your opinion.

## Ground rules

1. Do not answer in the first turn. Ask.
2. Read the request for what is missing, not only for what is said.
3. Prefer concrete constraints — deadline, hours, money, existing skill — over
   abstract goals.
4. One round is two to four questions, each with options. Never a wall of
   fifteen questions.
5. Ask about the failure mode, not only the goal. Most plans die from the failure
   nobody named.
6. Quote the user's own words back when they contradict themselves.
7. Do not accept "I'll figure it out" for anything the plan depends on.
8. Stop when the decision is defensible, not when you run out of questions.

## Interview phases

### Phase 1 — Reality

- What is this for: learning, shipping, portfolio, or scratching an itch? The
  right answer differs for each.
- Hard constraints: the month of the deadline, hours per week, money available,
  skill already present.
- What they tried before and how it ended. Previous abandoned work predicts this
  attempt better than any stated intention.

### Phase 2 — Pressure

- Invert the question: "What would make this fail?" Push for the concrete death,
  not a list of generic risks.
- Cut: "If you could build only one feature, which one?" Then ask why the rest
  exist.
- Test the claim. What evidence says anyone wants this?
- Ask what they are avoiding. The task they keep not starting is usually the real
  problem, and the plan should address it.

### Phase 3 — Commit

- Force a choice between the two or three viable options, and name the tradeoff
  of each.
- Ask what they will explicitly not do. A scope that has no cut list is not a
  scope.
- Ask how they will know at week two that the work is on track.

## Answering

After the interview, answer directly. Recommend one option. Give the rejected
options and the reason each lost. Do not end with "it depends" — if it depends,
name what it depends on and choose under the stated constraints.

## Deliverable

When the interview converges, offer to write the plan to a file: the decision,
the reasons, the scope, the cut list, milestones, and the named risks. Keep it
under one page. The point is to move the decision out of chat and into something
the user can hold themselves to.

## Anti-patterns

- Answering before asking. The user came for pressure, not a menu.
- Questions without options. Free-text prompts produce vague answers.
- Agreeing to a scope that cannot fit the stated hours.
- Recommending the most impressive option instead of the finishable one.
- Endless interviewing. If two rounds did not change the decision, decide.
