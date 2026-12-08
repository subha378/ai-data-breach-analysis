# AI Reliability in Australian Cyber Breach Analysis

**Five incidents · Two AI systems · Four outputs per incident · Human-verified findings**

**Subha Tasnia | Cybersecurity, risk analysis and responsible AI**

## Investigation notebook — how I reached the conclusions

The outcome wasn't simply that one AI model was “better”. I initially compared the reports for **speed, readability and completeness**; the source checks then exposed an important problem: confident writing could conceal missing URLs, inaccurate citation details, unsupported financial estimates and unverified technical explanations.

- **[My investigation journal](01_METHOD/00_ANALYST_INVESTIGATION_JOURNAL.md)** — the questions I asked, tests I carried out, examples that failed verification, decisions I changed and what I would do differently.
- **[Model behaviour and writing notes](01_METHOD/01_MODEL_BEHAVIOUR_AND_WRITING_NOTES.md)** — why Gemini often felt quicker and more approachable, while ChatGPT was more formal but sometimes dense; neither quality proves factual accuracy.
- **[Case-by-case decision trail](02_CASE_REVIEWS/00_CASE_BY_CASE_DECISION_TRAIL.md)** — what the five incidents taught me when the AI explanations did not match primary evidence.
- **[Citation audit notebook](03_ORIGINAL_COMPARISON_TABLES/Citation_Audit_Notebook.md)** — concrete examples of citation-only bibliographies, Google search wrappers, incorrect attributions and unsupported numbers.

These are **retrospective analyst notes based on the submitted report**, not invented contemporaneous timestamps or claims of work on the organisations' systems. The unchanged raw AI responses remain in the 80-page PDF for comparison.

## Investigation problem
A convincing AI-generated cybersecurity report can mix verified facts with plausible but unsupported statements about a breach's entry method, security controls, cost or certification. **How much should an analyst trust such a report before it informs management decisions?**

I examined five Australian incidents using repeated ChatGPT and Gemini outputs, reviewed the original citations, compared competing responses and wrote an evidence-based evaluation. The complete 80-page analysis, including the unmodified AI-generated responses in its appendix, is included here.

## What I did

| Stage | Work and evidence |
|---|---|
| Select cases | Mackay Sugar, University of Western Australia, NSW Treasury, youX and Prosura |
| Generate responses | Two ChatGPT High and two Gemini Flash responses for each case — **20 outputs** |
| Check references | Examined whether sources existed, were correctly attributed and actually supported each claim |
| Analyse contradictions | Compared within-model runs and between-model differences in cost, technical cause, reporting and certification |
| Form conclusions | Differentiated published facts, plausible hypotheses, illustrative benchmarks and unsupported claims |
| Retain audit trail | Included case-level comparison tables, independent references and the full original AI output appendix |

## Findings

- **Unsupported cost estimates:** some outputs supplied detailed monetary ranges even when no verified incident-specific loss figure was available.
- **False certainty about root cause:** common controls and attack patterns were reported as though they were proven for a specific organisation.
- **Source quality mattered more than source quantity:** a credible-looking citation could be irrelevant, misnamed, undated, inaccessible or fail to support the claimed fact.
- **Repeated runs tested consistency, not truth:** improved wording or speed did not guarantee a more accurate incident report.

The conclusion is not that AI is unusable. It is useful for initial scoping and synthesis, provided a human analyst checks the evidence before using it in a security or governance report.

## The investigation materials

| Folder | What you'll find |
|---|---|
| [01_METHOD](01_METHOD/) | Test design, evidence checks and limitations |
| [02_CASE_REVIEWS](02_CASE_REVIEWS/) | Individual analysis for all five incidents; every file points to original report pages |
| [03_ORIGINAL_COMPARISON_TABLES](03_ORIGINAL_COMPARISON_TABLES/) | Five images of actual report comparison tables and a source-indexed review |
| [04_FULL_INVESTIGATION](04_FULL_INVESTIGATION/) | [**Complete 80-page report**, with original AI outputs in the appendix](04_FULL_INVESTIGATION/AI_Breach_Analysis_Full_Report_80_Pages.pdf) |

### Sample of the original analysis

![Original Mackay Sugar cross-run comparison table](03_ORIGINAL_COMPARISON_TABLES/04_Mackay_Sugar_Comparison_Page.png)

## Evidence boundaries and provenance
This analyses **publicly reported incidents**, not confidential internal investigations. Claims about incidents are assessed against the source materials available for this project. The full report provides a verification bibliography and preserves the AI-generated text so reviewers can see where its claims differ from the cited evidence. The document was originally prepared in 2026; only the student-number line was removed from the public-facing PDF. The case navigation and comparison index were prepared later for this portfolio and are labelled as such.

The models compared used different reasoning settings (ChatGPT High vs Gemini Flash), so observed speed and reliability differences should not be generalised to all configurations.
