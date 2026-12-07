# Creative Scenario Simulation (CSS)

Creative Scenario Simulation is a structured way to use imaginative situations to explore how systems, people, or agents might respond to changing conditions. It starts with a story-shaped question and ends with explicit candidate insights, uncertainties, and validation steps.

CSS is a **qualitative exploration method**. It does not predict what will happen, establish facts about people, or authorize real-world action. A scenario can generate hypotheses and design questions; evidence outside the scenario is needed to validate them.

## The loop

```text
Frame  Instantiate  Run  Branch  Challenge  Extract  Validate
```

1. **Frame** the focal system, question, evidence basis, perspective, boundaries, and time horizon.
2. **Instantiate** actors, environment, goals, constraints, available information, and starting state.
3. **Run** the scenario turn by turn, updating state as events occur.
4. **Branch** at meaningful triggers, shocks, or decisions; retain more than one plausible path when warranted.
5. **Challenge** the emerging explanation with competing hypotheses, disconfirming evidence, and alternative perspectives.
6. **Extract** mechanisms, transfer claims, analogical limits, unknowns, and candidate requirements.
7. **Validate** important claims against historical evidence, domain experts, experiments, or operational data before applying them.

## What belongs here

- The CSS method and scenario-unit template
- Evaluation guidance for coherence, transfer, uncertainty, and usefulness
- Clearly labeled example scenarios and debriefs
- Optional ethical stress-testing guidance, kept distinct from CSS

## Quick start

Copy [`templates/scenario_unit.yaml`](templates/scenario_unit.yaml), fill in the known fields, and mark unknowns explicitly. Use [`docs/method.md`](docs/method.md) for the full workflow and [`docs/evaluation.md`](docs/evaluation.md) for review criteria.

## Scenario families

Use one of three epistemic classes and label it before the run:

| Class | Basis | Example use |
|---|---|---|
| `historically_modified` | A documented case with controlled changes | Explore how a changed trigger or resource constraint could alter the response |
| `reality_grounded_continuation` | Current evidence extended into a plausible near or long-term setting | Explore possible consequences of AI integration into a home, team, or organization |
| `fictional_exploration` | Invented setting or entities | Reveal mechanisms and questions through a deliberately unfamiliar world |

Fiction can be useful, but its claims need reality anchors before they are treated as evidence.

## Boundaries

- Distinguish scenario events from interpretations and real-world evidence.
- Keep the simulated actor's knowledge and authority bounded.
- Preserve human control over real-world decisions.
- Do not call a narrative sandbox a digital twin. A twin requires a sufficiently faithful model of a real system, including state and feedback.
- Keep ethical QA separate: CSS explores what could happen; ethical QA tests how a system should behave under pressure.

## Repository status

This is a public-facing method scaffold. The examples are deliberately abstracted from working material. Add source transcripts, names, organizational details, or proprietary architecture only after deciding they are suitable for public release.


