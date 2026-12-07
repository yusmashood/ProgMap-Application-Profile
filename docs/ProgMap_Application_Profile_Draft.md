# ProgMap Application Profile — Draft

**Release:** 0.1.0-draft  
**Date:** 27 November 2026  
**Status:** Draft — not approved for production validation  
**Registry basis:** ProgMap Master Property Registry 0.1.0-working (640 candidate properties)


> **Draft snapshot note:** This profile snapshot was generated on 27 November 2026 from the then-current working registry. A subsequent working reconciliation dated 28 November 2026 reported 638 explicit provisional property IDs, a conditional structured-address proposal, and that the previously stated 640-property baseline had not yet been verified. The JSON and Turtle catalogue are preserved as the original draft snapshot; they are not a frozen or approved registry.

## 1. Scope

This profile formalises the ProgMap data model across Common, Shared and Domains A–H. It is the semantic contract for ProgMap data exchange, storage, publication and validation. It does not turn ProgMap into an operational LMS, SIS, placement-management or examination system.

## 2. Application-profile components

1. Class definitions and class hierarchy.
2. Canonical property definitions and ownership.
3. Class-to-property applicability.
4. Relationship semantics and target-resource classes.
5. Datatypes, node kinds, ranges and cardinalities.
6. Controlled vocabularies and versioned concept schemes.
7. Identifier and namespace policy.
8. Provenance, evidence and verification requirements.
9. Conditional and cross-property business rules.
10. Versioning, deprecation and compatibility policy.

## 3. Property catalogue baseline

The draft JSON profile contains all 640 candidate canonical property records, their provisional IDs, source IDs, owner, definition and current approval status. It does not treat source datatype hints as approved technical decisions. The accompanying Turtle catalogue declares provisional property resources using a non-public working URN namespace.

## 6. Non-negotiable semantic safeguards

- Unknown is not zero; missing is not unavailable; unavailable is not not-applicable.
- Programme dates are not offering dates.
- A programme relationship does not establish learner progression or attainment.
- A programme credential requirement is not an awarded credential.
- An experiential-learning opportunity is not an individual participation record.
- An assessment specification is not an assessment result.
- A verification result is not proof of universal truth or legal recognition.
- Accreditation and authorisation are distinct and scope-bound.
- Historical observations retain the indicator version used when they were produced.
- Outcome counts must use explicit population and reporting-period definitions.
