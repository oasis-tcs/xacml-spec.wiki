# Example 4 --- Multi‑Tenant SaaS Isolation Policy

------------------------------------------------------------------------

# 1. Scope and Value

This example models one of the most important authorization requirements
in modern SaaS systems: **tenant isolation**.

In multi‑tenant architectures, multiple organizations share the same
application infrastructure while maintaining strict logical separation
of their data. A user belonging to one tenant must **never be able to
access data belonging to another tenant**.

Typical systems where this applies include:

• SaaS business applications\
• CRM platforms\
• enterprise collaboration systems\
• multi‑tenant analytics systems

This example demonstrates a core ABAC authorization pattern:

**organizational boundary enforcement through attribute equality**.

Instead of relying solely on roles, the policy ensures that:

> the tenant associated with the subject matches the tenant associated
> with the resource.

This pattern is extremely common in distributed systems and forms the
basis for safe multi‑tenant architectures.

The policy controls whether a subject may perform the action
**access-tenant-resource** on a resource belonging to a tenant‑scoped
dataset.

Within core JACAL, the authorization logic is expressed using:

• a top‑level **Policy** element\
• a **CombinerInput** wrapper containing a Rule\
• a **Condition** constructed from **Apply**, **AttributeDesignator**,
and **Value** expressions

The ACAL schema requires:

• `PolicyId`\
• `Version`\
• `CombiningAlgId`

for `PolicyType`, and requires:

• `Id`\
• `Effect`

for `RuleType`.

The `Target` element remains optional and is not used in this example.
All decision logic is expressed directly in the rule condition.

------------------------------------------------------------------------

# 2. Deployment Context

This policy is evaluated by a JACAL-compliant PDP. The multi-tenant
application service (PEP) constructs an authorization request containing
subject tenant identifier and resource tenant identifier before each
tenant-scoped resource access.

See [[JACAL-Architecture-and-Evaluation-Flow]] for the PEP/PDP/PIP interaction
model and [[JACAL-Attribute-Sourcing]] for guidance on populating request
attributes at runtime.

All attributes referenced in this policy use `MustBePresent: true`. If
the system cannot establish tenant identity for either the subject or
the resource, the rule returns Indeterminate, which under
`deny-unless-permit` results in Deny.
------------------------------------------------------------------------

# 3. Authorization Model

This example uses attributes from three categories: **Subject**,
**Action**, and **Resource**.

------------------------------------------------------------------------

## Subject

  -------------------------------------------------------------------------------------------
  Attribute                                  Datatype             Description
  ------------------------------------------ -------------------- ---------------------------
  urn:example:jacal:saas:subject:tenant-id   string               Identifier for the tenant
                                                                  to which the user belongs

  -------------------------------------------------------------------------------------------

This attribute identifies the tenant context of the authenticated user.

------------------------------------------------------------------------

## Action

  -------------------------------------------------------------------------------------------------
  Attribute                                      Datatype            Expected Value
  ---------------------------------------------- ------------------- ------------------------------
  urn:oasis:names:tc:acal:1.0:action:action-id   string              access-tenant-resource

  -------------------------------------------------------------------------------------------------

This attribute represents a request to access a tenant‑scoped resource.

------------------------------------------------------------------------

## Resource

  --------------------------------------------------------------------------------------------
  Attribute                                   Datatype             Description
  ------------------------------------------- -------------------- ---------------------------
  urn:example:jacal:saas:resource:type        string               Identifies the resource as
                                                                   tenant‑scoped

  urn:example:jacal:saas:resource:tenant-id   string               Identifier of the tenant
                                                                   that owns the resource
  --------------------------------------------------------------------------------------------

The `resource:tenant-id` attribute determines which tenant owns the
resource.

------------------------------------------------------------------------

# 4. What the Policy Is Intended to Do

The policy permits access **only when all of the following conditions
are true**:

• the action is **access-tenant-resource**\
• the resource type is **tenant-resource**\
• the **subject tenant identifier matches the resource tenant
identifier**

In other words:

    subject.tenant-id == resource.tenant-id

If this equality condition fails, the rule does not match and the
request is denied.

Because the policy uses the **deny‑unless‑permit** combining algorithm,
any request that fails the permit rule results in **Deny**.

This ensures that users cannot access resources belonging to another
tenant.

------------------------------------------------------------------------

# 5. JACAL Policy

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:saas-tenant-isolation",
    "Version": "1.0",
    "Description": "Permit access to a tenant-scoped resource only when the subject tenant identifier matches the resource tenant identifier.",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitSameTenantAccess",
          "Description": "Permit access only when the subject tenant identifier equals the resource tenant identifier.",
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
                          "AttributeId": "urn:example:jacal:saas:resource:type",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "tenant-resource"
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
                          "AttributeId": "urn:example:jacal:saas:subject:tenant-id",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:saas:resource:tenant-id",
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

The policy remains fully within **core JACAL** and uses:

• the root `Policy` wrapper\
• required `PolicyType` properties\
• a `CombinerInput` wrapper containing the rule\
• a rule `Condition` expressed through `Apply`, `AttributeDesignator`,
and `Value`

No profile‑specific extensions are required.

------------------------------------------------------------------------

# 6. Decision Checks

## Permit Case

• subject tenant-id = tenantA\
• action id = access-tenant-resource\
• resource type = tenant-resource\
• resource tenant-id = tenantA

Result:

Permit.

The subject tenant matches the resource tenant. The equality predicate
evaluates true and the permit rule matches.

Under `deny‑unless‑permit`, the final result is **Permit**.

------------------------------------------------------------------------

## Deny Case --- Cross‑Tenant Access

• subject tenant-id = tenantA\
• action id = access-tenant-resource\
• resource type = tenant-resource\
• resource tenant-id = tenantB

Result:

Deny.

The tenant identifiers do not match, so the rule condition fails. The
permit rule does not match.

Under `deny‑unless‑permit`, the final result is **Deny**.

------------------------------------------------------------------------

## Deny Case --- Incorrect Resource Type

• subject tenant-id = tenantA\
• action id = access-tenant-resource\
• resource type = global-config\
• resource tenant-id = tenantA

Result:

Deny.

The resource type comparison fails, preventing the rule from matching.

------------------------------------------------------------------------

## Deny Case --- Missing Tenant Identifier

• resource tenant-id attribute absent\
• other attributes present and otherwise matching

Result:

The rule evaluates **Indeterminate** because the resource tenant
identifier is referenced with `MustBePresent: true`.

Under `deny‑unless‑permit`, the final decision becomes **Deny**.

This behavior prevents access when the system cannot determine the
ownership of the resource.

------------------------------------------------------------------------

# 7. Implementation Notes and Considerations

## Organizational Boundary Enforcement

Tenant identifiers function as **organizational boundary attributes**.
The equality comparison enforces strict isolation between tenants
sharing the same infrastructure.

This pattern is widely used across SaaS systems to ensure data belonging
to one organization cannot be accessed by another.

------------------------------------------------------------------------

## Attribute‑to‑Attribute Equality

Like the previous example involving user identity matching, this policy
demonstrates **attribute equality across two categories**:

    subject.tenant-id
    resource.tenant-id

This type of comparison is one of the most powerful capabilities of
attribute‑based authorization.

------------------------------------------------------------------------

## Cardinality Considerations

Tenant identifiers are typically **single‑valued attributes**.

Because of this, equality comparison using `string-equal` is appropriate
and safe.

Attributes such as roles or permissions may be multi‑valued and require
bag‑aware comparison functions.

------------------------------------------------------------------------

## Tenant Identifier Governance

The tenant identifier used for the subject must originate from a
**trusted identity context**, typically:

• a verified authentication token\
• an identity provider assertion\
• a secure session record

The application must never rely on client‑supplied tenant identifiers.

------------------------------------------------------------------------

------------------------------------------------------------------------

# 8. Summary

This example demonstrates one of the most critical authorization
patterns in modern SaaS architectures:

**tenant isolation through attribute equality**.

Key concepts illustrated include:

• enforcing organizational boundaries using attributes\
• comparing subject and resource attributes\
• safe evaluation under `deny‑unless‑permit`\
• preventing cross‑tenant access when attributes are missing

Understanding this pattern is essential for designing secure
multi‑tenant systems where infrastructure is shared but data must remain
strictly isolated.
