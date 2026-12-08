# Analyst investigation journal — from first AI output to defensible findings

**Project:** AI reliability in reporting five Australian cybersecurity incidents  
**Analyst:** Subha Tasnia  
**Evidence base:** [Complete 80-page investigation](../04_FULL_INVESTIGATION/AI_Breach_Analysis_Full_Report_80_Pages.pdf), especially pp. 3–18; preserved original model responses, pp. 19–80.  
**Provenance:** This journal was assembled for the portfolio in December 2026 by organising the decisions, disagreements and reflections already documented in the report. It is **not** a dated laboratory log or a claim that every step was recorded contemporaneously.

## 1. The problem I wanted to test

When an AI system produces a confident cybersecurity report, it can sound credible even if it mixes real disclosures with a plausible but unproven technical explanation. A polished answer may give exact costs, root causes or certification statements without showing a supporting primary source. The question was not simply “Which model writes better?” It was **whether its output could survive evidence checks before informing a cybersecurity or management decision**.

I selected five publicly reported Australian incidents: Mackay Sugar, the University of Western Australia (UWA), NSW Treasury, youX and Prosura. I deliberately tested two AI systems, not one, so I could see whether the same question led to consistent evidence and whether repeating a prompt changed the findings.

## 2. What I actually tested

- Used **ChatGPT High** and **Gemini Flash**, with **two responses per model for each incident**: five incidents × two models × two runs = **20 outputs**.
- Compared the claims each system made about dates, affected assets, threat mechanisms, actual losses and penalties, security standards and remediation.
- Checked source **existence, identity, date, retrievability and claim-level support**. A citation was not counted as reliable just because its title looked relevant or the URL resolved.
- Compared **within-model consistency** (run 1 versus run 2) and **between-model consistency** (ChatGPT versus Gemini).
- Looked separately at writing quality, speed and readability. Those features matter to readers, but they cannot substitute for factual support.
- Preserved **the original responses** in the full report appendix rather than silently correcting AI-generated text after verification.

The configurations were unequal: **ChatGPT High** versus **Gemini Flash**. The observed difference in speed cannot be generalised to all versions of these services. The final report notes that I considered Gemini Extended Thinking, but did not add it because that would change the prescribed test design (pp. 15–16).

## 3. My investigation log: what worked, what failed, what changed

| Investigation point | Initial output / observation | What I checked or challenged | Decision after reviewing the evidence |
|---|---|---|---|
| **Mackay Sugar — attribution** | AI could produce a technically plausible story using publicly known capabilities of *The Gentlemen* ransomware group | Compared general threat-intelligence reports with **Mackay-specific** disclosures. Some material described the group's usual tactics, not verified actions in this incident | Kept the possible technique as **context**, not as a confirmed attack chain (pp. 4–6) |
| **Mackay Sugar — costs** | ChatGPT produced different revenue/throughput exposure calculations; Gemini supplied a later **A$12–20m** range | Asked whether these figures were the organisation's **measured incident loss** | Retained clearly labelled illustrative figures as estimates only; rejected unsupported cost as an established fact (pp. 4–6) |
| **UWA — cause** | Gemini suggested that exposed credentials came from a public repository or deployment script and inferred missing secret scanning | Checked the official UWA incident notice: it said credentials were **unintentionally exposed online**, not how that happened | Did not convert a possible technical mechanism into a finding; flagged root cause as unresolved (pp. 7–8) |
| **NSW Treasury — controls** | Gemini suggested missing DLP/UEBA and a **A$5.0–9.8m** impact estimate | Checked government disclosures for evidence about monitoring, technical controls and financial loss | Confirmed the publicly described insider-related event; did not claim DLP/UEBA absence or an actual quantified cost (pp. 9–10) |
| **youX — legal evidence** | Gemini proposed different multimillion-dollar cost ranges and inconsistent ISO/OAIC conclusions | Cross-checked the **NSW Supreme Court decision**, company security update and the correctly attributed Website Planet report | Prioritised dated primary evidence. Rejected unsupported costs and certification conclusions; corrected the S3-versus-MongoDB confusion in the analysis (pp. 11–12) |
| **Prosura — regulatory obligations** | Model outputs mixed insurer obligations, general standards and company-specific claims | Distinguished Prosura's role from the insurance entity and checked what APRA, company materials and public reporting actually established | Did not present an AFSL or associated insurer's prudential obligations as a Prosura cybersecurity certification (pp. 13–14) |

These are **reasoning and verification failures in the generated reports**, not claims that I conducted tests against those organisations' production systems.

## 4. A citation check changed my view of “good research”

I noticed several different problems that can look the same at first glance:

1. **Missing direct URL** — a model gave a plausible bibliographic citation but nothing I could open directly. For example, the report records citation-only Gemini bibliographies in the Mackay runs and in youX Gemini run 2.
2. **Search-wrapper URL** — the link led to a Google search target rather than directly to the purported source. I identified these in **NSW Treasury Gemini run 2**, among other outputs.
3. **Misattributed or mistitled source** — the material may exist, but the model described its origin or title inaccurately. One example is **Website Planet/Fowler** being misidentified in the youX material.
4. **Real reference, wrong evidence** — a valid general ransomware or security article cannot prove a particular technique was used in a particular breach.
5. **Unsupported numerical precision** — a detailed cost breakdown sounded calculated but was not based on published company-specific figures.

I stopped treating “number of citations” as a useful proxy for correctness. My verification test became: **Can I retrieve the actual record, identify its scope, and point to where it supports this precise claim?**

The [Citation Audit Notebook](../03_ORIGINAL_COMPARISON_TABLES/Citation_Audit_Notebook.md) traces these outcomes back to specific cases and runs. Exact detailed references and response text remain in the full report.

## 5. The writing-quality trade-off I observed

In my testing, **Gemini Flash was generally quicker** and the segmented writing sometimes felt more engaging, approachable and thought-provoking. This is a qualitative reading impression, **not a measured empathy test**. It sometimes made a complicated story easier to scan, but the polished delivery could make speculative claims appear established.

**ChatGPT High was usually more formal and evidence-conscious**. I found its reports closer to the style expected in a conventional cybersecurity report, with clearer treatment of unknown costs and technical causes. However, the prose could be dense, slow to read and less natural in its transitions. Some answers still failed exact prompt constraints, and some references in either model were not directly usable. The original report found ChatGPT references generally more retrievable, but that is not a claim that every ChatGPT link worked. A well-written ChatGPT response was not automatically verified.

In the report, ChatGPT High generally took **about one to five minutes**, while Gemini Flash typically returned outputs **within seconds**. Those are observations from the particular configurations tested, not a benchmark of model families (report pp. 15–16).

I would not choose a system only for speed or tone. I would choose a workflow where the model proposes leads, a human checks primary evidence, unsupported claims are marked, and the final report states what remains unknown.

## 6. How my conclusion evolved

**Early interpretation:** Models were useful at quickly finding themes and building coherent narratives about a breach. Repeated runs appeared to make them more polished.

**The problems I encountered:** Repetition could improve the presentation but leave incorrect technical assertions intact; sometimes the second output introduced **more** unsupported precision. A good-looking bibliography could be hard to retrieve or irrelevant to its claim.

**My final position:** AI is a useful **first-pass research assistant**, especially for search ideas, synthesis and identifying lines of enquiry. It is not an independent evidentiary authority for breach cost, attack vector, security-control effectiveness or certification. Confidence must come from sourced, dated, case-specific records.

## 7. What I would do differently next time

- Create a claim-by-claim verification matrix **before** writing the management summary.
- Record direct URLs, source publication dates, claim support and evidence limits in one place.
- Compare models using equivalent reasoning configurations and a controlled time window, with repeated prompts and documented timing.
- Score **source accuracy** separately from **writing clarity and reader engagement**.
- Mark all unverified cost figures, technical chains and standards claims as **unknown or illustrative**, not factual.
- Preserve original outputs and a transparent edit trail so another reviewer can reproduce the decisions.

**Main lesson:** An analyst's responsibility is not to turn the most convincing AI story into a report. It is to decide **which parts of that story the evidence actually allows**.

**Read next:** [Case-by-case decision trail](../02_CASE_REVIEWS/00_CASE_BY_CASE_DECISION_TRAIL.md) · [Citation audit](../03_ORIGINAL_COMPARISON_TABLES/Citation_Audit_Notebook.md) · [Full original report](../04_FULL_INVESTIGATION/AI_Breach_Analysis_Full_Report_80_Pages.pdf).
