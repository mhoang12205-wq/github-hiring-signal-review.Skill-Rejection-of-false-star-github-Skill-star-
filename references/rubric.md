# Rubric

Use this rubric when a repository requires more than a quick qualitative pass.

## Dimension Ratings

Rate each dimension as:

- `Strong`
- `Mixed`
- `Weak`
- `Not Assessed`

## 1. Repo Value

Question:
- Does the repository demonstrate meaningful engineering ability?

Positive signals:

- architecture or decomposition reflects deliberate design
- implementation depth goes beyond UI polish or glue code
- tests, CI, deployment, or operational thinking are present when appropriate
- error handling, state management, data modeling, or observability are considered
- commit history shows debugging, refinement, or trade-offs

Negative signals:

- README maturity far exceeds code maturity
- functionality is mostly thin wrappers over third-party services
- dependency footprint is large compared with custom logic
- code is mostly scaffold or template with little differentiated implementation

## 2. Author Authenticity

Question:
- Does the candidate appear to have materially contributed?

Positive signals:

- authorship touches core modules
- commits reflect real iteration, fixes, refactors, and follow-through
- candidate shows related technical continuity in other repositories
- ownership includes difficult or central changes

Negative signals:

- candidate mostly edits docs, config, or UI copy
- core modules are authored by others
- commit history shows little evidence of candidate-led iteration
- candidate profile has no adjacent technical continuity

## 3. Claim Consistency

Question:
- Do explicit candidate claims align with public evidence?

Positive signals:

- claimed modules match authored files and commit history
- claimed system behavior matches implementation depth
- claimed scale or duration matches repository evolution

Negative signals:

- claimed ownership conflicts with file or commit evidence
- claimed advanced capability is absent or outsourced
- claimed architecture is not reflected in code boundaries

If no claims are available:

- use `Not Assessed`
- do not infer claims

## 4. Interview Risk

Question:
- How unsafe is it to treat this repository as a strong hiring signal without verification?

Raise risk when:

- repo value is weak
- authorship evidence is weak
- claims conflict with evidence
- evidence is sparse or ambiguous

## Strong Red Flags

Treat these as high-weight:

- claim-to-authorship conflict
- core module ownership mismatch
- suspiciously polished repo with little visible iteration trail
- advanced claims implemented as thin wrappers
- abrupt capability jump without adjacent history
- popularity without credible technical follow-through

## Weak Red Flags

Treat these as cumulative only:

- generic commit messages
- template-like layout
- uneven code style
- sparse tests
- branding polish outpacing engineering depth

## False Positive Controls

Apply explicit caution for:

- student work
- prototypes and hackathons
- repos with low community surface area
- shared repos with narrow candidate scope
- AI-assisted work that still shows real ownership and iteration

## Suggested Internal Weighting

Use this weighting for the verification priority score:

- `Repo Value Risk`: 30
- `Author Authenticity Risk`: 35
- `Claim Consistency Risk`: 25
- `Evidence Sufficiency Modifier`: 10

If no claim text exists:

- redistribute claim weight toward authorship risk and evidence sufficiency

Use the score for prioritization only.

## Decision Mapping

- `Proceed`: credible positive signal with low unresolved risk
- `Proceed With Targeted Verification`: mixed evidence or specific unresolved risks
- `Do Not Treat As Strong Evidence`: weak support, strong conflict, or shallow repo value
