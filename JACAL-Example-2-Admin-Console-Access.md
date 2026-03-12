# Example 2 --- Administrative Console Access Policy

------------------------------------------------------------------------

# 1. Scope and Value

This example models a common web application requirement: **restricting
access to administrative functionality**.

Most production systems include administrative interfaces used to:

• manage users\
• configure system behavior\
• review operational logs\
• perform maintenance operations

Because these capabilities can affect the entire system, they must be
accessible **only to authorized administrative users**.

This example demonstrates a classic authorization pattern:

**role-based administrative access expressed using attribute-based
logic**.

Even though the logic resembles traditional RBAC, ACAL models the
decision using **attributes of the subject and resource**, making it
compatible with full ABAC evaluation and future extensibility.

The policy controls whether a subject may perform the action
**access-admin-page** on a resource representing an **administrative
console page**.

Within core JACAL, this logic is expressed using:

• a top-level **Policy** element\
• a **CombinerInput** wrapper containing a Rule\
• a **Condition** built from **Apply**, **AttributeDesignator**, and
**Value** expressions

The ACAL schema requires:

• `PolicyId`\
• `Version`\
• `CombiningAlgId`

for `PolicyType`, and requires:

• `Id`\
• `Effect`

for `RuleType`.

`Target` remains optional and is not used here. All authorization logic
is contained in the rule condition.

------------------------------------------------------------------------

# 2. Deployment Context

This policy is evaluated by a JACAL-compliant PDP. The web application
(PEP) constructs an authorization request containing subject role and
resource type attributes before each administrative page access.

See [[JACAL-Architecture-and-Evaluation-Flow]] for the PEP/PDP/PIP interaction
model and [[JACAL-Attribute-Sourcing]] for guidance on populating request
attributes at runtime.

All attributes referenced in this policy use `MustBePresent: true`.
Administrative access should never succeed if the caller's role cannot
be determined — an absent role attribute returns Indeterminate, which
under `deny-unless-permit` results in Deny.
------------------------------------------------------------------------

# 3. Authorization Model

This example uses three attribute categories: **Subject**, **Action**,
and **Resource**.

------------------------------------------------------------------------

## Subject

  Attribute                                Datatype   Expected Value
  ---------------------------------------- ---------- ----------------
  urn:example:jacal:website:subject:role   string     admin

The role attribute represents the user's authorization classification.

------------------------------------------------------------------------

## Action

  -------------------------------------------------------------------------------------------------
  Attribute                                      Datatype            Expected Value
  ---------------------------------------------- ------------------- ------------------------------
  urn:oasis:names:tc:acal:1.0:action:action-id   string              access-admin-page

  -------------------------------------------------------------------------------------------------

This attribute identifies the administrative operation requested.

------------------------------------------------------------------------

## Resource

  Attribute                                 Datatype   Expected Value
  ----------------------------------------- ---------- ----------------
  urn:example:jacal:website:resource:type   string     admin-page

This attribute identifies the resource as part of the administrative
interface.

------------------------------------------------------------------------

# 4. What the Policy Is Intended to Do

The policy permits administrative console access **only when all of the
following are true**:

• the action is **access-admin-page**\
• the resource type is **admin-page**\
• the subject role is **admin**

Any request that does not satisfy these conditions fails to match the
permit rule.

Because the policy uses the **deny-unless-permit** combining algorithm,
any unmatched request results in **Deny**.

This ensures that administrative functionality is never accessible
unless the user is explicitly identified as an administrator.

------------------------------------------------------------------------

# 5. JACAL Policy

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:webapp-admin-console-access",
    "Version": "1.0",
    "Description": "Permit access to administrative web application endpoints only for active subjects with the admin role.",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitAdminConsoleAccess",
          "Description": "Permit access to admin-zone endpoints only for active administrators.",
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
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "access"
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
                          "AttributeId": "urn:example:jacal:webapp:resource:type",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "endpoint"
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
                          "AttributeId": "urn:example:jacal:webapp:resource:access-zone",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "admin"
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
                          "AttributeId": "urn:example:jacal:webapp:subject:account-status",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "active"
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
                          "AttributeId": "urn:example:jacal:webapp:subject:role",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "admin"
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

This policy remains fully compliant with **core JACAL**.

It includes:

• the required `Policy` wrapper\
• required `PolicyType` properties\
• a `CombinerInput` containing the rule\
• rule logic expressed through `Apply`, `AttributeDesignator`, and
`Value` expressions

No short identifiers or profile extensions are used.

------------------------------------------------------------------------

# 6. Decision Checks

## Permit Case

• subject role = admin\
• action id = access-admin-page\
• resource type = admin-page

Result:

Permit.

All predicates evaluate true, so the permit rule matches. Under
`deny-unless-permit`, one matching permit rule yields **Permit**.

------------------------------------------------------------------------

## Deny Case --- Role Mismatch

• subject role = user\
• action id = access-admin-page\
• resource type = admin-page

Result:

Deny.

The role comparison fails, preventing the rule from matching.

------------------------------------------------------------------------

## Deny Case --- Incorrect Resource

• subject role = admin\
• action id = access-admin-page\
• resource type = user-profile-page

Result:

Deny.

The resource type comparison fails, preventing the rule from matching.

------------------------------------------------------------------------

## Deny Case --- Missing Role Attribute

• subject role attribute absent\
• other attributes present and otherwise matching

Result:

The rule evaluates **Indeterminate** because the role attribute is
referenced with `MustBePresent: true`.

Under `deny-unless-permit`, the final decision becomes **Deny**.

This behavior is intentional: administrative access cannot be granted if
the caller's role cannot be determined.

------------------------------------------------------------------------

# 7. Implementation Notes and Considerations

## RBAC within ABAC

Although this example resembles a traditional RBAC rule, it is
implemented using **attribute-based evaluation**. This means the policy
can later evolve to incorporate additional attributes such as:

• time-of-day restrictions\
• device trust level\
• location constraints

without changing the authorization architecture.

------------------------------------------------------------------------

## Multi-Valued Roles

In many systems, a user may possess multiple roles simultaneously, for
example:

    ["admin", "auditor"]

If the attribute returns multiple values, policy authors must ensure the
comparison function supports bag semantics.

In such environments, `string-is-in` may be safer than `string-equal`.

------------------------------------------------------------------------

## Attribute Governance

Administrative roles should typically be sourced from a **trusted
identity provider**.

The PEP should not rely on user-supplied attributes or request
parameters when determining administrative status.

------------------------------------------------------------------------

------------------------------------------------------------------------

# 8. Summary

This example demonstrates a fundamental authorization pattern:

**restricting administrative functionality to authorized roles**.

Key concepts illustrated include:

• attribute-based representation of role checks\
• rule evaluation under `deny-unless-permit`\
• explicit modeling of administrative resources\
• safe handling of missing attributes using `MustBePresent`

This pattern forms the basis for protecting high-privilege functionality
across many types of systems.
