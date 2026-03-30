# Short ID Expression

------------------------------------------------------------------------

# 1. Scope and Value

Full ACAL URIs are precise and unambiguous, but they impose a
significant verbosity tax on policy documents. A single condition
predicate may carry four or five URIs, each fifty to eighty characters
long. In a realistic policy with multiple rules and conditions, the
structural intent of the authorization logic can become difficult to
read at a glance.

ACAL addresses this through the **Short Identifier** mechanism,
described in Sections 6.2.2 and 6.2.3 of the ACAL Core specification.
A Short Identifier Set assigns a short human-readable alias to each
full URI. Wherever an `IdentifierType` value appears in a JACAL
document — `FunctionId`, `Category`, `AttributeId`, `DataType`,
`CombiningAlgId`, notice obligation identifiers, and so on — the alias
may be substituted for the full URI.

The ACAL specification (§7.1.2.3.8) defines three valid forms for an
`IdentifierType` value:

- **Full URI** — the complete identifier, e.g. `urn:oasis:names:tc:acal:1.0:function:string-equal`
- **Bare alias name** — the alias alone, e.g. `string-equal` (simplest form)
- **Embedded alias** — an alias enclosed in curly braces, optionally
  preceded or followed by URI characters, e.g. `{string-equal}` or
  `urn:example:{short-name}` (needed only when composing a partial-URI
  substitution)

The three cases are syntactically unambiguous: a value containing `{`
uses the embedded form; a value matching the alias name pattern (starts
with a letter, no colon) uses the bare form; otherwise it is a full URI.
For pure aliases — the common case — the bare name is the simplest and
most readable form.

The PDP is responsible for resolving all aliases back to their full
URIs before evaluation. From the perspective of the authorization
engine, a document expressed with short IDs is semantically identical
to the same document expressed with full URIs.

This chapter introduces the Short Identifier Set constructed for the
ten policies in this guide and then presents each policy restated in
short ID form. The comparison makes the structural logic of each policy
substantially easier to read.

------------------------------------------------------------------------

# 2. Anatomy of a Short Identifier Set

A Short Identifier Set document is a JSON object with the following
top-level properties.

`Id` is the URI that uniquely identifies this set. Other sets or
policies reference it by this value.

`ShortIdSetReference` is an optional array of set URIs whose aliases
are imported into this set. This supports modular composition: a
deployment-specific set can import the standard ACAL core set rather
than repeating its entries.

`ShortId` is an array of alias records. Each record contains `Name`,
the short alias string, and `Value`, the full URI it resolves to.

Short ID names must match the pattern `^[A-Za-z][0-9A-Za-z]*(-[0-9A-Za-z]+)*$`,
meaning they start with a letter, contain only letters and digits, and
use hyphens as the sole separator.

A policy document declares which identifier sets are in scope by
including a `ShortIdSetReference` array as a property of the `Policy`
object. All aliases from the referenced sets — and transitively from
any sets those sets import — are then available throughout the policy.

------------------------------------------------------------------------

# 3. The Guide Identifier Set

The following identifier set covers all application-defined URIs used
across the ten policies in this guide. It imports the standard ACAL
core identifier set, which covers the full ACAL function library,
attribute categories, data types, combining algorithms, and standard
attribute identifiers.

``` json
{
  "Id": "urn:example:jacal:guide:identifiers",
  "ShortIdSetReference": ["urn:oasis:names:tc:acal:1.0:core:identifiers"],
  "ShortId": [

    { "Name": "website-content-tier",  "Value": "urn:example:jacal:website:resource:content-tier" },
    { "Name": "website-account-type",  "Value": "urn:example:jacal:website:subject:account-type" },

    { "Name": "webapp-resource-type",  "Value": "urn:example:jacal:webapp:resource:type" },
    { "Name": "webapp-access-zone",    "Value": "urn:example:jacal:webapp:resource:access-zone" },
    { "Name": "webapp-owner-id",       "Value": "urn:example:jacal:webapp:resource:owner-id" },
    { "Name": "webapp-role",           "Value": "urn:example:jacal:webapp:subject:role" },
    { "Name": "webapp-account-status", "Value": "urn:example:jacal:webapp:subject:account-status" },
    { "Name": "webapp-user-id",        "Value": "urn:example:jacal:webapp:subject:user-id" },

    { "Name": "saas-resource-type",      "Value": "urn:example:jacal:saas:resource:type" },
    { "Name": "saas-subject-tenant-id",  "Value": "urn:example:jacal:saas:subject:tenant-id" },
    { "Name": "saas-resource-tenant-id", "Value": "urn:example:jacal:saas:resource:tenant-id" },

    { "Name": "api-resource-type",  "Value": "urn:example:jacal:api:resource:type" },
    { "Name": "api-granted-scope",  "Value": "urn:example:jacal:api:subject:granted-scope" },
    { "Name": "api-required-scope", "Value": "urn:example:jacal:api:resource:required-scope" },

    { "Name": "finance-resource-type",       "Value": "urn:example:jacal:finance:resource:type" },
    { "Name": "finance-role",                "Value": "urn:example:jacal:finance:subject:role" },
    { "Name": "finance-subject-department",  "Value": "urn:example:jacal:finance:subject:department" },
    { "Name": "finance-resource-department", "Value": "urn:example:jacal:finance:resource:department" },
    { "Name": "finance-approval-limit",      "Value": "urn:example:jacal:finance:subject:approval-limit" },
    { "Name": "finance-amount",              "Value": "urn:example:jacal:finance:resource:amount" },

    { "Name": "healthcare-resource-type",          "Value": "urn:example:jacal:healthcare:resource:type" },
    { "Name": "healthcare-role",                   "Value": "urn:example:jacal:healthcare:subject:role" },
    { "Name": "healthcare-clinician-id",           "Value": "urn:example:jacal:healthcare:subject:clinician-id" },
    { "Name": "healthcare-assigned-clinician-id",  "Value": "urn:example:jacal:healthcare:resource:assigned-clinician-id" },
    { "Name": "healthcare-record-id",              "Value": "urn:example:jacal:healthcare:resource:record-id" },
    { "Name": "healthcare-emergency-override",     "Value": "urn:example:jacal:healthcare:environment:emergency-override" },
    { "Name": "healthcare-justification-provided", "Value": "urn:example:jacal:healthcare:environment:justification-provided" },
    { "Name": "audit-break-glass",                 "Value": "urn:example:jacal:notice:obligation:audit-break-glass-access" },
    { "Name": "healthcare-notice-event-type",      "Value": "urn:example:jacal:healthcare:notice:event-type" },
    { "Name": "healthcare-notice-clinician-id",    "Value": "urn:example:jacal:healthcare:notice:clinician-id" },
    { "Name": "healthcare-notice-record-id",       "Value": "urn:example:jacal:healthcare:notice:record-id" },

    { "Name": "mcp-resource-type",             "Value": "urn:example:jacal:mcp:resource:type" },
    { "Name": "mcp-role",                      "Value": "urn:example:jacal:mcp:subject:role" },
    { "Name": "mcp-registry-approval-status",  "Value": "urn:example:jacal:mcp:resource:registry-approval-status" },
    { "Name": "mcp-subject-tenant-id",         "Value": "urn:example:jacal:mcp:subject:tenant-id" },
    { "Name": "mcp-resource-tenant-id",        "Value": "urn:example:jacal:mcp:resource:tenant-id" },
    { "Name": "mcp-conversation-mode",         "Value": "urn:example:jacal:mcp:environment:conversation-mode" },
    { "Name": "mcp-tool-risk-limit",           "Value": "urn:example:jacal:mcp:subject:tool-risk-limit" },
    { "Name": "mcp-tool-risk-level",           "Value": "urn:example:jacal:mcp:resource:tool-risk-level" },
    { "Name": "mcp-data-clearance-level",      "Value": "urn:example:jacal:mcp:subject:data-clearance-level" },
    { "Name": "mcp-data-classification-level", "Value": "urn:example:jacal:mcp:resource:data-classification-level" },

    { "Name": "ep-resource-type",           "Value": "urn:example:jacal:external-endpoint:resource:type" },
    { "Name": "ep-role",                    "Value": "urn:example:jacal:external-endpoint:subject:role" },
    { "Name": "ep-vendor-approval-status",  "Value": "urn:example:jacal:external-endpoint:resource:vendor-approval-status" },
    { "Name": "ep-character-set-profile",   "Value": "urn:example:jacal:external-endpoint:resource:character-set-profile" },
    { "Name": "ep-mixed-script-detected",   "Value": "urn:example:jacal:external-endpoint:resource:mixed-script-detected" },
    { "Name": "ep-normalized-domain-match", "Value": "urn:example:jacal:external-endpoint:resource:normalized-domain-match" }

  ]
}
```

The set is organized by application domain: `website-`, `webapp-`,
`saas-`, `api-`, `finance-`, `healthcare-`, `ai-`, and `ep-`. The
`ep-` prefix covers the external-endpoint domain used in Example 10.
Because the full URI segment `external-endpoint` is long and the
abbreviated `ep` is the least self-evident of the prefixes used here,
alternative choices such as `endpoint-` or `ext-` would be equally
valid; consistency with a project-wide naming convention should guide
the final selection.

The `audit-break-glass` alias covers the break-glass obligation URI,
which belongs to the notice namespace rather than a specific attribute
category. Its placement in the healthcare section reflects its
functional relationship to Example 8 rather than any namespace
hierarchy.

------------------------------------------------------------------------

# 4. Applying Short IDs in a Policy Document

To activate short identifier resolution in a policy, add a
`ShortIdSetReference` array to the `Policy` object. Each entry is the
URI of an identifier set whose aliases will be in scope throughout the
document.

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:example",
    "Version": "1.0",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    ...
  }
}
```

Because `urn:example:jacal:guide:identifiers` imports
`urn:oasis:names:tc:acal:1.0:core:identifiers`, both the
application-defined aliases and the full ACAL core library of aliases
are available in any policy that references the guide set.

Inside the policy, every `IdentifierType` field that has a
corresponding alias may be written as the bare alias name. This includes
`FunctionId`, `Category`, `AttributeId`, `DataType`, `CombiningAlgId`,
and notice obligation identifiers. String values such as rule `Id`,
`Description`, and literal `Value` expressions are not identifiers and
are never substituted.

The following sections show each of the ten guide policies restated
using short IDs. The shorthand form is semantically identical to the
full-URI form; the only change is the substitution of bare alias names
for their corresponding full URIs.

------------------------------------------------------------------------

# 5. Policies in Short ID Form

------------------------------------------------------------------------

## Example 1 --- Website Content Access

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:website-content-access",
    "Version": "1.0",
    "Description": "Permit view access to website pages according to the page content tier and, where required, the subject account type.",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitPublicContentView",
          "Description": "Permit any request to view public content.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "view" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "website-content-tier",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "public" }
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
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "view" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "website-content-tier",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "registered" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "or",
                    "Expression": [
                      {
                        "Apply": {
                          "FunctionId": "string-equal",
                          "Expression": [
                            {
                              "AttributeDesignator": {
                                "Category": "access-subject",
                                "AttributeId": "website-account-type",
                                "DataType": "string",
                                "MustBePresent": true
                              }
                            },
                            { "Value": "registered" }
                          ]
                        }
                      },
                      {
                        "Apply": {
                          "FunctionId": "string-equal",
                          "Expression": [
                            {
                              "AttributeDesignator": {
                                "Category": "access-subject",
                                "AttributeId": "website-account-type",
                                "DataType": "string",
                                "MustBePresent": true
                              }
                            },
                            { "Value": "premium" }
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
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "view" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "website-content-tier",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "premium" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "website-account-type",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "premium" }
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

------------------------------------------------------------------------

## Example 2 --- Webapp Admin Console Access

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:webapp-admin-console-access",
    "Version": "1.0",
    "Description": "Permit access to administrative web application endpoints only for active subjects with the admin role.",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitAdminConsoleAccess",
          "Description": "Permit access to admin-zone endpoints only for active administrators.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "access" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "webapp-resource-type",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "endpoint" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "webapp-access-zone",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "admin" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "webapp-account-status",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "active" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "webapp-role",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "admin" }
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

------------------------------------------------------------------------

## Example 3 --- Webapp Self-Service Profile Edit

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:webapp-self-service-profile-edit",
    "Version": "1.0",
    "Description": "Permit editing of a user-profile resource only when the authenticated subject is the owner of that profile.",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitSelfProfileEdit",
          "Description": "Permit profile editing only when the subject user identifier matches the resource owner identifier.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "edit" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "webapp-resource-type",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "user-profile" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "webapp-user-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "webapp-owner-id",
                          "DataType": "string",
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

------------------------------------------------------------------------

## Example 4 --- SaaS Tenant Isolation

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:saas-tenant-isolation",
    "Version": "1.0",
    "Description": "Permit access to a tenant-scoped resource only when the subject tenant identifier matches the resource tenant identifier.",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitSameTenantAccess",
          "Description": "Permit access only when the subject tenant identifier equals the resource tenant identifier.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "access" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "saas-resource-type",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "tenant-resource" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "saas-subject-tenant-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "saas-resource-tenant-id",
                          "DataType": "string",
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

------------------------------------------------------------------------

## Example 5 --- API Gateway Scope Authorization

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:api-gateway-scope-authorization",
    "Version": "1.0",
    "Description": "Permit invocation of an API endpoint only when the subject granted scope matches the scope required by the endpoint.",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitInvokeWhenScopeMatches",
          "Description": "Permit API invocation only when the granted scope equals the required scope for the endpoint.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "invoke" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "api-resource-type",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "api-endpoint" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "api-granted-scope",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "api-required-scope",
                          "DataType": "string",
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

------------------------------------------------------------------------

## Example 6 --- Finance Expense Approval

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:finance-expense-approval",
    "Version": "1.0",
    "Description": "Permit approval of an expense request only when the subject is a manager in the same department and the request amount does not exceed the subject approval limit.",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitManagerExpenseApprovalWithinLimit",
          "Description": "Permit approval only for managers whose department matches the request department and whose approval limit is at least the request amount.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "approve" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "finance-resource-type",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "expense-request" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "finance-role",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "manager" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "finance-subject-department",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "finance-resource-department",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "integer-greater-than-or-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "finance-approval-limit",
                          "DataType": "integer",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "finance-amount",
                          "DataType": "integer",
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

------------------------------------------------------------------------

## Example 7 --- Healthcare Chart Access

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:healthcare-chart-access-treatment-relationship",
    "Version": "1.0",
    "Description": "Permit viewing of a patient record only when the subject is a clinician and the subject clinician identifier matches the assigned clinician identifier on the record.",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitAssignedClinicianView",
          "Description": "Permit viewing of a patient record only for the clinician assigned to that record.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "view" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "healthcare-resource-type",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "patient-record" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "healthcare-role",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "clinician" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "healthcare-clinician-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "healthcare-assigned-clinician-id",
                          "DataType": "string",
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

------------------------------------------------------------------------

## Example 8 --- Healthcare Break-Glass Emergency Override

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:healthcare-break-glass-emergency-override",
    "Version": "1.0",
    "Description": "Permit emergency viewing of a patient record only for a clinician when emergency override is asserted and justification has been provided, and require audit logging of the break-glass access.",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitBreakGlassEmergencyView",
          "Description": "Permit emergency viewing of a patient record only when a clinician asserts emergency override and justification is present.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "view" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "healthcare-resource-type",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "patient-record" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "healthcare-role",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "clinician" }
                    ]
                  }
                },
                {
                  "AttributeDesignator": {
                    "Category": "environment",
                    "AttributeId": "healthcare-emergency-override",
                    "DataType": "boolean",
                    "MustBePresent": true
                  }
                },
                {
                  "AttributeDesignator": {
                    "Category": "environment",
                    "AttributeId": "healthcare-justification-provided",
                    "DataType": "boolean",
                    "MustBePresent": true
                  }
                }
              ]
            }
          },
          "NoticeExpression": [
            {
              "Id": "audit-break-glass",
              "IsObligation": true,
              "AppliesTo": "Permit",
              "AttributeAssignmentExpression": [
                {
                  "AttributeId": "healthcare-notice-event-type",
                  "Expression": {
                    "Value": "break-glass-emergency-view"
                  }
                },
                {
                  "AttributeId": "healthcare-notice-clinician-id",
                  "Expression": {
                    "AttributeDesignator": {
                      "Category": "access-subject",
                      "AttributeId": "healthcare-clinician-id",
                      "DataType": "string",
                      "MustBePresent": true
                    }
                  }
                },
                {
                  "AttributeId": "healthcare-notice-record-id",
                  "Expression": {
                    "AttributeDesignator": {
                      "Category": "resource",
                      "AttributeId": "healthcare-record-id",
                      "DataType": "string",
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

------------------------------------------------------------------------

## Example 9 --- AI Agent MCP Gateway Tool Invocation

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:mcp-gateway-approved-tool-invocation",
    "Version": "1.0",
    "Description": "Permit MCP tool invocation only when the request originates from an AI agent session, the target tool is approved in the internal MCP registry, the tenant matches, the conversation mode is user-mediated, and the session's authorized risk and data thresholds are sufficient.",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitApprovedMcpToolInvocationWithinTenantAndRiskLimits",
          "Description": "Permit tool invocation through the MCP gateway only when the tool is approved, scoped to the caller's tenant, executed in user-mediated mode, and within the session's risk and data thresholds.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "invoke-tool" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "mcp-resource-type",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "mcp-tool" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "mcp-role",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "ai-agent" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "mcp-registry-approval-status",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "approved" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "mcp-subject-tenant-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "mcp-resource-tenant-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "environment",
                          "AttributeId": "mcp-conversation-mode",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "user-mediated" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "integer-greater-than-or-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "mcp-tool-risk-limit",
                          "DataType": "integer",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "mcp-tool-risk-level",
                          "DataType": "integer",
                          "MustBePresent": true
                        }
                      }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "integer-greater-than-or-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "mcp-data-clearance-level",
                          "DataType": "integer",
                          "MustBePresent": true
                        }
                      },
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "mcp-data-classification-level",
                          "DataType": "integer",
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

------------------------------------------------------------------------

## Example 10 --- External Endpoint Anti-Spoof Validation

``` json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:policy:external-endpoint-anti-spoof-validation",
    "Version": "1.0",
    "Description": "Permit connection to an external endpoint only when the subject is an AI agent, the vendor is approved, and the endpoint passes anti-spoof validation checks.",
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "CombiningAlgId": "deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitApprovedExternalEndpointWhenAntiSpoofChecksPass",
          "Description": "Permit connection only when the endpoint is approved and the anti-spoof validation attributes indicate a safe target.",
          "Effect": "Permit",
          "Condition": {
            "Apply": {
              "FunctionId": "and",
              "Expression": [
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "action",
                          "AttributeId": "action-id",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "connect" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "ep-resource-type",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "external-endpoint" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "access-subject",
                          "AttributeId": "ep-role",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "ai-agent" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "ep-vendor-approval-status",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "approved" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "string-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "ep-character-set-profile",
                          "DataType": "string",
                          "MustBePresent": true
                        }
                      },
                      { "Value": "ascii-only" }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "boolean-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "ep-mixed-script-detected",
                          "DataType": "boolean",
                          "MustBePresent": true
                        }
                      },
                      { "Value": false }
                    ]
                  }
                },
                {
                  "Apply": {
                    "FunctionId": "boolean-equal",
                    "Expression": [
                      {
                        "AttributeDesignator": {
                          "Category": "resource",
                          "AttributeId": "ep-normalized-domain-match",
                          "DataType": "boolean",
                          "MustBePresent": true
                        }
                      },
                      { "Value": true }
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

------------------------------------------------------------------------

# 6. Implementation Notes

## Scope of Short ID Resolution

Short ID aliases are resolved by scope: only the identifier sets
referenced in a policy's `ShortIdSetReference` array, and any sets
transitively imported through `ShortIdSetReference` within those sets,
are in scope for that policy. An alias that is not defined in any
reachable set is an error.

In these examples, referencing `urn:example:jacal:guide:identifiers`
transitively brings in `urn:oasis:names:tc:acal:1.0:core:identifiers`,
so the full ACAL function and type library is available alongside the
application-defined aliases.

------------------------------------------------------------------------

## What Short IDs Do Not Cover

Short IDs replace `IdentifierType` values only. They do not apply to:

- rule `Id` fields, which use `LocalIdentifierType` (a non-URI local name)
- string `Value` literals in expressions, which are application data
- JSON property names (`FunctionId`, `Category`, `AttributeId`, etc.), which are fixed by the JACAL schema

The `PolicyId` values in these examples are retained as full URIs.
While `PolicyId` is an `IdentifierType` and could in principle use a
short alias, policy identifiers serve as stable external references
used in logs, audit trails, delegation chains, and cross-policy
references. Retaining full URIs for `PolicyId` is generally the more
durable choice.

------------------------------------------------------------------------

## Section 8.19: Short IDs in PDP Responses

ACAL Section 8.19 permits the PDP to use short IDs in authorization
responses. The PDP may choose which identifier sets to reference in a
response and is responsible for ensuring correct URI resolution in the
returned `Response` document. The `ShortIdSetReference` property
appears on the `Result` type in the JACAL schema for this purpose, and
attributes marked `IncludeInResult` may carry alias names
consistent with the identifier sets in scope for that response.

------------------------------------------------------------------------

## Choosing a Prefix Convention

The guide uses domain-prefixed naming throughout: `website-`,
`webapp-`, `saas-`, `api-`, `finance-`, `healthcare-`, `mcp-`, and
`ep-`. This convention keeps aliases unambiguous when multiple domains
define attributes with the same local name. For example, `role` appears
in the webapp, finance, healthcare, MCP, and external-endpoint
domains; the prefixes `webapp-role`, `finance-role`, `healthcare-role`,
`mcp-role`, and `ep-role` are distinct without requiring inspection of
the full URI.

The `ep-` prefix abbreviates `external-endpoint`. It is the least
self-evident prefix in the set. Deployment teams may prefer `endpoint-`
or `ext-` if those alternatives better match their naming conventions.
Whatever prefix is chosen should be applied consistently across all
identifiers in that domain.

------------------------------------------------------------------------

# 7. Summary

Short identifiers are an optional but practical ACAL mechanism that
reduces policy verbosity without changing evaluation semantics. A single
`ShortIdSetReference` declaration in the `Policy` object activates an
identifier set, and all defined aliases are then available anywhere an
`IdentifierType` value appears in that document.

The guide identifier set defined in this chapter covers all
application-specific attributes from the ten examples, and by importing
the standard ACAL core set it also covers the full library of functions,
combining algorithms, data types, and attribute categories.

The shorthand forms shown in Section 5 demonstrate that the structural
intent of each policy — the attribute categories consulted, the
functions applied, the comparison patterns used — is considerably easier
to read when the URI noise is removed. For production deployments, the
decision of whether to express policies in short ID form or full URI
form depends on tooling support, team preference, and whether the
deployment environment performs alias validation at policy load time or
at evaluation time.
