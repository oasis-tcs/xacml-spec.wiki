# ACAL Architecture and Evaluation Flow

## Developer and Implementation Guide

## Table of Contents

-   1.  Purpose of This Guide
-   2.  Relationship to Other ACAL Documentation
-   3.  Core ACAL System Components
-   4.  The Authorization Request Lifecycle
-   5.  Policy Evaluation Flow
-   6.  Attribute Resolution and Sources
-   7.  Policy Decision Outcomes
-   8.  NoticeExpression and Obligation Handling
-   9.  Deployment Architecture Patterns
-   10. Debugging and Observability
-   11. Performance and Scaling Considerations
-   12. Security Considerations
-   13. Example Evaluation Walkthrough
-   14. Implementation Checklist
-   15. Conclusion

------------------------------------------------------------------------

# 1. Purpose of This Guide

This document explains the **architecture and runtime evaluation flow of
ACAL authorization systems**.

It is intended for:

-   system architects
-   platform engineers
-   developers implementing PDP/PEP integrations
-   security engineers designing authorization infrastructure

The goal is to describe **how ACAL authorization works operationally**,
including the lifecycle of an authorization request and the interactions
between system components.

This document complements:

-   **ACAL / JACAL Policy Examples Guide**
-   **ACAL Policy Authoring Patterns and Pitfalls**

Together these documents form a practical developer guide for
implementing ACAL-based authorization systems.

------------------------------------------------------------------------

# 2. Relationship to Other ACAL Documentation

The ACAL documentation set is organized into three complementary guides.

| Document | Purpose |
|---|---|
| Policy Examples Guide | Demonstrates real-world authorization scenarios |
| Authoring Patterns Guide | Explains best practices for writing policies |
| Architecture Guide (this document) | Explains runtime system behavior |

The architecture guide focuses on **how authorization decisions are
produced and enforced at runtime**.

------------------------------------------------------------------------

# 3. Core ACAL System Components

An ACAL authorization system typically contains several core components.

| Component | Role |
|---|---|
| **PEP** (Policy Enforcement Point) | Intercepts requests and enforces decisions |
| **PDP** (Policy Decision Point) | Evaluates authorization policies |
| **PIP** (Policy Information Point) | Supplies attribute values — called by the PEP, by the PDP, or by both |
| **Policy Repository** | Stores ACAL/JACAL policies |
| **Attribute Sources** | Identity, resource, and context data providers |

These components work together to determine whether a request should be
permitted.

------------------------------------------------------------------------

# 4. The Authorization Request Lifecycle

The authorization lifecycle typically follows these steps:

1.  A subject attempts to perform an action on a resource.
2.  The **PEP intercepts the request**.
3.  The PEP constructs an **authorization request context**.
4.  The request is sent to the **PDP**.
5.  The PDP retrieves applicable policies.
6.  The PDP resolves required attributes via PIPs.
7.  The PDP evaluates the policy expressions.
8.  A decision is returned to the PEP.
9.  The PEP enforces the decision.

------------------------------------------------------------------------

# 5. Policy Evaluation Flow

The PDP evaluates policies according to the following sequence.

1.  **Policy Selection**
    -   Identify policies applicable to the request.
2.  **Target Evaluation**
    -   Determine whether the policy applies to the request context.
3.  **Rule Evaluation**
    -   Evaluate rule conditions.
4.  **Combining Algorithm Application**
    -   Combine rule outcomes.
5.  **Decision Generation**
    -   Produce final authorization result.

Common combining algorithms include:

-   permit-overrides
-   deny-overrides
-   deny-unless-permit

------------------------------------------------------------------------

# 6. Attribute Resolution and Sources

Policies depend on attribute values describing the request.

Attributes may originate from:

| Source | Example Attributes |
|---|---|
| Identity provider | user-id, role, tenant-id |
| Resource database | owner-id, classification |
| Runtime environment | IP address, time |
| External registries | vendor approval status |

Attribute retrieval may occur through **Policy Information Points (PIPs)**. Attributes may be supplied by the PEP in the authorization request, fetched by the PDP from a configured PIP at evaluation time, or both — the ACAL specification supports all of these patterns. If a required attribute is absent from the request and no PIP is configured to retrieve it, the `AttributeDesignator` returns Indeterminate, which under `deny-unless-permit` results in Deny.

For a detailed treatment of the PEP→PIP→PDP data flow and guidance on
designing attribute sourcing for your deployment, see
[[JACAL-Attribute-Sourcing]].

------------------------------------------------------------------------

# 7. Policy Decision Outcomes

ACAL policy evaluation produces one of several outcomes.

| Result | Meaning |
|---|---|
| Permit | Access is allowed |
| Deny | Access is forbidden |
| NotApplicable | Policy does not apply |
| Indeterminate | Evaluation failed |

In systems using **deny-unless-permit**, only explicit permits allow
access.

------------------------------------------------------------------------

# 8. NoticeExpression and Obligation Handling

ACAL supports attaching obligations to decisions using
**NoticeExpression**.

Examples include:

-   audit logging
-   alerting
-   workflow triggers

The PDP returns obligations alongside the decision.

The PEP is responsible for executing these obligations.

------------------------------------------------------------------------

# 9. Deployment Architecture Patterns

Several common deployment models exist.

### Embedded Authorization

The PDP is integrated directly into the application.

Advantages:
- low latency
- simple architecture

Disadvantages:
- difficult to share policies across systems

------------------------------------------------------------------------

### Centralized Authorization Service

Applications call a shared PDP service.

Advantages:
- centralized policy management
- consistent authorization behavior

Disadvantages:
- network latency

------------------------------------------------------------------------

### Sidecar Authorization

A local PDP runs alongside each service.

Advantages:
- reduced latency
- centralized policy distribution

Disadvantages:
- operational complexity

------------------------------------------------------------------------

### MCP Gateway as Policy Enforcement Point

In AI platform deployments, an internal MCP gateway can act as the
**Policy Enforcement Point (PEP)** for model-initiated tool use.

In this pattern, the gateway:

- exposes only approved MCP servers and tools to the model runtime
- gathers subject, resource, action, and environment attributes before
  execution
- calls a centralized PDP to authorize each tool invocation
- enforces the returned decision and any obligations

This pattern is especially useful when organizations need to separate:

- public or developer-facing MCP discovery
- internal approval of MCP servers and tools
- runtime authorization of actual tool execution

See [[JACAL-Example-9-AI-Agent-Tool-Invocation]] for a worked policy
example using this deployment model.

------------------------------------------------------------------------

# 10. Debugging and Observability

Effective authorization systems provide observability.

Important debugging capabilities include:

-   policy evaluation traces
-   attribute inspection
-   decision logs

These allow engineers to determine why a request was permitted or
denied.

------------------------------------------------------------------------

# 11. Performance and Scaling Considerations

Performance considerations include:

-   attribute retrieval latency
-   policy complexity
-   PDP processing overhead

Common optimization techniques:

-   attribute caching
-   policy indexing
-   evaluation short-circuiting

------------------------------------------------------------------------

# 12. Security Considerations

Authorization systems must be designed securely.

Key considerations include:

-   ensuring attribute integrity
-   protecting the policy repository
-   preventing unauthorized policy changes
-   validating inputs at the PEP

------------------------------------------------------------------------

# 13. Example Evaluation Walkthrough

This walkthrough traces two authorization requests through the Example 1
policy ([[JACAL-Example-1-Website-Content-Access]]) to illustrate how the
components described in this chapter interact at runtime.

## Scenario A: Permit — basic user views public content

**Step 1 — The PEP intercepts the request.**
A user with account-type "basic" requests to view a public content page.
The web application (PEP) intercepts the HTTP request before serving
the resource.

**Step 2 — The PEP constructs the JACAL request.**
The PEP queries its identity provider for the subject's account-type
attribute and its content metadata store for the resource's content-tier.
It assembles:

```json
{
  "Request": {
    "RequestEntity": [
      {
        "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
        "RequestAttribute": [
          {
            "AttributeId": "urn:example:jacal:website:subject:account-type",
            "Value": ["basic"],
            "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string"
          }
        ]
      },
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:action",
        "RequestAttribute": [
          {
            "AttributeId": "urn:oasis:names:tc:acal:1.0:action:action-id",
            "Value": ["view"],
            "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string"
          }
        ]
      },
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
        "RequestAttribute": [
          {
            "AttributeId": "urn:example:jacal:website:resource:content-tier",
            "Value": ["public"],
            "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string"
          }
        ]
      }
    ]
  }
}
```

**Step 3 — The PDP receives the request and retrieves the applicable policy.**

**Step 4 — The PDP evaluates the policy.**
The policy's `CombiningAlgId` is `deny-unless-permit`. The PDP evaluates
each Rule in the `CombinerInput` array:

Rule `PermitPublicContentView`:
- `string-equal(action-id, "view")` → `"view" == "view"` → **true**
- `string-equal(content-tier, "public")` → `"public" == "public"` → **true**
- `and(true, true)` → **true** → Condition satisfied
- Rule Effect = **Permit** → contributes Permit to the combining algorithm

Rule `PermitRegisteredContentView`: content-tier is "public", not "registered" → first predicate resolves false → Rule is NotApplicable.

Rule `PermitPremiumContentView`: content-tier is "public", not "premium" → first predicate resolves false → Rule is NotApplicable.

**Step 5 — Combining algorithm resolves the decision.**
`deny-unless-permit`: one Permit was contributed. Final decision = **Permit**.

**Step 6 — The PDP returns its response.**

```json
{
  "Response": {
    "Result": [{
      "Decision": "Permit",
      "Status": {
        "StatusCode": {
          "Value": "urn:oasis:names:tc:acal:1.0:status:ok"
        }
      }
    }]
  }
}
```

**Step 7 — The PEP enforces the decision.** The content is served.

------------------------------------------------------------------------

## Scenario B: Deny via Indeterminate — missing subject attribute

The user requests a registered-tier content page, but the PEP fails to
populate the subject `account-type` attribute (for example, the
identity provider call timed out).

The PDP evaluates:

Rule `PermitPublicContentView`: content-tier is "registered", not "public"
→ false → NotApplicable.

Rule `PermitRegisteredContentView`:
- `string-equal(action-id, "view")` → true
- `string-equal(content-tier, "registered")` → true
- `string-equal(account-type, "registered")` → `account-type` is absent;
  `MustBePresent: true` → AttributeDesignator returns **Indeterminate**
- `and(true, true, Indeterminate)` → **Indeterminate** → Rule returns
  Indeterminate

Rule `PermitPremiumContentView`: content-tier is "registered", not "premium"
→ false → NotApplicable.

`deny-unless-permit`: no Permits; one Indeterminate. Final decision =
**Deny**. Status code remains `ok` — the PDP evaluated successfully and
determined that access must be refused.

This is the correct secure behavior: when the PDP cannot determine the
subject's classification, it must not grant access.

------------------------------------------------------------------------

# 14. Implementation Checklist

When deploying ACAL authorization:

-   define attribute schema
-   deploy PDP service
-   configure PEP integrations
-   establish attribute sources
-   implement logging and monitoring
-   test authorization scenarios

------------------------------------------------------------------------

# 15. Conclusion

ACAL provides a flexible and powerful authorization framework capable of
supporting modern distributed systems.

Understanding the **architecture and evaluation flow** is essential for
building reliable authorization infrastructure.

Combined with clear policies and well-designed attributes, ACAL enables
consistent, scalable authorization decisions across complex
environments.
