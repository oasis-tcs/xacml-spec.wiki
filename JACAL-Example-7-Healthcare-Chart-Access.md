# Example 7 --- Healthcare Chart Access Policy

------------------------------------------------------------------------

# 1. Scope and Value

This example models a common authorization requirement in healthcare
systems: **restricting access to patient charts to the clinician
assigned to the patient**.

Healthcare information systems must carefully control access to
sensitive medical data. Typical systems include:

• electronic health record (EHR) platforms\
• clinical information systems\
• hospital patient-management systems\
• telemedicine platforms

A common rule is that a clinician may view or update a patient chart
**only if they are assigned to the patient's care team**.

This example demonstrates a key ABAC authorization pattern:

**relationship-based access control modeled through attribute
equality.**

Rather than relying solely on roles such as *doctor* or *nurse*, the
policy checks the **relationship between the subject and the resource**.

In this case:

> the clinician identifier associated with the subject must match the
> clinician assigned to the patient record.

This pattern appears frequently in sensitive data systems such as:

• healthcare records\
• legal case management systems\
• financial advisory platforms\
• research data governance systems

Within core JACAL, the authorization logic is expressed using:

• a top-level **Policy** element\
• a **CombinerInput** wrapper containing a Rule\
• a **Condition** built from **Apply**, **AttributeDesignator**, and
**Value** expressions

The ACAL core schema requires the following properties for `PolicyType`:

• `PolicyId`\
• `Version`\
• `CombiningAlgId`

and requires the following properties for `RuleType`:

• `Id`\
• `Effect`

The optional `Target` element is not used in this example. All
authorization logic is expressed directly in the rule condition.

------------------------------------------------------------------------

# 2. Deployment Context

This policy is evaluated by a JACAL-compliant PDP. The healthcare
application (PEP) constructs an authorization request containing
clinician identity attributes and patient record ownership attributes
before each chart access decision.

See [[JACAL-Architecture-and-Evaluation-Flow]] for the PEP/PDP/PIP interaction
model and [[JACAL-Attribute-Sourcing]] for guidance on populating request
attributes at runtime.

All attributes referenced in this policy use `MustBePresent: true`. If
the system cannot determine either the clinician's identity or the
patient record's ownership, the rule returns Indeterminate, which under
`deny-unless-permit` results in Deny.
------------------------------------------------------------------------

# 3. Authorization Model

This example uses attributes from three categories: **Subject**,
**Action**, and **Resource**.

------------------------------------------------------------------------

## Subject

  ----------------------------------------------------------------------------------------------------
  Attribute                                           Datatype             Description
  --------------------------------------------------- -------------------- ---------------------------
  urn:example:jacal:healthcare:subject:clinician-id   string               Unique identifier for the
                                                                           clinician making the
                                                                           request

  urn:example:jacal:healthcare:subject:role           string               Role of the healthcare
                                                                           provider (doctor, nurse,
                                                                           specialist)
  ----------------------------------------------------------------------------------------------------

These attributes describe the clinician requesting access.

------------------------------------------------------------------------

## Action

  Attribute                                      Datatype   Expected Value
  ---------------------------------------------- ---------- ----------------
  urn:oasis:names:tc:acal:1.0:action:action-id   string     view-chart

This attribute represents the request to view a patient's medical chart.

------------------------------------------------------------------------

## Resource

  --------------------------------------------------------------------------------------------------------------
  Attribute                                                     Datatype             Description
  ------------------------------------------------------------- -------------------- ---------------------------
  urn:example:jacal:healthcare:resource:type                    string               Identifies the resource as
                                                                                     a patient chart

  urn:example:jacal:healthcare:resource:assigned-clinician-id   string               Identifier of the clinician
                                                                                     assigned to the patient
  --------------------------------------------------------------------------------------------------------------

The `assigned-clinician-id` attribute represents the care-team
assignment for the patient.

------------------------------------------------------------------------

# 4. What the Policy Is Intended to Do

The policy permits chart access **only when all of the following
conditions are true**:

• the action is **view-chart**\
• the resource type is **patient-chart**\
• the **subject clinician identifier matches the resource assigned
clinician identifier**

In other words:

    subject.clinician-id == resource.assigned-clinician-id

If this equality condition fails, the rule does not match and the
request is denied.

Because the policy uses the **deny-unless-permit** combining algorithm,
any request that does not satisfy the permit rule results in **Deny**.

This ensures that clinicians cannot access charts for patients outside
their assigned care responsibility.

------------------------------------------------------------------------

# 5. JACAL Policy

```json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:healthcare-chart-access-treatment-relationship",
    "Version": "1.0",
    "Description": "Permit viewing of a patient record only when the subject is a clinician and the subject clinician identifier matches the assigned clinician identifier on the record.",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitAssignedClinicianView",
          "Description": "Permit viewing of a patient record only for the clinician assigned to that record.",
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
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
                          "AttributeId": "urn:example:jacal:healthcare:subject:clinician-id",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:healthcare:resource:assigned-clinician-id",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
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

• the root `Policy` wrapper\
• required `PolicyType` properties\
• a `CombinerInput` wrapper containing the rule\
• a rule `Condition` expressed through `Apply`, `AttributeDesignator`,
and `Value` expressions

No profiles or short identifiers are required.

------------------------------------------------------------------------

# 6. Decision Checks

## Permit Case

• subject clinician-id = clinician123\
• subject role = doctor\
• action id = view-chart\
• resource type = patient-chart\
• resource assigned-clinician-id = clinician123

Result:

Permit.

The clinician identifier matches the assigned clinician identifier, so
the rule condition evaluates true and the permit rule matches.

Under `deny-unless-permit`, the final result is **Permit**.

------------------------------------------------------------------------

## Deny Case --- Assignment Mismatch

• subject clinician-id = clinician123\
• action id = view-chart\
• resource type = patient-chart\
• resource assigned-clinician-id = clinician987

Result:

Deny.

The clinician identifiers do not match, preventing the rule from
matching.

------------------------------------------------------------------------

## Deny Case --- Incorrect Action

• subject clinician-id = clinician123\
• action id = update-system-config\
• resource type = patient-chart\
• resource assigned-clinician-id = clinician123

Result:

Deny.

The action comparison fails, preventing the rule from matching.

------------------------------------------------------------------------

## Deny Case --- Missing Assignment Attribute

• resource assigned-clinician-id attribute absent\
• other attributes present and otherwise matching

Result:

The rule evaluates **Indeterminate** because the resource assignment
attribute is required with `MustBePresent: true`.

Under `deny-unless-permit`, the final decision becomes **Deny**.

This prevents access when the system cannot determine who is responsible
for the patient's care.

------------------------------------------------------------------------

# 7. Implementation Notes and Considerations

## Relationship-Based Authorization

This example illustrates **relationship-based authorization**, where
access depends on the relationship between the subject and the resource
rather than only on roles.

This pattern is common in:

• healthcare systems\
• legal case management systems\
• research collaboration platforms

------------------------------------------------------------------------

## Attribute Equality Pattern

The authorization decision depends on an equality comparison between:

    subject.clinician-id
    resource.assigned-clinician-id

This type of comparison is one of the most powerful features of
attribute-based authorization.

------------------------------------------------------------------------

## Attribute Cardinality

Attributes such as clinician identifiers are typically **single-valued
attributes**.

Because of this, equality comparisons using `string-equal` are safe and
do not encounter bag-cardinality issues.

Attributes such as roles or permissions may contain multiple values and
require bag-aware comparison functions.

------------------------------------------------------------------------

## Identity Source Integrity

The clinician identity attribute must originate from a **trusted
authentication context**, such as:

• a verified identity provider assertion\
• a secure session identity record\
• a signed authentication token

Client-supplied identifiers should never be trusted when determining
authorization decisions.

------------------------------------------------------------------------

------------------------------------------------------------------------

# 8. Summary

This example demonstrates an important authorization pattern used in
sensitive data systems:

**relationship-based access control modeled through attribute
equality**.

Key concepts illustrated include:

• relationship-based authorization\
• attribute equality comparisons between subject and resource\
• safe evaluation under `deny-unless-permit`\
• protection against access when assignment attributes are missing

Understanding this pattern is essential when designing authorization
policies for systems that manage highly sensitive data such as
healthcare records.
