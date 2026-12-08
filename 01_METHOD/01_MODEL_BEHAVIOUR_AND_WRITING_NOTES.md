# Model behaviour and writing observations

*Retrospective qualitative notes by Subha Tasnia, compiled for the portfolio. Grounded in the investigation report (pp. 4–16) and my later reflections; not a formal usability experiment or quantitative model-ranking study.*

## What drew my attention first

I noticed that Gemini Flash was **fast and easy to read**. Its use of headings, short passages and sometimes diagram-like transitions made the output feel more conversational. My personal impression was that some responses were more empathetic or thought-provoking in their language. This did not mean their cybersecurity claims were more trustworthy.

ChatGPT High generally sounded more **formal and report-like**. It was useful for explaining dates, conditional statements, calculations and the difference between a known loss and a scenario estimate. The downside was that some writing felt long, dense or less natural or coherent from sentence to sentence, even when the technical material was useful. I could not treat professional tone as proof of technical correctness either.

## Separate tests for separate qualities

| Dimension | What I observed in the tested runs | What the observation does **not** prove |
|---|---|---|
| **Speed** | Gemini Flash generally answered within seconds; ChatGPT High took about 1–5 minutes in the reported tests | That all Gemini systems are always faster, or that speed equals accuracy |
| **Clarity / tone** | Gemini often segmented answers and felt more approachable to me; ChatGPT was more conventional, sometimes dense | That one provider is inherently more empathetic or objectively a better writer |
| **Evidence handling** | ChatGPT more often maintained qualifications about unknown cost, attack method and certifications | That ChatGPT never cites irrelevant or inaccessible material |
| **References** | Several Gemini runs contained citation-only bibliographies, generic wrappers or misdescribed sources | That every Gemini link is invented, or every ChatGPT link works |
| **Second run** | Often more polished and quicker; sometimes introduced or increased unsupported specificity | That repetition improves factual reliability |

## The moment that mattered more than style

The **youX** comparison was especially revealing. Gemini's first and second runs produced different unsupported impact estimates and diverged on compliance conclusions. Both read confidently, yet the court and company records were more authoritative. That changed my evaluation from “Which answer seems better?” to “Which conclusions can I independently verify?”

The **UWA** case showed the same issue for technical details: an exposed credential was disclosed, but neither a GitHub repository nor a deployment-script origin was publicly established. A plausible route cannot fill that gap.

The **Mackay Sugar** case showed that ChatGPT's calculated throughput/revenue context should also be clearly labelled as **exposure modelling**, not confused with actual financial loss.

## My conclusion about human review

I would use either model to **generate a starting map**, identify source candidates and ask better investigation questions. I would not submit its unsupported numbers, inferred control failures or citations without testing them. The human review must be more demanding, not less, when a response sounds polished and certain.

**Sources inside this repository:** [Full report pp. 4–16](../04_FULL_INVESTIGATION/AI_Breach_Analysis_Full_Report_80_Pages.pdf); [raw model responses pp. 19–80](../04_FULL_INVESTIGATION/AI_Breach_Analysis_Full_Report_80_Pages.pdf). For an exact comparison, consult the report rather than relying on these retrospective impressions alone.
