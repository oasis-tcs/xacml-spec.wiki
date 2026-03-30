# Example 9 --- AI Agent MCP Gateway Tool Invocation Policy

------------------------------------------------------------------------

# 1. Scope and Value

This example models a modern authorization scenario: **controlling how
AI agents invoke tools through an MCP gateway**.

As Model Context Protocol (MCP) servers proliferate, organizations need
more than simple per-server allowlists. They need a policy-driven way
to decide:

- which MCP tools are approved for use
- which tenant a tool belongs to
- whether the tool's risk and data exposure fit the current session
- whether the invocation is allowed in the current conversation mode

In this architecture, an internal **MCP gateway** acts as the **Policy
Enforcement Point (PEP)**. The gateway brokers tool execution, assembles
the authorization request, calls the PDP, and enforces the decision
before forwarding the invocation to the target MCP server.

This example demonstrates several important ABAC modeling patterns:

- **MCP gateway as PEP**
- **approved-tool registry enforcement**
- **tenant isolation using attribute-to-attribute comparison**
- **numeric risk and data-classification thresholds**
- **conversation-mode-aware authorization**

The policy controls whether an AI runtime may perform the action
**invoke-tool** on a resource representing an MCP-exposed tool.

Within core JACAL, the authorization logic is expressed using:

- a top-level **Policy** element
- a **CombinerInput** wrapper containing a Rule
- a **Condition** built from **Apply**, **AttributeDesignator**, and
  **Value** expressions

The ACAL schema requires:

- `PolicyId`
- `Version`
- `CombiningAlgId`

for `PolicyType`, and requires:

- `Id`
- `Effect`

for `RuleType`.

The optional `Target` element is not used in this example.

------------------------------------------------------------------------

# 2. Deployment Context

This policy is evaluated by a JACAL-compliant PDP. The MCP gateway
(PEP) constructs an authorization request before each tool execution
decision.

At runtime, the flow is:

1. A model session proposes an MCP tool call.
2. The MCP gateway identifies the target server and tool.
3. The gateway gathers subject, resource, action, and environment
   attributes.
4. The PDP evaluates the JACAL policy.
5. The gateway either executes the tool call or blocks it.

In many deployments, the gateway also performs **capability filtering**
before tool execution. That is, it may use the same attribute model to
decide which MCP servers and tools are shown to the model at all, then
perform a second authorization check at execution time.

See [[JACAL-Architecture-and-Evaluation-Flow]] for the PEP/PDP/PIP
interaction model and [[JACAL-Attribute-Sourcing]] for guidance on
populating request attributes at runtime.

All attributes referenced in this policy use `MustBePresent: true`. If
the gateway cannot establish a required attribute such as the tool's
risk level or the conversation mode, the rule returns Indeterminate,
which under `deny-unless-permit` results in Deny.

------------------------------------------------------------------------

# 3. Authorization Model

This example uses attributes from four categories: **Subject**,
**Action**, **Resource**, and **Environment**.

------------------------------------------------------------------------

## Subject

| Attribute | Datatype | Description |
|---|---|---|
| urn:example:jacal:mcp:subject:role | string | Role of the caller represented to the PDP |
| urn:example:jacal:mcp:subject:user-id | string | End-user identity associated with the session |
| urn:example:jacal:mcp:subject:session-id | string | Session identifier for the AI interaction |
| urn:example:jacal:mcp:subject:tenant-id | string | Tenant associated with the session |
| urn:example:jacal:mcp:subject:tool-risk-limit | integer | Maximum tool risk level authorized for the session |
| urn:example:jacal:mcp:subject:data-clearance-level | integer | Maximum data classification level authorized for the session |

Expected role in this example:

    ai-agent

------------------------------------------------------------------------

## Action

| Attribute | Datatype | Expected Value |
|---|---|---|
| urn:oasis:names:tc:acal:1.0:action:action-id | string | invoke-tool |

------------------------------------------------------------------------

## Resource

| Attribute | Datatype | Description |
|---|---|---|
| urn:example:jacal:mcp:resource:type | string | Identifies the resource as an MCP-exposed tool |
| urn:example:jacal:mcp:resource:server-id | string | Identifier for the target MCP server |
| urn:example:jacal:mcp:resource:tool-name | string | Name of the target MCP tool |
| urn:example:jacal:mcp:resource:tenant-id | string | Tenant that owns or governs the target tool |
| urn:example:jacal:mcp:resource:registry-approval-status | string | Approval state from the internal MCP registry |
| urn:example:jacal:mcp:resource:tool-risk-level | integer | Risk classification of the tool invocation |
| urn:example:jacal:mcp:resource:data-classification-level | integer | Highest data sensitivity exposed by the tool |

The resource attributes are typically sourced from an internal MCP
registry or service catalog rather than from the model itself.

------------------------------------------------------------------------

## Environment

| Attribute | Datatype | Description |
|---|---|---|
| urn:example:jacal:mcp:environment:conversation-mode | string | Execution mode of the current AI session |

Expected value in this example:

    user-mediated

This environment attribute lets the gateway distinguish between safer
interactive sessions and higher-risk autonomous sessions.

------------------------------------------------------------------------

# 4. What the Policy Is Intended to Do

The policy permits tool invocation **only when all of the following
conditions are true**:

- the action is **invoke-tool**
- the resource type is **mcp-tool**
- the subject role is **ai-agent**
- the target MCP tool is **approved** in the internal registry
- the subject tenant matches the resource tenant
- the conversation mode is **user-mediated**
- the subject's tool risk limit is greater than or equal to the
  resource tool risk level
- the subject's data clearance level is greater than or equal to the
  resource data classification level

In other words:

    subject.tenant-id = resource.tenant-id

and

    subject.tool-risk-limit >= resource.tool-risk-level

and

    subject.data-clearance-level >= resource.data-classification-level

Any request that fails these conditions does not match the permit rule
and is denied.

Because the policy uses the **deny-unless-permit** combining algorithm,
unmatched requests result in **Deny**.

------------------------------------------------------------------------

# 5. JACAL Policy

```json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:mcp-gateway-approved-tool-invocation",
    "Version": "1.0",
    "Description": "Permit MCP tool invocation only when the request originates from an AI agent session, the target tool is approved in the internal MCP registry, the tenant matches, the conversation mode is user-mediated, and the session's authorized risk and data thresholds are sufficient.",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitApprovedMcpToolInvocationWithinTenantAndRiskLimits",
          "Description": "Permit tool invocation through the MCP gateway only when the tool is approved, scoped to the caller's tenant, executed in user-mediated mode, and within the session's risk and data thresholds.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "urn:oasis:names:tc:acal:1.0:function:and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:action",
                          "AttributeId": "urn:oasis:names:tc:acal:1.0:action:action-id",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "invoke-tool"
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:mcp:resource:type",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "mcp-tool"
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
                          "AttributeId": "urn:example:jacal:mcp:subject:role",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "ai-agent"
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:mcp:resource:registry-approval-status",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "approved"
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
                          "AttributeId": "urn:example:jacal:mcp:subject:tenant-id",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:mcp:resource:tenant-id",
                          "MustBePresent": true
                        }
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:environment",
                          "AttributeId": "urn:example:jacal:mcp:environment:conversation-mode",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "user-mediated"
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:integer-greater-than-or-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
                          "AttributeId": "urn:example:jacal:mcp:subject:tool-risk-limit",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:mcp:resource:tool-risk-level",
                          "MustBePresent": true
                        }
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:integer-greater-than-or-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
                          "AttributeId": "urn:example:jacal:mcp:subject:data-clearance-level",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:mcp:resource:data-classification-level",
                          "MustBePresent": true
                        }
                      }
                    ]
                  }
                }
              ]
            }
          }
        }
      }
    ]
  }
}
```

The policy remains fully compliant with **core JACAL**.

It uses:

- the root `Policy` wrapper
- required `PolicyType` properties
- a `CombinerInput` wrapper containing the rule
- rule logic expressed using `Apply`, `AttributeDesignator`, and
  `Value` expressions

No profiles or short identifiers are required.

------------------------------------------------------------------------

# 6. Decision Checks

## Permit Case

- subject role = ai-agent
- subject user-id = u123
- subject session-id = sess-789
- subject tenant-id = acme
- subject tool-risk-limit = 4
- subject data-clearance-level = 3
- action id = invoke-tool
- resource type = mcp-tool
- resource server-id = mcp.crm.prod
- resource tool-name = createTicket
- resource tenant-id = acme
- resource registry-approval-status = approved
- resource tool-risk-level = 2
- resource data-classification-level = 2
- environment conversation-mode = user-mediated

Result:

Permit.

The tool is approved, the tenant matches, the session is
user-mediated, and both numeric threshold checks evaluate true:

    4 >= 2

and

    3 >= 2

Under `deny-unless-permit`, the final result is **Permit**.

------------------------------------------------------------------------

## Deny Case --- Tool Not Approved

- subject tenant-id = acme
- resource tenant-id = acme
- resource registry-approval-status = pending
- other attributes present and otherwise matching

Result:

Deny.

The internal registry approval comparison fails, so the permit rule does
not match.

------------------------------------------------------------------------

## Deny Case --- Cross-Tenant Tool Invocation

- subject tenant-id = acme
- resource tenant-id = globex
- other attributes present and otherwise matching

Result:

Deny.

The tenant comparison fails because the MCP tool belongs to a different
tenant boundary.

------------------------------------------------------------------------

## Deny Case --- Autonomous Session

- environment conversation-mode = agent-autonomous
- other attributes present and otherwise matching

Result:

Deny.

The conversation mode comparison fails. This policy permits execution
only in user-mediated sessions.

------------------------------------------------------------------------

## Deny Case --- Missing Tool Classification Attribute

- resource data-classification-level attribute absent
- other attributes present and otherwise matching

Result:

The rule evaluates **Indeterminate** because the classification
attribute is referenced with `MustBePresent: true`.

Under `deny-unless-permit`, the final decision becomes **Deny**.

------------------------------------------------------------------------

# 7. Implementation Notes and Considerations

## MCP Gateway as PEP

This example maps cleanly onto an enterprise MCP architecture:

- the **model runtime** proposes a tool call
- the **MCP gateway** acts as the PEP
- the **JACAL PDP** evaluates the request
- the **internal MCP registry** supplies authoritative tool metadata

This separation is useful because the model should not be trusted to
describe tool risk, tenant ownership, or approval status correctly.

------------------------------------------------------------------------

## Capability Filtering Versus Execution Authorization

In mature deployments, the same attribute model can drive two related
controls:

- **capability filtering**: which MCP servers and tools are injected
  into model context
- **execution authorization**: whether a proposed invocation is allowed
  right now

This example focuses on the execution decision, but the same attributes
can also support pre-execution filtering at the gateway.

------------------------------------------------------------------------

## Conversation Mode as an Environment Attribute

MCP systems often support multiple operating modes, such as:

- user-mediated sessions
- background automation
- agent-autonomous planning and execution

Representing the mode as an **environment** attribute lets policy
authors express different safety postures without changing application
code.

------------------------------------------------------------------------

## Internal Registry Integration

The `registry-approval-status`, `tool-risk-level`, and
`data-classification-level` attributes should come from a trusted
internal registry, service catalog, or governance database.

This lets organizations separate:

- public discovery of MCP servers
- internal approval of MCP servers
- runtime authorization of MCP tool execution

------------------------------------------------------------------------

## Natural Extension: Obligations

A production deployment may add obligations for outcomes such as:

- audit every permitted write-capable tool invocation
- require human approval for higher-risk tools
- mask selected fields before returning tool output

Those patterns build naturally on this example and on the obligation
mechanics described in [[JACAL-Requests-and-Responses]] and
[[JACAL-Example-8-Break-Glass-Emergency-Override]].

------------------------------------------------------------------------

# 8. Summary

This example demonstrates how ACAL can govern **AI agent access to MCP
tools** through a policy-aware gateway.

Key concepts illustrated include:

- MCP gateway as the policy enforcement point
- approved-tool enforcement through an internal registry
- tenant isolation using attribute-to-attribute comparison
- conversation-mode-aware authorization
- numeric risk and data-classification thresholds

This pattern is especially relevant as organizations move from
experimental tool use toward managed MCP platforms with centralized
governance.
