# Authoring Your First Policy

This chapter bridges the conceptual introduction and the ten worked examples. It walks a newcomer through the process of designing and writing a JACAL policy from scratch, using a running example: "Only active employees in the finance department may view payroll records."

This is a hands-on tutorial. You will take a plain-English authorization requirement, map it to attributes and predicates, and produce a valid JACAL policy. By the end, you'll understand the workflow well enough to apply it to your own systems.

## 1. Start with the Authorization Question

Every policy answers a specific question: "Under what conditions should this request be permitted?" Before writing any JSON, stop and articulate the question precisely in plain language. This discipline saves time later.

**Bad authorization questions:**
- "What is a payroll record?" (This is not a question about access.)
- "When can employees access things?" (Too vague; "things" is undefined.)

**Good authorization questions:**
- "May a subject view a payroll record?"
- "May a subject create a new invoice?"
- "May a subject delete a department's audit log?"

For our running example, the question is: **"May a subject view a payroll record?"**

Now, write the answer in plain English:

> Yes, if the subject is an active employee AND the subject's department is finance AND the resource type is a payroll record AND the action is view.

This English statement is the skeleton of your JACAL rule. Notice the logical structure:
- The Effect is **Permit** (the answer is "yes").
- The Condition is a logical **AND** of four predicates.

Each predicate corresponds to a comparison: an attribute value matched against a literal or another attribute.

## 2. Identify Your Attribute Categories

ACAL groups attributes into four standard categories. Each element of your authorization question belongs to one category.

Map the payroll example:

| English Concept | ACAL Category | Example Attribute ID |
|---|---|---|
| "active employee" | subject (access-subject) | `urn:example:hr-system:subject:employment-status` |
| "finance department" | subject (access-subject) | `urn:example:hr-system:subject:department` |
| "payroll record" | resource | `urn:example:hr-system:resource:type` |
| "view" | action | `urn:oasis:names:tc:acal:1.0:action:action-id` |

The four standard category URIs are:

```
Subject:
  urn:oasis:names:tc:acal:1.0:subject-category:access-subject

Action:
  urn:oasis:names:tc:acal:1.0:attribute-category:action

Resource:
  urn:oasis:names:tc:acal:1.0:attribute-category:resource

Environment:
  urn:oasis:names:tc:acal:1.0:attribute-category:environment
```

Every decision request you write must supply attribute values in one or more of these categories. Attributes that do not belong to any category are ignored by the policy engine.

## 3. Define Your Attribute Identifiers

Each attribute needs a stable, globally-unique identifier. Use a consistent namespace. For internal applications, a pattern like `urn:example:<app>:<category>:<attribute-name>` works well.

For the payroll example:

```
urn:example:hr-system:subject:employment-status
urn:example:hr-system:subject:department
urn:example:hr-system:resource:type
urn:oasis:names:tc:acal:1.0:action:action-id
```

Notice that `action-id` is already standardized by OASIS ACAL, so we use the official URI. When you define attributes in your own namespace, keep identifiers URL-safe (lowercase letters, hyphens, no spaces or special characters).

A good attribute identifier is:
- **Stable**: it does not change from month to month.
- **Descriptive**: the name conveys the semantic meaning.
- **Partitioned**: different applications or teams use different namespace prefixes to avoid collisions.

## 4. Determine Cardinality

For each attribute, decide: is it single-valued (one string) or multi-valued (a bag or set)?

In our payroll example:

| Attribute | Cardinality | Justification | Function to Use |
|---|---|---|---|
| `employment-status` | Single | A person is either "active" or "inactive", not both. | `string-equal` |
| `department` | Single | In most systems, an employee belongs to one department. | `string-equal` |
| `resource:type` | Single | A record is one type: "payroll-record" or "invoice" or "report". | `string-equal` |
| `action-id` | Single | A request performs one action. | `string-equal` |

However, if your system allows employees to belong to *multiple* departments, the `department` attribute could carry a bag (set) of values: `["finance", "audit"]`. In that case, you must use `string-is-in` instead of `string-equal`:

```json
{
  "Apply": {
    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-is-in",
    "Expression": [
      {
        "Value": "finance"
      },
      {
        "AttributeDesignator": {
          "Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject",
          "AttributeId": "urn:example:hr-system:subject:department"
        }
      }
    ]
  }
}
```

**Do not mix cardinalities.** If `department` is truly single-valued, do not use `string-is-in`. If it is multi-valued, do not use `string-equal`. See [[JACAL-Common-Mistakes]] for what happens when you get this wrong.

## 5. Choose a Combining Algorithm

The combining algorithm tells the policy engine how to combine the results of multiple rules into a final decision (Permit, Deny, or NotApplicable).

For most production systems: use **`deny-unless-permit`**. This algorithm ensures that if no rule explicitly permits the request, access is denied. It is the safest default for authorization: the system is "closed" by default and only opens when a rule explicitly allows it.

Other combining algorithms exist—`permit-unless-deny` (unsafe for most use cases) and `first-applicable` (rarely recommended)—but `deny-unless-permit` is the right choice for your first policies. See [[JACAL-Combining-Algorithms]] for a full explanation.

The combining algorithm URI to use:

```
urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit
```

## 6. Write the Rule Condition

Now build the condition as an `Apply` tree. Start with the outermost operator (AND of all four predicates) and work inward.

The four inner predicates are:
1. `string-equal(action-id, "view")`
2. `string-equal(resource-type, "payroll-record")`
3. `string-equal(employment-status, "active")`
4. `string-equal(department, "finance")`

These are combined with `and`.

Here is the complete JACAL policy:

```json
{
  "Policy": {
    "PolicyId": "urn:example:hr-system:policy:payroll-view",
    "Version": "1.0",
    "Description": "Permit active finance employees to view payroll records.",
    "CombiningAlgId": "urn:oasis:names:tc:acal:1.0:combining-algorithm:deny-unless-permit",
    "CombinerInput": [
      {
        "Rule": {
          "Id": "PermitFinancePayrollView",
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
                          "AttributeId": "urn:example:hr-system:resource:type",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "payroll-record"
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
                          "AttributeId": "urn:example:hr-system:subject:employment-status",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "active"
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
                          "AttributeId": "urn:example:hr-system:subject:department",
                          "MustBePresent": true
                        }
                      },
                      {
                        "Value": "finance"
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

**Key elements:**
- **PolicyId**: Unique identifier for this policy.
- **CombiningAlgId**: Set to `deny-unless-permit` for safe-by-default authorization.
- **CombinerInput**: Array of rules. This policy has one rule.
- **Rule.Effect**: Set to `Permit` for positive authorization (allow).
- **Condition**: A nested `Apply` tree. The outermost `Apply` uses `and` to combine four predicates. Each inner `Apply` uses `string-equal` to compare an attribute to a literal value.
- **AttributeDesignator**: Refers to an attribute in the decision request.
- **MustBePresent**: Set to `true` if the attribute is required for the decision to succeed.

## 7. Walk Through Decision Scenarios

Now trace three scenarios manually. This is the most important step: it forces you to verify that your policy behaves as intended.

**Scenario A (Permit):**

The decision request supplies:
- `subject.employment-status = "active"`
- `subject.department = "finance"`
- `resource.type = "payroll-record"`
- `action.action-id = "view"`

Evaluation:
1. The rule condition (AND of four predicates) is evaluated.
2. `string-equal(action-id, "view")` → `True`
3. `string-equal(resource-type, "payroll-record")` → `True`
4. `string-equal(employment-status, "active")` → `True`
5. `string-equal(department, "finance")` → `True`
6. AND(True, True, True, True) → `True`
7. Rule fires with effect Permit.
8. **Final decision: Permit**

This is correct: an active finance employee may view a payroll record.

**Scenario B (Deny):**

The decision request supplies:
- `subject.employment-status = "active"`
- `subject.department = "engineering"`
- `resource.type = "payroll-record"`
- `action.action-id = "view"`

Evaluation:
1. The rule condition is evaluated.
2. `string-equal(action-id, "view")` → `True`
3. `string-equal(resource-type, "payroll-record")` → `True`
4. `string-equal(employment-status, "active")` → `True`
5. `string-equal(department, "finance")` → `False` (the request says "engineering")
6. AND(True, True, True, False) → `False`
7. Rule does not fire.
8. No rule permits the request.
9. Combining algorithm `deny-unless-permit` applies: deny by default.
10. **Final decision: Deny**

This is correct: an active engineering employee may not view a payroll record.

**Scenario C (Deny via Indeterminate):**

The decision request supplies:
- `subject.employment-status` is **absent**
- `subject.department = "finance"`
- `resource.type = "payroll-record"`
- `action.action-id = "view"`

Evaluation:
1. The rule condition is evaluated.
2. `string-equal(action-id, "view")` → `True`
3. `string-equal(resource-type, "payroll-record")` → `True`
4. The AttributeDesignator for `employment-status` has `MustBePresent: true`. The attribute is absent.
5. This causes an **Indeterminate** result (the condition cannot be evaluated).
6. The rule does not fire.
7. Combining algorithm `deny-unless-permit` applies: deny by default.
8. **Final decision: Deny**

This is correct behavior: an authorization system that cannot verify employment status should not grant access. The `MustBePresent: true` flag enforces this safety requirement.

Manual tracing like this catches mistakes early. If any of these three scenarios produced an unexpected decision, you would revise your policy before deployment.

## 8. When to Add More Rules

A single-rule policy is the simplest form, but many real systems require multiple rules. Add more rules when:

**Multiple permission tiers:**

Suppose HR admins can view *and edit* payroll records, while finance employees can only view. You need two rules:

- **Rule 1**: If action is "view" and subject is (active AND finance), Permit.
- **Rule 2**: If action is ("view" OR "edit") and subject is (active AND hr-admin), Permit.

The first rule handles finance employees. The second handles HR admins. A request from an HR admin viewing a payroll record matches Rule 2 and is permitted. A request from a finance employee editing a payroll record matches neither rule and is denied.

**Explicit deny for documentation:**

Under `deny-unless-permit`, explicit deny rules are redundant: anything not explicitly permitted is denied. However, you might add a deny rule for clarity or to satisfy an audit requirement:

- **Rule 1**: If subject is contractor, Deny (contractors never access payroll).
- **Rule 2**: If action is "view" and subject is (active AND finance), Permit.

This makes the policy's intent clearer: "We explicitly forbid contractors, and we permit active finance employees."

**Obligations:**

If certain permits require side effects—such as logging to an audit trail—add a `NoticeExpression` to the permit rule. See [[JACAL-Example-8-Break-Glass-Emergency-Override]] for a detailed example with obligations.

For most first-time policies, one rule is enough. Start simple, and add rules only when you need them.

## 9. Summary Checklist

Before deploying your policy, verify that you have completed each step:

1. **Write the authorization question in plain English.** For example, "May a subject view a payroll record?"

2. **Map each concept to an attribute category and identifier.** Create a table with columns: English concept, ACAL category, attribute URI.

3. **Determine cardinality for each attribute.** Is the attribute single-valued (use `string-equal`) or multi-valued (use `string-is-in`)?

4. **Choose combining algorithm.** Use `deny-unless-permit` for production systems unless you have a specific reason otherwise.

5. **Build the rule condition as an Apply tree.** Use `and` to combine predicates. Use `string-equal` or `string-is-in` for individual comparisons.

6. **Set MustBePresent correctly.** Use `MustBePresent: true` for all required attributes. Set `MustBePresent: false` for optional attributes.

7. **Trace at least one Permit, one Deny, and one Indeterminate scenario manually.** Write out the evaluation step-by-step to verify correctness.

8. **Validate the document against the JACAL JSON Schema before deployment.** Use a JSON schema validator to catch syntax errors.

Once you have completed this checklist, your policy is ready for testing and deployment.

---

## See Also

- [[JACAL-Introduction]] — Conceptual overview of ACAL and JACAL.
- [[JACAL-Policy-Authoring-Patterns-and-Pitfalls]] — Common patterns and how to avoid mistakes.
- [[JACAL-Common-Mistakes]] — Detailed walkthrough of cardinality errors, attribute sourcing errors, and more.
- [[JACAL-Combining-Algorithms]] — Full reference on combining algorithms and when to use each.
- [[JACAL-Attribute-Sourcing]] — How to define and retrieve attributes in your system.
