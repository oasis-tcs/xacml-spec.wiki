# Example 10 --- External URL and Domain Anti-Spoof Validation Policy

------------------------------------------------------------------------

# 1. Scope and Value

This example models a modern security control increasingly relevant in
AI-enabled systems: **validating external endpoints before allowing
automated systems to connect to them**.

AI agents, integration services, and automation workflows frequently
call external URLs. However, malicious endpoints can exploit weaknesses
such as:

• visually deceptive domain names\
• mixed Unicode character sets\
• homograph attacks\
• domain normalization inconsistencies

These techniques can trick both humans and automated systems into
connecting to malicious services.

This example demonstrates how ACAL policies can enforce **external
endpoint validation requirements** by evaluating attributes that
represent the results of upstream security checks.

The authorization decision therefore depends not only on the identity of
the caller but also on **security properties of the endpoint itself**.

This example demonstrates several key ABAC patterns:

• resource security validation attributes\
• boolean policy conditions\
• external service approval enforcement

The policy controls whether a subject may perform the action **connect**
on a resource representing an external endpoint.

Within core JACAL, the authorization logic is expressed using:

• a top-level **Policy** element\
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

------------------------------------------------------------------------

# 2. Deployment Context

This policy is evaluated by a JACAL-compliant PDP. The AI runtime or
integration layer (PEP) constructs an authorization request containing
subject identity, vendor approval status, and endpoint validation
attributes before each external connection decision.

See [[JACAL-Architecture-and-Evaluation-Flow]] for the PEP/PDP/PIP interaction
model and [[JACAL-Attribute-Sourcing]] for guidance on populating request
attributes at runtime.
------------------------------------------------------------------------

# 3. Authorization Model

This example uses attributes from three categories: **Subject**,
**Action**, and **Resource**.

------------------------------------------------------------------------

## Subject

  ---------------------------------------------------------------------------------------------------
  Attribute                                          Datatype             Description
  -------------------------------------------------- -------------------- ---------------------------
  urn:example:jacal:external-endpoint:subject:role   string               Role of the calling system

  ---------------------------------------------------------------------------------------------------

Expected value in this example:

    ai-agent

------------------------------------------------------------------------

## Action

  Attribute                                      Datatype   Expected Value
  ---------------------------------------------- ---------- ----------------
  urn:oasis:names:tc:acal:1.0:action:action-id   string     connect

------------------------------------------------------------------------

## Resource

  -----------------------------------------------------------------------------------------------------------------------
  Attribute                                                              Datatype             Description
  ---------------------------------------------------------------------- -------------------- ---------------------------
  urn:example:jacal:external-endpoint:resource:type                      string               Identifies the resource as
                                                                                              an external endpoint

  urn:example:jacal:external-endpoint:resource:vendor-approval-status    string               Indicates whether the
                                                                                              service vendor is approved

  urn:example:jacal:external-endpoint:resource:character-set-profile     string               Character set
                                                                                              classification of the
                                                                                              domain

  urn:example:jacal:external-endpoint:resource:mixed-script-detected     boolean              Indicates whether mixed
                                                                                              scripts were detected

  urn:example:jacal:external-endpoint:resource:normalized-domain-match   boolean              Indicates whether
                                                                                              normalized domain
                                                                                              validation succeeded
  -----------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

# 4. What the Policy Is Intended to Do

The policy permits connection **only when all of the following
conditions are true**:

• the action is **connect**\
• the resource type is **external-endpoint**\
• the subject role is **ai-agent**\
• the resource vendor approval status is **approved**\
• the resource character-set profile is **ascii-only**\
• mixed-script detection is **false**\
• normalized-domain matching is **true**

These conditions collectively ensure that:

• the endpoint belongs to an approved vendor\
• the domain does not use deceptive Unicode characters\
• the domain passes canonicalization validation

Any request failing these conditions does not match the permit rule and
results in **Deny**.

Because the policy uses the **deny-unless-permit** combining algorithm,
only explicitly permitted requests succeed.

------------------------------------------------------------------------

# 5. JACAL Policy

```json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:external-endpoint-anti-spoof-validation",
    "Version": "1.0",
    "Description": "Permit connection to an external endpoint only when the subject is an AI agent, the vendor is approved, and the endpoint passes anti-spoof validation checks.",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitApprovedExternalEndpointWhenAntiSpoofChecksPass",
          "Description": "Permit connection only when the endpoint is approved and the anti-spoof validation attributes indicate a safe target.",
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
                        "Value": "connect"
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
                          "AttributeId": "urn:example:jacal:external-endpoint:resource:type",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "external-endpoint"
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
                          "AttributeId": "urn:example:jacal:external-endpoint:subject:role",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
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
                          "AttributeId": "urn:example:jacal:external-endpoint:resource:vendor-approval-status",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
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
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:external-endpoint:resource:character-set-profile",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "ascii-only"
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:boolean-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:external-endpoint:resource:mixed-script-detected",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:boolean",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": false
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:boolean-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:external-endpoint:resource:normalized-domain-match",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:boolean",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": true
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

It uses:

• the root `Policy` wrapper\
• required `PolicyType` properties\
• a `CombinerInput` wrapper containing the rule\
• authorization logic expressed through `Apply`, `AttributeDesignator`,
and `Value`

No profile extensions or short identifiers are required.

------------------------------------------------------------------------

# 6. Decision Checks

## Permit Case

• subject role = ai-agent\
• action id = connect\
• resource type = external-endpoint\
• resource vendor-approval-status = approved\
• resource character-set-profile = ascii-only\
• resource mixed-script-detected = false\
• resource normalized-domain-match = true

Result:

Permit.

All validation predicates evaluate true, allowing the connection.

------------------------------------------------------------------------

## Deny Case --- Mixed Script Attack

• subject role = ai-agent\
• action id = connect\
• resource type = external-endpoint\
• resource vendor-approval-status = approved\
• resource character-set-profile = ascii-only\
• resource mixed-script-detected = true\
• resource normalized-domain-match = true

Result:

Deny.

The mixed-script detection predicate fails, preventing the rule from
matching.

------------------------------------------------------------------------

## Deny Case --- Unicode Character Set

• subject role = ai-agent\
• action id = connect\
• resource type = external-endpoint\
• resource vendor-approval-status = approved\
• resource character-set-profile = unicode-mixed\
• resource mixed-script-detected = false\
• resource normalized-domain-match = true

Result:

Deny.

The character-set profile comparison fails.

------------------------------------------------------------------------

## Deny Case --- Missing Normalization Attribute

• resource normalized-domain-match attribute absent\
• other attributes present and otherwise matching

Result:

The rule evaluates **Indeterminate** because the normalization attribute
is required with `MustBePresent: true`.

Under `deny-unless-permit`, the final decision becomes **Deny**.

This behavior ensures that the system will not connect to endpoints
whose validation status cannot be determined.

------------------------------------------------------------------------

# 7. Implementation Notes and Considerations

## Separation of Validation and Authorization

The policy intentionally **does not implement the validation algorithms
itself**.

Instead, specialized services perform:

• domain normalization\
• script analysis\
• vendor approval verification

The policy simply evaluates the **results of those checks**.

This separation keeps the policy readable while allowing security
validation logic to evolve independently.

------------------------------------------------------------------------

## Anti-Spoof Domain Protection

Domain spoofing attacks frequently rely on:

• Unicode homograph attacks\
• mixed-script domain names\
• visually deceptive characters

Representing the results of these checks as resource attributes allows
the policy to enforce consistent validation requirements.

------------------------------------------------------------------------

## AI Agent Security

Automated systems can interact with external services far more quickly
than humans.

Policies like this allow organizations to place **strict guardrails
around automated integrations**, preventing connections to endpoints
that fail validation.

------------------------------------------------------------------------

------------------------------------------------------------------------

# 8. Summary

This example demonstrates how ACAL can protect automated systems from
**external endpoint spoofing attacks**.

Key concepts illustrated include:

• resource validation attributes\
• external vendor approval enforcement\
• Unicode spoof protection\
• safe evaluation under `deny-unless-permit`

By combining external validation services with attribute-based policy
evaluation, systems can safely govern AI and automation interactions
with external services.
