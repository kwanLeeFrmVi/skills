---
name: user-audit
description: Audit a product by using it as a real user would, to find missing options, dead ends, misleading guidance and wrong assumptions that tests and spec reviews pass. Works on any web app, mobile app, CLI, API or docs. Use when the user asks for a user audit, persona testing, a UX walkthrough, "act like a user", dogfooding, or asks why testing missed something users noticed. Not for code review, load testing or security testing.
---

# User audit

Tests prove the product matches its spec. This audit asks whether the spec
matches people's lives. An agent that has read the code will excuse the product,
so the work is split:

- **Lead (you):** reads the project, writes the scenarios, triages. Never plays the user.
- **User agents:** know only a person's situation and what the product shows them.

## 1. Set up

Find or ask for: the target (URL, build, command), a test account, and which
tasks matter most. Work out the rest from the repository.

- Prefer a local or staging target. On production, stay read-only unless the
  user has approved the account and the writes.
- Never make real payments, message real people, or use real personal data.
- Pick the tool that operates the real interface: a browser or device tool for
  apps, a shell for a CLI, an HTTP client for an API. If nothing can operate it,
  say so and stop. Reading code or guessing from screenshots is not this audit.
- Agree the size: 3 to 5 scenarios by default. Each one costs a full agent run.

## 2. Write the scenarios

Use [references/scenarios.md](references/scenarios.md). Start from how the subject
works in the real world, **not** from the fields and options the product has;
otherwise every scenario fits and nothing is found.

Each scenario is a person, exact facts, today's date, and an outcome to reach.
Never name a screen, button or feature in it. Show the user the list if they
want to choose; otherwise proceed.

## 3. Run the user agents

Start one **fresh** agent per scenario with the brief in
[references/user-agent.md](references/user-agent.md). Do not use a fork: it
inherits what you know. Start it outside the repository when the harness allows,
since project instruction files leak the design. Do not tell it your suspicions,
known bugs or the expected route.

Run agents in parallel only if they have separate accounts and browser sessions.

No subagents available? Play the user yourself before reading any code or spec,
and say in the report that the run was not blind.

## 4. Triage

Reproduce each finding, then read the code, spec and tests. Give it one label:

| Label            | Meaning                                                   |
| ---------------- | --------------------------------------------------------- |
| Bug              | It breaks its own spec                                    |
| Missing          | A common real-world case has no way in                    |
| Spec in question | It works as designed, and the design surprised the person |
| Misleading       | Wording, help or an assistant sent them the wrong way     |
| Agent error      | It did not reproduce, or a tool caused it                 |

- "Works as designed" never closes a finding. It becomes **Spec in question**
  and a person decides.
- For each real finding, say why tests missed it: no test, a test that locks in
  the behaviour, mocked data, or not testable by assertion.
- Merge duplicates, but keep how many scenarios hit each one.
- Drop only agent errors, and list how many you dropped.

## 5. Report

Lead with whether each person reached their outcome. Then findings by impact:

- what the person was trying to do, expected and got
- evidence: steps, screenshot or output
- label, `file:line` of the cause if found, and why tests missed it
- smallest fix, and any test that must change with it

End with what was not covered. Do not fix anything unless asked.

## Check the audit itself

When users have already reported problems, run against a version that still has
them **without telling the user agents**. If the audit finds fewer than about
three in four, improve the scenarios before trusting a clean result. Runs vary,
so repeat important scenarios. A clean run is not proof: agents judge missing
options and contradictions well, but trust, frustration and habit poorly. Say so
when the release matters, and suggest real users.
