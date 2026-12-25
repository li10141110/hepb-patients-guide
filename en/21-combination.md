# Ch 21 · Why the Future Is Combination Therapy

> Single drugs can't beat HBV. That's already an industry consensus.

---

## Lessons from HIV

Before 1996, single-drug HIV regimens failed at very high rates. The virus mutated too fast. Any one drug hit resistance within a few months.

That year, the "**cocktail therapy**" (HAART) arrived. **Three drugs at once, so the virus couldn't mutate around all of them at the same time.**

HIV went from "death sentence" to "chronic disease."

**HBV is now walking down the same path.**

---

## Why hitting one step isn't enough

Look back at the viral life cycle in Chapter 2. You'll see that **HBV has 7 points that can be attacked**. But each drug only hits one:

- Nucleos(t)ide analogs → reverse transcription
- Interferon → transcription + immunity
- siRNA/ASO → mRNA
- Capsid inhibitors → assembly
- Entry inhibitors → cell entry
- Therapeutic vaccines → immunity
- CRISPR → cccDNA

**Every single point has a "bypass channel":**

- NUCs suppress replication, but cccDNA is still transcribing HBsAg
- siRNA drops HBsAg, but after stopping, mRNA rebounds
- Immunotherapy activates T cells, but antigen pressure exhausts them again

**Only by hitting multiple points at once and waking up immunity can you actually achieve "off-treatment cure."**

---

## Three design ideas for combination therapy

**A. Multi-point antiviral**
- NUC + siRNA/ASO + Capsid inhibitor (the REEF-2 trial already suggests this route isn't enough by itself)
- Goal: suppress the virus from all sides, reduce antigen
- Style: **"stifle it"**

**B. Antiviral + immune modulation**
- NUC + siRNA + therapeutic vaccine/PD-1
- Goal: drop antigen pressure, wake up immunity
- Style: **"unload + wake up"**

**C. Full-scale bombing**
- NUC + siRNA + Capsid + immunity
- Goal: multi-pronged attack
- Style: **"cocktail"**

**Type B combinations get the most attention now**, and most are still in Phase II.

---

## Why "antiviral + immunity" is the core

You can suppress the virus as hard as you want. If the **immune system is still in a tolerant state**, stopping treatment leads to rebound.

For a real cure, you need to:

> **Lower antigen pressure while getting T cells to recognize HBV again.**

Think of it like giving a tired soldier rest + tactical training. Rest (lowering antigen) has to come first, then training (immune activation) can actually work.

**That's why the most promising regimens usually look like:**

1. **First** NUC + siRNA/ASO to drop HBsAg (4-24 weeks)
2. **Then** therapeutic vaccine / PD-1 to retrain the immune system (24-48 weeks)
3. **Finally** stop treatment, let the immune system take over long-term control

---

## Specific combinations (as of December 2026)

> 📅 Most of the combinations in the old version have been stopped, redirected or changed hands. This is the checked status.

**Approved: nucleoside + Bepirovirsen (ASO)**
- Strictly speaking, this is already a two-drug combination
- 19% functional cure in Phase III (see [Ch 23](./23-aso.md))

**Approved in China: nucleoside + Pegbing (long-acting interferon)**
- Approved October 2025, see [Ch 17](./17-interferon.md)

**GSK: siRNA (daplusiran/tomligisiran, formerly JNJ-3989) → then Bepirovirsen**
- Phase IIb B-United (NCT06537414); recruitment closed, results not out yet ([GSK study register](https://www.gsk-studyregister.com/trials/218309))
- The idea: use the siRNA to push HBsAg down first, so more people enter Bepirovirsen's effective range

**Roche: Xalnesiran (siRNA) + Peg-IFN or a TLR7 agonist**
- Phase II, HBsAg loss 24 weeks after stopping: 23% with Peg-IFN, 12% with Ruzotolimod, 3–7% with neither
- Loss was seen **only** in people with baseline HBsAg < 1000 ([Healio on the NEJM paper](https://www.healio.com/news/gastroenterology/20250121/chronic-hbv-treatment-with-xalnesiran-plus-immunomodulator-confers-highest-hbsag-loss))

**Vir: Elebsiran (VIR-2218) + Tobevibart (VIR-3434) ± Peg-IFN**
- Phase II MARCH: functional cure 4% (2/51); 10% (3/30) with Peg-IFN
- The company says it won't run a hepatitis B Phase III without a partner ([Vir press release, May 2025](https://investors.vir.bio/news/news-details/2025/Vir-Biotechnology-Announces-Preliminary-24-Week-Post-End-of-Treatment-Data-for-Tobevibart-and-Elebsiran-Combinations-in-Chronic-Hepatitis-B-From-the-MARCH-Study/default.aspx)). It now focuses on **hepatitis D**

**Brii / Vir: Elebsiran + BRII-179 (therapeutic vaccine) + Peg-IFN** 📅
- Phase II ENHANCE (147 people, randomized, baseline HBsAg 100–3000): HBsAg loss **17.3%** 24 weeks after stopping, versus 6.1% with Peg-IFN alone
- Phase II ENRICH (148 people, single arm): **32.4%**
- Source: [HCPLive, 2026-11-06](https://www.hcplive.com/view/triple-therapy-more-than-doubles-hbsag-loss-vs-peginterferon-in-hbv), conference data
- This is some of the best evidence so far for "drop antigen + wake immunity"

**Cosunter (广生堂): GST-HG131 + GST-HG141 + nucleoside (all oral)** 📅
- GST-HG131 is an oral HBsAg inhibitor; in Phase II it lowered HBsAg by 0.9 log on average at 12 weeks
- GST-HG141 is a core protein modulator; as an add-on it is in Phase III, with 578 people enrolled by February 2026
- The triple combination is in Phase II. Source: [Sina Finance, Dec 2026, in Chinese](https://cj.sina.com.cn/articles/view/1801487174/6b60834602003bycw)

**Failed: siRNA + capsid inhibitor (REEF-2)**
- HBsAg fell about 1.9 log, but **nobody** reached functional cure after stopping ([REEF-2](https://air.unimi.it/handle/2434/1157595))
- Lesson: **"stifling" the virus without waking the immune system isn't enough**

---

## An idealized pathway

If we drew out the "dream regimen":

```
Phase 1 (0-12 weeks):
  NUC + siRNA/ASO baseline
  → HBV DNA + HBsAg both drop

Phase 2 (12-36 weeks):
  + Capsid inhibitor
  → Cut off resupply, cccDNA pool slowly shrinks

Phase 3 (36-48 weeks):
  + Therapeutic vaccine or PD-1
  → Immune system retrained

Phase 4 (48+ weeks):
  Stop treatment, observe
  → Immunity holds, HBsAg stays negative, functional cure achieved
```

**No Phase III trial is testing a four-stage regimen like this. It is only an idea.** The closest are Phase II sequential trials such as B-United (siRNA followed by ASO).

**Key questions:**
- How long? 12 months? 24 months?
- Is cumulative side-effect load manageable?
- What's the post-treatment maintenance rate?
- Cost?

---

## Challenges

There are still some big pitfalls on the road to combination therapy:

**① Stacked side effects**
- Multiple drugs together may amplify adverse reactions synergistically
- Especially with immune modulation added, liver injury risk needs close monitoring

**② Complex trial design**
- Too many combinations, can't test them all
- Each combo needs 200-1000 people
- **Cross-company cooperation is also hard.** Combining drugs from different companies runs into commercial and IP barriers

**③ High cost**
- Single drugs are already expensive, combos even more so
- **How to make it affordable for 240 million patients globally is a must-answer question**

**④ Defining "off-treatment success"**
- How long counts as success? 1 year? 5 years? Lifetime?
- How do you evaluate reliability of "long-term immune control"?

---

## China's role

China is catching up fast in combination therapy:

- **AusperBio AHB-137** (ASO): Phase III finished enrolling more than 570 people in December 2025 ([AusperBio press release, 2025-12-22](https://www.prnewswire.com/news-releases/ausperbio-completes-patient-enrollment-in-phase-iii-aushine-study-of-ahb-137-for-chronic-hepatitis-b-302647929.html))
- **Hengrui HRS-5635** (siRNA): Phase III under way, expected to finish in 2028 ([36Kr, 2026](https://eu.36kr.com/en/p/3852263194121219))
- Chia Tai Tianqing, Qilu, Ribo and others also have siRNA programs
- Several domestic Phase III projects are moving forward
- **Large Chinese patient base is a key resource for global combination trials**
- Many universities and institutes are doing basic research

**In the next 5-10 years, we may see a China-led combination regimen get approval.**

---

## A patient's-eye view

If you're a patient stable on NUCs, combination therapy means:

- **Don't stop treatment.** Not unless you're in a clinical trial
- **Watch ClinicalTrials.gov** for trials that fit you
- **Ask your doctor** whether any Phase III trials are recruiting in your city
- **Get your HBsAg quantitation measured.** Bepirovirsen is approved for ≤ 3000, and many trials require < 3000 or < 1000

**In the coming years, if a combination regimen gets approved, whether you can use it depends on:**
- Your baseline status
- Your doctor's willingness
- Insurance coverage
- Drug availability

**Prepare on these points and you'll be among the first to benefit.**

---

## 📍 Key Points

- **Hitting one step doesn't cure most people**; even Bepirovirsen is used on top of a nucleoside
- Three combination approaches: multi-point antiviral / antiviral + immunity / full-scale
- **"Drop antigen + wake immunity"** is the mainstream path
- Key combo: **NUC + siRNA/ASO + immunity** (vaccine or PD-1)
- Challenges: stacked side effects, trial design, cost, off-treatment definitions
- China is catching up fast
- **What patients can do: don't stop treatment, keep HBsAg low, watch trials**

---

**Further Reading**
- Fanning GC. et al. *Therapeutic strategies for HBV cure*. Nat Rev Drug Discov. 2019

> Next chapter → [Ch 21.5 · Drug map](./21.5-drug-map.md), then [Ch 22 · siRNA](./22-sirna.md)
