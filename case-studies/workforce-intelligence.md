# Case study: making vacancy decisions auditable

**Private development prototype · synthetic data · no live use**

## The problem

A recruitment request can look simple while its supporting information is fragmented: the funded establishment, the payroll position, the staff actually in post, the funding basis and the authority to recruit may not tell the same story. A useful tool must show **which facts agree, which do not and who can authorise an exception**. It must not turn an approval suggestion into a claim of approval.

## Product question

How might a manager submit one understandable request while retaining a traceable, evidence-based path from the underlying workforce and finance data to a properly authorised vacancy?

## Prototype approach

1. **One request, explicit inputs.** Separate manager-supplied request details from establishment, payroll and staff-in-post records.
2. **Reconcile before routing.** Flag disagreements rather than silently picking one system as authoritative.
3. **Make cost assumptions visible.** Show the basis for any estimated cost and record missing data.
4. **Keep authorities distinct.** A recommendation, finance review, workforce authorisation and recruitment action are different states.
5. **Retain a decision trail.** Preserve assumptions, exception reasons, approval roles and testable outcomes.

```mermaid
flowchart TD
  A[Manager submits request] --> B[Reconcile funded establishment, payroll and staff in post]
  B --> C{Discrepancy or missing evidence?}
  C -->|Yes| D[Record exception and responsible reviewer]
  C -->|No| E[Cost proposal and approval route]
  D --> E
  E --> F{Authorised by the right roles?}
  F -->|No| G[Hold: no recruitment authorisation]
  F -->|Yes| H[Create authorised vacancy handover]
```

## Evidence discipline

The private codebase includes source modules, tests with synthetic fixtures, acceptance criteria, traceability and a register of outstanding governance decisions. These support development review; **they do not establish clinical, financial or operational production suitability**.

| Question | Current claim |
|---|---|
| Has a working prototype been developed? | Yes, in a private development repository |
| Are synthetic test fixtures used? | Yes |
| Has it processed real recruitment requests in production? | No claim made |
| Has an employing organisation approved it? | No claim made |
| Are financial savings realised and validated? | **Not quantified / not claimed** |
| Is it safe to deploy? | **Not yet authorised** |

## What this illustrates

The main lesson is not a particular technology stack. It is how to **make data lineage, financial assumptions, governance decisions and user experience visible in the same workflow**, without confusing a working prototype with an operationally approved system.

This case study is deliberately high-level. No real staff records, financial records, employer documents or private implementation files are published.
