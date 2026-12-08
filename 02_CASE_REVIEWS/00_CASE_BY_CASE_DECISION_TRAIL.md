# Case-by-case decision trail — five incidents

This is a **portfolio reconstruction** of the decisions in my 2026 report, not a timestamped forensic activity log. Every case started with two ChatGPT and two Gemini outputs. I then compared the answer against independently identified records and kept the uncertainty when the evidence stopped.

## 1. Mackay Sugar — don't confuse a threat-group profile with this breach

**Question:** Could I confirm the attacker, attack chain and financial loss from the AI-generated reports?

**What I tried:** Compared the model responses with Mackay Sugar's own incident updates, ABC reporting and general threat intelligence. I looked at where each model was drawing the line between reporting and estimation.

**Where the reasoning failed:** Gemini was relatively confident about *The Gentlemen* and their methods; some sources described that group's broader capabilities but did not establish how this particular breach unfolded. Gemini's later **A$12–20m** estimate was not a reported actual loss. ChatGPT presented **A$8.9m** weekly throughput exposure and **A$20.8m** revenue-equivalent activity under different assumptions, but those were still **calculations**, not measured cost.

**Decision:** Separate confirmed operational disruption, plausible attribution, benchmark exposure and actual confirmed loss. Leave incident-specific cost unresolved.

[Case analysis](01_Mackay_Sugar.md) · [Original comparison page](../03_ORIGINAL_COMPARISON_TABLES/04_Mackay_Sugar_Comparison_Page.png) · Report pp. 4–6.

## 2. UWA — exposed credentials do not identify the exposure mechanism

**Question:** Could the AI show how the Callista credentials were leaked and prove what controls failed?

**What I tried:** Used UWA's official incident notice and cyber framework wording to check the model's claim that a repository or deployment script exposed a secret.

**Where it failed:** The official statement established **unintentional online credential exposure**, but not a particular public repository, script or missing secret-scanning control. Gemini also added a **A$2.5–4m** organisation-specific figure without a matching official total.

**Decision:** Record the credential exposure, leave the mechanism unknown, and treat “ISO-based framework” as **alignment**, not proof of a current whole-organisation certificate.

[Case analysis](02_University_of_Western_Australia.md) · [Original comparison page](../03_ORIGINAL_COMPARISON_TABLES/07_University_of_Western_Australia_Comparison_Page.png) · Report pp. 7–8.

## 3. NSW Treasury — detection occurred, so what was actually absent?

**Question:** Did the public account show that a specific detection or data-loss-prevention system failed?

**What I tried:** Compared government statements about detected activity and police action with the models' detailed explanations.

**Where it failed:** Gemini described an absence of DLP/UEBA and introduced an **A$5–9.8m** cost estimate that the cited material did not support. The public account showed **monitoring detected the activity**, not that monitoring was absent.

**Decision:** Describe an insider-related suspected transfer and maintain uncertainty about internal control coverage, detection sequence and actual costs. Consider residual exposure without inventing deficiencies.

[Case analysis](03_NSW_Treasury.md) · [Original comparison page](../03_ORIGINAL_COMPARISON_TABLES/09_NSW_Treasury_Comparison_Page.png) · Report pp. 9–10.

## 4. youX — reliable primary documents changed the model conclusion

**Question:** What could the court and company records establish about the ransom, cost, certification and later regulator status?

**What I tried:** Cross-checked model statements with the NSW Supreme Court decision and youX's company update, and inspected how the Website Planet report was cited.

**Where it failed:** Gemini proposed **A$7.3–12.5m** in one run and **A$18–35m** in the next, neither supported as actual losses. One run mischaracterised a reported **S3** exposure as an exposed **MongoDB** system. The later run also contradicted the company's **ISO 27001 recertification** language.

**Decision:** Use primary legal/company records for the established result: no ransom paid, no verified total incident cost and a qualified certification timeline. Preserve information gaps and disputed claims.

[Case analysis](04_youX.md) · [Original comparison page](../03_ORIGINAL_COMPARISON_TABLES/11_youX_Comparison_Page.png) · Report pp. 11–12.

## 5. Prosura — don't attribute a partner's regulatory obligations to the incident organisation

**Question:** Could the model establish the actual impact, exact affected-person count, certification and root cause?

**What I tried:** Read ABC and company information against APRA obligations and other regulatory sources, then compared repeated responses.

**Where it failed:** Gemini produced **A$7–11.5m** in one run without a verified actual cost, then removed the cost but asserted further control problems in the next. Some references were missing URLs or misdescribed. Material about an affiliated insurance entity did not establish a Prosura-specific **CPS 234 certification**.

**Decision:** Keep confirmed disclosure separate from unverified financial, technical or certification claims. The organisation's AFSL is not a cybersecurity credential.

[Case analysis](05_Prosura.md) · [Original comparison page](../03_ORIGINAL_COMPARISON_TABLES/13_Prosura_Comparison_Page.png) · Report pp. 13–14.

## Pattern I noticed across the cases

The most difficult mistakes were not obvious nonsense. They were **reasonable-sounding specifics** that exceeded what public evidence could support. The same error repeated across different incidents—exact dollar values, apparently standard technical weaknesses, and confident compliance labels. In the final analysis I treated these as hypotheses or unverified assertions, not findings.

For raw response text and source references, see the [full 80-page report](../04_FULL_INVESTIGATION/AI_Breach_Analysis_Full_Report_80_Pages.pdf), especially pp. 19–80.
