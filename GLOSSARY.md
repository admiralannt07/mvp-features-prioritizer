# MVP Decision Support and Dataset

This glossary defines the project's domain terms across the app, curated knowledge-base, and separate UTS workstreams. It records meaning only, not implementation details.

## MVP prioritization

**MVP**:
The smallest useful first version of a product, limited to the capabilities needed to address its main user need.
_Avoid_: Complete product

**MVP brief**:
A user's description of the product context, target users, problem, and goal for the first product version.
_Avoid_: Requirements list

**Feature candidate**:
A potential product capability proposed for consideration based on the confirmed MVP context and available evidence. It is not selected for implementation unless the user chooses it.
_Avoid_: Selected feature

**Feature selection**:
The user's choice of which feature candidates to include in a development handoff. It does not mean the system has found an optimal feature bundle.
_Avoid_: Automatic MVP selection

**Criterion**:
A dimension used to assess a feature candidate, such as user impact, business value, validation value, development effort, or technical risk.
_Avoid_: Requirement

**Hard constraint**:
A mandatory condition a candidate must satisfy to be eligible for ranking; a gain on another criterion cannot compensate for failing it.
_Avoid_: Weighted criterion

**Eligible candidate**:
A feature candidate that satisfies confirmed hard constraints or has an explicit user override, and can therefore be included in the SAW ranking.
_Avoid_: Recommended feature

**Constraint override**:
A user's explicit, reasoned decision to include a candidate despite a failed hard constraint. It records an exception, not proof that the constraint was satisfied.
_Avoid_: Constraint pass

**Criterion value**:
An estimate or assessment of one feature candidate against one criterion. The user may review and change it.
_Avoid_: SAW score

**Criterion weight**:
The relative importance assigned to a criterion in the prioritization method. In this project, the weights are fixed working settings, not universal or objectively proven values.
_Avoid_: Feature score

**Person-day**:
A unit for estimated total work equivalent to one person's work for one working day. It describes effort, not calendar duration or team size; fractional values may be used when appropriate.
_Avoid_: Calendar day, team-day

**SAW score**:
A preference value calculated from normalized criterion values and their weights. It reflects the chosen inputs and settings, not a guarantee that a feature is the best business decision.
_Avoid_: Evidence of success

**Feature ranking**:
The ordered list of feature candidates based on their SAW scores. A ranking orders individual features; it does not optimize a complete MVP bundle.
_Avoid_: MVP package recommendation

## Evidence and data

**Source requirement**:
A statement about a software need that can be traced to a source record. It informs a feature proposal but is not itself proof that a feature succeeded in practice.
_Avoid_: Validated feature

**Curated knowledge base**:
A selected collection of traceable software requirements used to inform feature proposals across contexts where relevant evidence exists.
_Avoid_: Feature catalog

**Evidence trace**:
A recorded connection between a proposed feature or assessment and the source requirement(s) that informed it. A trace supports review; it does not prove an outcome.
_Avoid_: Proof of impact

**AI estimate**:
An AI-proposed assessment, such as a criterion value or effort estimate. It is an estimate rather than a measured fact and can be reviewed by the user.
_Avoid_: Observed result

**Active value**:
The validated criterion value currently used in SAW, selected from an AI estimate or a user-provided value. Its origin remains traceable.
_Avoid_: Raw model output

**Stale result**:
A previously computed result whose relevant inputs have changed and that must not be presented as current until refreshed.
_Avoid_: Current result

**Runtime decision session**:
One user's MVP brief, proposed and reviewed feature candidates, assessments, evidence, and resulting ranking. It is distinct from the source requirements used as evidence.
_Avoid_: Curated knowledge-base record

## Coursework case

**Synthetic assumption**:
An explicitly hypothetical detail or value used for the UTS case. It is not source evidence or an observed real-world fact.
_Avoid_: Dataset finding

**UTS case**:
The separate hypothetical catfish-farming MVP with five feature alternatives, used for academic SAW demonstration and calculation checking. It is not part of the app's general-purpose knowledge base and does not represent real outcomes.
_Avoid_: App test case
