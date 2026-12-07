# Governing consequential actions

This proposed operating model covers create, update, delete and other consequential operations exposed to agents. It can also apply to sensitive reads or external data disclosure.

The risk review produces a reusable action policy. Each execution then applies that policy to the requester, arguments, target records and current business state.

## Risk and human oversight

Consider impact, reversibility, volume, data sensitivity, external commitments and downstream automation. Creating a financial commitment may be more consequential than deleting a temporary draft.

| Category | Proposed oversight |
| --- | --- |
| Reversible and narrowly scoped change | Requester confirms the concrete change |
| Material operational consequence | Designated business approver |
| Irreversible, bulk or highly sensitive change | Independent approval and additional reviewers where business controls require them |
| Outside permitted boundaries | Denial or an established manual process |

These are starting patterns for enterprise review. The business owner sets thresholds and eligible approvers. A change in scope or risk triggers reassessment.

Separate onboarding approval, per-execution authorization, requester intent confirmation and independent business approval. A requester may be authorized to propose a change while another person must authorize its execution.

## What a human interaction authorizes

| Mechanism | What it establishes | Where to enforce |
| --- | --- | --- |
| OAuth consent or stronger authentication | A grant or stronger proof of the caller's identity | Authorization server and resource server |
| Client trust prompt or tool-call confirmation | Trust in the connection or requester intent for the reviewed call | Host UI and host runtime |
| MCP elicitation | A supported way to collect input within a request. URL mode can move sensitive interaction to a separate trusted page. | Host handles interaction. The service independently verifies any resulting approval. |
| Business approval | An eligible reviewer approved a specific operation at a specific time under a named policy | Approval service records it. Controlled executor or domain API gates the write. |

Host prompts are useful for interactive confirmation. Independent and asynchronous approvals require an authenticated decision path and a durable record. For MCP 2026-07-28, elicitation uses the multi-round-trip request model. Verify profile and supported elicitation modes on the complete route. An external approval workflow can work with clients that lack elicitation, such as a headless runner that only submits a proposal and reads status.

Glean documents a **Wait for user input** tool for manual runs in the Glean app. Its documentation excludes scheduled runs and agents accessed through Slack, MCP or Glean APIs for that tool. When Glean is the client, verify the approval behavior of the exact invocation path. An external workflow lets the MCP proposal proceed asynchronously under enforceable business policy. [Glean interaction support](https://docs.glean.com/tools/glean/wait-for-user-input) · [MCP elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)

## Runtime workflow

```mermaid
flowchart TD
    A["Propose a change"] --> B["Validate and prepare preview"]
    B --> C{"Policy permits request?"}
    C -->|No| D["Reject"]
    C -->|Yes| E["Collect required human approval"]
    E --> F{"Approved before expiry?"}
    F -->|No| G["Close without execution"]
    F -->|Yes| H["Recheck approval and current state"]
    H --> I{"Still valid?"}
    I -->|No| J["Refresh proposal"]
    J --> E
    I -->|Yes| K["Execute and record outcome"]
```

### Prepare

Resolve record identifiers and calculate the change through trusted application logic. Present the environment, target records, before-and-after values, record count, downstream effects and recovery options. For bulk changes, bind approval to the concrete set or an explicitly bounded snapshot.

Keep the proposal durable so approval survives a closed chat or restarted agent. An agent may explain its reasoning, while the authoritative preview comes from validated application data.

### Approve

Use authenticated approval channels and eligible business approvers. Apply separation of duties where required. Reuse existing application approval workflows when they cover the intended operation.

Persist requester, approver, action and version, environment, canonical arguments, targets, policy version, expiry and relevant record versions. Protect the record from modification by the agent.

Reference it using an opaque identifier or a signed authorization whose integrity and issuer can be verified. A prompt assertion or model-supplied approval boolean cannot authorize execution.

### Resume across identities

Expose a bounded proposal operation and a status operation to the requesting client. Keep approval and execution endpoints restricted to eligible reviewers and the trusted executor. Use a stable proposal reference across timeouts and client restarts. Authorize status reads and approval links against the tenant and intended audience. Make any approval link short-lived and require the reviewer to authenticate.

Record initiator, OAuth client, approver and execution identity separately. Bind the decision to tenant, environment, tool and version, target system, canonical arguments, applicable policy, record versions and expiry. At resume, verify the requester remains eligible under the current policy. If the domain requires delegated execution and the grant is unavailable, request fresh authorization or route to the existing business workflow. Apply service execution only when explicitly allowed and preserve the initiating identity in the audit record.

### Verify and execute

Recheck current authorization, approval expiry and revocation, arguments, target scope and domain preconditions immediately before execution. Use a domain transaction or conditional update to close the race between checking record state and changing it.

A material change invalidates the proposal and requires renewed approval. Approval grants authority only for its defined operation.

Associate the approval with one logical transaction. Atomically claim execution where possible and coordinate it with durable idempotency state. A single-use marker alone cannot solve the crash window between a downstream write and recording success.

For remote services, use their idempotency or conditional-write facilities where available. If the result is uncertain, reconcile the actual state before retrying. Retain per-item outcomes for partial bulk failures and define whether continuation needs new approval.

### Record and recover

Record the verified proposal, decision, policy version, execution identity, actual outcome and correlation identifiers. Minimize sensitive log payloads and apply retention controls.

Define compensation or correction procedures for partial failure. Compensation may itself require authorization. Restrict subsequent agent behavior to the approved scope.

## Control placement

| Component | Responsibility |
| --- | --- |
| MCP gateway | Enterprise identity, tool access, approved routing, limits and disablement |
| Approval workflow | Reviewer eligibility, separation of duties, expiry, escalation and durable decisions |
| Adapter or action service | Preview, approval binding, verification and execution coordination |
| Domain API | Object permissions, business preconditions, concurrency and duplicate protection |
| Agent runtime | User experience, pause/resume and outcome presentation |

A gateway can validate approval evidence if its extension points support the required checks. An adapter or action service can supply that function when necessary. The domain service still enforces its own entitlements.

For vendor-hosted MCP, qualify native approvals against the same contract, including object-level access, independent reviewers, revalidation and audit. When the vendor offers only generic tool-call consent, expose a proposal through an enterprise action service and execute via a supported vendor API or vendor workflow. Constrain direct vendor credentials and connector tools so alternate paths cannot perform the controlled write. If these controls are unavailable, scope the integration to permitted reads or hand the transaction to the existing business process.

For a direct enterprise MCP route, the MCP server or domain API enforces the same contract as the gateway route. When a scheduled job or low-code platform proposes the change, its identity should have proposal permissions. Keep execution rights on the trusted workflow or action service.

## Illustrative action

An order-management assistant proposes changing an eligible order's delivery date.

The preview identifies the order and original date, proposed date, current version and any consequential notifications. The approved policy determines whether requester confirmation or supervisor authorization is required. At execution, the service checks the order remains eligible and its version matches the proposal. A conflicting update returns the proposal for review.

All identifiers, thresholds and business rules in implementation examples should be synthetic.

## Human approval patterns to qualify

| Scenario | Runtime design |
| --- | --- |
| IDE proposes a reversible update | Show the authoritative preview and collect requester intent in the host where supported. Enforce the action policy at execution. |
| Glean agent requests a material operational change | Submit the proposal and return its status reference. Send it through the business approval workflow and recheck scope, arguments and entitlements on resume. |
| Scheduled job detects a bulk change | Issue one proposal bound to the approved record snapshot and bounds. Require the designated reviewer or quorum. Track per-record outcomes and reconcile ambiguous vendor responses. |
| Vendor-hosted MCP supports a write and displays a confirmation | Check whether the vendor binds and enforces the concrete decision. Where independent approval is required, restrict the raw write and invoke the approved vendor workflow or mediated API route. |

Measure proposal-to-decision time, decision-to-execution time, stale or expired decisions, denied or bypass attempts, and uncertain or duplicate execution outcomes. Test explicit rejection, reviewer reassignment, requester offboarding while pending, no available interactive channel, duplicate callbacks, changed arguments, changed targets and write success followed by a response timeout.

## Streamlining oversight

- Maintain a small catalog of reusable approval patterns.
- Reuse existing business approval workflows and their evidence.
- Review material changes against the previously approved policy.
- Approve a bounded business transaction with explicit effects across internal calls.
- Track approval delay, correction rate, stale approvals, failures, prevented duplicates and unauthorized execution attempts.

Pilot a reversible update with a small scope and an existing business approver. Test changed arguments, expired or revoked approval, changed records, unauthorized reviewers, retries, partial failure and direct-call bypass.

The [action policy template](../templates/action-policy.md) captures the implementation contract. [Enterprise MCP authentication](authentication.md) covers caller and execution credentials. [Industry research](research-and-sources.md) distinguishes provider features from this proposed design.
