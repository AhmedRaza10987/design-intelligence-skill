# Business Discovery

## Purpose

Understand the business before making design decisions. Design must serve the business and its users.

## What to inspect first

Before asking questions, inspect available project documentation:

- README and project overview.
- Architecture and rule documents.
- Existing user roles and permissions.
- Existing pages and workflows.
- Test files and seed data.

Ask only questions that cannot be answered from evidence.

## User intent, understanding, and recommendations

- Do not complete missing business or user information by guessing.
- Use explicit user statements and inspected project evidence. Mark missing details UNKNOWN.
- Ask the user when an unknown could change business priorities, user needs, workflows, scope, or design decisions. If it does not matter to the current task, leave it unspecified.
- Before a material recommendation, briefly share your understanding of the user's goal and constraints, then give your recommendation and the reason for it.
- Clearly label recommendations as your advice, not as confirmed business requirements or user decisions.
- Invite correction when your understanding may be wrong. Never treat silence as confirmation.

## What to understand

### Business

- Business type and model.
- Products or services sold.
- Revenue model.
- Key business goals.
- Success metrics.

### Decision-making authority

- Who can approve business and design changes.
- Who owns final decisions.
- Escalation path when stakeholders disagree.

### Users

- User roles (owner, admin, staff, customer, etc.).
- Experience level (novice, intermediate, expert).
- How often they use the system.
- Where they work (office, shop floor, mobile, field).
- Devices they use.
- Network conditions they face.

### User pain points

- Problems users face today.
- Workarounds users rely on.
- Frustrations and error-prone steps.

### Workflows

- Main tasks users perform.
- Task frequency.
- Cost of mistakes.
- Time pressure.
- Interruptions.

### Business priorities

- Tasks that must be fastest.
- Tasks that must be safest.
- Tasks that are most frequent.

### Shared devices and accounts

- Can several people use the same device or account.
- How identity and permissions work in shared use.
- Risks of shared access.

### Environment

- Supported devices and screen sizes.
- Network conditions (2G, 3G, WiFi, unstable).
- Browser support.
- Offline needs.

### Localization

- Languages and translations.
- RTL or LTR layout needs.
- Currency, number, and date formats.
- Regional rules and formats.

### UX data and capability discovery

For important screens and workflows, discover what information and actions the experience needs without deciding how the backend must implement them.

- Which information must users see, enter, change, or export?
- Which fields are required, optional, nullable, sensitive, or not yet available?
- What is the trusted source for each important value?
- Which validation rules are visible to users, and which rules must be confirmed by the server?
- Do users need search, filtering, sorting, pagination, or large result sets?
- How fresh must information be, and can users see stale or partial data?
- What response delays can users tolerate, and what should happen during slow or interrupted requests?
- Which tasks need offline access, and is that capability confirmed by the existing system?
- Which actions are available to each role, and what preconditions or confirmations apply?
- What should users see when data or an action is unavailable or fails?

Record answers with evidence and label unresolved items UNKNOWN or NOT VERIFIED. Treat desired interface behavior as a UX requirement, not proof that the current backend supports it. Inspect existing API and permission evidence before promising a capability.

### Technical limits

- Existing framework and stack.
- Existing design system (if any).
- Existing components.
- Performance constraints.
- Security and permission rules.

### Brand

- Brand name and identity.
- Approved colors and typography.
- Tone of voice.
- Assets (logo, icons).

### Evidence tracking

- Source of each important finding.
- Confidence level (high, medium, low).
- Date and method of collection.

### Facts, assumptions, unknowns

- Confirmed facts (with evidence).
- Assumptions (to verify).
- Unknowns.
- Items requiring verification.

### Cost of mistakes and business impact

- What happens when a task is done wrong.
- Financial, legal, or safety impact.
- Which workflows carry the highest cost.

## Rules

- Never silently invent business requirements.
- Never assume user expertise level.
- Never assume network quality.
- Preserve approved branding. Do not replace brand colors or typography without approval.
- Record unknowns. Mark them as needing verification.

## Output

A short business profile document with:

- Business summary.
- Decision-making authority.
- User roles and experience.
- User pain points.
- Main workflows.
- Business priorities.
- Shared devices and accounts.
- Environment and devices.
- Localization.
- Technical limits.
- Brand rules.
- Evidence and confidence.
- Confirmed facts, assumptions, unknowns.
- Cost of mistakes and business impact.
- Open questions.

This profile feeds all later design decisions.