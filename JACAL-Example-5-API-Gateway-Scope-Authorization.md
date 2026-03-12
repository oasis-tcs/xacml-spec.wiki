# Example 5 --- API Gateway Scope Authorization Policy

------------------------------------------------------------------------

# 1. Scope and Value

This example models a very common pattern in modern API architectures:
**authorization based on OAuth-style scopes**.

API gateways frequently act as the first enforcement layer for service
access. When a client sends a request, the gateway evaluates attributes
contained in the caller's authentication token (for example an OAuth
access token or similar credential). These tokens commonly contain **a
set of scopes** that represent the permissions granted to the caller.

Typical examples include:

• read:profile\
• write:profile\
• read:orders\
• write:orders

Each API endpoint may require a specific scope in order to be accessed.

The authorization decision therefore becomes:

> does the subject possess the scope required by the endpoint being
> called?

This example is important because it introduces a key concept in ACAL
policy modeling:

**bag semantics**.

Unlike attributes such as identity identifiers or tenant identifiers,
which typically contain a single value, scope attributes almost always
contain **multiple values**. The authorization logic must therefore
evaluate whether a specific element is contained within a set of values.

Within core JACAL, this logic is expressed using:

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

This policy is evaluated by a JACAL-compliant PDP. The API gateway
(PEP) constructs an authorization request containing the subject's
granted scope set and the endpoint's required scope before each API
call.

See [[JACAL-Architecture-and-Evaluation-Flow]] for the PEP/PDP/PIP interaction
model and [[JACAL-Attribute-Sourcing]] for guidance on populating request
attributes at runtime.

All attributes referenced in this policy use `MustBePresent: true`. The
key modeling decision in this example is that:

• the subject attribute **granted-scope** contains the scopes present in
the token\
• the resource attribute **required-scope** identifies the permission
required for the endpoint
------------------------------------------------------------------------

# 3. Authorization Model

This example uses attributes from three categories: **Subject**,
**Action**, and **Resource**.

------------------------------------------------------------------------

## Subject

  ----------------------------------------------------------------------------------------------
  Attribute                                     Datatype             Description
  --------------------------------------------- -------------------- ---------------------------
  urn:example:jacal:api:subject:granted-scope   string (bag)         Scopes granted to the
                                                                     caller

  ----------------------------------------------------------------------------------------------

The `granted-scope` attribute is typically **multi-valued**,
representing all permissions included in the authentication token.

Example:

    ["read:profile", "write:orders"]

------------------------------------------------------------------------

## Action

  Attribute                                      Datatype   Expected Value
  ---------------------------------------------- ---------- ----------------
  urn:oasis:names:tc:acal:1.0:action:action-id   string     invoke-api

This attribute represents the invocation of an API endpoint.

------------------------------------------------------------------------

## Resource

  ------------------------------------------------------------------------------------------------
  Attribute                                       Datatype             Description
  ----------------------------------------------- -------------------- ---------------------------
  urn:example:jacal:api:resource:type             string               Identifies the resource as
                                                                       an API endpoint

  urn:example:jacal:api:resource:required-scope   string               Scope required to invoke
                                                                       the endpoint
  ------------------------------------------------------------------------------------------------

Example value:

    read:profile

------------------------------------------------------------------------

# 4. What the Policy Is Intended to Do

The policy permits the API request **only when all of the following
conditions are true**:

• the action is **invoke-api**\
• the resource type is **api-endpoint**\
• the required scope for the endpoint is **present within the subject's
granted scopes**

In other words:

    string-is-in(resource.required-scope, subject.granted-scope)

If the required scope is not present in the granted scope set, the rule
does not match and the request is denied.

Because the policy uses the **deny-unless-permit** combining algorithm,
any request that fails the permit rule results in **Deny**.

------------------------------------------------------------------------

# 5. JACAL Policy

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:api-gateway-scope-authorization",
    "Version": "1.0",
    "Description": "Permit invocation of an API endpoint only when the subject granted scope matches the scope required by the endpoint.",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitInvokeWhenScopeMatches",
          "Description": "Permit API invocation only when the granted scope equals the required scope for the endpoint.",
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
                        "Value": "invoke"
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
                          "AttributeId": "urn:example:jacal:api:resource:type",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "api-endpoint"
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
                          "AttributeId": "urn:example:jacal:api:subject:granted-scope",
                          "DataType": "urn:oasis:names:tc:acal:1.0:data-type:string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
                          "AttributeId": "urn:example:jacal:api:resource:required-scope",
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

No extensions or profiles are required.

------------------------------------------------------------------------

# 6. Decision Checks

## Permit Case

• subject granted-scope = \["read:profile", "write:orders"\]\
• action id = invoke-api\
• resource type = api-endpoint\
• resource required-scope = read:profile

Result:

Permit.

The required scope appears in the subject's granted-scope bag. The
`string-is-in` predicate evaluates true and the permit rule matches.

Under `deny-unless-permit`, the final result is **Permit**.

------------------------------------------------------------------------

## Deny Case --- Missing Required Scope

• subject granted-scope = \["write:orders"\]\
• action id = invoke-api\
• resource type = api-endpoint\
• resource required-scope = read:profile

Result:

Deny.

The required scope is not present in the granted scope bag. The rule
condition evaluates false and the permit rule does not match.

------------------------------------------------------------------------

## Deny Case --- Incorrect Resource Type

• subject granted-scope = \["read:profile"\]\
• action id = invoke-api\
• resource type = api-admin-endpoint\
• resource required-scope = read:profile

Result:

Deny.

The resource type comparison fails, preventing the rule from matching.

------------------------------------------------------------------------

## Deny Case --- Missing Scope Attribute

• subject granted-scope attribute absent\
• other attributes present and otherwise matching

Result:

The rule evaluates **Indeterminate** because the granted-scope attribute
is referenced with `MustBePresent: true`.

Under `deny-unless-permit`, the final decision becomes **Deny**.

This prevents API access when the system cannot determine the caller's
granted permissions.

------------------------------------------------------------------------

# 7. Implementation Notes and Considerations

## Bag Semantics

This example illustrates the use of **bag-aware comparison functions**.

The `string-is-in` function evaluates membership:

    string-is-in(element, bag)

Meaning:

> does the bag contain the specified element?

This is necessary because the subject attribute may contain multiple
scope values.

------------------------------------------------------------------------

## Argument Order

The argument order for `string-is-in` is important.

Correct usage:

    string-is-in(required-scope, granted-scopes)

This reads naturally as:

> is the endpoint's required scope included in the caller's granted
> scopes?

Reversing the arguments would invert the logic and produce incorrect
authorization results.

------------------------------------------------------------------------

## Scope Modeling

The policy separates the **scope granted to the subject** from the
**scope required by the resource**.

This modeling approach allows a single policy to authorize many
endpoints simply by changing the resource metadata.

------------------------------------------------------------------------

## Token Trust Model

The scopes provided to the PDP must originate from a **trusted
authentication token** issued by a verified identity provider.

The gateway must never rely on client-supplied parameters when
determining the granted scopes.

------------------------------------------------------------------------

------------------------------------------------------------------------

# 8. Summary

This example introduces one of the most important modeling concepts in
ACAL policy construction:

**bag membership evaluation**.

Key concepts demonstrated include:

• scope-based authorization\
• bag-aware comparison using `string-is-in`\
• separation of subject permissions and resource requirements\
• safe evaluation under `deny-unless-permit`

This pattern is widely used in modern API gateways and service
architectures to enforce permission-based access to endpoints.
