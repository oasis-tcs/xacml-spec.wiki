# Example 6 --- Finance Approval Workflow with Amount Limits

------------------------------------------------------------------------

# 1. Scope and Value

This example models an expense-approval workflow in which a manager may
approve an expense request only when:

• the request belongs to the manager's department\
• the requested amount does not exceed the manager's approval limit

The policy controls whether a subject may perform the action **approve**
on a resource representing an **expense request**.

This is a strong ABAC example because the authorization decision depends
on **multiple real business attributes**, including:

• an organizational relationship between the subject and the resource\
• a numeric comparison between two attributes

The policy therefore demonstrates two key authorization patterns:

• **attribute equality comparison** (department matching)\
• **numeric comparison** (approval limit vs requested amount)

These patterns appear frequently in enterprise authorization systems
including:

• financial approval workflows\
• procurement systems\
• contract approval processes\
• budget authorization controls

Within core JACAL, this authorization logic is expressed using:

• a top-level **Policy** element\
• a **CombinerInput** wrapper containing a Rule\
• a **Condition** built from **Apply**, **AttributeDesignator**, and
**Value** expressions

The ACAL schema requires the following properties for `PolicyType`:

• `PolicyId`\
• `Version`\
• `CombiningAlgId`

and requires the following properties for `RuleType`:

• `Id`\
• `Effect`

The `Target` element is optional and is not used in this example. All
authorization logic is expressed directly within the rule condition.

------------------------------------------------------------------------

# 2. Deployment Context

This policy is evaluated by a JACAL-compliant PDP. The business
application (PEP) constructs an authorization request containing the
manager's role, department, and approval limit alongside the expense
request's department and amount before each approval decision.

See [[JACAL-Architecture-and-Evaluation-Flow]] for the PEP/PDP/PIP interaction
model and [[JACAL-Attribute-Sourcing]] for guidance on populating request
attributes at runtime.

This example requires a **fully identified business actor** and a
**fully described expense request**. All referenced attributes use
`MustBePresent: true`.
------------------------------------------------------------------------

# 3. Authorization Model

This example uses attributes from three categories: **Subject**,
**Action**, and **Resource**.

------------------------------------------------------------------------

## Subject

  -----------------------------------------------------------------------------------------------------
  Attribute                                          Datatype            Expected Value
  -------------------------------------------------- ------------------- ------------------------------
  urn:example:jacal:finance:subject:role             string              manager

  urn:example:jacal:finance:subject:department       string              sales, engineering, finance

  urn:example:jacal:finance:subject:approval-limit   integer             maximum expense amount the
                                                                         manager may approve
  -----------------------------------------------------------------------------------------------------

These attributes describe the **authorization authority of the
manager**.

------------------------------------------------------------------------

## Action

  Attribute                                      Datatype   Expected Value
  ---------------------------------------------- ---------- ----------------
  urn:oasis:names:tc:acal:1.0:action:action-id   string     approve

This attribute represents approval of an expense request.

------------------------------------------------------------------------

## Resource

  ------------------------------------------------------------------------------------------------
  Attribute                                       Datatype             Description
  ----------------------------------------------- -------------------- ---------------------------
  urn:example:jacal:finance:resource:type         string               Identifies the resource as
                                                                       an expense request

  urn:example:jacal:finance:resource:department   string               Department responsible for
                                                                       the expense

  urn:example:jacal:finance:resource:amount       integer              Monetary amount of the
                                                                       expense
  ------------------------------------------------------------------------------------------------

These attributes describe the **expense request being evaluated**.

------------------------------------------------------------------------

# 4. What the Policy Is Intended to Do

The policy permits approval **only when all of the following conditions
are true**:

• the action is **approve**\
• the resource type is **expense-request**\
• the subject role is **manager**\
• the subject department equals the resource department\
• the subject approval limit is **greater than or equal to** the
resource amount

In other words:

    subject.department == resource.department
    subject.approval-limit ≥ resource.amount

Any request that fails these conditions will not match the permit rule.

Because the policy uses the **deny-unless-permit** combining algorithm,
any unmatched request results in **Deny**.

------------------------------------------------------------------------

# 5. JACAL Policy

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:finance-expense-approval",
    "Version": "1.0",
    "Description": "Permit approval of an expense request only when the subject is a manager in the same department and the request amount does not exceed the subject approval limit.",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitManagerExpenseApprovalWithinLimit",
          "Description": "Permit approval only for managers whose department matches the request department and whose approval limit is at least the request amount.",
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
                        "Value": "approve"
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
                          "AttributeId": "urn:example:jacal:finance:resource:type",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "expense-request"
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
                          "AttributeId": "urn:example:jacal:finance:subject:role",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "manager"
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
                          "AttributeId": "urn:example:jacal:finance:subject:department",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:finance:resource:department",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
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
                          "AttributeId": "urn:example:jacal:finance:subject:approval-limit",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:integer",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:finance:resource:amount",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:integer",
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

This policy remains entirely within **core JACAL**.

It uses:

• the schema-defined root `Policy` wrapper\
• required `PolicyType` properties\
• a `CombinerInput` wrapper containing a Rule\
• a rule `Condition` expressed through `Apply`, `AttributeDesignator`,
and `Value` expressions

No short identifiers or profile-specific extensions are used.

------------------------------------------------------------------------

# 6. Decision Checks

## Permit Case

• subject role = manager\
• subject department = sales\
• subject approval-limit = 5000\
• action id = approve\
• resource type = expense-request\
• resource department = sales\
• resource amount = 3200

Result:

Permit.

All predicates evaluate true, including department matching and numeric
comparison:

    5000 ≥ 3200

Under `deny-unless-permit`, the final result is **Permit**.

------------------------------------------------------------------------

## Deny Case --- Amount Exceeds Limit

• subject role = manager\
• subject department = sales\
• subject approval-limit = 5000\
• action id = approve\
• resource type = expense-request\
• resource department = sales\
• resource amount = 6200

Result:

Deny.

The numeric comparison fails because the expense exceeds the manager's
approval authority.

------------------------------------------------------------------------

## Deny Case --- Department Mismatch

• subject role = manager\
• subject department = sales\
• subject approval-limit = 5000\
• action id = approve\
• resource type = expense-request\
• resource department = engineering\
• resource amount = 3200

Result:

Deny.

The department equality comparison fails, so the rule does not match.

------------------------------------------------------------------------

## Deny Case --- Missing Approval Limit

• subject approval-limit attribute absent\
• other attributes present and otherwise matching

Result:

The rule evaluates **Indeterminate** because `approval-limit` is
required with `MustBePresent: true`.

Under `deny-unless-permit`, the final result becomes **Deny**.

This behavior is intentional because the system cannot determine the
manager's approval authority without that attribute.

------------------------------------------------------------------------

# 7. Implementation Notes and Considerations

## Numeric Comparison Semantics

The argument order for numeric comparison functions is important.

Example:

    integer-greater-than-or-equal(approval-limit, amount)

This evaluates as:

    approval-limit ≥ amount

Reversing the arguments would invert the authorization logic and could
accidentally allow approvals only when the request **exceeds** the
manager's limit.

------------------------------------------------------------------------

## Currency Representation

This example uses **integer** datatypes for monetary values.

This typically represents currency in **cents**, which avoids
floating-point precision errors.

If fractional currency values were required, the policy could instead
use:

• `double` datatype\
• `double-greater-than-or-equal` function

------------------------------------------------------------------------

## Organizational Matching

The department equality comparison ensures that managers can approve
expenses only within their own organizational unit.

This pattern is common in enterprise workflows where approval authority
is limited by organizational structure.

------------------------------------------------------------------------

## Attribute Cardinality

Attributes such as department and approval-limit are typically
**single-valued**.

Because of this, equality comparison using `string-equal` and numeric
comparison functions is appropriate.

Attributes such as roles or scopes may contain multiple values and
require bag-aware comparison functions.

------------------------------------------------------------------------

------------------------------------------------------------------------

# 8. Summary

This example demonstrates a powerful ABAC pattern combining:

• attribute equality comparison\
• numeric authorization thresholds\
• organizational constraints

Key concepts illustrated include:

• department matching between subject and resource\
• approval limits represented as numeric attributes\
• numeric comparison using `integer-greater-than-or-equal`\
• safe evaluation under `deny-unless-permit`

These patterns are widely used in enterprise systems where authorization
decisions depend on both **organizational relationships** and
**quantitative approval limits**.
