# Common Authoring Mistakes

This chapter is a reference for policy authors who are getting unexpected results. Each section describes a specific mistake, shows the wrong pattern alongside the correct pattern (in JACAL JSON or pseudocode notation), explains what goes wrong, and links to the example where this pattern appears correctly.

---

## **Mistake 1: Using string-equal on a multi-valued (bag) attribute**

**WRONG:**
```json
{
  "Apply": {
    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-equal",
    "Expression": [
      {
        "AttributeDesignator": {
          "Category": "...:subject-category:access-subject",
          "AttributeId": "...subject:role",
          "MustBePresent": true
        }
      },
      {
        "Value": "admin"
      }
    ]
  }
}
```

When `subject.role = ["admin", "auditor"]`, `string-equal` receives a bag and a string. Because `string-equal` is a singleton function, it returns **Indeterminate** when given a bag argument.

**What happens:** The policy fails to evaluate correctly. The rule does not match as expected; instead, the entire rule becomes non-applicable (or contributes Indeterminate under deny-unless-permit, which resolves to Deny).

**RIGHT:**
```json
{
  "Apply": {
    "FunctionId": "urn:oasis:names:tc:acal:1.0:function:string-is-in",
    "Expression": [
      {
        "Value": "admin"
      },
      {
        "AttributeDesignator": {
          "Category": "...:subject-category:access-subject",
          "AttributeId": "...subject:role",
          "MustBePresent": true
        }
      }
    ]
  }
}
```

`string-is-in` is designed for bag membership testing. Note the argument order: element first, bag second.

**Why:** Singleton functions like `string-equal` operate on single values only. When an AttributeDesignator returns multiple values, the function cannot process a bag and returns Indeterminate. Use bag functions (e.g., `string-is-in`, `integer-is-in`) when the attribute may return multiple values.

See [[JACAL-Example-5-API-Gateway-Scope-Authorization]] for correct use of bag membership testing.

---

## **Mistake 2: Reversing function arguments**

**WRONG:**
```
integer-greater-than-or-equal(expense-amount, approval-limit)
```

This evaluates `expense-amount ≥ approval-limit`, which permits only when the expense exceeds the limit — the opposite of the intended logic.

**What happens:** The policy authorizes the wrong requests. An expense of $5000 with a $2000 limit would be denied when it should be approved, because the condition becomes "is 5000 >= 2000?" (yes, so the rule triggers with the intended Effect).

Actually, let me correct this: if the rule Effect is Permit and the condition is "is 5000 >= 2000?" (true), then Permit is granted. But that's backwards — you wanted to permit when the **limit** covers the expense, not when the expense exceeds the limit.

**RIGHT:**
```
integer-greater-than-or-equal(approval-limit, expense-amount)
```

This evaluates `approval-limit ≥ expense-amount`, permitting when the limit covers the amount.

**Why:** JACAL functions are positional. For numeric comparisons (`integer-greater-than`, `integer-less-than`, `integer-greater-than-or-equal`, etc.), the first argument is the left-hand operand and the second is the right-hand operand. Reversing arguments silently inverts authorization logic without producing an error, leading to permission decisions opposite the intended behavior.

See [[JACAL-Example-6-Finance-Expense-Approval]] for correct numeric comparison argument order.

---

## **Mistake 3: DataType mismatch between policy and request**

**WRONG (policy expects integer, request sends string):**

Policy AttributeDesignator: `"DataType": "urn:oasis:names:tc:acal:1.0:data-type:integer"`

Request attribute value: `"Value": ["5000"]` (a string)

**What happens:** The type coercion fails. The function that consumes the attribute value receives a value of the wrong type. The PDP cannot match or compare the types, so the function returns **Indeterminate**. Under deny-unless-permit, Indeterminate resolves to Deny, and the request is rejected even though it may have been intended to match.

**RIGHT:**

Ensure the DataType declared in the AttributeDesignator matches the actual type of the value in the request. If the policy uses `data-type:integer`, the request must supply a JSON number (not a quoted string):

```json
"Value": [5000]
```

Similarly, for strings, dates, and other types, the JSON representation in the request must match the declared DataType.

**Why:** JACAL is strongly typed. The PDP uses the DataType to interpret and compare values. A mismatch means the function receives unexpected input and cannot safely proceed, resulting in Indeterminate. Always verify that request attributes are produced with the correct types by your PIP and that your policy's DataType declarations match your source data.

---

## **Mistake 4: MustBePresent: false on a required attribute**

**WRONG:**
```json
{
  "AttributeDesignator": {
    "AttributeId": "...subject:role",
    "MustBePresent": false,
    "Category": "..."
  }
}
```

When `subject.role` is absent, the AttributeDesignator returns an empty bag instead of Indeterminate. Depending on the function that processes the bag, the result may be false (the rule doesn't match) rather than Indeterminate.

**What happens:** Under deny-unless-permit, this still results in Deny — but if any other rule has looser conditions, the empty bag could cause unexpected behavior. Worse, a subtle policy bug may not surface in testing if the attribute is usually present. When the attribute goes missing in production, authorization fails silently in the wrong direction.

**RIGHT:**

Use `MustBePresent: true` for every attribute your rule logic depends on:

```json
{
  "AttributeDesignator": {
    "AttributeId": "...subject:role",
    "MustBePresent": true,
    "Category": "..."
  }
}
```

Reserve `MustBePresent: false` only for optional context attributes where the policy is explicitly designed to handle the absent case (e.g., an optional audit code that may or may not be provided).

**Why:** If an attribute is essential for your authorization decision, `MustBePresent: true` ensures that the rule becomes Indeterminate (and safely denied) if the attribute is unavailable. This prevents silent failures and makes missing data visible in policy decision logs.

---

## **Mistake 5: Wrong Category URI for the subject**

**WRONG:**
```json
"Category": "urn:oasis:names:tc:acal:1.0:attribute-category:subject"
```

This URI does not exist in the ACAL standard. The PDP will not find attributes under this category.

**What happens:** The AttributeDesignator fails to retrieve any values. It returns an empty bag. Depending on the function, this produces Indeterminate or false, and the rule does not match. The policy becomes NotApplicable or Deny.

**RIGHT:**
```json
"Category": "urn:oasis:names:tc:acal:1.0:subject-category:access-subject"
```

The standard subject category URI uses `subject-category:access-subject`, not `attribute-category:subject`. The other standard categories are:

- `urn:oasis:names:tc:acal:1.0:attribute-category:action`
- `urn:oasis:names:tc:acal:1.0:attribute-category:resource`
- `urn:oasis:names:tc:acal:1.0:attribute-category:environment`

Note the asymmetry: subject uses `subject-category:access-subject`; the other three use `attribute-category:<name>`.

**Why:** The ACAL v1.0 specification defines these exact category URIs. There is no flexibility here; using the wrong URI means the request attributes are categorized differently than the policy expects. Always reference the specification or use short-ID aliases to avoid typos.

---

## **Mistake 6: Nesting and/or logic incorrectly**

**WRONG (evaluates the wrong condition):**
```
and(
  action = "view",
  or(role = "admin"),
  role = "superuser"
)
```

This means `action = "view" AND (role = "admin") AND (role = "superuser")` — impossible to satisfy because a subject cannot have both the "admin" and "superuser" role simultaneously.

**What happens:** The rule never matches. Even if the subject is an admin viewing a resource, the rule fails because it also requires the superuser role. The policy becomes NotApplicable and resolves to Deny.

**RIGHT:**

Map logical intent to the Apply tree explicitly:

```
or(
  and(action = "view", role = "admin"),
  role = "superuser"
)
```

This means `(action = "view" AND role = "admin") OR (role = "superuser")` — permits if the action is view and the user is an admin, OR if the user is a superuser regardless of action.

`and` takes all its Expression elements and requires all to be true. `or` requires any one to be true. When in doubt, add parentheses mentally and build the tree inside-out.

**Why:** JACAL's Apply nesting structure can be subtle. All arguments to `and` are implicitly AND-ed; all arguments to `or` are implicitly OR-ed. Nesting these incorrectly leads to logic that never (or always) matches. Test your condition with concrete request examples to verify it behaves as intended.

---

## **Mistake 7: Incorrect string-is-in argument order**

**WRONG:**
```
string-is-in(bag-attribute, "admin")
```

This passes the bag as the first argument and the string as the second. The `string-is-in` function signature is `string-is-in(element, bag)` — element first, bag second.

**What happens:** The function receives arguments in the wrong order. It attempts to treat the bag as the element and the string as the bag, producing incorrect (or Indeterminate) results. The rule fails to match as expected.

**RIGHT:**
```
string-is-in("admin", bag-attribute)
```

The string literal or singleton value comes first; the bag (returned by an AttributeDesignator) comes second.

**Why:** This is distinct from Mistake 1 (choosing the wrong function) — it's about argument order within the correct function. `string-is-in` is specifically designed to test if a singleton value is a member of a bag. Always place the value being tested first, and the bag to test against second.

---

## See also

- [[JACAL-Policy-Authoring-Patterns-and-Pitfalls]]
- [[JACAL-Attribute-Sourcing]]
- [[JACAL-Glossary]]
