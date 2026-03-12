# Combining Algorithms

**Summary:** A combining algorithm aggregates the outcomes of multiple rules into a single policy decision, and understanding which algorithm to use is essential to defining your authorization system's semantics.

## 1. What a Combining Algorithm Does

In ACAL-based systems, policies contain one or more rules. When the PDP evaluates a policy, each rule produces an outcome: Permit, Deny, NotApplicable, or Indeterminate. A combining algorithm is the mechanism that takes that collection of rule outcomes and produces a single final decision for the policy.

The combining algorithm is where policy-wide semantics are defined. Two policies with identical rules but different combining algorithms will produce different final decisions for the same request. Conversely, understanding your system's combining algorithm is prerequisite to understanding how your policies will behave.

Combining algorithms can appear at two levels in ACAL:

- **Policy level:** A Policy contains multiple Rules. The `CombiningAlgId` in the Policy element specifies how Rule outcomes are combined into the Policy's final decision.
- **Bundle level:** A Bundle contains multiple Policies. A Bundle-level combining algorithm aggregates Policy outcomes into the final authorization decision. (This guide focuses on Policy-level combining; see the ACAL specification for Bundle-level semantics.)

## 2. The Four Standard Algorithms

### deny-unless-permit

**Description:** Access is denied unless at least one rule explicitly returns Permit.

**Behavior:**
- If any rule returns Permit → Policy decision is Permit
- If no rule returns Permit → Policy decision is Deny (even if some rules return NotApplicable)
- NotApplicable rules are effectively ignored; they contribute no Permit, so they result in Deny
- Indeterminate is treated as Deny: if a rule returns Indeterminate (e.g., because of a missing required attribute), the policy cannot grant access

**Why it's secure:** When access decisions are derived from business attributes, the absence of an explicit "yes" is not implicit "no" in the policy author's mind — it's a policy gap or an error. This algorithm forces the policy author to be explicit: every path must end in an explicit Permit to grant access. MustBePresent errors (Indeterminate) are also treated as Deny, reflecting the principle that if the PDP cannot determine who is asking or what they are asking for, granting access is a security flaw.

**Recommended for:** Production systems, APIs, and any context where the secure default is "deny."

### permit-unless-deny

**Description:** Access is permitted unless at least one rule explicitly returns Deny.

**Behavior:**
- If any rule returns Deny → Policy decision is Deny
- If no rule returns Deny → Policy decision is Permit (even if some rules return NotApplicable)
- NotApplicable rules are ignored; if none return Deny, the result is Permit
- Indeterminate is treated as Permit: if a rule encounters an error that could not be resolved, the policy grants access

**When to use it:** Systems where the default-open posture is acceptable and desirable, such as internal developer tooling where broad access is the baseline and only specific restrictions are needed. This is rarely recommended for production systems, as it requires absolute faith that every Deny rule is correctly specified and will be evaluated.

### deny-overrides

**Description:** If any rule returns Deny, the policy returns Deny. Otherwise, if at least one rule returns Permit, the policy returns Permit.

**Behavior:**
- If any rule returns Deny → Policy decision is Deny (even if other rules return Permit)
- If no rule returns Deny and at least one returns Permit → Policy decision is Permit
- If no rule returns Deny or Permit (all are NotApplicable) → Policy decision is NotApplicable
- Indeterminate with potential to be Deny (Indeterminate{D}): if a rule returns Indeterminate and could potentially be Deny, the policy result is Indeterminate

**When to use it:** Multi-policy systems where an explicit prohibition from any policy blocks access regardless of other policies. For example, a system with separate policies for role-based access, resource ownership, and organizational hierarchy might use deny-overrides so that a Deny from any layer prevents access.

### permit-overrides

**Description:** If any rule returns Permit, the policy returns Permit. Otherwise, if at least one rule returns Deny, the policy returns Deny.

**Behavior:**
- If any rule returns Permit → Policy decision is Permit (even if other rules return Deny)
- If no rule returns Permit and at least one returns Deny → Policy decision is Deny
- If no rule returns Permit or Deny (all are NotApplicable) → Policy decision is NotApplicable

**When to use it:** Multi-policy systems where an explicit grant from any policy permits access. Less common than deny-overrides in production; used in systems with federated or distributed trust models where multiple authorization sources can each grant access independently.

### first-applicable

**Description:** Returns the decision of the first rule whose condition evaluates to a value (not Indeterminate). Rules are evaluated in order.

**Behavior:**
- Rules are evaluated in the order they appear in the policy
- The first rule whose condition is not Indeterminate returns its decision (Permit, Deny, or NotApplicable)
- That decision is returned as the policy decision; remaining rules are not evaluated
- If all rules return Indeterminate, the policy decision is Indeterminate
- If all rules return NotApplicable, the policy decision is NotApplicable

**When to use it:** Policies where rule order matters and you want early termination. For example, a policy that grants temporary emergency access if a flag is set, but only if that rule is checked first. This algorithm is powerful but requires careful design: a rule placed early that always evaluates to Permit will prevent all subsequent rules from being considered.

### Algorithm Comparison Table

| Algorithm | Safe Default? | Indeterminate treated as | Missing attributes → | When to use |
|---|---|---|---|---|
| deny-unless-permit | Yes | Deny | Deny | Production APIs, access control where absent = unsafe |
| permit-unless-deny | No | Permit | Permit | Internal tools, default-open systems |
| deny-overrides | Yes | Deny | Deny | Multi-policy where any Deny blocks access |
| permit-overrides | Moderate | Permit | Permit | Multi-policy where any Permit grants access |
| first-applicable | Depends | Depends | Depends on rule order | Ordered rule evaluation, early termination |

## 3. Why All Examples Use deny-unless-permit

Throughout this guide, every example policy uses the `deny-unless-permit` combining algorithm. This is not arbitrary; it reflects a fundamental design principle.

When a policy is written using business attributes — "if the subject has role 'Reviewer', grant access" — the policy author is making an explicit claim. The presence of the rule is an affirmation that this condition merits access. The *absence* of a rule or an unsatisfied condition is not the policy author saying "deny implicitly"; it is the policy author not having addressed that case.

Under `deny-unless-permit`, if a condition is not satisfied, or if an attribute needed to evaluate a condition is missing (MustBePresent: true → Indeterminate), the policy returns Deny. This is correct because:

1. **It is conservative.** If the policy cannot confirm that access should be granted, it denies.
2. **It surfaces policy gaps.** If attributes frequently return Indeterminate, operations teams notice and investigate, often discovering that the PEP is not populating required attributes.
3. **It prevents "default grant" bugs.** A missing rule, a typo in an attribute identifier, or a misconfigured PIP will not accidentally grant access.

In contrast, `permit-unless-deny` makes sense only in low-risk or internal-only systems, because it requires *perfect specification of all Deny conditions*. Any gap in a Deny rule becomes a security hole.

## 4. Choosing an Algorithm for Your System

### Production API Authorization

**Scenario:** You operate a REST API where authorization is derived from user roles, resource ownership, and organizational policies. Absent explicit authorization should result in denial.

**Recommendation:** `deny-unless-permit`

**Policy structure:** One policy per API endpoint (or resource), containing rules for allowed access patterns (role-based, owner-based, etc.). If no rule matches, or if a required attribute is missing, access is denied.

### Internal Developer Tooling

**Scenario:** You operate internal dashboards and tools where engineers should have broad default access, with specific restrictions carved out (e.g., "no access to production customer data").

**Recommendation:** `permit-unless-deny` (with caution and governance)

**Policy structure:** A default Permit rule, plus explicit Deny rules for sensitive operations. This requires discipline: every sensitive operation must have an associated Deny rule, or access will be granted.

### Multi-Policy Authorization with Separation of Concerns

**Scenario:** You have separate authorization policies for role-based access control (RBAC), attribute-based access control (ABAC), and organizational hierarchy. If *any* policy denies, access should be denied.

**Recommendation:** `deny-overrides` at the Bundle level, combining Policy outcomes

**Policy structure:** Each policy operates independently. The Bundle-level algorithm ensures that a Deny from the RBAC policy, the organizational policy, or the ABAC policy blocks access regardless of other policies' decisions.

### Federated Authorization

**Scenario:** Multiple independent authorization systems (each with their own PDP and policies) can grant access. Any one system permitting is sufficient.

**Recommendation:** `permit-overrides` at the Bundle level

**Policy structure:** Multiple policies, each from a different authority. If any returns Permit, access is granted. (This is less common and requires careful trust assumptions.)

### Ordered Rule Evaluation with Rule Priority

**Scenario:** You have high-priority rules that should be evaluated first and should short-circuit evaluation of lower-priority rules. For example, "if emergency-override flag is set, permit immediately; otherwise, evaluate normal access rules."

**Recommendation:** `first-applicable`

**Policy structure:** Rules are ordered by priority. The first rule whose condition is satisfiable returns its decision. Subsequent rules are not evaluated.

## 5. Algorithm Identifier URIs

Each combining algorithm is identified by a URN in the ACAL specification. When you define a Policy, you specify the algorithm using the `CombiningAlgId` field with the full URN.

The five standard combining algorithm URIs are:

```
urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit
urn:oasis:names:tc:acal:1.0:combining-algorithm:permit-unless-deny
urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-overrides
urn:oasis:names:tc:acal:1.0:combining-algorithm:permit-overrides
urn:oasis:names:tc:acal:1.0:combining-algorithm:first-applicable
```

### Example: Policy with deny-unless-permit

```json
{
  "Policy": {
    "PolicyId": "urn:example:jacal:healthcare:access-patient-record",
    "Version": "1.0",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "Rules": [
      {
        "RuleId": "urn:example:jacal:healthcare:rule:clinician-read",
        "RuleEffect": "Permit",
        "Condition": {
          "FunctionId": "urn:oasis:names:tc:acal:1.0:function:and",
          "Arguments": [
            {
              "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
              "Arguments": [
                {
                  "AttributeDesignator": {
                    "AttributeId": "urn:example:jacal:healthcare:subject:role",
                    "DataType": "urn:oasis:names:tc:acal:1.0:datatype:string",
                    "Category": "urn:oasis:names:tc:acal:1.0:category:access-subject",
                    "MustBePresent": true
                  }
                },
                {
                  "AttributeValue": {
                    "DataType": "urn:oasis:names:tc:acal:1.0:datatype:string",
                    "Value": "clinician"
                  }
                }
              ]
            },
            {
              "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
              "Arguments": [
                {
                  "AttributeDesignator": {
                    "AttributeId": "urn:example:jacal:healthcare:resource:record-type",
                    "DataType": "urn:oasis:names:tc:acal:1.0:datatype:string",
                    "Category": "urn:oasis:names:tc:acal:1.0:category:resource",
                    "MustBePresent": true
                  }
                },
                {
                  "AttributeValue": {
                    "DataType": "urn:oasis:names:tc:acal:1.0:datatype:string",
                    "Value": "medical-record"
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

In this policy, the `CombiningAlgId` is set to `deny-unless-permit`. The policy contains one rule. If the rule's condition is satisfied (subject role is "clinician" AND resource type is "medical-record"), the rule returns Permit, and the policy's decision is Permit. If the condition is not satisfied, or if either required attribute is missing (MustBePresent: true), the policy's decision is Deny.

---

**Note:** For algorithm behavior in Bundle contexts (combining multiple Policy outcomes), see the ACAL specification. Bundle-level combining uses the same algorithm URIs but operates on Policy decisions rather than Rule decisions.

---

**See also:** [[Policy-Structure]], [[Rule-Evaluation]], [[JACAL-Attribute-Sourcing]]
