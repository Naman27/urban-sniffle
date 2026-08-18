# First implementation step: OCPP 1.6J context for the Bedrock agent

## Purpose

Add a version-locked OCPP 1.6J knowledge layer to the existing Bedrock agent so it can interpret OCPP logs accurately.
 
This is the first technical milestone. It does **not** add analytics, anomaly detection, scheduled jobs, or charger controls. It gives the existing agent a safe way to retrieve relevant protocol knowledge when it analyses a log or session.

---

## Expected outcome

After this change, an OCPP-log query such as:

> Why did connector 2 not start charging after authorization?

should allow the agent to:

1. inspect the log evidence already returned by the existing backend;
2. retrieve only the relevant OCPP 1.6J sequence and message schema;
3. explain the sequence using the correct protocol version;
4. identify any vendor-specific unknowns instead of guessing;
5. cite the exact reference document used in its response or structured output.

---

## Architecture for this first step

~~~mermaid
flowchart LR
    U["User / Operations UI"] --> A["Existing Bedrock Agent"]
    A --> L["Existing log lookup"]
    A --> T["OCPP 1.6J reference tool"]
    T --> R["Pinned local protocol reference"]
    L --> E["Scoped log evidence"]
    R --> E
    E --> O["Grounded explanation"]
    O --> U
~~~

### Important design decision

Do **not** put the complete protocol repository into every prompt.

The agent should call a small, read-only reference tool such as:

~~~text
get_ocpp_reference(
  version = "1.6J",
  action = "StatusNotification",
  state = "Faulted",
  query = "authorization accepted but no transaction began"
)
~~~

The tool returns a few relevant, source-labelled excerpts. This keeps token usage low, prevents version mixing, and makes the result auditable.

---

## OCPP reference content to use

Use the public <a href="https://github.com/alexeimoisseev/ocpp.md">OCPP.md repository</a> as the source reference.

For this milestone, copy or pin only these OCPP 1.6J areas:

~~~text
docs/OCPP-1.6J.md
docs/OCPP-1.6J-Schemas/
docs/OCPP-1.6J-Sequences/
docs/OCPP-1.6J-SmartCharging/     # include only if smart-charging logs are in scope
~~~

Explicitly exclude OCPP 2.0.1 and OCPP 2.1 content. The agent must not mix the meanings of fields, actions, or state transitions across protocol versions.

The reference repository publishes separate OCPP 1.6J schemas, sequences, and smart-charging material, which makes this version-scoped setup possible. [Repository structure](https://github.com/alexeimoisseev/ocpp.md/tree/main/docs)

---

## Implementation approach

### 1. Inspect the existing codebase before changing anything

The coding agent on the second computer should first identify:

~~~text
1. Backend language and framework
2. Where the Bedrock model or Bedrock Agent is invoked
3. How system prompts and context are constructed
4. How tool/function calls are implemented
5. How the current DynamoDB log lookup is exposed to the agent
6. Existing configuration, secret handling, test conventions, and deployment method
~~~

It should report the integration point before implementing. Do not introduce a new agent framework or refactor unrelated code if the existing agent already has a tool-calling pattern.

### 2. Add a pinned protocol-reference directory

Create a project-owned knowledge directory or git submodule. The exact location should match the codebase conventions; an example structure is:

~~~text
<project-root>/
  knowledge/
    ocpp-1.6j/
      README.md
      manifest.json
      overview/
      schemas/
      sequences/
      smart-charging/
  scripts/
    sync-ocpp-reference
~~~

Requirements:

- record the upstream repository URL and commit SHA in <code>manifest.json</code>;
- copy only the permitted OCPP 1.6J documentation;
- provide a repeatable sync process, but do not silently update the reference at runtime;
- preserve each source path so the agent can cite it;
- review the upstream licence before committing any copied content.

Example manifest:

~~~json
{
  "source_repository": "https://github.com/alexeimoisseev/ocpp.md",
  "source_commit": "<pinned-commit-sha>",
  "protocol_version": "1.6J",
  "included_paths": [
    "docs/OCPP-1.6J.md",
    "docs/OCPP-1.6J-Schemas",
    "docs/OCPP-1.6J-Sequences"
  ]
}
~~~

### 3. Build a deterministic reference lookup service

Start without a vector database. OCPP documentation is structured by action and sequence, so deterministic retrieval is more transparent for the first release.

Create an internal service/module that:

1. accepts <code>version</code>, <code>action</code>, <code>state</code>, <code>error_code</code>, and <code>query</code>;
2. rejects any version other than <code>1.6J</code>;
3. finds the matching overview, schema, and sequence document;
4. ranks direct action and state matches before generic text matches;
5. returns a limited number of excerpts with source IDs and file paths;
6. returns an explicit <code>no matching protocol reference</code> result when nothing matches.

Suggested contract:

~~~json
{
  "protocol_version": "1.6J",
  "references": [
    {
      "reference_id": "ocpp-1.6j-sequence-transaction",
      "source_path": "knowledge/ocpp-1.6j/sequences/transactions.md",
      "title": "Transaction sequence",
      "excerpt": "Relevant extracted protocol text",
      "match_reason": "StartTransaction sequence"
    }
  ],
  "warnings": [
    "Vendor error code interpretation requires vendor-specific documentation."
  ]
}
~~~

### 4. Expose the lookup as an agent tool

Use the existing Bedrock integration pattern:

~~~mermaid
flowchart TD
    Q["Agent receives a log-analysis query"] --> D{"Existing integration style?"}
    D -->|"Custom Bedrock model invocation"| F["Register local function tool"]
    D -->|"Managed Bedrock Agent"| L["Add read-only action group / Lambda"]
    F --> R["Reference lookup service"]
    L --> R
    R --> G["Grounded agent response"]
~~~

For a custom Bedrock model invocation, register the lookup as a tool/function in the existing tool loop.

For a managed Bedrock Agent, expose the lookup through a read-only action group. It must not have access to any action that changes a charger or operational system.

The tool description should make selection reliable:

~~~text
Use this tool whenever you need to interpret an OCPP message,
state transition, transaction sequence, standard error code, or expected
behaviour. This tool contains OCPP 1.6J only. Do not infer vendor-specific
causes from it.
~~~

### 5. Add protocol-grounding instructions

Add the following requirements to the existing agent system instruction:

~~~text
Protocol scope:
- The active charging protocol is OCPP 1.6J only.
- Do not use OCPP 2.0.1 or OCPP 2.1 semantics.

Grounding:
- Retrieve protocol context before explaining OCPP message behaviour.
- Separate observed log facts from protocol interpretation.
- Cite retrieved reference IDs in the result.
- If an error code or behaviour is vendor-dependent, state that it is unconfirmed
  until a vendor manual or an approved internal runbook is retrieved.

Safety:
- This agent is read-only.
- Never claim to have reset, unlocked, stopped, configured, or otherwise
  controlled a charger.
~~~

### 6. Store provenance in the response

Add optional fields to the existing response shape:

~~~json
{
  "protocol_version_used": "1.6J",
  "protocol_references": [
    {
      "reference_id": "ocpp-1.6j-schema-StatusNotification",
      "source_path": "knowledge/ocpp-1.6j/schemas/StatusNotification.md"
    }
  ],
  "vendor_specific_information_required": false
}
~~~

This is important for operator trust and future debugging.

---

## Required tests

The implementation is complete only after these tests pass:

| Test | Expected result |
|---|---|
| <code>StatusNotification</code> with <code>Faulted</code> | Agent retrieves an OCPP 1.6J state/schema reference and cites it. |
| <code>Authorize</code> accepted but no <code>StartTransaction</code> | Agent retrieves the relevant transaction sequence and identifies incomplete evidence. |
| <code>StartTransaction</code> followed by <code>MeterValues</code> and <code>StopTransaction</code> | Agent recognises a normal completed session. |
| Standard <code>CALLERROR</code> | Agent retrieves protocol error context and distinguishes it from vendor faults. |
| Unknown vendor error code | Agent does not invent a meaning; it requests vendor documentation or marks the cause as unconfirmed. |
| Request for OCPP 2.0.1 meaning | Tool rejects the request or returns a version-scope message. |
| No log evidence | Agent does not state a diagnosis as fact. |

### Test response requirements

Every successful diagnostic response should contain:

~~~text
1. Observed evidence: message, timestamp, and relevant fields
2. OCPP 1.6J interpretation: grounded in retrieved reference
3. Uncertainty: missing data or vendor-specific information
4. Safe next action: operator investigation, not autonomous control
5. Reference IDs: documents used by the agent
~~~

---

## Acceptance criteria for this milestone

- The existing Bedrock agent can retrieve version-scoped OCPP 1.6J context at runtime.
- No OCPP 2.0.1 or 2.1 content is available to this integration.
- No full protocol repository is appended to every model prompt.
- The reference lookup is deterministic, read-only, and source-labelled.
- Existing log-analysis behaviour continues to work.
- Unit tests cover standard sequence interpretation, error handling, and version boundaries.
- No charger-control capability is added.

---

## Paste this instruction into the coding session on the second computer

~~~text
You are working in an existing application that already uses Amazon Bedrock
and can retrieve microservice logs from DynamoDB. Implement the first
milestone for an OCPP diagnostic capability: provide the existing agent with
retrievable OCPP 1.6J context at runtime.

First inspect the repository and report:
1. the language/framework;
2. Bedrock invocation or Bedrock Agent integration point;
3. current agent tool/function pattern;
4. current log lookup path;
5. relevant tests and configuration conventions.

Do not refactor unrelated code or add a new agent framework if one already
exists.

Then implement a version-locked, read-only OCPP reference lookup:
- source from https://github.com/alexeimoisseev/ocpp.md;
- include OCPP 1.6J overview, schemas, and sequences only;
- exclude every OCPP 2.0.1 and OCPP 2.1 document;
- pin the upstream commit and retain source paths;
- do not add the entire reference to every prompt;
- expose a tool that accepts version, action, state, error code, and query;
- reject a protocol version other than 1.6J;
- return short relevant excerpts with source IDs and warnings;
- integrate the tool using the existing Bedrock tool-calling/action-group
  pattern;
- add system rules requiring OCPP 1.6J grounding, source citations, explicit
  uncertainty, and no vendor-specific guessing;
- keep all tools read-only and do not add charger-control actions;
- add unit/integration tests for Faulted status, incomplete transaction
  sequence, normal session, CALLERROR, unknown vendor error, and invalid
  protocol version.

At the end provide:
- files changed;
- setup/configuration changes;
- tests run and results;
- an example agent response showing protocol reference provenance;
- any unresolved assumptions that need product-owner input.
~~~

---

## What comes next

After this milestone is verified against a small exported log set, the next step is to transform raw OCPP events into session, attempt, visit, uptime, and health metrics. The agent will then investigate a smaller and higher-quality set of detected incidents instead of interpreting raw logs one by one.
