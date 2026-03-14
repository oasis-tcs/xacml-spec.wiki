# Attribute Sourcing

**Summary:** Attributes used in JACAL policies must be populated and delivered to the PDP by external systems; understanding where attributes come from and how they reach the authorization engine is fundamental to designing working authorization systems.

## 1. Attributes Don't Appear Automatically

A JACAL policy references attributes by identifier. For example, a rule might contain an `AttributeDesignator` with `AttributeId: "urn:example:jacal:healthcare:subject:role"`. When the PDP evaluates this designator, it expects the PDP Request to contain an `Attribute` element with that same `AttributeId`.

Attributes reach the PDP through one or both of two mechanisms:

- **PEP-supplied attributes.** The PEP retrieves attribute values from external sources — identity providers, resource databases, runtime context — and includes them in the authorization request before sending it to the PDP.
- **PDP-fetched attributes.** The PDP is configured with one or more Policy Information Points (PIPs) that it calls at evaluation time to retrieve attribute values not present in the request.

Both mechanisms are valid and defined by the ACAL specification. Many deployments use a combination of both. The choice is an architectural decision driven by factors such as security boundaries (a PEP may not be authorized to access a sensitive PIP directly), attribute confidentiality (some attributes must not be visible to the PEP), and separation of concerns (PEPs need not know every attribute a policy may reference).

If an attribute is referenced in a policy but absent from the request and no PIP is configured to retrieve it, the attribute is missing. An `AttributeDesignator` with `MustBePresent: true` will return Indeterminate, which under the `deny-unless-permit` combining algorithm results in Deny.

This design is intentional. Regardless of whether attributes are supplied by the PEP or fetched by the PDP via a PIP, responsibility for attribute accuracy is explicit: whoever provides an attribute value is responsible for its correctness.

## 2. Attribute Flow Patterns

ACAL supports two primary patterns for delivering attributes to the PDP. Understanding both patterns — and their tradeoffs — is essential to designing reliable authorization systems.

### Pattern A: PEP-Assembled Attributes

In this pattern, the PEP is responsible for gathering all required attribute values from PIPs before sending the authorization request to the PDP. The PDP evaluates the request using only the attributes supplied in it.

**When to use this pattern:**
- The PEP has network access to all required attribute sources.
- All attributes are safe to expose to the PEP.
- You want the PDP to remain stateless with no external dependencies at evaluation time.

#### Step-by-Step Flow

**1. Subject initiates an action.** A user makes an HTTP GET request to `/api/resource/123`, or a service calls an internal API, or a batch job attempts to read a file.

**2. The Policy Enforcement Point (PEP) intercepts.** The PEP is typically your application, API gateway, reverse proxy, or microservice. Its job is to:
   - Intercept the incoming request
   - Determine what authorization decision is needed
   - Gather the necessary attributes
   - Construct an authorization request
   - Consult the PDP
   - Enforce the decision

The PEP is the boundary between the untrusted external world and your application logic.

**3. The PEP determines required attributes.** The PEP—or its configuration—decides which attributes are relevant to the authorization decision. This might be:
   - Subject attributes: Who is asking? (user ID, roles, tenant, clearance level, approval limit)
   - Resource attributes: What are they asking for? (resource ID, classification, owner, data tier)
   - Action attributes: What action? (HTTP method, operation name, derived from request context)
   - Environment attributes: What is the context? (current time, emergency mode flag, client IP, TLS version)

**4. The PEP consults Policy Information Points (PIPs).** For each attribute the policy requires, the PEP determines its source and retrieves the value:
   - **Subject attributes** typically come from an identity provider (OAuth2 IdP, OIDC token, LDAP, an identity database, or a claims service).
   - **Resource attributes** typically come from a resource database, metadata service, or resource API.
   - **Action attributes** are derived from the request itself (HTTP method, URL path, operation name).
   - **Environment attributes** come from system context (system clock, feature flags, runtime configuration).

PIPs are external services or data sources. In this pattern, the PEP is responsible for calling them and assembling the results into the authorization request.

**5. The PEP constructs the JACAL Request.** With all attributes in hand, the PEP builds a JACAL `Request` document containing:
   - One or more `Attributes` elements, each with a Category (e.g., `access-subject`, `resource`, `action`, `environment`)
   - Each `Attribute` element contains `AttributeId`, `DataType`, and `Value`

**6. The PEP sends the Request to the PDP.** The request is sent via HTTP, gRPC, or another transport. The PDP is the Policy Decision Point — a service or library that evaluates policies.

**7. The PDP evaluates the policy.** The PDP reads the policy and evaluates each rule's condition against the supplied attributes:
   - Each `AttributeDesignator` in a condition looks up the corresponding `Attribute` in the request
   - If the attribute is present, its value is used
   - If the attribute is absent and `MustBePresent: true`, the designator returns Indeterminate
   - If the attribute is absent and `MustBePresent: false`, the designator returns an empty bag
   - Functions operate on these values
   - Rules produce Permit, Deny, NotApplicable, or Indeterminate
   - The combining algorithm aggregates rule outcomes into a policy decision

**8. If an attribute is missing at PDP evaluation time, it is too late to fix.** The PDP returns Indeterminate (or a Deny decision under `deny-unless-permit` with MustBePresent: true). The authorization fails.

**9. The PDP returns a decision to the PEP.** The decision is Permit, Deny, NotApplicable, or Indeterminate.

**10. The PEP enforces the decision.** If the decision is Permit, the PEP allows the request to proceed. If the decision is Deny, the PEP rejects the request with 403 Forbidden (or equivalent). If NotApplicable or Indeterminate, the PEP policy dictates the response (typically Deny).

#### Data Flow Diagram

```
┌─────────────┐
│   Subject   │
│  initiates  │
└──────┬──────┘
       │
       │ HTTP request / API call
       │
       ▼
┌─────────────────┐
│      PEP        │  Intercepts request, gathers attributes
│ (API Gateway,   │
│  Application)   │
└────────┬────────┘
         │
         │ Query for attributes
         │
    ┌────┴────────────────┬────────────────┬─────────────┐
    ▼                     ▼                ▼             ▼
 ┌─────┐            ┌──────────┐      ┌──────────┐  ┌────────┐
 │ IdP │            │ Resource │      │ System   │  │Request │
 │(roles,          │ Database │      │ Context  │  │Context │
 │claims)          │(owner,   │      │(time,    │  │(method,│
 │                 │ classif.)│      │flags)    │  │ path)  │
 └─────┘            └──────────┘      └──────────┘  └────────┘
    │                   │                 │             │
    │ User role,        │ Resource        │ System      │ Action
    │ tenant,           │ properties      │ context     │
    │ clearance         │                 │             │
    └────────┬──────────┴─────────────────┴─────────────┘
             │
             │ Assembled attributes
             │
             ▼
    ┌────────────────────┐
    │  JACAL Request     │
    │  - Subject attrs   │
    │  - Resource attrs  │
    │  - Action attrs    │
    │  - Environment     │
    └─────────┬──────────┘
              │
              │ POST /authorize
              │
              ▼
    ┌────────────────────┐
    │      PDP           │
    │ (Policy Decision   │
    │  Point)            │
    │  - Evaluates rules │
    │  - Applies         │
    │    combining algo  │
    └─────────┬──────────┘
              │
              │ Decision: Permit / Deny
              │
              ▼
    ┌────────────────────┐
    │      PEP           │
    │  Enforce decision  │
    └─────────┬──────────┘
              │
              │ Allow or Reject
              │
              ▼
         ┌─────────┐
         │ Request │
         │Allowed/ │
         │Rejected │
         └─────────┘
```

### Pattern B: PDP-Fetched Attributes via PIP

In this pattern, the PDP is configured with one or more PIPs that it calls directly at evaluation time to retrieve attribute values not present in the incoming request. The PEP sends a partial or minimal request, and the PDP resolves the remaining attributes as needed.

**When to use this pattern:**
- The PEP should not have access to a particular attribute source (for example, a high-sensitivity classification service or an internal risk-scoring system).
- Certain attribute values must be kept confidential from the PEP (for example, security clearance levels or internal audit flags).
- You want to decouple PEP implementation from knowledge of every attribute a policy may reference — the PDP retrieves what it needs without requiring the PEP to know policy internals.

#### Flow

```
┌─────────────┐
│   Subject   │
│  initiates  │
└──────┬──────┘
       │ HTTP request / API call
       ▼
┌─────────────────┐
│      PEP        │  Intercepts request, assembles available attributes
└────────┬────────┘
         │ Authorization request (may not include PDP-sourced attributes)
         ▼
┌────────────────────┐       ┌─────────────────┐
│      PDP           │──────>│    PIP(s)        │
│ (Policy Decision   │<──────│ (Attribute       │
│  Point)            │ attrs │  Sources)        │
│  Fetches missing   │       └─────────────────┘
│  attrs via PIPs,   │
│  evaluates rules   │
└─────────┬──────────┘
          │ Decision: Permit / Deny
          ▼
┌────────────────────┐
│      PEP           │  Enforce decision
└─────────┬──────────┘
          │ Allow or Reject
          ▼
     ┌─────────┐
     │ Request │
     │Allowed/ │
     │Rejected │
     └─────────┘
```

In this pattern, an attribute absent from the request is not necessarily missing from the evaluation: the PDP may retrieve it from a configured PIP before the `AttributeDesignator` returns Indeterminate. Whether a given `AttributeDesignator` resolves to a value or to Indeterminate depends on whether the PDP has a PIP configured that can supply that attribute for the given request context.

---

## 3. Common Attribute Sources by Category

Different attribute categories typically come from different sources. Understanding which source is responsible for each attribute helps you design policies that can actually be evaluated.

| Attribute Category | Typical Source | Example Attributes | Sourced By |
|---|---|---|---|
| **Subject** (access-subject) | Identity Provider (IdP) — OAuth2, OIDC, LDAP, internal identity database | user-id, display-name, email, roles, groups, tenant-id, department, approval-limit, clearance-level, MFA-status | PEP retrieves from JWT, LDAP query, or identity API; or PDP fetches via PIP — common for sensitive attributes such as clearance level that should not pass through the PEP |
| **Resource** | Resource database, metadata service, or resource API | resource-id, owner-id, classification, data-tier, content-type, created-date, last-modified | PEP queries resource database; or PDP fetches via PIP — useful when resource classification must be kept confidential from the PEP |
| **Action** | Request context — derived from incoming request | action-id (e.g., "read", "write", "delete"), HTTP-method, operation-name, api-path | PEP derives from HTTP method, URL path, or operation name in request |
| **Environment** | System context, runtime configuration, feature flags | current-time, current-date, emergency-flag, incident-mode, client-ip, client-country, tls-version, deployment-region | PEP reads from system clock or configuration service; or PDP fetches via PIP for centrally managed context attributes |

## 4. Attribute Availability and Policy Design

Here is where many authorization systems fail in production: **a policy author writes a rule that references an attribute, but the PEP never populates that attribute.**

For example, a policy might contain a rule like:

```json
{
  "Condition": {
    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
    "Arguments": [
      {
        "AttributeDesignator": {
          "AttributeId": "urn:example:jacal:finance:subject:approval-limit",
          "DataType": "urn:oasis:names:tc:acal:1.0:datatype:integer",
          "Category": "urn:oasis:names:tc:acal:1.0:category:access-subject",
          "MustBePresent": true
        }
      },
      {
        "AttributeValue": {
          "DataType": "urn:oasis:names:tc:acal:1.0:datatype:integer",
          "Value": 10000
        }
      }
    ]
  }
}
```

This rule requires the attribute `urn:example:jacal:finance:subject:approval-limit`. If the PEP is not configured to retrieve this attribute from the identity provider, or if the identity provider does not supply it, every authorization request will have this attribute missing. The `AttributeDesignator` will return Indeterminate (because `MustBePresent: true`). Under `deny-unless-permit`, the policy will return Deny, and no one will be able to use the system.

This is a common failure mode in production. The policy is correctly written. The PDP is correctly evaluating it. But the authorization system fails silently because of a coordination failure between the policy author and the infrastructure team.

### Design Principle

**For every `AttributeDesignator` in your policy, know:**
1. **What attribute is required?** (AttributeId)
2. **What is the authoritative source?** (Which system owns this data?)
3. **How is it retrieved?** (Does the PEP supply it in the request, or does the PDP fetch it from a configured PIP at evaluation time? Which system is responsible, and what is the API?)
4. **What is the attribute format?** (DataType, value range, expected values)
5. **Is it always available, or sometimes absent?** (Should `MustBePresent` be true or false?)

Before deploying a policy, walk through this checklist for every attribute it references. Coordinate with whoever operates the PEP and the PIPs. If you cannot answer any of these questions with certainty, you have found a potential failure mode.

## 5. MustBePresent and the Missing Attribute Outcome

The `MustBePresent` field in an `AttributeDesignator` controls what happens if the attribute is not in the request.

### MustBePresent: true

If `MustBePresent: true` and the attribute is absent from the request, the `AttributeDesignator` returns Indeterminate. This means:
- The rule cannot be evaluated (its condition is indeterminate)
- Under `deny-unless-permit`, the rule contributes to the Indeterminate outcome, which results in Deny
- Access is denied

**Use `MustBePresent: true`** for every attribute your policy logic depends on. If the attribute is missing, you want the policy to fail safely (Deny).

### MustBePresent: false

If `MustBePresent: false` and the attribute is absent, the `AttributeDesignator` returns an empty bag (a collection with zero values). Functions that operate on empty bags may return false (for most comparison functions) or Indeterminate (for aggregation functions), depending on the function.

**Example:** If you check `string-is-in-list(user-groups, "admin")` with an empty groups bag:
- The function returns false (the user is not in the admin group)
- The rule's condition evaluates to false
- The rule returns NotApplicable
- The policy continues to evaluate other rules

**Use `MustBePresent: false`** only for optional context attributes that your policy is explicitly designed to work without. For example, a policy that checks `if emergency-mode is true, permit; otherwise, continue evaluating other rules` can set `MustBePresent: false` on the emergency-mode attribute. If emergency-mode is absent, the function returns false, and the policy moves on.

### Common Pitfall: Missing Attributes and Silent Denial

The most common authorization bug in production is:

1. Policy author writes a rule with `MustBePresent: false` on an attribute, expecting that if the attribute is absent, the rule simply doesn't apply.
2. The policy author doesn't realize that their business logic is wrong: they actually meant "only permit if this attribute is present and has value X."
3. The PEP is not configured to retrieve the attribute, so it is always absent.
4. The rule always returns NotApplicable, and other rules fail to grant access.
5. Users are denied access for mysterious reasons. Logs show "Deny" but no one understands why.

**Prevention:** For every attribute in every policy, ask yourself: "If this attribute is missing, is my rule guaranteed to behave correctly?" If the answer is "I'm not sure," use `MustBePresent: true`.

## 6. A Diagnostic Checklist

If a JACAL policy is returning unexpected Deny decisions, or if authorization is failing for users who should have access, work through this checklist:

### Attribute Presence and Naming

- [ ] **Is the required attribute being sent by the PEP?** Check the PEP logs or add a debug endpoint that shows the attributes in the authorization request. Verify that the attribute is present.
- [ ] **Is the attribute Category URI matching exactly?** The `Category` in the request must match the `Category` in the `AttributeDesignator` exactly (e.g., `urn:oasis:names:tc:acal:1.0:category:access-subject` must match exactly, with no typos).
- [ ] **Is the attribute ID matching exactly?** The `AttributeId` in the request must match the `AttributeId` in the `AttributeDesignator` exactly. Typos are a common source of missing attributes.
- [ ] **Is the attribute DataType matching?** The `DataType` in the request must match the `DataType` expected by the `AttributeDesignator`. For example, if the policy expects an integer but the PEP sends a string, the attribute will not match correctly.

### Attribute Values

- [ ] **Is the attribute Value format correct?** For example, is a date sent as `"2026-03-12"` or as a timestamp? Is a role sent as `"clinician"` or `"urn:example:role:clinician"`? The function in the policy will compare values as-is; if the format doesn't match, the comparison will fail.
- [ ] **Are there unexpected trailing spaces or case differences?** A role sent as `"Clinician"` (capitalized) will not equal `"clinician"` (lowercase) under `string-equal`. Check the PEP and PIP for string normalization.
- [ ] **Is the attribute Value a multi-valued bag when the policy expects a single value?** If the policy uses `string-equal` on a bag with multiple values, the behavior depends on the function definition. Some functions return true if any value matches; others return false if the bag has multiple values. Consult the ACAL function specification.

### MustBePresent and Indeterminate

- [ ] **Is `MustBePresent: true` causing Indeterminate for an optional attribute?** If an attribute is not always available, but the policy has `MustBePresent: true`, every request without that attribute will return Indeterminate → Deny. Consider whether `MustBePresent: false` is more appropriate and whether your business logic handles missing attributes correctly.
- [ ] **Are Indeterminate outcomes being treated as Deny?** Check the combining algorithm. Under `deny-unless-permit`, Indeterminate is treated as Deny. If you see Indeterminate in the PDP logs, the request is being denied.

### Policy Evaluation

- [ ] **Is the correct policy being evaluated?** Verify that the policy ID in the request matches the policy being evaluated. PEP configuration errors sometimes load the wrong policy.
- [ ] **Are all rules being evaluated, or is the combining algorithm short-circuiting?** If using `first-applicable`, only the first rule with a non-Indeterminate condition is evaluated. If using `deny-overrides` or `permit-overrides`, rules are evaluated until a decision is reached. Check the policy's `CombiningAlgId`.
- [ ] **Is the rule condition being evaluated correctly?** Trace through the rule's condition step by step. If the condition uses `and`, all sub-conditions must be true. If the condition uses `or`, at least one must be true. A missing attribute in any sub-condition can cause the entire condition to evaluate to Indeterminate.

### Testing and Debugging

- [ ] **Can you test the policy in isolation?** Construct a minimal JACAL Request with a single attribute and evaluate the simplest rule. Does it behave as expected?
- [ ] **Can you enable policy evaluation logging in the PDP?** Most PDPs can log the outcome of each rule and sub-expression. This logging is invaluable for diagnosing authorization failures.
- [ ] **Have you checked the PEP's attribute assembly code?** If the PEP is not correctly populating attributes, no policy fix will help. Review the code that retrieves attributes from PIPs and assembles the request.

---

**See also:** [[JACAL-Combining-Algorithms]], [[Rule-Evaluation]], [[Policy-Structure]], [[Attribute-Identifiers]]
