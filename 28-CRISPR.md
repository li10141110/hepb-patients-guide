# Ch 28 · CRISPR 与基因编辑

> 真正的"根治"是否可能?

---

## 一分钟 CRISPR

CRISPR/Cas9 = **"基因剪刀"**。

**工作原理:**

1. 一段"向导 RNA"(sgRNA)带 Cas9 蛋白去找目标 DNA 序列
2. Cas9 在目标位点**剪断双链 DNA**
3. 细胞尝试修复,通常出现**移码突变** → 基因失活

**在乙肝领域:**

- sgRNA 设计成识别 **cccDNA** 或**整合 HBV DNA**
- Cas9 切断它们
- HBV 无法再表达任何蛋白

**理论上,基因编辑这一类是目前唯一能"直接消除" cccDNA 的方法。**

---

## 为什么它比其他药更有希望"彻底治愈"

回顾第 7 章:

- siRNA/ASO 只是"让 mRNA 消失"——cccDNA 还在
- Capsid 抑制剂只是"切补货"——cccDNA 还在
- 免疫疗法只是"让感染细胞死"——但不是每个都死得掉

**只有 CRISPR 直接对着 cccDNA 下刀。**

如果:
- cccDNA 被切断——> 无法转录 → 病毒表达停止
- 整合 DNA 被切断——> HBsAg 也停

理论上,一次成功的 CRISPR 治疗,可以让病毒**从体内消失**。

这就是所谓的 **Sterilizing Cure(彻底治愈)** 或 **Virological Cure**。

---

## 现实中的四大挑战

**① 递送(Delivery)**

CRISPR 系统必须**送到肝细胞核内**。这是最大难题。

主要递送工具:
- **AAV(腺相关病毒)** — 已上市多个 AAV 基因治疗药,但载量有限,且有免疫原性
- **LNP(脂质纳米颗粒)** — 新冠 mRNA 疫苗的技术,可能是首选
- **电穿孔** — 体外治疗,不适合肝

**LNP + mRNA-Cas9 是目前最看好的组合**——参考 Intellia 用 LNP 在体内编辑肝脏基因(转甲状腺素蛋白淀粉样变性)的临床经验。

**② 脱靶(Off-target)**

Cas9 可能切错地方——切到宿主基因组。

- 如果切到无关基因:多半没事
- 如果切到抑癌基因或原癌基因:**可能诱发癌症**

安全性评估要求极严——每一处潜在切割点都要验证。

**③ 覆盖率(Coverage)**

肝里的 cccDNA 分布在**几十亿个肝细胞**中。CRISPR 能覆盖多少?

- LNP 递送效率约 5-30%
- 也就是说,即使一次治疗,可能只覆盖部分肝细胞
- **剩下的 cccDNA 会重新扩散**
- **可能需要多次治疗**

**④ 免疫反应**

CRISPR/Cas9 蛋白本身来自细菌,人体可能产生**抗 Cas9 抗体**——

- 重复给药效果打折
- 有些人有预存免疫,更难成功

---

## 目前的临床进展

**Precision BioSciences:PBGENE-HBV(ARCUS)** ⭐

- ARCUS 是一种**归巢核酸内切酶**,**不是 Cas9**,也不需要向导 RNA(旧版写成"改良的 Cas9",有误)
- 用 LNP 递送 mRNA,切割 cccDNA,同时让整合 DNA 失活
- 📅 **已进入 I 期人体试验** ELIMINATE-B(NCT06680232)。2026 年 11 月 AASLD 年会公布([Precision 公告 2026-11-05](https://investor.precisionbiosciences.com/news-releases/news-release-details/precision-biosciences-announces-late-breaking-pbgene-hbv-data)):
  - 25 名患者,共 59 次给药
  - 24 名可评估患者的 HBsAg 都有下降,最多接近 94%
  - **两名患者的配对肝穿:cccDNA 下降约 10 倍和 35 倍**
  - 主要副作用是输注反应;选定剂量组无严重不良事件,1 例 ALT 一过性升到 306
  - II 期 ELIMINATE-B2 计划 2027 年第一季度开始给药

**怎么看这些数据?** 这是公开资料里少有的、在人体肝组织中看到 cccDNA 明显下降的报告,意义很大。但是:**肝穿只有 2 个人;公告没有报告任何人 HBsAg 转阴;数据来自公司,尚未同行评审。** 离"根治"还很远。

**Tune Therapeutics:TUNE-401(表观沉默)** ⭐ 📅

- **不切 DNA**,而是给 cccDNA 和整合 DNA 加上甲基化标记,相当于"上锁"
- 用 LNP 静脉给药。已在新西兰、香港、摩尔多瓦做 Ib/IIa 期
- 2026 年 5 月 EASL 年会([Tune 公告 2026-05-30](https://businesswire.com/news/home/20260530052195/en/Tune-Therapeutics-Presents-Positive-Phase-1b2a-Proof-of-Concept-Data-on-TUNE-401-a-First-in-Class-Epigenetic-Silencer-for-Patients-with-Hepatitis-B-at-EASL-2026)):较高剂量组的所有人病毒指标都下降;5 名 HBeAg 阳性者中 3 人 HBeAg 转阴;单次给药后的抑制最长已观察到 17 个月
- 副作用以输注反应和一过性转氨酶升高为主
- II 期最早 2026 年底启动
- **局限**:公司数据,人数很少,没有肝穿数据,也没有报告功能性治愈

**为什么值得关注?** 不切断 DNA,理论上比"剪刀"安全。但"锁"能不能一直锁住,还要时间证明。

**Excision BioTherapeutics**
- 曾开发抗 HIV 的 CRISPR 药物
- 未来可能扩展到 HBV

**中国相关研究**
- 多个实验室在做,主要在临床前

**综合来说:基因编辑治乙肝已经从临床前走到 I 期,即将进入 II 期。距离获批,预计仍要 5-10 年(我的推测)。**

---

## 碱基编辑(Base Editing)

CRISPR 有一个更"精细"的变种——**碱基编辑**。

- 不切断 DNA,而是**精确改写一个碱基**
- 例如把 C 变成 T
- 安全性理论上更高

**在 HBV:**
- 靶向 cccDNA 关键调控区域
- 让 HBV 基因**失活**而不是**切断**
- 减少染色体大重排风险

**碱基编辑 + LNP 递送**,可能是未来最安全的"精准治愈"方案。

**主要研究力量:Broad Institute、Beam Therapeutics 等。**

---

## Prime Editing:另一个方向

Prime Editing 是碱基编辑的进阶版——**可以做小规模插入、删除、替换**。

理论上能:
- 精确修改 cccDNA 的多个位点
- 或修改整合 DNA 的关键区域

**目前仍在探索阶段,离乙肝临床还早。**

---

## CRISPR 的安全性框架

监管机构对 CRISPR 治乙肝的要求会极严:

- **必须证明脱靶率 < 一定阈值**
- **必须评估长期基因组稳定性**
- **必须排除肿瘤诱发风险**
- **临床试验规模大、随访长**(至少 10 年)

这就是为什么 CRISPR 走得慢——**不是技术不够,是安全性验证的门槛极高**。

---

## 一个哲学问题:值得为极端结果付极端代价吗?

CRISPR 治乙肝面临一个根本抉择:

- **如果能"一次彻底治愈"**,那即使有 0.1% 的严重副作用,可能仍然值得
- **如果只能"部分治愈"**,那已有的功能性治愈方案可能已经够用,不需要冒 CRISPR 的风险

**核心问题:CRISPR 是否能提供比"功能性治愈"更好的结果,值得为此承担基因编辑的风险?**

这个问题目前没有答案。**需要临床数据说话。**

---

## 患者视角

**5 年内:**
- 除非参加临床试验,否则你不会用到它

**10 年内:**
- 少数早期获批可能出现
- 但大概率是"特殊人群 + 有限适应症"——例如肝硬化未愈者
- 价格极高——参考现有基因治疗药物 100 万美元+

**20 年内:**
- 如果安全性数据积累充分,可能进入常规适应症
- 与其他治疗一起,成为"彻底治愈"的选项之一

**这本书 20 年后重看,CRISPR 那一章应该是最重要的更新方向之一。**

---

## 我的判断

CRISPR 是**乙肝领域最激动人心也最有争议的方向**。

- **希望**:目前看来最有可能走向彻底根除的技术
- **风险**:递送、脱靶、免疫、覆盖率、成本
- **时间线**:比 siRNA/ASO 慢 5-10 年

**如果非要给一个概率:**

- **2030 年前 CRISPR 治乙肝获批**:< 10%
- **2035 年前**:20-30%
- **2040 年前**:40-60%

这些是我的个人推测,不是预测。请当参考。

---

## 📍 本章要点

- 基因编辑(CRISPR、ARCUS 等)是**目前唯一直接针对 cccDNA 本身的思路**
- 四大挑战:递送、脱靶、覆盖率、免疫反应
- 进展最快的 **PBGENE-HBV(ARCUS)已在 I 期**,首次报告人体肝内 cccDNA 下降(仅 2 例肝穿)
- 表观沉默药 **TUNE-401** 在 Ib/IIa 期:不切 DNA,只"上锁"
- LNP + mRNA 是最看好的递送方式
- **碱基编辑**和 **Prime Editing** 是更精细的变种
- 监管门槛极高,时间线保守估计 10-20 年
- **是 sterilizing cure 的唯一希望,但不是短期方案**

---

**延伸阅读**
- [Precision 公告 2026-11-05](https://investor.precisionbiosciences.com/news-releases/news-release-details/precision-biosciences-announces-late-breaking-pbgene-hbv-data)
- Ramanan V. et al. *CRISPR/Cas9 cleavage of HBV cccDNA*. Sci Rep. 2015
- Yang HC, Chen PJ. *The potential and challenges of CRISPR-Cas9 for HBV*. Emerg Microbes Infect. 2018

> 下一章 → [Ch 29 · 组合方案盘点](./29-组合方案.md)
