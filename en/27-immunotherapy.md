# Ch 27 · Immunotherapy

> Waking the sleeping soldiers.

---

## The core idea

Chapter 6 covered this: the root problem in chronic hepatitis B isn't a weak immune system. It's **immune tolerance + T cell exhaustion**.

Immunotherapy **steps directly into the immune system** to try to reverse that.

**Five routes:**

1. **PD-1 / PD-L1 inhibitors** — release the T cell brake
2. **TLR agonists** — activate innate immunity
3. **RIG-I agonists** — supply the missing interferon signal
4. **NK cell therapy** — strengthen natural killer cells
5. **CAR-T** — engineered killer T cells

---

## PD-1/PD-L1 inhibitors

**In cancer, PD-1 inhibitors were a revolution.**

In chronic hepatitis B the idea is the same:

- Exhausted T cells carry a lot of PD-1 on their surface
- A PD-1 inhibitor "jams" that brake
- In theory, the T cells recover their function

**Candidates:**

- **Nivolumab** (Opdivo) — on the market for cancer; small trials in hepatitis B
- **Cemiplimab** — similar
- **Envafolimab** — a PD-L1 antibody injected under the skin. In a Phase II expansion cohort, 4 of 19 people with baseline HBsAg < 100 lost HBsAg ([2025 review](https://pmc.ncbi.nlm.nih.gov/articles/PMC11925432/))
- Next-generation low-dose, liver-targeted PD-1 drugs — fewer whole-body side effects

**Trial data:**
- Very limited effect alone: in one small Nivolumab trial, HBsAg fell only **0.3 log** on average at 24 weeks, and 1 person lost HBsAg ([J Hepatol 2019](https://pubmed.ncbi.nlm.nih.gov/31306680/))
- Early results look better **with a therapeutic vaccine or siRNA**
- A few patients reached HBsAg loss

**The key risk is autoimmune reactions**, including inflammation of the thyroid, colon, liver and lungs. That's why the doses used in hepatitis B are usually far below those for cancer.

---

## TLR agonists

**TLRs (Toll-like receptors) are key sensors of innate immunity.**

Activate a TLR → interferon is released and dendritic cells switch on → adaptive immunity wakes up.

**Candidates:**

- **Vesatolimod / GS-9620** (Gilead) — TLR7 agonist, stopped at Phase II
- **Selgantolimod / GS-9688** (Gilead) — TLR8 agonist, Phase II
- **Ruzotolimod** (Roche) — TLR7, Phase II

**Why did GS-9620 stop?**
- It was well tolerated, but HBsAg barely moved
- As **part of a combination**, the class is still being explored

**The role of TLR agonists is "starter," not main force.**

---

## RIG-I agonists

RIG-I is another sensor, one that detects viral RNA. Activating it is like **"telling the cell there's a virus nearby,"** which triggers an interferon response.

**Candidate:**

- **Inarigivir** (Spring Bank) — Phase II stopped after a death
- The old version also listed SB-11285 and RGT-100. The first is actually a STING agonist, and neither is an active hepatitis B program, so both have been removed

**This route has had setbacks, but basic research goes on.**

---

## NK cell therapy

NK cells (natural killer cells) work poorly in chronic hepatitis B. **Boosting them** is an emerging idea.

- Infuse NK cells grown outside the body
- Or use NK agonists (IL-15 type)
- **Early stage, limited data**

In theory NK cells have an advantage: **they may not tire as easily as T cells, and they may also kill cells carrying integrated DNA**.

---

## CAR-T: the radical idea

**CAR-T was a revolution in blood cancers.** Could it work in chronic hepatitis B?

How it works: take the patient's T cells, give them an engineered receptor that recognizes HBsAg or HBcAg, and put them back. These "modified T cells" then kill hepatocytes that carry HBV antigens.

**The problems:**

- **Huge risk** — killing large numbers of hepatocytes could cause **liver failure**
- **Technically complex**
- **Extremely expensive**

**It's only in very early trials.** The closest is **SCG101** (a TCR-T, similar to CAR-T). It was given to 6 people with **advanced HBV-related liver cancer**: HBsAg fell by a median of about 2 log within 2 weeks and tumors shrank in 3 people, but ALT rose sharply in everyone and grade 3 cytokine release syndrome occurred ([Gut 2025](https://pubmed.ncbi.nlm.nih.gov/40803751/)). That was a trial for liver cancer patients, not for ordinary hepatitis B patients.

**If the safety problem can be solved, CAR-T is in theory the most "thorough" immunotherapy.**

---

## Neutralizing antibodies: another path

**Neutralizing antibodies** are a special class. They don't activate the immune system directly, but they **help it see its target**.

**Tobevibart (VIR-3434)** (Vir Biotechnology)
- A monoclonal antibody against HBsAg
- Neutralizes HBsAg in the blood
- Helps clear immune complexes
- **Combined with Elebsiran (VIR-2218, an siRNA)**
- 📅 After hepatitis B Phase II, there will be no Phase III without a partner ([Vir press release, May 2025](https://investors.vir.bio/news/news-details/2025/Vir-Biotechnology-Announces-Preliminary-24-Week-Post-End-of-Treatment-Data-for-Tobevibart-and-Elebsiran-Combinations-in-Chronic-Hepatitis-B-From-the-MARCH-Study/default.aspx)). **It now focuses on hepatitis D**, where Phase III met its primary endpoint ([report on ECLIPSE 1, Nov 2026](https://www.panabee.com/news/vir-biotechnology-phase-3-eclipse-1-trial-meets-primary-endpoint-with-44-response-rate-i))

The idea:
- The siRNA lowers HBsAg "at the source"
- The antibody clears another layer "in the blood"
- Together they reduce antigen pressure and let immunity recover

**The results in hepatitis B were modest**: functional cure 24 weeks after stopping was 4% (2/51), and 10% (3/30) with Peg-IFN.

---

## The core dilemma

Immunotherapy has to walk a tightrope:

- **Too weak** — the immune system doesn't wake up, no effect
- **Too strong** — an immune flare, liver damage, possibly liver failure

**The ideal: precise control + combined with antigen reduction.**

That's why the current direction is:

**First use siRNA/ASO to bring HBsAg down (take off the pressure), then use immunotherapy to wake up T cells, watching ALT closely the whole way.**

This two-step "unload + wake up" strategy is currently **one of the most promising paths to functional cure**.

---

## A summary table

| Immunotherapy | Mechanism | Stage | Main partners |
|---------|------|------|---------|
| PD-1 inhibitors | Release the brake | Phase II | Vaccine, siRNA |
| TLR 7/8 agonists | Innate immunity | Phase II | siRNA, NUC |
| RIG-I agonists | Trigger interferon | Partly stopped | — |
| Therapeutic vaccines | Train T cells | Phase II | PD-1, siRNA |
| Neutralizing antibodies | Help recognition | Hep B Phase II; hep D Phase III | siRNA |
| NK cells | Non-selective killing | Early | — |
| CAR-T / TCR-T | Precisely kill infected cells | Phase I (liver cancer patients) | — |

---

## The next 10 years

The biggest variable in immunotherapy is:

**Can PD-1 drugs find the best window of "low dose + liver-targeted"?**

If they can:
- Combined with siRNA + vaccine → functional cure might reach 30–40% (my guess)
- Some people reach long-term immune control

If they can't:
- Immunotherapy will still be part of combinations, but in a smaller role

**I personally think this is the direction most worth following, because:**

- Immunotherapy has a much higher ceiling than any single antiviral
- Once the immune system truly "takes over," cure has a chance to "maintain itself off treatment"
- It's the bridge from "suppressing the virus" to "clearing the virus"

---

## 📍 Key Points

- The core of immunotherapy: **reverse tolerance + rescue exhausted T cells**
- Five routes: PD-1, TLR, RIG-I, NK, CAR-T
- **PD-1 + vaccine + siRNA is one of the hottest combinations**
- Neutralizing antibodies (Tobevibart / VIR-3434) are a "recognition aid" and have mostly moved to hepatitis D
- The core dilemma: **how hard to wake it vs the risk of liver damage**
- The most promising strategy: two steps, **unload + wake up**
- **Immunotherapy has a higher ceiling than any antiviral alone.** It's the bridge to cure

---

**Further Reading**
- Bertoletti A. et al. *Immunotherapy for chronic HBV*. Nat Rev Gastroenterol Hepatol. 2023
- Gane E. et al. *Anti-PD-1 in HBV: phase 2 data*. J Hepatol. 2022

> Next chapter → [Ch 28 · CRISPR and Gene Editing](./28-crispr.md)
