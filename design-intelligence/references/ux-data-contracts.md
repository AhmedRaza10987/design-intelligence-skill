# UX Data Contracts

## Purpose and boundary

Before frontend implementation, define the **UX data contract** for each important screen or workflow. This is the interface's statement of what information and operations it needs—not a decision about how the backend must be built.


- **Data fields:** field name, user-facing meaning, type or format when known, source of truth, and whether it is required, optional, nullable, or unavailable.
- **Display and validation rules:** formatting, allowed values, dependencies, limits, and validation feedback. Distinguish immediate client-side guidance from authoritative server-side validation; never assume the client can enforce business rules securely.
- **Data availability:** when data is loaded, freshness expectations, empty and partial results, and what the interface can show while data is unavailable.
- **Collection behavior:** filtering, sorting, search, pagination or incremental loading, and expected result-size behavior where relevant.
- **Timing and connectivity:** expected response-time needs, slow or interrupted requests, offline read needs, and which actions must remain unavailable without a confirmed connection.
- **User actions:** action name, required inputs, role or permission needs, preconditions, confirmation needs, expected result, and recoverable failure states.
- **State transitions:** loading, empty, populated, validation error, server error, success after confirmation, stale data, and retry behavior where applicable.

For each item, label it as confirmed by an inspected API or project document, agreed as a proposed UX requirement, assumed for discussion, or UNKNOWN / NOT VERIFIED. Do not invent fields, business rules, permission behavior, response-time guarantees, or offline capabilities.

For an existing backend, inspect its actual API documentation, schemas, permissions, and observed behavior before treating a capability as available. If evidence is missing, record the gap and design a safe unresolved state rather than pretending the capability exists.

The UX data contract does **not** prescribe database tables, storage technology, server architecture, endpoint implementation, authentication design, security controls, or transaction handling. Those are engineering decisions governed by the project's architecture, security rules, and applicable adapter. The backend team decides how to satisfy the agreed contract safely; the UX team explains what the interface needs and how it should behave.

Keep the contract small and task-focused. Do not create a separate document when an existing API specification, feature brief, or project contract already captures the same information. Update it only through the normal approved workflow.

