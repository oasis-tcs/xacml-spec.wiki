# JACAL Requests and Responses

------------------------------------------------------------------------

# 1. The Authorization Exchange

Every authorization decision begins with a request from the Policy
Enforcement Point (PEP) and ends with a response from the Policy
Decision Point (PDP). The PEP collects the facts it knows about the
current interaction — who is asking, what they want to do, and what
they want to do it to — and encodes those facts as attributes in a
JACAL Request document. The PDP evaluates applicable policies against
those attributes and returns a JACAL Response document containing a
decision, a status code, and any obligations or advice attached to the
decision.

This chapter describes the structure of both documents and illustrates
the full request-response cycle using the website content access policy
from Example 1. Three scenarios are shown — a permitted anonymous
request, a denied anonymous request, and a permitted authenticated
request — followed by a fourth scenario demonstrating the obligation
payload returned by the break-glass policy from Example 8.

------------------------------------------------------------------------

# 2. Anatomy of a JACAL Request

A JACAL Request is a JSON object with the discriminator key `"Request"`.
The value of that key is a `RequestType` object whose required property
is `RequestEntity`, an array of attribute collections organized by
category.

``` json
{
  "Request": {
    "RequestEntity": [ ... ]
  }
}
```

Each element of `RequestEntity` is a `RequestEntityType` object with
two key properties.

`Category` is an `IdentifierType` value naming the attribute category
this entity represents — for example, the access-subject category, the
action category, the resource category, or the environment category.
The full standard URIs for these categories, and their short ID
equivalents, are defined in the ACAL core identifier set.

`RequestAttribute` is an array of attribute objects, each supplying one
named attribute value for the category. Each attribute has an
`AttributeId` (an `IdentifierType` URI or alias), a `Value` array
containing one or more values for that attribute, and an optional
`DataType` that defaults to `string` when omitted. An optional
`IncludeInResult` flag (default `false`) instructs the PDP to echo the
attribute back in the response — useful for correlation in environments
where multiple requests are processed concurrently.

``` json
{
  "Request": {
    "RequestEntity": [
      {
        "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
        "RequestAttribute": [
          {
            "AttributeId": "urn:example:attribute:role",
            "Value": ["admin"]
          }
        ]
      },
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:action",
        "RequestAttribute": [
          {
            "AttributeId": "urn:oasis:names:tc:acal:1.0:action:action-id",
            "Value": ["edit"]
          }
        ]
      }
    ]
  }
}
```

A few structural points are worth noting. `Value` is always an **array**,
even for a single-valued attribute. An attribute with two elements in
its `Value` array presents a two-element bag to the PDP; functions like
`string-equal` operate on singleton bags but `string-is-in` operates on
bags of any size. Absent attributes — those not present in any
`RequestEntity` — return empty bags to the evaluation engine; if a
policy's `AttributeDesignator` has `MustBePresent: true` and the
attribute is absent, the expression returns `Indeterminate`.

The `Request` object also accepts an optional `ShortIdSetReference`
array at the top level, allowing the same `{alias}` notation used in
policies to appear in request documents.

------------------------------------------------------------------------

# 3. Anatomy of a JACAL Response

A JACAL Response is a JSON object with the discriminator key
`"Response"`. Its value is a `ResponseType` object whose required
property is `Result`, an array of result objects. In the simple case
— a single policy evaluated against a single request — the array
contains exactly one element.

``` json
{
  "Response": {
    "Result": [
      {
        "Decision": "Permit",
        "Status": {
          "StatusCode": {
            "Value": "urn:oasis:names:tc:acal:1.0:status:ok"
          }
        }
      }
    ]
  }
}
```

Each `ResultType` object has the following properties.

`Decision` is one of the four ACAL decision values: `"Permit"`,
`"Deny"`, `"NotApplicable"`, or `"Indeterminate"`.

`Status` carries a `StatusCode` with a URI indicating the evaluation
outcome. `urn:oasis:names:tc:acal:1.0:status:ok` is the normal success
code regardless of whether the decision is Permit or Deny; error
conditions use `missing-attribute`, `syntax-error`, or
`processing-error`. An optional `StatusMessage` string provides a
human-readable explanation, and `StatusDetail` carries machine-readable
detail such as a `MissingAttributeDetail` list when required attributes
were absent from the request.

`Notice` is an optional array of notice items returned by the PDP when
the decision triggers obligations or advice. Each notice item carries
the notice obligation's `Id`, a boolean `IsObligation` flag (true for
obligations, false for advice), and an `AttributeAssignment` array
holding the values the PEP needs to fulfill the obligation.

------------------------------------------------------------------------

# 4. Worked Example: Website Content Access

The three scenarios below use the policy from Example 1 (website
content access), which applies `deny-unless-permit` across three rules:

• **PermitPublicContentView** — Permit a `view` of any `public`-tier
  resource with no subject requirements.\
• **PermitRegisteredContentView** — Permit a `view` of a `registered`-
  tier resource when the subject `account-type` is `"registered"` or
  `"premium"`.\
• **PermitPremiumContentView** — Permit a `view` of a `premium`-tier
  resource when the subject `account-type` is `"premium"`.

------------------------------------------------------------------------

## Scenario A: Anonymous User Views a Public Page → Permit

An unauthenticated visitor requests to view a page whose content tier
is `"public"`. No subject attributes are available.

**Request**

``` json
{
  "Request": {
    "RequestEntity": [
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:action",
        "RequestAttribute": [
          {
            "AttributeId": "urn:oasis:names:tc:acal:1.0:action:action-id",
            "Value": ["view"]
          }
        ]
      },
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
        "RequestAttribute": [
          {
            "AttributeId": "urn:example:jacal:website:resource:content-tier",
            "Value": ["public"]
          }
        ]
      }
    ]
  }
}
```

**Evaluation trace**

The PDP evaluates the three rules in `CombinerInput` order under
`deny-unless-permit`.

PermitPublicContentView: `action-id = "view"` → true. `content-tier =
"public"` → true. Condition → true. Rule fires → **Permit**.

Because `deny-unless-permit` stops at the first Permit, the remaining
rules are not evaluated. The final decision is Permit.

**Response**

``` json
{
  "Response": {
    "Result": [
      {
        "Decision": "Permit",
        "Status": {
          "StatusCode": {
            "Value": "urn:oasis:names:tc:acal:1.0:status:ok"
          }
        }
      }
    ]
  }
}
```

------------------------------------------------------------------------

## Scenario B: Anonymous User Views a Registered Page → Deny

The same anonymous visitor now requests a page whose content tier is
`"registered"`. The subject entity is absent from the request because
the visitor is not authenticated.

**Request**

``` json
{
  "Request": {
    "RequestEntity": [
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:action",
        "RequestAttribute": [
          {
            "AttributeId": "urn:oasis:names:tc:acal:1.0:action:action-id",
            "Value": ["view"]
          }
        ]
      },
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
        "RequestAttribute": [
          {
            "AttributeId": "urn:example:jacal:website:resource:content-tier",
            "Value": ["registered"]
          }
        ]
      }
    ]
  }
}
```

**Evaluation trace**

PermitPublicContentView: `content-tier = "public"` → false (it is
`"registered"`). Rule does not fire → **NotApplicable**.

PermitRegisteredContentView: `action-id = "view"` → true. `content-tier
= "registered"` → true. The `AttributeDesignator` for `account-type`
has `MustBePresent: true` and the attribute is absent. The designator
returns **Indeterminate**. The enclosing `and` propagates Indeterminate.
Rule outcome → **Indeterminate**.

PermitPremiumContentView: `content-tier = "premium"` → false. Rule
does not fire → **NotApplicable**.

Under `deny-unless-permit`, no rule returned Permit. Final decision:
**Deny**.

**Response**

``` json
{
  "Response": {
    "Result": [
      {
        "Decision": "Deny",
        "Status": {
          "StatusCode": {
            "Value": "urn:oasis:names:tc:acal:1.0:status:ok"
          }
        }
      }
    ]
  }
}
```

Note that `StatusCode` is `"ok"` even for a Deny decision — status
reflects whether evaluation completed successfully, not whether access
was granted. Deny with status `"ok"` means the PDP successfully
determined the request is not authorized. A `"missing-attribute"` status
code would indicate the PDP could not complete evaluation because a
required attribute was absent and could not be retrieved from a PIP.

------------------------------------------------------------------------

## Scenario C: Premium User Views a Premium Page → Permit

An authenticated user with `account-type = "premium"` requests a page
whose content tier is `"premium"`.

**Request**

``` json
{
  "Request": {
    "RequestEntity": [
      {
        "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
        "RequestAttribute": [
          {
            "AttributeId": "urn:example:jacal:website:subject:account-type",
            "Value": ["premium"]
          }
        ]
      },
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:action",
        "RequestAttribute": [
          {
            "AttributeId": "urn:oasis:names:tc:acal:1.0:action:action-id",
            "Value": ["view"]
          }
        ]
      },
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
        "RequestAttribute": [
          {
            "AttributeId": "urn:example:jacal:website:resource:content-tier",
            "Value": ["premium"]
          }
        ]
      }
    ]
  }
}
```

**Evaluation trace**

PermitPublicContentView: `content-tier = "public"` → false.
→ **NotApplicable**.

PermitRegisteredContentView: `content-tier = "registered"` → false.
→ **NotApplicable**.

PermitPremiumContentView: `action-id = "view"` → true. `content-tier =
"premium"` → true. `account-type = "premium"` → true. Condition → true.
Rule fires → **Permit**.

**Response**

``` json
{
  "Response": {
    "Result": [
      {
        "Decision": "Permit",
        "Status": {
          "StatusCode": {
            "Value": "urn:oasis:names:tc:acal:1.0:status:ok"
          }
        }
      }
    ]
  }
}
```

------------------------------------------------------------------------

# 5. Obligations in Responses

When a policy includes a `NoticeExpression` with `IsObligation: true`,
and the rule that carries it fires with a matching effect, the PDP
includes the obligation in the `Notice` array of the response. The PEP
is responsible for fulfilling the obligation before considering the
decision enforced.

The example below uses the break-glass emergency override policy from
Example 8. A clinician with the `emergency-override` and
`justification-provided` environment flags asserted requests to view a
patient record. The policy's single rule fires and the audit obligation
is returned with the clinician's identifier and record identifier
already resolved.

**Request**

``` json
{
  "Request": {
    "RequestEntity": [
      {
        "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
        "RequestAttribute": [
          {
            "AttributeId": "urn:example:jacal:healthcare:subject:role",
            "Value": ["clinician"]
          },
          {
            "AttributeId": "urn:example:jacal:healthcare:subject:clinician-id",
            "Value": ["CLN-4821"]
          }
        ]
      },
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:action",
        "RequestAttribute": [
          {
            "AttributeId": "urn:oasis:names:tc:acal:1.0:action:action-id",
            "Value": ["view"]
          }
        ]
      },
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:resource",
        "RequestAttribute": [
          {
            "AttributeId": "urn:example:jacal:healthcare:resource:type",
            "Value": ["patient-record"]
          },
          {
            "AttributeId": "urn:example:jacal:healthcare:resource:record-id",
            "Value": ["REC-00192"]
          }
        ]
      },
      {
        "Category": "urn:oasis:names:tc:acal:1.0:attribute-category:environment",
        "RequestAttribute": [
          {
            "AttributeId": "urn:example:jacal:healthcare:environment:emergency-override",
            "DataType": "urn:oasis:names:tc:acal:1.0:data-type:boolean",
            "Value": [true]
          },
          {
            "AttributeId": "urn:example:jacal:healthcare:environment:justification-provided",
            "DataType": "urn:oasis:names:tc:acal:1.0:data-type:boolean",
            "Value": [true]
          }
        ]
      }
    ]
  }
}
```

**Response**

``` json
{
  "Response": {
    "Result": [
      {
        "Decision": "Permit",
        "Status": {
          "StatusCode": {
            "Value": "urn:oasis:names:tc:acal:1.0:status:ok"
          }
        },
        "Notice": [
          {
            "Id": "urn:example:jacal:notice:obligation:audit-break-glass-access",
            "IsObligation": true,
            "AttributeAssignment": [
              {
                "AttributeId": "urn:example:jacal:healthcare:notice:event-type",
                "Value": ["break-glass-emergency-view"]
              },
              {
                "AttributeId": "urn:example:jacal:healthcare:notice:clinician-id",
                "Value": ["CLN-4821"]
              },
              {
                "AttributeId": "urn:example:jacal:healthcare:notice:record-id",
                "Value": ["REC-00192"]
              }
            ]
          }
        ]
      }
    ]
  }
}
```

The PEP receives this response, confirms the decision is Permit,
confirms `IsObligation: true` on the notice, writes an audit record
using the assignment values, and only then grants access. If the PEP
cannot fulfill the obligation — for example, if the audit service is
unavailable — the correct behavior is to treat the decision as failed
and deny access, since an obligation is a mandatory side-effect of
the Permit.

------------------------------------------------------------------------

# 6. Using Short IDs in Requests

The same `ShortIdSetReference` mechanism available in policy documents
applies to requests and responses. Adding a `ShortIdSetReference` to
the `Request` object activates alias resolution for all `IdentifierType`
values within the request — attribute categories, attribute identifiers,
and data types. The following is Scenario C restated using the guide
identifier set.

``` json
{
  "Request": {
    "ShortIdSetReference": ["urn:example:jacal:guide:identifiers"],
    "RequestEntity": [
      {
        "Category": "{access-subject}",
        "RequestAttribute": [
          {
            "AttributeId": "{website-account-type}",
            "Value": ["premium"]
          }
        ]
      },
      {
        "Category": "{action}",
        "RequestAttribute": [
          {
            "AttributeId": "{action-id}",
            "Value": ["view"]
          }
        ]
      },
      {
        "Category": "{resource}",
        "RequestAttribute": [
          {
            "AttributeId": "{website-content-tier}",
            "Value": ["premium"]
          }
        ]
      }
    ]
  }
}
```

------------------------------------------------------------------------

# 7. Implementation Notes

## Attribute Absence vs. Attribute Present with No Value

A category with no `RequestEntity` element and a category that is
present but contains no entry for a specific attribute are both treated
identically: the PDP receives an empty bag for any `AttributeDesignator`
referencing that attribute. If `MustBePresent: true`, the result is
`Indeterminate`; if `MustBePresent: false` (the default), the result is
an empty bag, which comparison functions evaluate to false rather than
Indeterminate.

In the majority of policies in this guide, `MustBePresent: true` is
used for attributes that are genuinely required for an authorization
determination. The exception is attributes that may legitimately be
absent — for example, subject attributes that are only present for
authenticated users. Such attributes must use `MustBePresent: false`
or appear only in rules that are not expected to apply to anonymous
requests.

------------------------------------------------------------------------

## Multi-Valued Attributes

When an attribute has more than one value in its `Value` array, the
PDP presents a multi-element bag to the evaluation engine. Functions
like `string-equal` that expect a singleton argument return
Indeterminate when given a multi-element bag. Use `string-is-in` when
an attribute may be multi-valued — it takes the element to test as the
first argument and the bag as the second, and returns true if the
element is a member of the bag.

------------------------------------------------------------------------

## The Status Code Distinction

`"ok"` status with `"Deny"` decision is the normal outcome for a
properly evaluated request that was not authorized. It should not be
treated as an error. Operational monitoring should distinguish between
high volumes of `Deny/ok` responses (normal policy enforcement) and
`Indeterminate/missing-attribute` responses (potential misconfiguration
or missing PIP data).

------------------------------------------------------------------------

## PEP Responsibility for Obligations

A response carrying a `Notice` item with `IsObligation: true` places a
mandatory requirement on the PEP. PEP implementations should have an
explicit policy for handling obligation fulfillment failures — typically:
deny access if the obligation cannot be completed, log the failure, and
alert the operations team.
