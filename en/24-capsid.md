# Ch 24 · Capsid Assembly Modulators

> Making the virus build its shell wrong.

---

## The principle in one minute

Recall step ⑥ of the life cycle in Chapter 2, **assembly**: core protein (HBcAg) wraps around pgRNA and the polymerase to form a new capsid.

Capsid assembly modulators (CAMs) hit this step.

**Two families, two ways of doing it:**

**A. CAM-I (aberrant assembly, also called CAM-A in the literature)**
- Disrupts how core proteins fit together
- Result: **misshapen, non-functional shells**
- They can't wrap pgRNA, so replication stops
- Examples: GLS4, RO7049389 (Roche)

**B. CAM-E (empty)**
- Makes core proteins assemble faster, but **empty**
- The shells contain **no pgRNA**
- Replication stops + less cccDNA replenishment
- Examples: **ALG-000184** (new generation, see below), Bersacapavir (JNJ, stopped)

> ⚠️ **Correction**: Bersacapavir used to be listed here as a CAM-I. According to the classification in this [2025 review](https://pmc.ncbi.nlm.nih.gov/articles/PMC11925432/), it belongs to **CAM-E**.

Either way, the result is the same: **new virus can't be built, and the supply to the cccDNA pool is cut**.

---

## Why it's useful

What CAMs bring:

- **Cut replenishment** — stop new rcDNA from flowing back, so the cccDNA pool slowly shrinks
- **Work with existing NUCs** — no conflict, can be combined
- **Don't depend on immunity** — act directly on the viral machinery
- **Oral** — easy to stick with

**Weaknesses:**

- **Don't clear existing cccDNA** — they treat the symptom, not the root
- **Limited HBsAg decline** — only 0.2–0.8 log in 28-day data; not enough to cure alone
- **Limited effect alone** — must be combined

**So the CAM's role is "supply cutter," an important link in a combination.**

---

## Main candidates

### CAM-I family (aberrant assembly)

**GLS4** (HEC Pharm, China), **RO7049389** (Roche)
- GLS4 with ritonavir is in Phase III ([Pharnex, Feb 2025, in Chinese](https://www.pharnexcloud.com/zixun/sd_37714)); RO7049389 stopped at Phase II

### GST-HG141 (Cosunter, China) 📅

- A core protein modulator, added for people whose DNA still isn't fully suppressed on a nucleoside
- Phase II (published in *eClinicalMedicine*, August 2025): at week 24, DNA fell below the limit of detection in **82–84%**, versus 32% on the nucleoside alone
- **Phase III finished enrolling 578 people in February 2026** ([Sina Finance, Dec 2026, in Chinese](https://cj.sina.com.cn/articles/view/1801487174/6b60834602003bycw))
- Note: its aim is to **suppress the virus more completely**, not to cure

### The Assembly Biosciences series

- **ABI-H2158**: stopped in Phase II because of liver toxicity
- **ABI-4334** (newer): after Phase Ib, Gilead gave up its option in March 2026 and the company is looking for another partner ([Fierce Biotech, 2026-03-20](https://www.fiercebiotech.com/biotech/gilead-turns-down-chance-take-assemblys-phase-1-stage-hbv-antiviral))

### CAM-E family (empty shells) ⭐

**ALG-000184** (Aligos Therapeutics)
- **A new-generation CAM-E**, an oral prodrug of the highly active compound ALG-001075
- **In Phase II**, with one site at the **University Health Network (UHN) in Toronto**
- ⭐ **A double mechanism** that hits two links:

  **Mechanism ①: build "empty shells" (the main front)**
  - Drives core proteins to clump abnormally into **empty capsids with no genetic material inside**
  - Blocks pgRNA packaging and the reverse transcription that follows
  - Result: HBV DNA and HBV RNA fall by **several logs**

  **Mechanism ②: block new cccDNA (the second front)**
  - At high concentrations, stops mature capsids from delivering genetic material into the nucleus
  - Cuts off **de novo cccDNA** and reduces the pool's self-replenishment
  - Expected result: lower production of HBsAg, HBeAg and HBcrAg

- Advantage over CAM-I: presses on "new virus assembly" and "cccDNA replenishment" at the same time
- The weakness is the same as CAM-I: not enough to cure alone, must be combined

**Why ALG-000184 is worth following:**
- Its Phase II readout will be the most important clinical test of the CAM-E family
- If the data is good, CAM-E may become part of the next generation of combinations

**There are other candidates; check the latest details on ClinicalTrials.gov.**

---

## Effect: can ALG-000184 lower HBsAg?

### Published hard data (PMID 41554267, Lancet Gastroenterology & Hepatology, 2026)

These are 28-day monotherapy results from the Phase 1 trial (NCT04536337), **published after peer review**:

**Design:**
- 59 people with chronic hepatitis B, in dose groups of 10/50/100/300 mg versus placebo
- Multiple centers (Hong Kong, mainland China, Moldova, New Zealand, UK)
- Median age 37, 68% Asian

**HBV DNA suppression:**
- **3–4 log₁₀ decline** at every dose (10–300 mg)
- Of 23 HBeAg-negative people, **83% reached HBV DNA < LLOQ (< 10 IU/mL)**
- 100% reached HBV RNA < LLOQ

**HBsAg decline (the key question!):**
- Seen only in HBeAg-positive patients
- 100 mg group: 1 person fell by 0.5 log₁₀ IU/mL
- 300 mg group: **4 of 8 people fell by 0.2–0.8 log₁₀ IU/mL**
- HBeAg-negative patients: no meaningful HBsAg decline
- **HBcrAg: not reported in this study**

**Safety:**
- Well tolerated, no serious drug-related adverse events
- ALT rises 31% (drug) vs 18% (placebo)
- AST rises 25% (drug) vs 9% (placebo)
- No discontinuations, no deaths

### ⚠️ About the "96-week data"

You may have seen claims online that after 96 weeks of ALG-000184 300 mg alone, HBcrAg falls 3.5 log and 70% of patients see HBsAg fall ≥ 1 log. These data **have not yet been published in a peer-reviewed journal**. Aligos may have mentioned them in a conference talk or press release, but the exact numbers and patient groups need formal publication.

**Confirmed vs still to be confirmed:**

| Marker | Published (28 days) | Unpublished (96-week claims) |
|------|-------------|-----------------|
| HBV DNA | ✅ 3–4 log decline | 100% < LLOQ |
| HBV RNA | ✅ 100% < LLOQ (HBeAg-negative) | All undetectable by week 52 |
| HBsAg | ✅ 0.2–0.8 log (some patients) | 70% ≥ 1 log, maximum 1.5 log |
| HBcrAg | ❌ Not reported | 100% ≥ 1 log, maximum 3.5 log |

### Bottom line: can ALG-000184 lower HBsAg?

**Yes, but not by much.**

The published 28-day data show HBsAg falling 0.2–0.8 log in some HBeAg-positive patients. That:
- ✅ Shows CAM-E **isn't completely without effect on HBsAg** (part of the old view is overturned)
- ❌ Is still far from "functional cure" (which needs HBsAg loss)
- 🔑 Leaves the key question: does it add up when combined with siRNA/ASO?

### What the Phase 2 trial B-SUPREME will tell us

> 📅 **April 2026**: the first interim analysis didn't trigger the "futility" stopping line. The monitoring committee advised enlarging the HBeAg-negative group from the original plan to 100 people, and the FDA granted Fast Track status. **The efficacy data are still blinded and unpublished** ([Aligos press release, 2026-04-14](https://investor.aligos.com/news-releases/news-release-details/aligos-therapeutics-announces-first-interim-analysis-results)).

The trial now running, **B-SUPREME (NCT06963710)**, is the key one:
- **200 patients, 48 weeks of ALG-000184 alone vs TDF**
- Started in 2025, primary results expected in 2027
- More than 50 centers worldwide, including **Toronto, Vancouver and Edmonton**
- Primary endpoint: HBV DNA < LLOQ (10 IU/mL)

The 48-week data will tell us **whether longer treatment brings HBsAg/HBcrAg down further**.

---

## A cautionary tale: JNJ-56136379 (Bersacapavir)

Bersacapavir was once the most promising CAM. **Janssen stopped its development in 2022.**

Why:
- Results from the **Phase IIb** (not Phase III) trials REEF-1 and REEF-2 were disappointing
- REEF-2: after 48 weeks of siRNA + Bersacapavir + nucleoside, **nobody** reached functional cure off treatment ([REEF-2](https://air.unimi.it/handle/2434/1157595))
- REEF-1: in the arm with Bersacapavir added, fewer people met the stopping criteria (9%) than with siRNA alone (16–19%) ([2025 review](https://pmc.ncbi.nlm.nih.gov/articles/PMC11925432/))

**Lessons:**

- CAMs can't cure on their own
- They **have to** be paired with immune modulation
- Combinations and their order need careful design

**This failure made the whole field rethink the role of CAMs: they may help, but they aren't sufficient.**

---

## CAM-I vs CAM-E, a closer look

How the field sees the two families is changing with the data:

- **CAM-E (empty)** — 96-week data on ALG-000184 were presented at the 2025 AASLD meeting and suggest HBcrAg and HBsAg also fall. They haven't been published after peer review, so they are "promising," not "proven"
- **CAM-I (aberrant)** — also lacks evidence of cure after stopping

**Neither has shown "cure after stopping" yet.** Which is better will have to wait for Phase II/III.

---

## Side effects and safety

Common side effects of CAMs:
- **Stomach upset** — nausea, diarrhea
- **ALT rises** — need monitoring
- **Rash** — more common with some structures
- **Liver toxicity** — has ended the development of some candidates (such as ABI-H2158)

### ALG-000184 safety data (28 days, published)

- **No serious drug-related adverse events**
- **Nobody stopped because of toxicity**
- ALT rises: 31% (drug) vs 18% (placebo), mostly mild
- AST rises: 25% (drug) vs 9% (placebo)
- High uric acid: 10% (drug) vs 18% (placebo)

Well tolerated. Safety data from the 96-week extension haven't been published.

---

## Which combination makes the most sense

On current evidence:

**Where CAMs fit best**:
- **Added on top of NUC + siRNA**
- For **deep viral suppression** (lower pgRNA and HBV RNA)
- With immune modulation (vaccine or PD-1)
- For 24–48 weeks

**What you'd hope for**:
- Fast, deep HBV DNA suppression
- HBV RNA down to undetectable
- A slowly shrinking cccDNA pool
- A window for the immune system to take over

---

## Looking ahead

The CAM field is being **repositioned**:

- **No longer expected to cure alone**
- A key link in "deep virological suppression"
- The "supply cutter" in combinations

**What to expect in 5–10 years:**

- At least one CAM approved (as part of a combination)
- Phase III results for Chinese drugs such as GST-HG141 and GLS4
- More mature data on combinations with siRNA and immune drugs

---

## 📍 Key Points

- CAMs disrupt **capsid assembly** and cut cccDNA replenishment
- Two families: **CAM-I** (aberrant) vs **CAM-E** (empty)
- ⭐ **ALG-000184** (pevifoscorvir sodium) is the most closely watched CAM-E, now in Phase 2
- **Published data (28 days, PMID 41554267)**: HBV DNA down 3–4 log; HBsAg down 0.2–0.8 log in some HBeAg-positive patients
- **The 96-week data (claimed HBsAg −1.5 log, HBcrAg −3.5 log) have not been peer-reviewed**; wait for them
- **B-SUPREME Phase 2 (NCT06963710)**: 200 people, 48 weeks alone vs TDF, readout in 2027, 50+ centers including Toronto and Vancouver
- Bersacapavir (JNJ, also a CAM-E) stopped at Phase IIb. CAMs aren't enough by themselves
- Role: **the "supply cutter" in combinations**. HBsAg falls only a little, so it needs siRNA/ASO alongside

---

**Further Reading**
- Aligos Therapeutics. *ALG-000184 (pevifoscorvir sodium) monotherapy in participants with chronic HBV infection: a phase 1, multicentre, randomised, dose-escalation study.* Lancet Gastroenterol Hepatol. 2026. PMID: 41554267
- Aligos Therapeutics. *The Discovery and Preclinical Profile of ALG-000184.* PMID: 39575679
- B-SUPREME Phase 2: ClinicalTrials.gov NCT06963710
- Phase 1 SAD/MAD: ClinicalTrials.gov NCT04536337

> Next chapter → [Ch 25 · Entry Inhibitors and Bulevirtide](./25-entry.md)
