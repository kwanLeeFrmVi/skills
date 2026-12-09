---
name: brainstorming
description: "Explore open problems and opportunities through collaborative idea generation, development, and selection. Use when asked to brainstorm, generate ideas or options, find non-obvious possibilities, or compare creative directions. Fully specified edits and known procedures do not need an ideation session."
---

# Brainstorming

Produce a varied pool of concrete possibilities, develop the strongest ones, and
help the user decide what deserves attention. Use multiple agents to broaden the
search, then a bounded exchange to improve the ideas. Finish with useful content
in the form the user requested.

## Look before you ask

When there is a project, a spec, files the user pointed at, or earlier
conversation, read it before anything else. Keep reading until you can explain
how the relevant parts work today and what an idea here would touch. Never ask
what the project or the conversation already answers, and never reopen what the
user has already decided.

Research or inspect uncertain facts when they matter. Separate facts, user
decisions, and proposals throughout; do not treat an imagined feature, customer
need, or failure as established evidence.

## Write the challenge brief

Before generating anything, write a short brief. It is both your check that you
understand the request and the shared input every contributor receives:

- **Challenge:** what problem or opportunity, in the user's terms.
- **For whom and why now:** who is affected and what prompted this.
- **Success:** what a good outcome looks like to the user.
- **Anti-goals:** what would make an idea a failure even if it technically works
  (too costly, off-brand, breaks an existing promise, adds support load).
- **Constraints:** budget, time, platform, team, policy, existing commitments.
- **Already tried or ruled out:** so contributors do not propose it again.
- **Known facts and evidence:** with sources; mark anything assumed.

Show the brief to the user in a few lines and continue in the same turn unless
a gap would materially redirect the session. If the user has not said why they
want this and the answer would change which ideas are good, ask that one open
question, in their own words, with no options attached, and say what the answer
would change. Otherwise state a reasonable assumption, label it, and start.

An acknowledgment or necessary question may come first. A finished answer or
recommendation must wait for the actual ideation. Even an apparently obvious
answer deserves exploration when the user explicitly asks to brainstorm.

## Size the session

Match effort to the request; say which size you chose in one line.

| Request | Session |
|---------|---------|
| Small and contained (a name, a phrasing, a handful of quick options) | Solo pass from 2–3 deliberately different angles. No agents. |
| Substantive (product, strategy, design, test, or research directions) | Full session: 3 contributors, one development exchange. |
| Several independent problems | Say so, agree an order, brainstorm one at a time. |

The user can override the size. More agents, more rounds, and longer lists are
not measures of quality.

## Generate with independent contributors

For a full session, dispatch at least two idea-generating agents; default to
three. Briefly tell the user what perspectives you are gathering. Only the lead
coordinates; contributors do not spawn agents.

**Dispatch mechanics.** Each contributor needs a fresh context, not one that
inherits a discussion already containing your preferred solution:

- Claude Code: one `Agent` call per contributor with a non-fork type such as
  `general-purpose`, all sent in the same message so they run in parallel. Keep
  each agent's id for the development exchange.
- Codex: spawn each with `fork_turns: "none"`.
- Other harnesses: whatever starts a subagent without the current conversation.

Give every contributor the same challenge brief. Do not show contributors each
other's ideas in this round, and do not include an example idea of your own: it
pulls every contributor toward it.

Vary the search deliberately. Assign relevant user situations, disciplines, or
ways of transforming the problem, rather than asking identical agents to "be
creative." For example, one can explore neglected user needs, another interactions
and failure conditions, and another alternatives that remove an assumed step.
Choose perspectives for this challenge; generic expert titles alone are not a
reason to expect different ideas.

Ask each agent for a batch of distinct candidates, including ordinary improvements
and less obvious possibilities. For a broad request, roughly 5–8 ideas per agent
is a practical starting point, not a quota or a proven optimum. Defer ranking.
Require the agent to revise candidates that merely repeat the same mechanism,
then describe the distinct ideas concretely. This is an artifact revision step,
not a request to reveal private reasoning.

A useful contributor brief:

> You are one contributor exploring [perspective] for [challenge].
>
> [challenge brief: challenge, for whom and why now, success, anti-goals,
> constraints, already tried or ruled out, known facts]
>
> Generate a varied batch of candidate ideas before choosing a winner.
> Differentiate ideas that share the same underlying mechanism; include
> possibilities a typical first answer would miss. Skip anything listed as
> already tried or ruled out, and anything that hits an anti-goal.
>
> Return each idea in this format:
> - **Name:** a few words
> - **Mechanism:** what changes and why it would work
> - **Example:** one concrete, realistic instance
> - **Assumptions:** what must be true, labeled as assumed
>
> Stay within the supplied task; do not implement or delegate.

If delegation cannot run, state the limitation and give a useful solo pass with
separate perspectives. Do not simulate agent participation in prose. Read-only
ideation does not authorize implementing the ideas.

## Optional check-in

For a large or strategic brainstorm, after the first round, show the user the
clusters in a few lines (names and one-line mechanisms, not the full pool) and
offer them the chance to steer which to develop. Say which you would develop by
default and continue with that unless they redirect. For an ordinary session,
skip this and go straight to development.

## Develop without flattening the pool

Wait for the independent contributions and read each result. Deduplicate by
mechanism, not wording. Preserve different mechanisms, minority suggestions, and
useful disagreements, including possibilities you would not initially recommend.
Keep the original distinct candidates available while developing combinations.

Run a focused follow-up with the same contributors (in Claude Code,
`SendMessage` to each agent id rather than a new agent). Share selected ideas
from other contributors and ask for extensions, combinations, or a different
variant. Avoid broadcasting an entire debate or requiring consensus. For a
shallow candidate, ask specifically what changes, how it works, and what a
realistic example looks like. For an unusual candidate, explore the benefit
before screening it out.

Use a transformation that addresses the gap: invert the desired outcome to expose
failure modes, remove an assumed constraint to find a new mechanism, transfer an
approach from a different context, or combine complementary ideas. Use structured
questions to expose unknowns when the problem is unclear. Choose the operation
that helps; naming a brainstorming technique is not itself doing the work.

Usually one development exchange is enough. Add another only for a specific
unresolved gap, and redirect the search if it starts repeating.

## Make depth observable

An idea needs more than a category and a benefit claim. Developed candidates
should explain the proposed change, its mechanism, a concrete example, and what
remains uncertain. Match the detail to the user's task instead of imposing the
same template everywhere.

For test ideas, give actual starting conditions, actions or interruptions, and
observable expected outcomes, plus the missed behavior they would expose. For
product ideas, describe the user situation and how the proposal changes it. For
creative work, show a sample or sketch where that communicates more than a label.
These are examples of depth, not a requirement to turn every brainstorm into a
specification.

If a product rule is unknown, identify the decision rather than inventing a
pass/fail result. Preserve useful specifics from contributors in the final
response. Do not replace their ideas with a summary of how one could organize
future brainstorming.

## Show, don't tell

Whenever seeing would help more than reading, sketch it in text: a few lines of
what the user would see. For ideas where the look itself matters, such as a
screen, page, or printout, a layout, a flow or sequence of steps, options that
would look different from each other, or a structure easier to see than read,
offer the visual companion:

- Offer it the first time such a moment comes up, never upfront, in a message
  of its own: "This might be easier if I show you. Want me to open a browser tab
  with some mockups?"
- If they decline, stay in text and do not offer again unless they raise it.
- Accepting it is not a mode: requirements, tradeoffs, and conceptual choices
  stay in text. Only mockups, layouts, diagrams, and side-by-side designs go to
  the browser.
- If they accept, read [visual-companion.md](visual-companion.md) before
  starting the server.

## Evaluate after exploring

Compare developed candidates against the success criteria and anti-goals from
the brief, plus whatever else matters to this request: usefulness,
distinctiveness, feasibility, effort, or ability to reveal risk. Explain the
reasons and tradeoffs; avoid unsupported numerical scores or treating agent votes
as proof. A plausible proposal or positive LLM review is not validation.

Recommend promising ideas or combinations, with their main uncertainty and the
smallest useful next check. Preserve a distinct alternative when it has meaningful
upside. Verify consequential factual claims against evidence, and leave decisions
that depend on user priorities visible.

Combine compatible ideas. Ask the user to choose only when directions genuinely
compete and their preference would change the result. Do not manufacture a choice
between two methods that work better together.

## Deliver and stop at the right point

Lead with what matters. Use plain language and the user's own vocabulary; never
process jargon, and never quote this skill to the user.

1. **Shortlist first:** the recommended ideas or combinations, each developed
   enough to act on, with its main uncertainty and smallest next check.
2. **Then the wider pool:** the other distinct ideas, grouped by mechanism when
   that helps, one or two lines each, so promising alternatives are not lost.
3. **Then a line on process:** which perspectives contributed and any meaningful
   disagreement.

Do not paste raw contributor output or transcripts, and do not compress
everything into three generic headings.

An ideas-only request is complete with tangible ideas and a reasoned shortlist
or useful next experiments. It needs no compulsory approval question, design doc,
commit, or planning-skill invocation.

When the user picks an idea and wants it built, the brainstorm is done: carry the
chosen direction, constraints, anti-goals, and open questions into the project's
normal design and implementation workflow. Respect existing authorization
requirements. If that work calls for a written design of a substantial project,
check it with [builder-check-prompt.md](builder-check-prompt.md) before handing
it over: dispatch a fresh subagent with that prompt and bring back only the
questions that the user alone can answer.

Before sending, check that real contributors generated different possibilities,
collaboratively developed them, and produced concrete ideas answering the actual
request. If the result still reads like categories, obvious advice, or a proposal
to do the work later, deepen it before presenting it.

## Red flags

| Thought | Reality |
|---------|---------|
| "The answer is obvious, I'll skip the agents" | They asked to brainstorm. Obvious answers are one candidate, not the session. |
| "I'll give contributors my idea as an example" | Every contributor anchors on it. Give the brief, not a seed. |
| "I'll reuse this conversation for the contributors" | It already contains your favorite. Fresh contexts only. |
| "All three agents agreed, so it's right" | Agreement between models is not evidence. Check it against the brief and the facts. |
| "30 ideas is thorough" | Count distinct mechanisms, not bullets. Cut repeats. |
| "I'll organize them into three categories" | Categories are not ideas. Show mechanisms and examples. |
| "This odd one doesn't fit, I'll drop it" | Explore its benefit first. Keep minority ideas in the pool. |
| "I'll fill in what they probably want" | Say the assumption out loud. An assumption they never saw is one they couldn't reject. |
| "Another round will make it better" | Only for a named gap. Otherwise you are spending tokens on repetition. |
| "They liked the idea, so I'll start building" | Ideas are not authorization. Building goes through the normal workflow. |

For evidence behind this workflow and its limitations, see
[research notes](references/research.md). Those notes explain the design; they do
not need to be loaded for each session.
