# Investigation design and workflow

## Question
How reliable are generative-AI reports about Australian cybersecurity incidents when judged against traceable incident evidence, and how much do outputs vary when the same prompt is repeated?

## Design implemented
- **Cases:** Mackay Sugar, University of Western Australia, NSW Treasury, youX and Prosura. The report's selection window is January–June 2026 (see full report, p. 3).
- **Models:** ChatGPT (OpenAI) in High reasoning mode, and Gemini (Google) Flash.
- **Repeated testing:** each model was run twice for each of the five cases (**20 outputs** in all). Raw responses are preserved in the full report's appendix, from p. 19.
- **Independent assessment:** compare outputs within and across models; verify cited material against company disclosures, government/regulatory sources, court records and reporting.
- **Criteria:** factual support, chronology, asserted technical cause, claimed costs and fines, certification interpretation, citation quality, consistency, prompt adherence, report clarity and generation time.

## Investigation sequence
1. Identify a publicly reported incident and establish the known facts.
2. Generate model reports with the same structured instructions; run each model twice.
3. Catalogue assertions about attack pathways, actual costs, certification, regulatory outcomes and remediation.
4. Check references individually: Does the document exist? Is its date and title correct? Does it support **that specific claim**?
5. Compare outputs from repeat runs and between providers, recording contradictions and unsupported precision.
6. Write a human-reviewed incident assessment and cross-case conclusion, preserving unresolved points rather than filling them with typical attack patterns.

## Important design limitation
ChatGPT High and Gemini Flash are not identical reasoning-effort settings. Speed and writing differences in this comparison are observations of the tested configurations, not proof of a general model ranking. The report explicitly identifies a possible future comparison with Gemini Extended Thinking (full report, pp. 15–16).

**Evidence:** [Complete original report](../04_FULL_INVESTIGATION/AI_Breach_Analysis_Full_Report_80_Pages.pdf), especially pp. 3–18; raw model results in pp. 19–80.
