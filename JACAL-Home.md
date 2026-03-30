# JACAL Practical Guide

A practical guide to writing JSON authorization policies using
**JACAL** — the JSON representation of the ACAL v1.0 OASIS standard.

ACAL (Attribute-Centric Authorization Language) is the successor to
XACML 3.0. JACAL is its JSON serialization, governed by a strict
JSON Schema that catches structural errors at validation time. This
guide teaches the policy authoring model through ten worked examples
drawn from real application domains, from simple content-tier gating
to MCP gateway tool authorization with tenant, mode, and risk-aware
controls.

---

## Who This Guide Is For

This guide is for **developers and solution architects** who need to
express fine-grained authorization requirements in JACAL and want to
learn through concrete, domain-specific examples rather than through
the formal specification alone. Familiarity with JSON is assumed;
prior experience with XACML or ABAC is helpful but not required.

---

## Reading Order

The chapters below are listed in recommended reading order. Each
builds on concepts established in the preceding chapters.

---

### Foundations

| Chapter | What You Will Learn |
|---------|---------------------|
| [[JACAL-Introduction]] | What ACAL is, how it evolved from XACML, what JACAL is, the four attribute categories, the four decision outcomes, and the scope of this guide |
| [[Architecture and Evaluation Flow\|JACAL-Architecture-and-Evaluation-Flow]] | The PEP/PDP/PIP runtime model, the authorization request lifecycle, combining algorithm semantics, deployment patterns, and a full evaluation trace using Example 1 |
| [[Policy Authoring Patterns and Pitfalls\|JACAL-Policy-Authoring-Patterns-and-Pitfalls]] | Attribute modeling, bag-versus-singleton semantics, `MustBePresent` behavior, function argument order, design patterns with links to examples, and secure defaults |
| [[Requests and Responses\|JACAL-Requests-and-Responses]] | The JACAL Request and Response document structures with three fully traced request/response exchanges and an obligation response example |
| [[Authoring Your First Policy\|JACAL-Authoring-Your-First-Policy]] | Step-by-step tutorial: choosing attributes, building a condition expression tree, verifying decisions, and a summary checklist for new policy authors |

---

### Policy Examples

Each example introduces one or more new JACAL authoring patterns. The
pattern column indicates what is new in that example.

| Example | Domain | New Patterns |
|---------|--------|-------------|
| [[Example 1 — Website Content Access\|JACAL-Example-1-Website-Content-Access]] | Web publishing | Multi-rule policy, `deny-unless-permit`, anonymous vs. authenticated access, `MustBePresent` design |
| [[Example 2 — Admin Console Access\|JACAL-Example-2-Admin-Console-Access]] | Web application | Role check, account-status gate, multi-attribute `and` condition |
| [[Example 3 — Self-Service Profile Edit\|JACAL-Example-3-Self-Service-Profile-Edit]] | Web application | Attribute-to-attribute comparison (`subject.user-id = resource.owner-id`) |
| [[Example 4 — SaaS Tenant Isolation\|JACAL-Example-4-SaaS-Tenant-Isolation]] | Multi-tenant SaaS | Tenant boundary enforcement using attribute-to-attribute comparison |
| [[Example 5 — API Gateway Scope Authorization\|JACAL-Example-5-API-Gateway-Scope-Authorization]] | API gateway | OAuth scope matching, `string-is-in` for multi-valued bags |
| [[Example 6 — Finance Expense Approval\|JACAL-Example-6-Finance-Expense-Approval]] | Financial workflow | `integer-greater-than-or-equal`, numeric authorization model |
| [[Example 7 — Healthcare Chart Access\|JACAL-Example-7-Healthcare-Chart-Access]] | Healthcare | Treatment-relationship enforcement via clinician-id comparison |
| [[Example 8 — Break-Glass Emergency Override\|JACAL-Example-8-Break-Glass-Emergency-Override]] | Healthcare | Environment-category attributes, boolean conditions, `NoticeExpression` obligation with attribute assignment |
| [[Example 9 — AI Agent MCP Gateway Tool Invocation\|JACAL-Example-9-AI-Agent-Tool-Invocation]] | AI / MCP gateway | MCP gateway as PEP, approved-tool registry enforcement, tenant comparison, environment mode check, dual integer gates |
| [[Example 10 — External Endpoint Anti-Spoof\|JACAL-Example-10-External-Endpoint-Anti-Spoof]] | AI agent security | `boolean-equal` for negated boolean checks, multi-signal anti-spoof validation |

---

### Reference

| Chapter | Contents |
|---------|----------|
| [[Short ID Expression\|JACAL-Short-ID-Expression]] | The ACAL short identifier mechanism, the guide's shared identifier set (47 application-defined aliases), and all ten policies rendered in short ID form |
| [[Combining Algorithms\|JACAL-Combining-Algorithms]] | All five standard ACAL combining algorithms with behavioral descriptions, a comparison table, security rationale for `deny-unless-permit`, and algorithm identifier URIs |
| [[Attribute Sourcing\|JACAL-Attribute-Sourcing]] | The PEP→PIP→PDP attribute data flow, common attribute sources by category, `MustBePresent` design guidance, and a diagnostic checklist for unexpected Deny decisions |
| [[Common Mistakes\|JACAL-Common-Mistakes]] | Seven documented authoring mistakes with wrong-versus-right JACAL examples: bag/singleton mismatch, reversed argument order, DataType mismatch, `MustBePresent: false`, wrong category URI, logic errors, and `string-is-in` argument order |
| [[JACAL-Glossary]] | Alphabetical definitions of all key terms used across the guide: Apply, AttributeDesignator, Bag, CombinerInput, DataType, Decision outcomes, MustBePresent, Notice, PDP/PEP/PIP, Policy, Request, Response, Rule, Short ID, Target, Value, and more |

---

## Quick Pattern Reference

If you know what authorization pattern you need, use this table to
find the right example.

| Pattern | Example |
|---------|---------|
| Simple role check | Example 2 |
| Ownership / self-service | Example 3 |
| Tenant boundary | Example 4 |
| OAuth scope match | Example 5 |
| Numeric threshold (budget, risk level) | Examples 6, 9 |
| MCP gateway tool authorization | Example 9 |
| Attribute-to-attribute comparison | Examples 3, 4, 5, 7 |
| Multi-valued attribute (bag) membership | Example 5 |
| Environment / context attributes | Example 8 |
| Audit obligation on Permit | Example 8 |
| Negated boolean check | Example 10 |
| Anonymous + authenticated in one policy | Example 1 |

---

## Companion Files

The policy JSON files referenced in the examples are available in the
repository alongside this guide:

- `policies/policy-1.json` through `policies/policy-10.json` — the ten
  compliant JACAL policy documents
- `policies/jacal-guide-identifiers.json` — the Short ID Set covering
  all application-defined attributes across all ten examples

---

## Specification References

This guide is a companion to the normative ACAL and JACAL specifications.
For authoritative definitions of evaluation semantics, combining algorithm
behavior, short identifier resolution, and conformance requirements, refer
to the OASIS ACAL Core v1.0 and JACAL Core v1.0 CSD01 documents.
