# CSS Method

## 1. Purpose

Creative Scenario Simulation (CSS) is a narrative foresight sandbox for examining possible system behavior, surfacing candidate mechanisms, and translating useful discoveries into questions or requirements that can be tested. It is designed for exploration and learning, not for prophecy or truth generation.

The central move is to vary a setting while tracking the mechanism of interest. A scenario about an unfamiliar animal, a ship's crew, an emergency team, or a future organization can all examine similar mechanisms-such as scarce resources, conflicting authority, incomplete information, coordination failure, adaptation, or recovery-without assuming the settings are equivalent.

## 2. Choose a mode

CSS can be run in three modes. A run may combine them, but should name its primary mode.

### Directed exploration

Start with a question or hypothesis. Design the scenario to expose the conditions under which it holds, weakens, or fails. Include at least one plausible disconfirming path.

### Open exploration

Start with a premise, not a preferred conclusion. Let the interaction reveal candidate mechanisms. Record which observations were introduced by the facilitator or model so they are not mistaken for independent evidence.

### Recursive review

Generate competing explanations, test them against the scenario, add a shock or new constraint, revise confidence, and repeat. Multiple human or AI participants can contribute distinct perspectives, but simulated perspectives must not be presented as independent real-world experts.

Reflective runs may also compare a participant's stated preferences with choices made under scenario tradeoffs. Treat the difference as a prompt for reflection, not as a diagnosis or stable personality finding.

## 3. Frame the scenario

Before play, record:

- **Focal entity or system:** what the scenario follows.
- **Question:** what the run is meant to illuminate.
- **Epistemic class:** historically modified, reality-grounded continuation, or fictional exploration.
- **Reality anchors:** source facts, assumptions, and known limits.
- **Perspective:** whose viewpoint is represented, with what knowledge and blind spots.
- **Environment and actors:** relevant participants, dependencies, and external forces.
- **Objective and constraints:** what the focal actor is trying to achieve and what limits its options.
- **Starting state and time horizon:** what is true at the beginning and how time advances.
- **Triggers and branch rules:** events or decisions that change the state or open alternate paths.
- **Stop condition:** when the run ends or needs human review.

Do not fill unknown fields with confident invention. Mark them `unknown`, make an explicit assumption, or ask for more evidence.

## 4. Run the scenario

Use a turn structure that preserves state:

1. State the current situation and what each focal actor can observe.
2. Present a decision point, environmental change, or event.
3. Record the actor's response and rationale.
4. Update state variables and any new signals.
5. Mark the branch taken and any plausible alternatives not pursued.
6. Pause when a trigger, authority boundary, safety boundary, or major uncertainty is reached.

The observer records events separately from interpretation. Avoid silently changing the actor's knowledge, resources, goals, or authority between turns.

## 5. Challenge the result

After an initial run, test the explanation rather than only extending the story:

- What competing explanation could account for the same outcome?
- What event would disconfirm the leading explanation?
- Which details are essential to the mechanism, and which are narrative decoration?
- Does the mechanism transfer to a second setting? What breaks in the analogy?
- How sensitive is the outcome to one changed assumption, resource, or actor?
- What evidence would raise or lower confidence outside the scenario?

When useful, use an Analysis of Competing Hypotheses style review: list alternatives, identify discriminating observations, and update confidence rather than defending the first compelling story.

## 6. Debrief and extract

Produce these items separately:

1. **Scenario record:** what happened within the imagined run.
2. **Observed mechanism:** the relationship or process the run made visible.
3. **Transfer claim:** where the mechanism may apply and why.
4. **Analogy boundary:** where the comparison stops working.
5. **Candidate insight or requirement:** a statement that could be tested or implemented.
6. **Unknowns and confidence:** unresolved variables, evidence gaps, and confidence basis.
7. **Validation plan:** the external evidence, replay, expert review, or experiment needed next.

Tag each statement as one of: `scenario_event`, `source_fact`, `assumption`, `inference`, `hypothesis`, `candidate_requirement`, or `validated_finding`.

## 7. Fidelity ladder

CSS can be one layer in a larger analysis pipeline:

| Stage | What it is | What it can support |
|---|---|---|
| Narrative scenario | Bounded, qualitative, turn-based exploration | Candidate mechanisms, questions, failure modes |
| Analytical scenario | Explicit variables, branches, and comparison criteria | Structured sensitivity and alternative-path review |
| Workflow or system model | Represented actors, states, transitions, and exceptions | Replayable process analysis when the model is grounded |
| Operational twin | A sufficiently faithful model connected to real evidence and feedback | Ongoing comparison and intervention analysis within the model's limits |

More detail does not automatically mean more fidelity. State, evidence, calibration, and feedback determine what claims a model can support.


