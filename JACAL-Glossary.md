# Glossary

A comprehensive reference for key terms used throughout this JACAL practical guide. Terms are organized alphabetically for easy lookup.

---

## A

**Apply** — The expression construct used to invoke a named function in a rule condition. An Apply has a FunctionId identifying the function and an Expression array containing its arguments. Apply elements can be nested: an Apply can contain other Apply elements, AttributeDesignators, and Values as arguments. Nested Applies enable complex logical and comparison expressions.

**AttributeDesignator** — An expression that retrieves a named attribute value from the request context. Specified by Category (which attribute category: subject, action, resource, or environment), AttributeId (the attribute name), DataType (the expected type), and MustBePresent (whether the attribute is required). Always returns a bag of zero or more values; if MustBePresent is true and the attribute is absent, returns Indeterminate instead of an empty bag.

**AttributeType** — In a Request, an AttributeType element specifies a single attribute within a RequestEntity. It has an AttributeId and a Value array containing the attribute's values. The DataType is not declared in the Request; it is only declared in the policy's AttributeDesignator.

---

## B

**Bag** — A multi-valued collection of attribute values returned by an AttributeDesignator. Even a single-valued attribute returns a bag containing one element. A bag can be empty (zero values). Singleton functions operate on individual values and cannot directly process bags; bag functions (e.g., string-is-in) are designed to test membership or aggregate over all values in a bag. Using a singleton function with a bag produces Indeterminate.

**Bundle** — A top-level JACAL document type that groups multiple Policies for combined evaluation at the highest level. The root discriminator is `{"Bundle": {...}}`. A Bundle has a BundleId, a CombiningAlgId, and a CombinerInput containing Policies. Bundle-level combining algorithms determine how the outcomes of multiple Policies are combined into a single final Decision.

---

## C

**Category** — A classification of attributes in an authorization request (and policy). The standard categories are subject, action, resource, and environment. Category URIs follow the pattern `urn:oasis:names:tc:acal:1.0:subject-category:access-subject` for subject and `urn:oasis:names:tc:acal:1.0:attribute-category:<name>` for the others. The Category property in both AttributeDesignators and RequestEntities must match.

**CombinerInput** — A wrapper element within a Policy that contains the Rules (or nested Policies) to be evaluated. The Policy's CombiningAlgId determines how CombinerInput outcomes are combined. The CombinerInput is the immediate child of a Policy containing its evaluable components.

**CombiningAlgId** — A URI identifier for the combining algorithm applied to a Policy or Bundle. It specifies how the outcomes (Permit, Deny, NotApplicable, Indeterminate) of rules or policies are combined into a single decision. See [[JACAL-Combining-Algorithms]] for a full reference of available algorithms.

---

## D

**DataType** — The type URI declared in an AttributeDesignator or Value specifying the data type of the value. Common types include `urn:oasis:names:tc:acal:1.0:data-type:string`, `urn:oasis:names:tc:acal:1.0:data-type:integer`, `urn:oasis:names:tc:acal:1.0:data-type:boolean`, and `urn:oasis:names:tc:acal:1.0:data-type:date`. DataType in the request must match DataType in the policy for functions to evaluate correctly; mismatches produce Indeterminate.

**Decision** — The outcome of policy evaluation. One of four values: Permit (access is authorized), Deny (access is denied), NotApplicable (no applicable rule matched), or Indeterminate (evaluation could not be completed due to missing data or type error). Decisions may be accompanied by Status (success or error details) and Notice (obligations or advice).

**deny-unless-permit** — A combining algorithm that returns Permit only if at least one rule explicitly returns Permit; all other outcomes (Deny, NotApplicable, Indeterminate) resolve to Deny. The recommended secure default for most authorization scenarios. See [[JACAL-Combining-Algorithms]] for details and alternatives.

---

## E

**Effect** — A Rule property specifying whether the rule, if its Condition evaluates to true, contributes a Permit or Deny outcome to its combining algorithm. A rule with Effect "Permit" and a true Condition contributes Permit. A rule with Effect "Deny" and a true Condition contributes Deny.

**Environment** — One of the four standard attribute categories, representing operational context such as the current time, network location, or system state. Environment attributes are queried from a PIP or embedded in the request.

---

## I

**Indeterminate** — A decision outcome meaning evaluation could not be completed. Common causes include a required attribute was absent (MustBePresent: true but the attribute has no values), a function received a value of the wrong type (DataType mismatch), or a bag function received a singleton argument when it expected a bag. Under deny-unless-permit, Indeterminate resolves to Deny. See [[JACAL-Common-Mistakes]] for examples of how to avoid Indeterminate.

---

## M

**MustBePresent** — An AttributeDesignator property (boolean, default false). When true, an absent attribute (returning zero values) causes the AttributeDesignator to return Indeterminate instead of an empty bag. When false, an absent attribute returns an empty bag. Always use true for attributes that the rule logic depends on; reserve false only for truly optional context where the policy is designed to handle absence.

---

## N

**Notice** — In a Response, a Notice element represents an obligation or advice accompanying the decision. It has an Id (identifying the source obligation), an IsObligation flag (true for obligations, false for advice), and an AttributeAssignment array specifying parameters of the obligation (e.g., log an event, apply a rate limit). The PEP enforces obligations; advice is informational.

**NoticeExpression** — In a Policy Rule, the construct that declares obligations or advice to be attached to a Permit or Deny decision. At response time, the PDP evaluates NoticeExpression (using Apply expressions) to produce Notice elements in the Response. Obligations are conditions that must be satisfied after authorization; advice is informational.

**NotApplicable** — A decision outcome meaning no applicable rule was found in the Policy evaluated. This occurs when all rules in the CombinerInput have Conditions that evaluate to false (i.e., no rule matched). Under deny-unless-permit, NotApplicable resolves to Deny.

---

## P

**PDP (Policy Decision Point)** — The component that receives authorization requests, evaluates applicable JACAL policies against the request attributes, and returns a decision (Permit, Deny, NotApplicable, or Indeterminate). The PDP does not enforce the decision; it only evaluates and returns the outcome. The PDP may query a PIP for additional attributes.

**PEP (Policy Enforcement Point)** — The component (typically the application, API gateway, or middleware) that intercepts subject requests, constructs authorization requests, sends them to the PDP, and enforces (or denies) the returned decision. The PEP acts on the decision.

**Permit** — A decision outcome meaning the request is authorized and may proceed. A Permit decision may be accompanied by Notice obligations that the PEP must enforce (e.g., log the access, apply rate limiting).

**PIP (Policy Information Point)** — A component that supplies attribute values to the PDP or PEP. PIPs may query identity providers (for subject attributes like roles and groups), resource databases (for resource attributes), or runtime context (for environment attributes). See [[JACAL-Attribute-Sourcing]] for integration patterns.

**Policy** — A top-level JACAL document type containing a combining algorithm and CombinerInput elements that group Rules. The root discriminator is `{"Policy": {...}}`. A Policy has a PolicyId (unique identifier), a CombiningAlgId, and a CombinerInput containing Rules or nested Policies.

**PolicyId** — A required URI that uniquely identifies a Policy document within an organization or deployment. Used in audit logs, error messages, and decision tracing. Example: `urn:example:policy:financial-approval-v2`.

---

## R

**Request** — A JACAL document describing an authorization request sent to the PDP. Contains a RequestEntity array, each entity representing attribute values for one of the four categories (subject, action, resource, environment). The root discriminator is `{"Request": {...}}`. A Request is matched against Policy Conditions to produce a Decision.

**RequestEntity** — An element within a JACAL Request representing one attribute category context. Each RequestEntity has a Category URI and a RequestAttribute array (legacy name: RequestAttribute, now typically AttributeType) of attribute name-value pairs. A typical Request has four RequestEntities: one for subject, one for action, one for resource, one for environment.

**Response** — A JACAL document returned by the PDP containing a Result array. Each Result has a Decision (Permit, Deny, NotApplicable, Indeterminate), a Status (success or error details), an optional Request (echoed for correlation), and an optional Notice array (obligations and advice). The root discriminator is `{"Response": {...}}`.

**Resource** — One of the four standard attribute categories, representing the object being accessed (e.g., a file, API endpoint, or database). Resource attributes specify the resource type, owner, sensitivity level, and other metadata relevant to authorization decisions.

**Rule** — A policy element within a CombinerInput that has an Id, an Effect (Permit or Deny), and an optional Condition. If the Condition evaluates to true, the Rule contributes its Effect to the combining algorithm. If Condition evaluates to false or is omitted, the Rule is NotApplicable for that request. Rules are the atomic decision units in a Policy.

---

## S

**ShortIdSet** — A document that defines a collection of short identifier aliases, mapping short names (e.g., `{acal:string-equal}`) to their full URIs. A ShortIdSet has a ShortIdSetId and a ShortIdDefinition array.

**ShortIdSetReference** — A Policy, Request, or Response property that references a set of short identifier aliases by URI. Allows the document to use short alias notation (e.g., `{acal:string-equal}`) instead of full URIs wherever an identifier appears. Reduces verbosity in policy documents significantly.

**Singleton** — A function that operates on a single value rather than a bag. Functions like `string-equal`, `integer-greater-than`, and `boolean-equal` are singleton functions. Using a singleton function with an AttributeDesignator that may return multiple values (a bag) produces Indeterminate. See [[JACAL-Common-Mistakes]] for details on choosing the correct function type.

**Subject** — One of the four standard attribute categories, representing the entity requesting access (typically a user, service, or device). Subject attributes include identity, roles, groups, clearance levels, and other characteristics used to authorize decisions.

---

## T

**Target** — An optional Policy or Rule property that specifies a matching expression evaluated before the main Condition. If the Target does not match the request, the policy or rule is considered NotApplicable without evaluating the full Condition. Targets are used to pre-filter applicability; all examples in this guide omit Target and express authorization logic entirely in Rule Conditions.

---

## V

**Value** — An inline literal value expression within an Apply. Used as a constant argument to a function alongside AttributeDesignators. For example, `{"Value": "admin"}` is a string Value, and `{"Value": 5000}` is an integer Value. In a Request, the Value property of an AttributeType is always a JSON array of values.

---

## See also

This glossary covers terms as used in this guide. For normative definitions, refer to the ACAL v1.0 specification and the JACAL JSON Schema.

- [[JACAL-Policy-Authoring-Patterns-and-Pitfalls]]
- [[JACAL-Common-Mistakes]]
- [[JACAL-Combining-Algorithms]]
- [[JACAL-Attribute-Sourcing]]
