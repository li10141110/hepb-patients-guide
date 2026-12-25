# Ch 28 · CRISPR and Gene Editing

> Is a true "root-and-branch" cure possible?

---

## CRISPR in one minute

CRISPR/Cas9 = **"gene scissors."**

**How it works:**

1. A "guide RNA" (sgRNA) leads the Cas9 protein to a target DNA sequence
2. Cas9 **cuts both strands of DNA** at that spot
3. The cell tries to repair it, usually leaving a **frameshift mutation** → the gene stops working

**In hepatitis B:**

- The sgRNA is designed to recognize **cccDNA** or **integrated HBV DNA**
- Cas9 cuts them
- HBV can no longer make any protein

**In theory, gene editing is the only class today that can "directly remove" cccDNA.**

---

## Why it has more hope of a "complete cure" than other drugs

Back to Chapter 7:

- siRNA/ASO only "make mRNA disappear"; cccDNA is still there
- Capsid inhibitors only "cut the resupply"; cccDNA is still there
- Immunotherapy only "lets infected cells die"; not every one does

**Only gene editing goes straight for cccDNA.**

If:
- cccDNA is cut → it can't be transcribed → viral expression stops
- Integrated DNA is cut → HBsAg stops too

In theory, one successful treatment could make the virus **disappear from the body**.

That's what is called a **sterilizing cure** or **virological cure**.

---

## Four real-world challenges

**① Delivery**

The CRISPR system has to be **delivered into the nucleus of hepatocytes**. This is the biggest problem.

The main delivery tools:
- **AAV (adeno-associated virus)** — several AAV gene therapies are on the market, but the cargo space is limited and it triggers immunity
- **LNP (lipid nanoparticles)** — the technology behind COVID mRNA vaccines, possibly the first choice
- **Electroporation** — for treatment outside the body, not suited to the liver

**LNP + mRNA-Cas9 is the combination with the most support right now.** Intellia's clinical experience using LNP to edit liver genes in the body (for transthyretin amyloidosis) is the reference.

**② Off-target cuts**

Cas9 may cut in the wrong place: the host genome.

- If it hits an irrelevant gene: mostly harmless
- If it hits a tumor suppressor gene or an oncogene: **it could cause cancer**

Safety requirements are extremely strict. Every potential cutting site has to be checked.

**③ Coverage**

cccDNA is spread across **billions of hepatocytes**. How many can CRISPR reach?

- LNP delivery efficiency is around 5–30%
- So one treatment might reach only some of the cells
- **The remaining cccDNA could spread again**
- **Several treatments may be needed**

**④ Immune reaction**

The Cas9 protein comes from bacteria, so people may make **anti-Cas9 antibodies**:

- Repeat doses work less well
- Some people already have immunity to it, which makes it harder

---

## Progress in the clinic so far

**Precision BioSciences: PBGENE-HBV (ARCUS)** ⭐

- ARCUS is a **homing endonuclease**. It is **not Cas9** and needs no guide RNA (the old version called it a "modified Cas9," which was wrong)
- mRNA is delivered in LNPs; it cuts cccDNA and also inactivates integrated DNA
- 📅 **It is in a Phase I human trial**, ELIMINATE-B (NCT06680232). Reported at the AASLD meeting in November 2026 ([Precision press release, 2026-11-05](https://investor.precisionbiosciences.com/news-releases/news-release-details/precision-biosciences-announces-late-breaking-pbgene-hbv-data)):
  - 25 patients, 59 doses in total
  - HBsAg fell in all 24 evaluable patients, by nearly 94% at most
  - **Paired liver biopsies in two patients: cccDNA down about 10-fold and 35-fold**
  - Infusion reactions were the main side effect; no serious adverse events in the selected dose group; one ALT rose temporarily to 306
  - Phase II, ELIMINATE-B2, is planned to start dosing in the first quarter of 2027

**How to read this?** It's one of the few public reports of a clear fall in cccDNA in human liver tissue, which matters a lot. But **only 2 people had biopsies, the statement doesn't report HBsAg loss in anyone, and the data come from the company and haven't been peer-reviewed.** It's still a long way from a "cure."

**Tune Therapeutics: TUNE-401 (epigenetic silencing)** ⭐ 📅

- **It doesn't cut DNA.** It adds methylation marks to cccDNA and integrated DNA, like putting a "lock" on them
- Given into a vein in LNPs. In Phase Ib/IIa in New Zealand, Hong Kong and Moldova
- At the EASL meeting in May 2026 ([Tune press release, 2026-05-30](https://businesswire.com/news/home/20260530052195/en/Tune-Therapeutics-Presents-Positive-Phase-1b2a-Proof-of-Concept-Data-on-TUNE-401-a-First-in-Class-Epigenetic-Silencer-for-Patients-with-Hepatitis-B-at-EASL-2026)): viral markers fell in everyone in the higher-dose groups; 3 of 5 HBeAg-positive people lost HBeAg; after a single dose, the longest suppression seen so far was 17 months
- Side effects were mostly infusion reactions and temporary rises in liver enzymes
- Phase II could start at the end of 2026 at the earliest
- **Limits**: company data, very few people, no biopsy data, no functional cure reported

**Why is it worth following?** Not cutting DNA should in theory be safer than "scissors." Whether the "lock" stays locked will take time to prove.

**Excision BioTherapeutics**
- Has developed a CRISPR drug against HIV
- Might expand to HBV

**Research in China**
- Several labs are working on it, mostly preclinical

**Overall: gene editing for hepatitis B has moved from preclinical work into Phase I and is about to enter Phase II. Approval is probably still 5–10 years away (my guess).**

---

## Base editing

CRISPR has a more "refined" relative: **base editing**.

- It doesn't cut the DNA. It **precisely rewrites one base**
- For example, C to T
- In theory, safer

**In HBV:**
- Target key control regions of cccDNA
- **Inactivate** HBV genes instead of **cutting** them
- Lower the risk of large chromosome rearrangements

**Base editing + LNP delivery** may become the safest "precision cure."

**Main research groups: the Broad Institute, Beam Therapeutics and others.**

---

## Prime editing: another direction

Prime editing goes a step beyond base editing: **it can make small insertions, deletions and replacements**.

In theory it could:
- Precisely change several sites in cccDNA
- Or change key regions of integrated DNA

**It's still exploratory and a long way from hepatitis B clinics.**

---

## The safety framework for CRISPR

Regulators will be extremely strict about CRISPR for hepatitis B:

- **Off-target rates have to be shown to be very low**
- **Long-term genome stability has to be assessed**
- **Tumor risk has to be ruled out**
- **Trials will need to be large, with long follow-up** (10 years or more)

That's why CRISPR moves slowly: **the technology isn't the only issue. The bar for proving safety is extremely high.**

---

## A question of values: is an extreme result worth an extreme price?

CRISPR for hepatitis B faces a basic choice:

- **If it could "cure completely in one go,"** even a 0.1% rate of severe side effects might be worth it
- **If it only "partly cures,"** existing functional cure regimens may be good enough, and there's no need to take on CRISPR's risk

**The core question: can CRISPR give a better result than functional cure, one worth the risk of gene editing?**

There's no answer yet. **Clinical data will have to tell us.**

---

## The patient's view

**Within 5 years:**
- You won't use it unless you join a clinical trial

**Within 10 years:**
- There may be a few early approvals
- Most likely for "special groups + limited indications"
- Very high prices; existing gene therapies cost $1 million and up

**Within 20 years:**
- If enough safety data builds up, it may enter routine use
- Alongside other treatments, as one option for a "complete cure"

**If you reread this book in 20 years, the CRISPR chapter should be one of the most heavily updated.**

---

## My judgment

CRISPR is **the most exciting and the most debated direction in hepatitis B**.

- **Hope**: it looks like the technology most likely to lead to complete eradication
- **Risk**: delivery, off-target cuts, immunity, coverage, cost
- **Timeline**: 5–10 years behind siRNA/ASO

**If I had to give odds:**

- **CRISPR approved for hepatitis B before 2030**: < 10%
- **Before 2035**: 20–30%
- **Before 2040**: 40–60%

These are my personal guesses, not forecasts. Take them as such.

---

## 📍 Key Points

- Gene editing (CRISPR, ARCUS and others) is **the only approach today aimed directly at cccDNA itself**
- Four challenges: delivery, off-target cuts, coverage, immune reaction
- The most advanced, **PBGENE-HBV (ARCUS), is in Phase I** and has reported a fall in cccDNA in human liver (only 2 biopsies)
- The epigenetic silencer **TUNE-401** is in Phase Ib/IIa: it doesn't cut DNA, it "locks" it
- LNP + mRNA is the favored delivery method
- **Base editing** and **prime editing** are more refined variants
- The regulatory bar is very high; a cautious timeline is 10–20 years
- **It's the main hope for a sterilizing cure, but not a short-term option**

---

**Further Reading**
- [Precision press release, 2026-11-05](https://investor.precisionbiosciences.com/news-releases/news-release-details/precision-biosciences-announces-late-breaking-pbgene-hbv-data)
- Ramanan V. et al. *CRISPR/Cas9 cleavage of HBV cccDNA*. Sci Rep. 2015
- Yang HC, Chen PJ. *The potential and challenges of CRISPR-Cas9 for HBV*. Emerg Microbes Infect. 2018

> Next chapter → [Ch 29 · Combination Regimens in Trials](./29-regimens.md)
