# Ch 22 · siRNA

> 关掉 HBsAg 工厂的开关。

---

## 一分钟理解 siRNA

siRNA = **small interfering RNA**(小干扰 RNA)。

原理:

1. 你注射进去一段**人工设计的双链 RNA**
2. 这段 RNA 序列**和 HBV 的 mRNA 互补**
3. 它进入细胞后,和 HBV mRNA 结合
4. 细胞里的 RNAi 机器把这段 mRNA **切成两段**、降解
5. HBsAg 和其他 HBV 蛋白**造不出来**

**一句话:让 HBV 的 mRNA "全部作废"。**

---

## 为什么它是革命性的

回顾第 4 章那张表——**siRNA 打的是 mRNA,不是 DNA**。

结果:

- **cccDNA 的 mRNA** — 被切
- **整合 DNA 的 mRNA** — **也被切**

**这是核苷药做不到的"通吃两个来源"。**

临床数据显示,siRNA 加核苷药能把 HBsAg 平均降 **1-2 个 log**(降到原来的十分之一到百分之一),少数人更多。这是核苷药单用很难做到的深度。

---

## 目前的主要候选药

> 📅 **2026 年 12 月核对**:截至目前,**还没有任何 siRNA 获批用于乙肝**。几款药的名字和东家都变了,容易混淆:

**Xalnesiran**(Roche,原名 RG6346 / DCR-HBVS)
- II 期结果发表于 NEJM(2024 年 12 月),见下文

**Daplusiran/Tomligisiran**(GSK,原名 JNJ-3989 / ARO-HBV)
- Arrowhead 发明,Janssen 开发过,现归 GSK
- 正在做"先 siRNA、后 Bepirovirsen"的 IIb 期 B-United([GSK 试验登记](https://www.gsk-studyregister.com/trials/218309))

**Elebsiran**(Vir,原名 VIR-2218)
- **旧版把 Elebsiran 和 VIR-2218 列成两个药,其实是同一个**(Alnylam 发明,授权给 Vir)
- 乙肝方向没有合作伙伴就不进 III 期([Vir 公告 2025-05](https://investors.vir.bio/news/news-details/2025/Vir-Biotechnology-Announces-Preliminary-24-Week-Post-End-of-Treatment-Data-for-Tobevibart-and-Elebsiran-Combinations-in-Chronic-Hepatitis-B-From-the-MARCH-Study/default.aspx));丁肝方向 III 期已达主要终点

**Elebsiran + BRII-179 + Peg-IFN**(Brii,大中华区)📅
- II 期 ENHANCE:停药 24 周后转阴 17.3%,单用 Peg-IFN 6.1%([HCPLive 2026-11-06](https://www.hcplive.com/view/triple-therapy-more-than-doubles-hbsag-loss-vs-peginterferon-in-hbv))

**Imdusiran**(Arbutus,AB-729)
- 公司称 IIa 期有 8 人达到功能性治愈,后续随访又增加 2 人;IIb 期在筹备([Arbutus 2026 Q2](https://www.technologypresswirenetherlands.com/article/933607709-arbutus-reports-second-quarter-2026-financial-results-and-provides-corporate-update))

**HRS-5635**(恒瑞)
- 中国 III 期,约 540 人,预计 2028 年完成([36氪 2026](https://eu.36kr.com/en/p/3852263194121219))

---

## GalNAc 递送:让药物精准到肝

siRNA 之所以能进入临床,离不开一个技术突破——**GalNAc 结合**。

GalNAc(N-乙酰半乳糖胺)是肝细胞表面 **ASGPR 受体**特异识别的糖分子。把 siRNA 和 GalNAc 连起来,注射后:

- 皮下注射进入血液
- 血液流经肝脏,肝细胞的 ASGPR "抓住" GalNAc
- siRNA 被内吞进肝细胞
- 精准到达 HBV mRNA 所在位置

**这就是为什么现代 siRNA 药物几乎全部靶向肝脏——GalNAc 天然只识别肝细胞。**

---

## 效果:HBsAg 深度下降

一些代表性临床数据:

**Xalnesiran(NEJM,II 期)**——停药 24 周后 HBsAg 转阴率([Healio 对 NEJM 论文的报道](https://www.healio.com/news/gastroenterology/20250121/chronic-hbv-treatment-with-xalnesiran-plus-immunomodulator-confers-highest-hbsag-loss)):

| 方案 | 转阴率 |
|------|--------|
| siRNA 单用(+ 核苷药) | 3-7% |
| siRNA + Ruzotolimod(TLR7) | 12% |
| **siRNA + Peg-IFN** | **23%** |
| 只用核苷药 | 0% |

转阴**只出现在**基线 HBsAg < 1000 的人里。

**JNJ-3989 + Bersacapavir + 核苷药(REEF-2)**([REEF-2](https://air.unimi.it/handle/2434/1157595)):
- 48 周时 HBsAg 平均降 1.9 log
- 停掉所有药后,**0 人**达到功能性治愈
- 但停药 48 周时仍有 47% 的人 HBsAg < 100(对照组 15%)

**Elebsiran + Tobevibart(MARCH)**([Vir 公告 2025-05](https://investors.vir.bio/news/news-details/2025/Vir-Biotechnology-Announces-Preliminary-24-Week-Post-End-of-Treatment-Data-for-Tobevibart-and-Elebsiran-Combinations-in-Chronic-Hepatitis-B-From-the-MARCH-Study/default.aspx)):
- 功能性治愈 4%(2/51);加 Peg-IFN 10%(3/30)

**一句话:siRNA 降 HBsAg 很强,但"降得低"不等于"治愈"。加上免疫药才有像样的转阴率。**

---

## 优点

- **深度降 HBsAg** — 这是核心武器
- **通吃 cccDNA + 整合** — 覆盖两个来源
- **注射频率友好** — 一般每 4-12 周一次
- 和口服核苷药相比,多了一点"停药后仍能维持"的可能
- **副作用总体温和**——注射部位反应,偶见 ALT 升高

---

## 缺点和挑战

**① 停药后 HBsAg 会反弹**
- siRNA 不消灭 cccDNA
- 停药后 mRNA 又开始被转录
- HBsAg 会缓慢回升
- **除非**停药前免疫系统被"重新训练"

**② 需要长期或联合方案**
- 单药很难独自实现治愈
- 必须搭配免疫策略

**③ 免疫反弹相关的 ALT 升高**
- 部分患者用药中或后 ALT 升高
- 通常是免疫开始活跃的迹象(可以是好事)
- 但也可能是免疫过度(坏事)
- **需要密切监测**

**④ 长期安全性尚在积累**
- 现在这一代 siRNA 用于 HBV 的临床研究只有几年
- 长期(> 5 年)数据还有限

---

## siRNA vs ASO 简单对比

siRNA 和 ASO 常被并列讨论,但机制略有不同:

| 维度 | siRNA | ASO |
|------|-------|-----|
| 化学结构 | 双链 RNA | 单链 DNA-like |
| 切割机制 | RISC 复合体切 mRNA | RNase H 切 mRNA |
| 靶点选择 | 更严格 | 灵活性略高 |
| 给药频率 | 4-12 周 | 每周(bepirovirsen) |
| 递送 | GalNAc | 部分 GalNAc,部分裸露 |
| 代表药 | Xalnesiran、Elebsiran | Bepirovirsen(已获批) |

**都是 mRNA 层面攻击,但临床结果并不一样:** 到目前为止,ASO 单药加核苷药的停药治愈率更高,已经获批;siRNA 降得更持久,但单用很少治愈。有一种解释是 Bepirovirsen 还能直接刺激免疫,这一点仍在研究。

---

## 一个患者视角

如果你在关注 siRNA 试验:

**入组常见要求:**
- HBsAg 在指定范围内(各试验不同,很多要求 100-3000,也有的收更高的)
- 已经稳定核苷药治疗
- 无肝硬化或轻度纤维化
- ALT < 2-3 × ULN

**试验期间要求:**
- 定期抽血(密集)
- 皮下注射(通常肚脐周围)
- 长期随访

**结束后:**
- 停药观察
- HBsAg 反弹很常见——不用绝望
- 只有一小部分达到功能性治愈,要有"可能没成功"的心理准备

---

## 5-10 年后的图景

**以下是推测,不是承诺:**

- **2026** — ASO 药物 Bepirovirsen 已经先一步获批
- **2027-2028** — B-United 等"siRNA → ASO"序贯试验、恒瑞 III 期陆续有结果
- **2030 前后** — 首个 siRNA 可能获批,大概率是联合方案

**siRNA 不会独自治愈乙肝,但它是"第一次真正在 HBsAg 上取得突破"的药物类别。**

---

## 📍 本章要点

- siRNA **降解 HBV mRNA**,让 HBsAg 造不出来
- **通吃 cccDNA 和整合 DNA 两个来源**
- 靠 GalNAc 递送,精准到肝
- HBsAg 平均下降约 1-2 log(核苷药很难做到)
- 主要候选:**Xalnesiran、Daplusiran/Tomligisiran、Elebsiran、Imdusiran、HRS-5635**;**都还没获批**
- 单药不能治愈,需要联合免疫策略
- 加 Peg-IFN 后停药转阴率约 23%(II 期,小样本)

---

**延伸阅读**
- Xalnesiran II 期:[PubMed 39774313](https://pubmed.ncbi.nlm.nih.gov/39774313/)
- [REEF-2](https://air.unimi.it/handle/2434/1157595)(NCT04129554)
- [Vir 公告 2025-05](https://investors.vir.bio/news/news-details/2025/Vir-Biotechnology-Announces-Preliminary-24-Week-Post-End-of-Treatment-Data-for-Tobevibart-and-Elebsiran-Combinations-in-Chronic-Hepatitis-B-From-the-MARCH-Study/default.aspx)

> 下一章 → [Ch 23 · ASO](./23-ASO.md)
