# Defending a Hospital Against Akira Ransomware

**A threat intelligence brief and security infrastructure plan, built end to end.**

I took one adversary — Akira, a ransomware-as-a-service operation actively targeting healthcare — and worked the problem the way a Security Infrastructure Engineer (SIE) would: verify the threat, map how it actually operates, assess what it would do to a specific hospital, design the controls, and present a 10-minute decision brief to a board.

Everything here is built from public reporting. No leak sites, no malware, no live testing.

---

## What I built

| Deliverable | What it is |
|---|---|
| **Part 1 — Research package** | Five steps: threat intelligence, ATT&CK and telemetry attack story, clinical and financial impact, risk rating, and the SIE control-gap analysis with a target architecture. |
| **Part 2 — Executive deck** | 13 main slides plus two technical appendices, speaker notes on every slide, timed for 10 minutes of delivery and 5 minutes of Q&A. |
| **Evidence pack** | The raw HHS OCR exports I verified names, dates and counts against, plus the exact rows I cited. |

The scenario: an MSSP (IronVale Security) briefing the CEO, CFO, board and CISO of a modeled regional hospital (Ellington Health Systems) on why Akira matters to them and what to approve.

---

## The part I care most about

Anyone can write "hospitals are targeted by ransomware." The harder, more useful thing is being precise about **what is confirmed and what is claimed.**

HHS OCR is a regulator: it records that an organization reported a breach, when, and how many individuals were affected. It does **not** name the attacker. So in this brief, every healthcare case is split into two separate statements:

- *Confirmed* — the breach, the dates, the affected-individual count, taken directly from the OCR export.
- *Claimed* — Akira's involvement, sourced to separate public reporting, with a stated confidence level and the caveat that no case-specific forensic confirmation was public in the sources I reviewed.

I also preserved a conflict rather than smoothing it over: one record reports **501** affected individuals in a structured field and **24,404** in the written narrative. Both are in the evidence file. I did not average them, pick the larger number, or quietly drop one.

That discipline is the actual skill on display here — not the slide count.

---

## How I worked

1. **Verified the victims.** Downloaded the HHS OCR Breach Portal's *Under Investigation* and *Archive* exports, matched named organizations to exact rows, and recorded retrieval timestamps and SHA-256 hashes so the evidence can be re-checked.
2. **Profiled the adversary.** Built the fact sheet from the joint CISA/FBI/HHS advisory (AA24-109A, updated November 2025), HHS HC3 guidance, and MITRE ATT&CK, keeping vendor aliases and the Conti question carefully qualified.
3. **Told the attack story in four techniques.** Initial access, defense impairment, credential access, and recovery inhibition — each with the observed Akira procedure, the telemetry source, a detection hypothesis, and a control.
4. **Assessed impact honestly.** Clinical consequences, HIPAA notification thresholds, a worked cash-flow example with labeled assumptions, and a do-not-pay recommendation.
5. **Designed the controls.** A gap-to-fix matrix tied to CIS Controls and DISA STIG settings, plus an editable before/after architecture separating care, administration and recovery.
6. **Built the deck.** Reworked it twice for audience after feedback — once for executive clarity, once for design discipline and density.


---

## Repository map

| Path | Contents |
|---|---|
| [`Akira_Capstone_Research.md`](Akira_Capstone_Research.md) | The full research package, assembled from the four step outputs. |
| [`Akira_Ransomware_Threat_Assessment_EHS_SIE.pptx`](Akira_Ransomware_Threat_Assessment_EHS_SIE.pptx) | The executive deck, with speaker notes. **This is the canonical version.** |
| [`Akira_Capstone_Final_Report.pdf`](Akira_Capstone_Final_Report.pdf) | PDF export for quick viewing without PowerPoint. |
| [`Threat_Intelligence_Analysis.md`](Threat_Intelligence_Analysis.md) | Step 1–2: adversary profile, verified healthcare cases, 20-source bibliography. |
| [`Attack_Telemetry_and_Detection.md`](Attack_Telemetry_and_Detection.md) | Step 3: four-technique breakdown mapped to Falcon, NG-SIEM and Splunk ES. |
| [`Impact_and_Risk_Assessment.md`](Impact_and_Risk_Assessment.md) | Step 4: clinical impact, HIPAA obligations, risk rating, top three recommendations. |
| [`SIE_Hardening_Recommendations.md`](SIE_Hardening_Recommendations.md) | Step 5: control-gap matrix, STIG/CIS settings, acceptance tests. |
| [`EHS_Security_Architecture_Diagram.svg`](EHS_Security_Architecture_Diagram.svg) | The editable before/after architecture diagram. |
| [`01_evidence/`](01_evidence/) | Raw OCR exports, cited rows, and retrieval notes with hashes. |
| [`Project_Plan.md`](Project_Plan.md) | The original scope, guardrails and pipeline plan. |



## Review it in five minutes

1. Open the **Final Report PDF** and read slides 2, 4 and 8. That's the argument: the decision, the evidence, the clinical consequence.
2. Open [`01_evidence/selected_rows.csv`](01_evidence/selected_rows.csv) and check the five OCR rows behind slide 4.
3. Read [`01_evidence/README.md`](01_evidence/README.md) to see the retrieval method and hashes.
4. Skim the speaker notes on slide 5 for how I handle technical detail without putting it on the slide.

---

## Considerations

- **Ellington Health Systems is a modeled scenario**, not a real client. The control gaps, risk rating and response timelines are planning assumptions, not findings from a live network.
- **Akira attribution is not forensically confirmed** for the healthcare cases shown. The brief labels confidence rather than implying certainty.
- **Financial figures are illustrative.** The cash-flow example uses labeled assumptions with instructions to replace them with real payer data.
- **No clinical harm was established** at the cited organizations. The brief says so rather than implying outages or injuries.


---

## Scope and safeguards

Public reporting only. I did not visit leak sites, download malware, or test any technique outside an authorized range. Technical detail in the brief is written for defenders — detection logic, telemetry mapping and configuration guidance — not as an attack guide.

---

*Built as an ECA Cohort 2 capstone on the Security Infrastructure Engineer track*
