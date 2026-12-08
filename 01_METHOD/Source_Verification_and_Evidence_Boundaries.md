# How the source-checking worked

This was a **public-record verification exercise**, not an investigation using private forensic logs or direct organisational access.

For each AI-generated claim, the report asks:

| Check | What counts as evidence | What does not establish the claim |
|---|---|---|
| Incident | Official disclosure, court or regulator record, attributable reporting | A generic example of the same attack technique |
| Root cause | Incident-specific technical or official evidence | Industry-wide threat patterns, vendor commentary alone |
| Financial impact | Published incident-specific measured loss or penalty | Revenue equivalents, generic industry averages, invented cost breakdowns |
| Compliance | Valid certificate or official framework statement with timing/scope | Following an ISO standard, or an unrelated entity's certification |
| Sources | Direct, correctly identified records supporting individual statements | A plausible bibliography, an inaccessible citation, or a Google wrapper |

## Common failure modes found
- **Unsupported precision:** LLMs assigned numeric cost ranges even where official incident cost had not been disclosed.
- **Inferred controls:** possible missing MFA, DLP, secret scanning or segmentation became assertions of known failures.
- **Citation problems:** citations with no URL, a misdescribed title or attribution, and credible references that did not substantiate the attached statement.
- **Consistency mistaken for accuracy:** repeated answers can consistently repeat an unjustified premise.

The human analyst's conclusions are in Part 2 and Part 3 (pp. 4–16); original AI response texts remain available for auditing in the appendix (pp. 19–80).
