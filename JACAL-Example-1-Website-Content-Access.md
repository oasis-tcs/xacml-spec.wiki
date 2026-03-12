# Example 1 --- Public Content Access Policy

------------------------------------------------------------------------

# 1. Scope and Value

This example models a simple website or web application that contains
**public content** which should be accessible to legitimate users of the
system. The policy controls whether a subject may perform the action
**view** on a resource representing a piece of content.

Although the scenario appears simple, it illustrates an important
foundational ABAC pattern: **authorization based on subject
classification and resource classification** rather than simple role
checks alone.

In this model:

-   the **subject** represents a user account interacting with the
    application,
-   the **action** represents a request to view a piece of content,
-   the **resource** represents the content object itself,
-   the **resource metadata** describes the visibility classification of
    that content.

This is a strong introductory ABAC example because the decision logic
evaluates **attributes of both the subject and the resource**. Even in
simple systems, content may be marked as public, subscriber-only, or
private, and authorization must account for those classifications.

Within core JACAL, this authorization logic is expressed using:

-   a top‑level **Policy** element,
-   a **CombinerInput** wrapper containing a Rule,
-   a **Condition** built from **Apply**, **AttributeDesignator**, and
    **Value** expressions.

The ACAL core schema requires:

-   `PolicyId`
-   `Version`
-   `CombiningAlgId`

for `PolicyType`, and requires:

-   `Id`
-   `Effect`

for `RuleType`.

`Target` is optional and is not used in this example. All authorization
logic is expressed directly in the rule condition.

------------------------------------------------------------------------

# 2. Deployment Context

This policy is evaluated by a JACAL-compliant PDP. The web application
(PEP) constructs an authorization request containing subject, action,
and resource attributes before each content access decision.

See [[JACAL-Architecture-and-Evaluation-Flow]] for the PEP/PDP/PIP interaction
model and [[JACAL-Attribute-Sourcing]] for guidance on populating request
attributes at runtime.

All attributes referenced in this policy use `MustBePresent: true`. If
any required attribute is absent, the rule returns Indeterminate, which
under `deny-unless-permit` results in Deny — the correct secure behavior
when the system cannot determine the caller's classification.
------------------------------------------------------------------------

# 3. Authorization Model

The policy uses three attribute categories: **Subject**, **Action**, and
**Resource**.

------------------------------------------------------------------------

## Subject

  ---------------------------------------------------------------------------------------------------
  Attribute                                        Datatype            Expected Value
  ------------------------------------------------ ------------------- ------------------------------
  urn:example:jacal:website:subject:account-type   string              basic, premium, admin

  ---------------------------------------------------------------------------------------------------

This attribute represents the classification of the user account
attempting to view content.

------------------------------------------------------------------------

## Action

  Attribute                                      Datatype   Expected Value
  ---------------------------------------------- ---------- ----------------
  urn:oasis:names:tc:acal:1.0:action:action-id   string     view

This attribute represents the operation requested by the subject.

------------------------------------------------------------------------

## Resource

  Attribute                                       Datatype   Expected Value
  ----------------------------------------------- ---------- ----------------
  urn:example:jacal:website:resource:type         string     content
  urn:example:jacal:website:resource:visibility   string     public

These attributes represent metadata associated with the content object.

------------------------------------------------------------------------

# 4. What the Policy Is Intended to Do

The policy permits viewing content **only when all of the following are
true**:

• the action is **view**\
• the resource type is **content**\
• the resource visibility classification is **public**\
• the subject account type is one of the recognized account tiers

Any request that does not satisfy these conditions will not match the
permit rule.

Because the policy uses the **deny-unless-permit** combining algorithm,
the final result for such requests will be **Deny**.

The policy therefore guarantees that content marked as public can be
viewed by legitimate users, while any requests that fail the
classification checks are denied.

------------------------------------------------------------------------

# 5. JACAL Policy

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:website-content-access",
    "Version": "1.0",
    "Description": "Permit view access to website pages according to the page content tier and, where required, the subject account type.",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitPublicContentView",
          "Description": "Permit any request to view public content.",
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
                        "Value": "view"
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
                          "AttributeId": "urn:example:jacal:website:resource:content-tier",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "public"
                      }
                    ]
                  }
                }
              ]
            }
          }
        }
      },
      {
        "Rule": {
          "Id": "PermitRegisteredContentView",
          "Description": "Permit registered and premium users to view registered content.",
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
                        "Value": "view"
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
                          "AttributeId": "urn:example:jacal:website:resource:content-tier",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "registered"
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:or",
                    "Expression": [
                      {
                        "Apply": {
                          "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
                          "Expression": [
                            {
                              "AttributeDesignator": {
                                "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
                                "AttributeId": "urn:example:jacal:website:subject:account-type",
                                "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                                "MustBePresent": true
                              }
                            },
                            {
                              "Value": "registered"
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
                                "AttributeId": "urn:example:jacal:website:subject:account-type",
                                "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                                "MustBePresent": true
                              }
                            },
                            {
                              "Value": "premium"
                            }
                          ]
                        }
                      }
                    ]
                  }
                }
              ]
            }
          }
        }
      },
      {
        "Rule": {
          "Id": "PermitPremiumContentView",
          "Description": "Permit only premium users to view premium content.",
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
                        "Value": "view"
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
                          "AttributeId": "urn:example:jacal:website:resource:content-tier",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "premium"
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
                          "AttributeId": "urn:example:jacal:website:subject:account-type",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "premium"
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

This policy remains entirely within **core JACAL**. It uses:

-   a root `Policy` wrapper
-   required `PolicyType` properties
-   a `CombinerInput` containing a single Rule
-   a `Condition` expressed through `Apply`, `AttributeDesignator`, and
    `Value`

No short identifiers or profile‑specific extensions are used.

------------------------------------------------------------------------

# 6. Decision Checks

## Permit Case

• subject account-type = basic\
• action id = view\
• resource type = content\
• resource visibility = public

Result:

Permit.

All predicates evaluate true, so the permit rule matches. Under the
`deny-unless-permit` combining algorithm, one matching permit rule
yields **Permit**.

------------------------------------------------------------------------

## Deny Case --- Visibility Mismatch

• subject account-type = basic\
• action id = view\
• resource type = content\
• resource visibility = private

Result:

Deny.

The visibility comparison fails, so the permit rule does not match.
Under `deny-unless-permit`, the final decision is **Deny**.

------------------------------------------------------------------------

## Deny Case --- Incorrect Action

• subject account-type = basic\
• action id = edit\
• resource type = content\
• resource visibility = public

Result:

Deny.

The action comparison fails, preventing the rule from matching.

------------------------------------------------------------------------

## Deny Case --- Missing Attribute

• subject account-type attribute absent\
• other attributes present and otherwise matching

Result:

The rule evaluates **Indeterminate** because the subject attribute is
referenced with `MustBePresent: true`.

Under the `deny-unless-permit` combining algorithm, the final result
becomes **Deny**.

This behavior is intentional: authorization cannot succeed if the system
cannot determine the caller's account classification.

------------------------------------------------------------------------

# 7. Implementation Notes and Considerations

## Argument Order

ACAL functions are positional. For example:

    string-is-in(element, bag)

means:

> is the element contained in the bag?

When checking account classifications, policy authors must ensure that
the correct argument order is used.

------------------------------------------------------------------------

## Multi-Valued Attributes

User accounts may carry multiple classifications in real systems (for
example both `premium` and `admin`).

If the subject attribute returns a bag of values, `string-equal` may
produce **Indeterminate**. In such environments, `string-is-in` may be
more appropriate.

------------------------------------------------------------------------

## Attribute Modeling

This example demonstrates a **resource classification pattern**. Instead
of embedding visibility logic inside application code, the content
classification is represented as a **resource attribute** evaluated by
the authorization policy.

This approach allows consistent enforcement of visibility rules across
the system.

------------------------------------------------------------------------

## Schema Observations

This example deliberately avoids using a `Target` element. The ACAL
schema defines `Target` as optional, and many deployments prefer
expressing authorization logic directly in rule conditions for clarity.

------------------------------------------------------------------------

# 8. Summary

This example introduces several foundational ACAL authorization
concepts:

• attribute-based authorization decisions\
• subject/resource classification comparison\
• rule evaluation under `deny-unless-permit`\
• handling of missing attributes through `MustBePresent`

Although simple, this pattern forms the basis for many real-world
authorization systems where access depends on the classification of both
the **caller** and the **resource**.
