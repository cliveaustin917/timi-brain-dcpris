# Research and Engineering Log

Use this log to distinguish verified findings from hypotheses and decisions.

## Initial project framing

- **Decision:** TIMI BRAIN is the core system being engineered.
- **Decision:** DPCRIS is the real-world regulatory problem domain used to develop TIMI BRAIN; it is not a separate plug-in attached to the intelligence system.
- **Principle:** research the regulatory and operational domain before committing to implementation.
- **Principle:** statutory regulatory authority remains with authorised human officers.
- **Principle:** evidence must retain provenance and verification state.

## Working hypotheses — not yet validated

- An event-driven model combined with structured domain knowledge may provide a suitable foundation.
- A layered deployment may be required; an ESP32 alone should not be assumed capable of national-scale operation.
- Operator reporting interfaces and traceable evidence workflows may be important, subject to official ToR confirmation.

## Open questions

- What exact capabilities does the official challenge ToR require?
- What data interfaces and reporting formats are available from operators?
- Which regulatory rules and licence conditions can be represented in machine-readable form?
- What are the applicable privacy, security, data retention and hosting requirements?
- Which parts of TIMI BRAIN's existing KnowledgeStore and LearningEngine can be reused or must be redesigned?

## Future entry format

For each entry record date, question/decision, evidence/source, finding, confidence and limitations, architecture impact and follow-up action.
