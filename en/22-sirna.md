# Ch 22 · siRNA

> Turning off the HBsAg factory switch.

---

## siRNA in one minute

siRNA = **small interfering RNA**.

How it works:

1. You inject an **artificially designed double-stranded RNA**
2. This RNA sequence is **complementary to HBV mRNA**
3. It gets into the cell and binds the HBV mRNA
4. The cell's RNAi machinery **chops that mRNA in two** and degrades it
5. HBsAg and other HBV proteins **can't be made**

**One line: it makes HBV's mRNA "all void."**

---

## Why it's revolutionary

Go back to that table in Chapter 4. **siRNA hits mRNA, not DNA.**

Result:

- **mRNA from cccDNA** — cut
- **mRNA from integrated DNA** — **also cut**

**That's the "double-source coverage" that NUCs can't do.**

Clinical data shows that siRNA plus a nucleoside lowers HBsAg by **1–2 logs** on average (to between a tenth and a hundredth of where it started), and more in a few people. Nucleosides alone rarely get that deep.

---

## Main candidates today

> 📅 **Checked December 2026**: so far, **no siRNA has been approved for hepatitis B**. Several have changed names and owners, which gets confusing:

**Xalnesiran** (Roche, formerly RG6346 / DCR-HBVS)
- Phase II results published in NEJM (December 2024), see below

**Daplusiran/Tomligisiran** (GSK, formerly JNJ-3989 / ARO-HBV)
- Invented by Arrowhead, developed by Janssen for a while, now GSK's
- Being tested in the Phase IIb trial B-United: siRNA first, then Bepirovirsen ([GSK study register](https://www.gsk-studyregister.com/trials/218309))

**Elebsiran** (Vir, formerly VIR-2218)
- **The old version listed Elebsiran and VIR-2218 as two drugs. They are the same one** (invented by Alnylam, licensed to Vir)
- In hepatitis B, no Phase III without a partner ([Vir press release, May 2025](https://investors.vir.bio/news/news-details/2025/Vir-Biotechnology-Announces-Preliminary-24-Week-Post-End-of-Treatment-Data-for-Tobevibart-and-Elebsiran-Combinations-in-Chronic-Hepatitis-B-From-the-MARCH-Study/default.aspx)); in hepatitis D, Phase III has met its primary endpoint

**Elebsiran + BRII-179 + Peg-IFN** (Brii, Greater China) 📅
- Phase II ENHANCE: 17.3% HBsAg loss 24 weeks after stopping, versus 6.1% with Peg-IFN alone ([HCPLive, 2026-11-06](https://www.hcplive.com/view/triple-therapy-more-than-doubles-hbsag-loss-vs-peginterferon-in-hbv))

**Imdusiran** (Arbutus, AB-729)
- The company says 8 people reached functional cure in Phase IIa and 2 more in later follow-up; Phase IIb is being prepared ([Arbutus, Q2 2026](https://www.technologypresswirenetherlands.com/article/933607709-arbutus-reports-second-quarter-2026-financial-results-and-provides-corporate-update))

**HRS-5635** (Hengrui)
- Phase III in China, about 540 people, expected to finish in 2028 ([36Kr, 2026](https://eu.36kr.com/en/p/3852263194121219))

---

## GalNAc delivery: getting drugs right to the liver

siRNA made it into the clinic thanks to one big technological breakthrough: **GalNAc conjugation**.

GalNAc (N-acetylgalactosamine) is a sugar specifically recognized by the **ASGPR receptor** on hepatocytes. Link siRNA to GalNAc, and after injection:

- Subcutaneous injection enters the bloodstream
- Blood flows through the liver, hepatocyte ASGPR "grabs" the GalNAc
- siRNA is internalized into the hepatocyte
- Reaches exactly where HBV mRNA lives

**That's why modern siRNA drugs almost all target the liver. GalNAc naturally only recognizes hepatocytes.**

---

## Effect: deep HBsAg reduction

Some representative clinical data:

**Xalnesiran (NEJM, Phase II)** — HBsAg loss 24 weeks after stopping ([Healio on the NEJM paper](https://www.healio.com/news/gastroenterology/20250121/chronic-hbv-treatment-with-xalnesiran-plus-immunomodulator-confers-highest-hbsag-loss)):

| Regimen | HBsAg loss |
|------|--------|
| siRNA without an immune drug (+ nucleoside) | 3–7% |
| siRNA + Ruzotolimod (TLR7) | 12% |
| **siRNA + Peg-IFN** | **23%** |
| Nucleoside only | 0% |

Loss was seen **only** in people with baseline HBsAg < 1000.

**JNJ-3989 + Bersacapavir + nucleoside (REEF-2)** ([REEF-2](https://air.unimi.it/handle/2434/1157595)):
- HBsAg down 1.9 log on average at week 48
- After stopping everything, **0 people** reached functional cure
- But 48 weeks after stopping, 47% still had HBsAg < 100 (15% in the control group)

**Elebsiran + Tobevibart (MARCH)** ([Vir press release, May 2025](https://investors.vir.bio/news/news-details/2025/Vir-Biotechnology-Announces-Preliminary-24-Week-Post-End-of-Treatment-Data-for-Tobevibart-and-Elebsiran-Combinations-in-Chronic-Hepatitis-B-From-the-MARCH-Study/default.aspx)):
- Functional cure 4% (2/51); 10% (3/30) with Peg-IFN

**In one line: siRNA is very good at lowering HBsAg, but "low" isn't "cured." It takes an immune drug on top to get a respectable rate of HBsAg loss.**

---

## Strengths

- **Deep HBsAg reduction** — the core weapon
- **Covers cccDNA + integrated DNA** — both sources
- **Convenient dosing** — usually once every 4–12 weeks
- Compared with oral nucleosides, a somewhat better chance of holding on after stopping
- **Side effects are mild overall** — injection site reactions, occasional ALT rises

---

## Weaknesses and challenges

**① HBsAg rebounds after stopping**
- siRNA doesn't destroy cccDNA
- After stopping, mRNA gets transcribed again
- HBsAg slowly climbs back
- **Unless** the immune system was "retrained" before stopping

**② It needs long courses or combinations**
- It's hard for one drug to cure by itself
- It has to be paired with an immune strategy

**③ ALT rises linked to immune rebound**
- Some patients see ALT go up during or after treatment
- Usually a sign the immune system is getting active (can be good)
- It can also be too much immune activity (bad)
- **Close monitoring needed**

**④ Long-term safety data is still building up**
- The current generation of siRNA has been in HBV clinical research for only a few years
- Data beyond 5 years is still limited

---

## siRNA vs ASO, briefly

siRNA and ASO are often discussed together, but the mechanisms differ a little:

| | siRNA | ASO |
|------|-------|-----|
| Chemistry | Double-stranded RNA | Single-stranded, DNA-like |
| How it cuts | RISC cuts the mRNA | RNase H cuts the mRNA |
| Target choice | Stricter | Slightly more flexible |
| Dosing | Every 4–12 weeks | Weekly (Bepirovirsen) |
| Delivery | GalNAc | Some GalNAc, some unconjugated |
| Examples | Xalnesiran, Elebsiran | Bepirovirsen (approved) |

**Both attack at the mRNA level, but the clinical results aren't the same.** So far, ASO plus a nucleoside has a higher off-treatment cure rate and has been approved. siRNA holds HBsAg down for longer but rarely cures without an immune drug. One explanation is that Bepirovirsen also stimulates the immune system directly; that is still being studied.

---

## A patient's-eye view

If you're watching siRNA trials:

**Common entry requirements:**
- HBsAg within a set range (varies by trial; many ask for 100–3000, some accept higher)
- Stable on a nucleoside already
- No cirrhosis, or only mild fibrosis
- ALT < 2–3 × ULN

**During the trial:**
- Regular blood draws (frequent)
- Subcutaneous injections (usually around the navel)
- Long follow-up

**Afterwards:**
- Off-treatment observation
- HBsAg rebound is common. It isn't a reason to despair
- Only a small share reach functional cure, so be ready for "it may not work"

---

## The picture in 5–10 years

**This is speculation, not a promise:**

- **2026** — the ASO Bepirovirsen got approved first
- **2027–2028** — results from "siRNA → ASO" sequential trials such as B-United, and from Hengrui's Phase III
- **Around 2030** — the first siRNA may be approved, most likely as part of a combination

**siRNA won't cure hepatitis B by itself, but it's the drug class that "made the first real breakthrough on HBsAg."**

---

## 📍 Key Points

- siRNA **degrades HBV mRNA**, so HBsAg can't be made
- **Covers both sources, cccDNA and integrated DNA**
- GalNAc delivers it precisely to the liver
- HBsAg falls about 1–2 logs on average (hard to do with nucleosides)
- Main candidates: **Xalnesiran, Daplusiran/Tomligisiran, Elebsiran, Imdusiran, HRS-5635**; **none approved yet**
- It can't cure by itself; it needs an immune strategy alongside
- With Peg-IFN, about 23% HBsAg loss off treatment (Phase II, small sample)

---

**Further Reading**
- Xalnesiran Phase II: [PubMed 39774313](https://pubmed.ncbi.nlm.nih.gov/39774313/)
- [REEF-2](https://air.unimi.it/handle/2434/1157595) (NCT04129554)
- [Vir press release, May 2025](https://investors.vir.bio/news/news-details/2025/Vir-Biotechnology-Announces-Preliminary-24-Week-Post-End-of-Treatment-Data-for-Tobevibart-and-Elebsiran-Combinations-in-Chronic-Hepatitis-B-From-the-MARCH-Study/default.aspx)

> Next chapter → [Ch 23 · ASO and Bepirovirsen](./23-aso.md)
