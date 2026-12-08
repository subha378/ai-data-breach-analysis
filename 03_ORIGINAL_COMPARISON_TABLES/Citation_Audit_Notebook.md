# Citation audit notebook — where the model evidence broke down

**Purpose:** Show how citation verification changed my conclusions. This notebook was assembled from the comparison tables and analysis in the submitted report (pp. 4–14); it is **not** a new external verification conducted after submission.

## Status vocabulary

- **Direct primary evidence**: the organisation, court, government or regulator document contains the fact being asserted.
- **Valid but indirect**: the source exists and helps explain a mechanism or benchmark, but does **not** establish this case's cause or cost.
- **Citation-only**: bibliographic text was supplied without a directly usable URL.
- **Search wrapper**: a link points through generic search results rather than directly to the referenced document.
- **Misattributed / misdescribed**: a source name, date, title or system was stated incorrectly.
- **Unsupported claim**: the listed reference(s) do not prove the precise conclusion or numerical estimate.

A link may open and still fail the evidence test; **retrievability** and **claim support** are different fields.

## Representative issues traceable to specific runs

| Case / model run | What I found in the original response | Verification issue | How I handled it | Report |
|---|---|---|---|---|
| Mackay / ChatGPT R1–R2 | Threat-intelligence sources on *The Gentlemen* among otherwise relevant citations | Group-level TTP information did not prove the incident-specific technical route | Kept context; did not assert a confirmed chain | pp. 4–6 |
| Mackay / Gemini R1 | 12 citations; final bibliography did not preserve direct URLs | Citation-only / difficult retrieval; proposed technique beyond incident evidence | Checked primary Mackay and ABC information | pp. 4–6 |
| Mackay / Gemini R2 | 11 citations; **A$12–20m** estimate | No source supported that as Mackay's verified loss | Rejected as confirmed loss | pp. 4–6 |
| UWA / Gemini R1 | 11 citation-only bibliography entries | No direct URLs; some older-case or generic sources | Cross-checked UWA's incident disclosure | pp. 7–8 |
| UWA / Gemini R2 | 10 supplied links, one Google search-wrapper destination; **A$2.5–4m** | Source retrieval and unsupported numerical assertion | Recorded cost as undisclosed | pp. 7–8 |
| NSW Treasury / Gemini R1 | Mixed linked and citation-only entries, 3 without explicit URLs | Could not automatically verify cited authority | Checked NSW Government and audit sources | pp. 9–10 |
| NSW Treasury / Gemini R2 | Five references among 10 linked through Google wrappers; **A$5–9.8m** | Links did not provide direct document evidence; estimated impact unsubstantiated | Rejected precise cost and unproven absent DLP/UEBA | pp. 9–10 |
| youX / Gemini R1 | Eight linked references, two citation-only; omitted decisive court judgment | Incomplete primary-source coverage; unsupported **A$7.3–12.5m** | Prioritised the judgment and youX update | pp. 11–12 |
| youX / Gemini R2 | All 11 references citation-only; Fowler report misattributed | Poor retrievability; unsupported **A$18–35m** and ISO statement | Used Website Planet, the court and company material | pp. 11–12 |
| Prosura / Gemini R1 | Seven linked and three citation-only entries; some doubtful titles | Mixed source validity; **A$7–11.5m** unsupported | Used company/ABC/APRA material, no invented loss | pp. 13–14 |
| Prosura / Gemini R2 | Only one of ten references linked; stronger control assertions | Citation-only references and unsupported ISO/IAM/MFA claims | Retained uncertainty | pp. 13–14 |

**Caution:** This table highlights problematic or decisive examples; it does **not** mean every unlisted ChatGPT reference was perfect or that all Gemini references were false. The report also records real, relevant Gemini references, and ChatGPT sometimes missed exact prompt requirements or gave contextual sources that could not support a claim about an incident.

## How I would reproduce the test on another incident

1. Capture the **original model response** before editing or following its suggestions.
2. Extract each **atomic claim** about incident date, attack route, affected assets, cost, penalty and certification.
3. For every cited source, record the direct source URL, title, author/publisher and date; note if only a search wrapper or a citation label exists.
4. Mark whether the specific claim is **explicitly supported, contextual only, contradicted, or unresolved**.
5. Distinguish **confirmed loss** from illustrative operational exposure or industry-average breach costs.
6. Compare repeated outputs and record changed numbers or contradictions. **Consistency alone does not verify truth.**
7. Write the human conclusion from the sources, then link back to the raw model output in the audit trail.

The exact AI reference lists and source-by-source analysis are preserved in the [original report](../04_FULL_INVESTIGATION/AI_Breach_Analysis_Full_Report_80_Pages.pdf). This notebook is intended as a **map through the evidence**, not a replacement for the full appendix.
