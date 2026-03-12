# ACAL Policy Authoring Patterns and Pitfalls

## Table of Contents

-   1.  Purpose of This Guide
-   2.  Relationship to the Example Guide
-   3.  The ACAL Evaluation Model
-   4.  Attribute Modeling Patterns
-   5.  Bag vs Singleton Attributes
-   6.  Function Semantics and Argument Order
-   7.  Indeterminate: The Silent Policy Killer
-   8.  Policy Design Patterns
-   9.  Separation of Responsibility: PEP vs PDP
-   10. Modeling Organizational Boundaries
-   11. Numeric Authorization Models
-   12. Resource Attribute Governance
-   13. Obligations and NoticeExpression
-   14. Policy Composition and Reuse
-   15. Debugging ACAL Policies
-   16. Performance Considerations
-   17. Secure Defaults
-   18. Final Recommendations

------------------------------------------------------------------------

# 1. Purpose of This Guide

ACAL is expressive enough to model complex authorization requirements
across a wide range of systems. Because of this flexibility, multiple
policy constructions can produce equivalent results.

This guide focuses on:

-   policy authoring patterns
-   modeling strategies
-   common implementation pitfalls

It complements the ACAL / JACAL Policy Examples Guide by explaining why
policies are structured the way they are.

------------------------------------------------------------------------

# 2. Relationship to the Example Guide

The companion document demonstrates real-world authorization scenarios
implemented using JACAL policies.

This guide explains the design principles behind those examples and
highlights considerations policy authors should keep in mind when
implementing ACAL policies in production systems.

------------------------------------------------------------------------

# 3. The ACAL Evaluation Model

ACAL evaluates authorization requests using four attribute categories:

  Category      Description
  ------------- --------------------------------
  Subject       The requesting entity
  Action        The operation requested
  Resource      The object being accessed
  Environment   Contextual runtime information

Most deployments use `deny-unless-permit` to ensure that requests are
denied unless explicitly permitted. All ten examples in this guide use
this algorithm. For a full explanation of all standard combining
algorithms and guidance on choosing between them, see
[[JACAL-Combining-Algorithms]].

------------------------------------------------------------------------

# 4. Attribute Modeling Patterns

Attributes are the foundation of ABAC authorization.

They may represent:

-   identity properties
-   organizational relationships
-   security classifications
-   contextual signals
-   operational constraints

Well-designed attributes dramatically simplify policy logic.

------------------------------------------------------------------------

# 5. Bag vs Singleton Attributes

Attributes may return either a single value or a bag of values.
An `AttributeDesignator` always returns a bag — even if it contains
only one item. Singleton functions like `string-equal` are defined to
operate on two single values. When a bag with multiple values is passed
to a singleton function, the result is **Indeterminate**, which under
`deny-unless-permit` silently resolves to Deny.

**WRONG** — when `subject.role = ["admin", "auditor"]`:

```json
{
  "Apply": {
    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
    "Expression": [
      {"AttributeDesignator": {
        "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
        "AttributeId": "...subject:role",
        "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
        "MustBePresent": true
      }},
      {"Value": "admin"}
    ]
  }
}
```
`string-equal` receives a two-element bag and a string → **Indeterminate**
→ Deny. The user is denied even though they hold the "admin" role.

**RIGHT** — use `string-is-in(element, bag)`:

```json
{
  "Apply": {
    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-is-in",
    "Expression": [
      {"Value": "admin"},
      {"AttributeDesignator": {
        "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
        "AttributeId": "...subject:role",
        "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
        "MustBePresent": true
      }}
    ]
  }
}
```
`string-is-in` tests bag membership. Note the argument order: **element
first, bag second** — reversing them is a separate common mistake (see
[[JACAL-Common-Mistakes]]).

`string-is-in` returns true if "admin" is present anywhere in the bag,
regardless of how many other roles the attribute contains.

See [[JACAL-Example-5-API-Gateway-Scope-Authorization]] for a real-world
multi-valued attribute handled with bag semantics.

------------------------------------------------------------------------

# 6. Function Semantics and Argument Order

Function argument order matters.

integer-greater-than-or-equal(a,b)

means:

a ≥ b

Example:

integer-greater-than-or-equal(approval-limit, amount)

Meaning:

approval-limit ≥ amount

Reversing arguments would invert authorization logic.

------------------------------------------------------------------------

# 7. Indeterminate: The Silent Policy Killer

Expressions evaluate to Indeterminate when the PDP cannot determine a
valid result.

Common causes:

-   missing attributes
-   incorrect data types
-   misuse of bag vs singleton functions

In systems using deny-unless-permit, this usually resolves to Deny.

------------------------------------------------------------------------

# 8. Policy Design Patterns

Common ABAC patterns and the guide examples that demonstrate them:

**Identity Match** — subject attribute equals resource attribute.
```
subject.user-id = resource.owner-id
```
The subject may only access resources they own.
→ See [[JACAL-Example-3-Self-Service-Profile-Edit]]

**Organizational Boundary** — subject and resource share a common
organizational attribute (tenant, department, team).
```
subject.tenant-id = resource.tenant-id
```
Prevents cross-tenant data access in multi-tenant systems.
→ See [[JACAL-Example-4-SaaS-Tenant-Isolation]]

**Role/Classification Membership** — subject attribute matches an
allowed value set; resource attribute matches a classification.
```
string-is-in(subject.role, allowed-roles)
resource.classification = required-tier
```
→ See [[JACAL-Example-2-Admin-Console-Access]],
[[JACAL-Example-7-Healthcare-Chart-Access]]

**Numeric Authorization** — a numeric attribute on the subject meets
a threshold derived from the resource.
```
approval-limit ≥ expense-amount
```
→ See [[JACAL-Example-6-Finance-Expense-Approval]]

**Risk Threshold** — a numeric risk ceiling on the subject covers the
risk level attached to the resource.
```
agent-risk-limit ≥ service-risk-level
```
→ See [[JACAL-Example-9-AI-Agent-Tool-Invocation]],
[[JACAL-Example-10-External-Endpoint-Anti-Spoof]]

**Emergency Override with Obligation** — a boolean environment flag
unlocks access, with a mandatory audit obligation attached to the
Permit.
→ See [[JACAL-Example-8-Break-Glass-Emergency-Override]]

------------------------------------------------------------------------

# 9. Separation of Responsibility: PEP vs PDP

  Component           Responsibility
  ------------------- ------------------------------------------
  PEP                 Collect attributes and enforce decisions
  PDP                 Evaluate policies
  Attribute Sources   Provide attribute values

Policies enforce constraints but should not compute complex domain
logic.

------------------------------------------------------------------------

# 10. Modeling Organizational Boundaries

Tenant isolation example:

subject.tenant-id = resource.tenant-id

This prevents cross-tenant data access.

------------------------------------------------------------------------

# 11. Numeric Authorization Models

Numeric comparisons support authorization models such as:

-   approval limits
-   risk thresholds
-   data classification ceilings

Integers are often used for currency values to avoid floating-point
precision errors.

------------------------------------------------------------------------

# 12. Resource Attribute Governance

Policies often rely on attributes produced by external systems.

Examples:

-   vendor approval status
-   classification levels
-   validation results

Maintaining these attributes correctly is essential.

------------------------------------------------------------------------

# 13. Obligations and NoticeExpression

ACAL allows obligations to be attached to authorization decisions using
NoticeExpression.

Typical uses:

-   audit logging
-   alerts
-   workflow triggers

------------------------------------------------------------------------

# 14. Policy Composition and Reuse

Large systems benefit from reusable policy components.

ACAL supports reuse through:

-   nested policies
-   policy references
-   combining algorithms

------------------------------------------------------------------------

# 15. Debugging ACAL Policies

Debugging strategies include:

-   PDP evaluation tracing
-   attribute inspection
-   isolated request testing

------------------------------------------------------------------------

# 16. Performance Considerations

Performance depends on:

-   attribute retrieval latency
-   policy complexity
-   evaluation depth

Optimization techniques include caching attributes and simplifying
expressions.

------------------------------------------------------------------------

# 17. Secure Defaults

Recommended practices:

-   use deny-unless-permit
-   treat missing attributes as authorization failures
-   avoid implicit authorization assumptions

------------------------------------------------------------------------

# 18. Final Recommendations

Effective ACAL policy design requires:

1.  Careful attribute modeling
2.  Explicit authorization logic
3.  Awareness of bag vs singleton semantics
4.  Separation of domain logic from authorization logic
5.  Secure default evaluation strategies
