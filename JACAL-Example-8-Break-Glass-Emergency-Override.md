# Example 8 --- Break-Glass Emergency Override Policy

------------------------------------------------------------------------

# 1. Scope and Value

This example models an **emergency override ("break‑glass")
authorization pattern** frequently used in safety‑critical systems.

Certain environments --- especially healthcare, public safety, and
infrastructure operations --- must allow **exceptional access during
emergencies**, even when normal authorization policies would deny
access.

Examples include:

• emergency access to patient charts\
• emergency control of industrial systems\
• disaster response coordination systems\
• security incident response tools

In these cases the system must allow temporary authorization **only when
an emergency override condition is explicitly declared**.

The break‑glass model therefore represents a **controlled exception to
standard authorization rules**.

However, such overrides must be carefully governed. Typical safeguards
include:

• explicit emergency indicators\
• mandatory audit logging\
• operational review of all emergency accesses

This example therefore demonstrates two key ACAL concepts:

• **context‑based authorization** using environment attributes\
• **NoticeExpression obligations** used to trigger audit logging or
downstream actions

Within core JACAL, the policy logic is expressed using:

• a top‑level **Policy** element\
• a **CombinerInput** wrapper containing a Rule\
• a **Condition** built from **Apply**, **AttributeDesignator**, and
**Value** expressions

The ACAL schema requires the following fields for `PolicyType`:

• `PolicyId`\
• `Version`\
• `CombiningAlgId`

and requires the following fields for `RuleType`:

• `Id`\
• `Effect`

The `Target` element is optional and is not used in this example.

------------------------------------------------------------------------

# 2. Deployment Context

This policy is evaluated by a JACAL-compliant PDP. The application
system (PEP) constructs an authorization request containing subject
identity attributes, resource attributes, and environment attributes —
including the emergency-status flag — before each protected access
decision.

See [[JACAL-Architecture-and-Evaluation-Flow]] for the PEP/PDP/PIP interaction
model and [[JACAL-Attribute-Sourcing]] for guidance on populating request
attributes at runtime.

In a break-glass scenario, the **environment attribute indicating
emergency status** must be present. All referenced attributes use
`MustBePresent: true`. If the system cannot determine whether an
emergency condition exists, the rule returns Indeterminate, which under
`deny-unless-permit` results in Deny.
------------------------------------------------------------------------

# 3. Authorization Model

This example uses attributes from four categories: **Subject**,
**Action**, **Resource**, and **Environment**.

------------------------------------------------------------------------

## Subject

  ----------------------------------------------------------------------------------------------
  Attribute                                     Datatype             Description
  --------------------------------------------- -------------------- ---------------------------
  urn:example:jacal:emergency:subject:user-id   string               Identifier of the user
                                                                     invoking the action

  ----------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## Action

  -------------------------------------------------------------------------------------------------
  Attribute                                      Datatype            Expected Value
  ---------------------------------------------- ------------------- ------------------------------
  urn:oasis:names:tc:acal:1.0:action:action-id   string              emergency-access

  -------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## Resource

  --------------------------------------------------------------------------------------------
  Attribute                                   Datatype             Description
  ------------------------------------------- -------------------- ---------------------------
  urn:example:jacal:emergency:resource:type   string               Identifies the protected
                                                                   resource

  --------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## Environment

  Attribute                                             Datatype   Expected Value
  ----------------------------------------------------- ---------- ----------------
  urn:example:jacal:emergency:environment:break-glass   boolean    true

This attribute represents the explicit declaration of an emergency
override condition.

------------------------------------------------------------------------

# 4. What the Policy Is Intended to Do

The policy permits emergency access **only when all of the following
conditions are true**:

• the action is **emergency-access**\
• the environment break‑glass indicator is **true**

When this occurs, the system permits access but attaches an **audit
obligation** requiring the event to be recorded.

Because the policy uses the **deny‑unless‑permit** combining algorithm,
any request that does not satisfy the emergency condition results in
**Deny**.

------------------------------------------------------------------------

# 5. JACAL Policy

```json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:healthcare-break-glass-emergency-override",
    "Version": "1.0",
    "Description": "Permit emergency viewing of a patient record only for a clinician when emergency override is asserted and justification has been provided, and require audit logging of the break-glass access.",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitBreakGlassEmergencyView",
          "Description": "Permit emergency viewing of a patient record only when a clinician asserts emergency override and justification is present.",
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
                          "AttributeId": "urn:example:jacal:healthcare:resource:type",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "patient-record"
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
                          "AttributeId": "urn:example:jacal:healthcare:subject:role",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "clinician"
                      }
                    ]
                  }
                },
                {
                  "AttributeDesignator": {
                    "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:environment",
                    "AttributeId": "urn:example:jacal:healthcare:environment:emergency-override",
                    "DataType": "urn:oasis:names:tc:acal:1.0:data-type:boolean",
                    "MustBePresent": true
                  }
                },
                {
                  "AttributeDesignator": {
                    "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:environment",
                    "AttributeId": "urn:example:jacal:healthcare:environment:justification-provided",
                    "DataType": "urn:oasis:names:tc:acal:1.0:data-type:boolean",
                    "MustBePresent": true
                  }
                }
              ]
            }
          },
          "NoticeExpression": [
            {
              "Id": "urn:example:jacal:notice:obligation:audit-break-glass-access",
              "IsObligation": true,
              "AppliesTo": "Permit",
              "AttributeAssignmentExpression": [
                {
                  "AttributeId": "urn:example:jacal:healthcare:notice:event-type",
                  "Expression": {
                    "Value": "break-glass-emergency-view"
                  }
                },
                {
                  "AttributeId": "urn:example:jacal:healthcare:notice:clinician-id",
                  "Expression": {
                    "AttributeDesignator": {
                      "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
                      "AttributeId": "urn:example:jacal:healthcare:subject:clinician-id",
                      "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                      "MustBePresent": true
                    }
                  }
                },
                {
                  "AttributeId": "urn:example:jacal:healthcare:notice:record-id",
                  "Expression": {
                    "AttributeDesignator": {
                      "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                      "AttributeId": "urn:example:jacal:healthcare:resource:record-id",
                      "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                      "MustBePresent": true
                    }
                  }
                }
              ]
            }
          ]
        }
      }
    ]
  }
}
```

This policy remains entirely within **core JACAL** and uses:

• the root `Policy` wrapper\
• required `PolicyType` properties\
• a `CombinerInput` wrapper containing a Rule\
• a rule `Condition` expressed through `Apply`, `AttributeDesignator`,
and `Value` expressions\
• a `NoticeExpression` used to attach an audit obligation to the Permit
decision

------------------------------------------------------------------------

# 6. Decision Checks

## Permit Case --- Emergency Override

• subject user-id = clinician123\
• action id = emergency-access\
• resource type = patient-chart\
• environment break-glass = true

Result:

Permit.

The emergency override condition evaluates true and the permit rule
matches.

Under `deny‑unless‑permit`, the final decision is **Permit**, and the
associated audit obligation is returned.

------------------------------------------------------------------------

## Deny Case --- No Emergency Condition

• subject user-id = clinician123\
• action id = emergency-access\
• resource type = patient-chart\
• environment break-glass = false

Result:

Deny.

The emergency condition evaluates false, so the permit rule does not
match.

------------------------------------------------------------------------

## Deny Case --- Incorrect Action

• subject user-id = clinician123\
• action id = view-chart\
• resource type = patient-chart\
• environment break-glass = true

Result:

Deny.

The action comparison fails, preventing the rule from matching.

------------------------------------------------------------------------

## Deny Case --- Missing Environment Attribute

• environment break-glass attribute absent\
• other attributes present and otherwise matching

Result:

The rule evaluates **Indeterminate** because the environment attribute
is required with `MustBePresent: true`.

Under `deny‑unless‑permit`, the final decision becomes **Deny**.

This prevents emergency access when the system cannot determine whether
the override condition is active.

------------------------------------------------------------------------

# 7. Implementation Notes and Considerations

## Emergency Governance

Break‑glass authorization should be accompanied by operational controls
such as:

• mandatory audit logging\
• supervisory review\
• time‑limited access windows

The `NoticeExpression` attached to the permit decision allows the system
to trigger downstream audit recording.

------------------------------------------------------------------------

## Environment Attributes

This example demonstrates the use of **environment attributes** in
authorization decisions.

Environment attributes describe runtime conditions rather than
properties of the subject or resource.

Examples include:

• emergency indicators\
• system operational state\
• time of day\
• network security posture

------------------------------------------------------------------------

## Obligation Handling

The PDP may return obligations alongside the authorization decision.

The PEP is responsible for executing these obligations.

Typical implementations include:

• logging events to an audit system\
• notifying supervisory services\
• recording justification for emergency access

------------------------------------------------------------------------

------------------------------------------------------------------------

# 8. Summary

This example demonstrates how ACAL policies can safely support
**controlled emergency access**.

Key concepts illustrated include:

• context‑based authorization using environment attributes\
• controlled exceptions to normal authorization rules\
• attaching obligations to authorization decisions using
`NoticeExpression`\
• safe evaluation under `deny‑unless‑permit`

The break‑glass pattern is widely used in systems that must balance
**strict access control** with **operational safety during
emergencies**.
