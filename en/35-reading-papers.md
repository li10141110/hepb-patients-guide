# Ch 35 · How a Patient Reads Papers

> I'm not a medical professional, but I've read hundreds of HBV papers. This chapter is about how I do it.

---

## A premise

You don't need to become an expert. You just need to **understand the key 20% of the content** — because the other 80% of technical detail doesn't affect your decisions.

**Goal:** Be able to figure out what a paper says, whether it's reliable, and whether it's relevant to you.

---

## Three main sources

**1. PubMed** — the central repository of medical papers
- https://pubmed.ncbi.nlm.nih.gov
- Free
- Keyword searches: "HBsAg loss", "HBV cure", "siRNA hepatitis B"

**2. ClinicalTrials.gov** — the clinical trial registry
- https://clinicaltrials.gov
- Free
- Lets you check: which drugs are in trials, recruitment status, readout timing

**3. bioRxiv / medRxiv** — preprints (not yet peer-reviewed)
- https://www.biorxiv.org / https://www.medrxiv.org
- Free
- Newest and fastest, but **not peer-reviewed** — read with caution

**Secondary sources:**

- **Society guidelines**: AASLD, EASL, APASL, and the Chinese Society of Hepatology
- **Conference abstracts**: AASLD and EASL annual meetings (usually open on the journal websites)
- **Company investor materials**: drug maker IR pages (freshest data disclosures)

---

## The structure of a paper

Most medical papers follow this format:

1. **Abstract** — 200-300 word summary
2. **Introduction** — background
3. **Methods** — how it was done
4. **Results** — what was found
5. **Discussion** — what it means, limitations
6. **References**

**80% of the information is in the Abstract. Read the Abstract first.**

---

## The 5-minute version of reading a paper

**Step 1 (30 seconds): Title + journal**

- Are the keywords in the title?
- Is it a high-impact journal?
- Is it a direction I care about?

**Step 2 (2 minutes): Abstract**

Look for 4 key points:
- **What drug was studied**
- **Who the population is**
- **What the primary endpoint is**
- **What the result is**

**Step 3 (1 minute): Figures and tables**

The key conclusions of a medical paper are usually in:
- **Figure 1** — patient flow diagram or mechanism of action
- **Figure 2-3** — main results data
- **Table 1** — baseline characteristics

**Step 4 (1 minute): Conclusion**

How do the authors themselves describe it? Conservative or aggressive?

**Step 5 (30 seconds): Limitations**

- How big is the sample? (< 50 = early stage)
- How long is the follow-up? (< 24 weeks = short)
- Is there a control group?

---

## 5 questions to judge reliability

**Q1: Journal quality?**

Top-tier (must-read):
- NEJM, Lancet, JAMA, Nature, Science, Cell

Hepatology specialty (must-read):
- Journal of Hepatology, Hepatology, Gut

Mid-tier:
- J Viral Hepatitis, Liver International, Aliment Pharmacol Ther

**Journal quality isn't the only criterion, but it's a good starting point.**

**Q2: Sample size?**

- < 10: lab or small case series
- 10-50: early clinical
- 50-200: Phase II
- 200-1000: Phase III
- \> 1000: large-scale

**The bigger the sample, the more reliable.**

**Q3: Is there a control group?**

- **RCT (randomized controlled trial)** — gold standard
- **Single-arm study** — no control, weak evidence
- **Observational study** — post-hoc analysis, possible bias

**Q4: What's the primary endpoint?**

The key is whether the **primary endpoint** has clinical meaning:
- ✅ HBsAg negative 24 weeks after stopping treatment = strong
- ⚠️ HBsAg drop at end of treatment = medium
- ❌ Only HBV DNA drop = weak

**Q5: Who funded it?**

- Government / national grants → relatively independent
- Drug company → possibly biased, but the data itself still needs to be examined

**It's not that drug-company-funded work should be ignored, it just means you should keep an extra eye out.**

---

## Quickly judging "is this relevant to me"

Look at two things:

**① The study population**

- Am I HBeAg+ or -?
- Am I genotype B/C?
- What range is my HBsAg quantitation in?
- What's my age and gender?

Check the enrollment criteria. If they're **completely different from you**, the conclusions may not apply.

**② The primary endpoint**

What do I care about?
- Off-therapy durability? Check if that's the primary endpoint
- HBsAg seroclearance? Check the primary endpoint
- Side effects? Check the safety data

**"This paper shows 20% of patients achieved HBsAg seroclearance" — but you might not be in that 20%.**

---

## A real example

This is a real paper: *Phase 3 Results of Bepirovirsen Treatment for Chronic Hepatitis B Virus Infection*, [NEJM 2026;394:2395-406](https://doi.org/10.1056/NEJMoa2515131).

**The 5-minute read:**

1. **Title** — Bepirovirsen phase 3 results, in NEJM. **Must-read**.
2. **Abstract** —
   - Drug: Bepirovirsen 300 mg weekly (extra doses in the first two weeks), 24 weeks
   - Population: adults stable on nucleoside therapy, **no cirrhosis**, HBsAg **100–3000**
   - Primary endpoint: HBsAg negative + DNA undetectable 24 weeks after stopping **all** drugs
   - Result: **20% and 19%** in the two trials, **0%** on placebo
3. **Subgroups** — 25–28% with HBsAg ≤ 1000; only 5–10% at 1000–3000
4. **Safety** — ALT above 3 × in 24%; platelets below 100 × 10⁹/L in about 10%
5. **Limitations** — only 8% were HBeAg positive; GSK designed and analyzed the trials itself; no data beyond week 72 at the time

**After 5 minutes, you can answer:**
- About 1 in 5 of the people enrolled reached functional cure; **4 in 5 did not**
- If your HBsAg > 3000 or you have cirrhosis, this result **doesn't apply to you**
- Next, look up the long-term follow-up and the warnings on the label

---

## Chinese-English glossary: key terms

| English | Chinese |
|---------|---------|
| Chronic hepatitis B / CHB | 慢性乙肝 |
| HBsAg loss / seroclearance | 表面抗原转阴 |
| Functional cure | 功能性治愈 |
| Sterilizing cure | 彻底治愈 |
| Viral load | 病毒载量 |
| Reactivation | 再激活 |
| Reservoir | 病毒储库 |
| Off-therapy | 停药后 |
| Sustained response | 持续应答 |
| Nucleoside analog | 核苷类似物 |

---

## What to do when you don't understand something

**Don't understand a technical term?**
- Google: term + "intro" or "explain"
- Or ask ChatGPT/Claude: "explain XX in simple language"

**Don't understand the statistics?**
- Odds Ratio (OR) — >1 means "the event" happens more often, <1 less often. **Whether that's good or bad depends on whether the event is a cure or a death**
- Hazard Ratio (HR) — similar, but it also takes time into account
- P value — smaller is more significant, < 0.05 is generally considered "meaningful"
- 95% CI — confidence interval: how precise the estimate is. If the interval for an OR/HR **crosses 1**, you can't say the groups differ; the wider it is, the less certain

**You don't have to become a statistician. Just be wary of "borderline significance" claims when you read the conclusions.**

---

## A suggestion: build a "one paper per week" habit

Pick a direction you're interested in (say, siRNA) and read one paper for 5 minutes each week.

Six months in, you'll:
- Know the main players in the field
- Be comfortable with the core terms
- Keep up with the main progress
- Be able to have deeper conversations with your doctor

**This is how I got started.**

---

## 📍 Key Points

- Three main sources: PubMed, ClinicalTrials.gov, bioRxiv
- 5-minute paper read: title → Abstract → figures → Conclusion → limitations
- 5 reliability questions: **journal, sample size, control, endpoint, funding**
- Judge relevance to you: **look at the population + primary endpoint**
- When stuck: **Google + AI to help explain**
- **One paper a week, and in six months you're a pro**

---

**Further Reading**
- PubMed Central free full-text
- Cochrane Reviews (systematic review tutorials)

> Next chapter → [Ch 36 · How to Evaluate a "New Drug"](./36-evaluating-drugs.md)
