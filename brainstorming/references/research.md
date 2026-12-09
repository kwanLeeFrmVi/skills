# Research behind the brainstorming workflow

Reviewed 2026-11-16. These are primary-source findings and the adaptations used
in this skill. No source establishes this exact combined workflow as universally
optimal. Agent count, output length, and agreement are not quality measures.

## Evidence and limitations

- **Prompt for operations, not a personality.** A GPT-4 study comparing 35 prompts
  for low-cost student product ideas found strong diversity results from generating
  candidates, revising their distinctness, then describing them. Some familiar
  creativity-method prompts did worse than the baseline. Its embedding measures,
  task scope, model-version differences, and excluded noncompliant runs limit
  generalization. Adaptation: require meaningful differentiation and concrete
  examples; do not copy its 100-idea quota or treat its “CoT” label as a demand for
  private reasoning. [Meincke, Mollick & Terwiesch, 2024](https://arxiv.org/pdf/2402.01727).

- **Separate exploration can support later depth.** A persona-based brainstorming
  preprint compared separate, together, and separate-then-together interactions.
  The staged condition received strong depth/novelty grades, while interaction
  also brought ideas closer together. The tasks and persona pairs were limited,
  and model grading does not establish real-world value. Adaptation: independent
  drafts followed by selective development, with original alternatives preserved.
  [Straub et al., 2025](https://arxiv.org/pdf/2512.04488).

- **Interaction can also collapse diversity.** A study of scientific-proposal
  generation reports diminishing group-size returns and reduced diversity under
  dense communication and authority-driven structures. Its proxy tasks and diversity
  metrics do not settle every creative workflow. Adaptation: avoid inherited
  recommendations, forced consensus, and unrestricted debate; bound the exchange.
  [Chen et al., ACL Findings 2026](https://aclanthology.org/2026.findings-acl.13/).

- **More samples and confident rankings can mislead.** A study with over 100 NLP
  researchers found repetition among generated research seeds and weak agreement
  between tested LLM rankers and expert judgments. Novelty ratings did not prove
  downstream research success. Adaptation: stop or change perspective when mechanisms
  repeat, explain selection criteria, and use recommendations as decision support.
  These results concern particular 2024 models and research tasks, not every model.
  [Si, Yang & Hashimoto, 2024, §7](https://arxiv.org/html/2409.04109v1).

- **Grounding and revision can improve developed proposals.** ResearchAgent combines
  retrieved literature, problem/method/experiment proposals, and reviewing agents;
  evaluations favor its full system. This is evidence for its scientific-ideation
  setup, not proof that arbitrary discussion creates depth. Adaptation: use relevant
  project evidence and ask for an inspectable mechanism, example, and next check.
  [Baek et al., NAACL 2025](https://aclanthology.org/2025.naacl-long.342/).

- **Explicit briefs and bounded orchestration matter.** Anthropic's engineering
  account recommends concrete objectives, outputs, boundaries, and source guidance
  for delegated research, while reporting substantial token and coordination costs.
  Its internal research evaluation does not prove that three agents are optimal for
  brainstorming. Two or three contributors and usually one development exchange
  are practical defaults for this skill, chosen for the user's desired collaboration.
  [Anthropic, 2025](https://www.anthropic.com/research/multi-agent-research-system).

- **Specify deliverables without demanding hidden reasoning.** Official reasoning
  guidance recommends clear goals, constraints, and success criteria, rather than
  prompting models to expose step-by-step thought. Adaptation: request candidate
  ideas, material revisions, examples, and concise reasons for selection.
  [OpenAI reasoning guidance](https://developers.openai.com/api/docs/guides/reasoning-best-practices).

## What to check in use

Compare outcomes on actual tasks: distinct mechanisms, useful developed examples,
assumptions made explicit, quality of the shortlist, and effort spent. Include a
simple direct-prompt baseline when comparing architectures; extra compute alone
can confound claims of improvement. Human preference and a relevant practical
check matter more than semantic spread or agreement between agent reviewers.
