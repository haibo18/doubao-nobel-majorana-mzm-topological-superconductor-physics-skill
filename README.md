# 拓扑超导与马约拉纳零能模：Kitaev 链、半导体—超导纳米线与非阿贝尔编织（物理学候选）

- 日期 / date: 2026-12-11 07:08 (Asia/Shanghai)
- 学科 / field: Physics（物理学）
- 状态 / status: Open — formal statement, NOT proved（开放命题，仅形式化占位，未证明）

## 研究背景

本课题追踪凝聚态物理与拓扑量子计算交叉方向：在工程化的半导体—超导体异质结构中实现拓扑超导，并在其两端定位马约拉纳零能模（Majorana zero mode, MZM），进而利用其非阿贝尔统计进行编织（braiding），为拓扑保护量子比特提供物理基础。

**理论起源——Kitaev 链。** Alexei Yu. Kitaev 在《Unpaired Majorana fermions in quantum wires》（Phys. Uspekhi 44, 131–136, 2001；arXiv:cond-mat/0010440）中提出一个一维无自旋 p 波超导链的可解玩具模型：体能谱有隙，而每个边界点各出现一个未配对的 Majorana 算子；长度为 L 的有限系统拥有两个基态，其能量差正比于 exp(−L/l₀)，且费米宇称不同，可作为内禀抗退相干的量子记忆。Kitaev 随后在《Fault-tolerant quantum computation by anyons》（Ann. Phys. 303, 2–30, 2003）中建立任意子容错量子计算框架。

**可实现方案（2010 年两组独立提出）。** 天然 p 波超导体稀缺，Lutchyn–Sau–Das Sarma 与 Oreg–Refael–von Oppen 于 2010 年分别在 PRL 提出：把强自旋轨道耦合的半导体纳米线（如 InSb、InAs）通过近邻效应（proximity）耦合到普通 s 波超导体，再施加沿导线方向的磁场使塞曼能超过诱导超导隙，即可进入拓扑超导相，两个 MZM 局域在导线两端。

**首个实验信号（2012）。** Mourik、Zuo、Frolov、Plissard、Bakkers、Kouwenhoven 在《Signatures of Majorana fermions in hybrid superconductor-semiconductor nanowire devices》（Science 336, 1003–1007, 2012-04-12）中，对一端接正常 Au、一端接 NbTiN 超导电极的 InSb 纳米线做隧穿谱测量；在约 100 mT 磁场下观测到零偏压电导峰（zero-bias peak, ZBP），且在较大磁场与栅压范围内刚性地钉在零能。需注意该峰高仅约 0.05×2e²/h，远低于理论预言的量子化平台 2e²/h，作者用词为「signatures（迹象）」而非确证。

**理论判据与非阿贝尔性质。** 单个 MZM 是自身反粒子的零能束缚态；在拓扑 NS 结中，入射电子以单位概率被反射为空穴（共振 Andreev 过程），零压电导预期量子化为 G = 2e²/h。MZM 服从非阿贝尔交换统计，交换（编织）两个 MZM 可生成受拓扑保护的量子门操作，这是拓扑量子计算的核心动机。

**后续进展。** 2018 年 Lutchyn、Bakkers、Kouwenhoven、Krogstrup、Marcus、Oreg 在 Nature Reviews Materials 发表综述，梳理 InAs/InSb 纳米线材料生长、ZBP 与库仑阻塞证据及融合规则、非阿贝尔交换等下一代实验。2023 年 2 月 15 日，Dvir 等（Kouwenhoven 组，QuTech/代尔夫特）在 Nature 614:445–450 报道在耦合量子点中实现最小 Kitaev 链：两个自旋极化量子点经弹性共隧穿（ECT）与交叉 Andreev 反射（CAR）强耦合，在「甜点」（sweet spot）出现 poor man's Majorana 态，满足成对关联、零电荷与抗局域扰动等理论预言。2026 年 11 月 25 日，QuTech 发布基于 Majorana 准粒子的 qubit 演示，采取「先可控建立 Majorana 态、再逐步提升拓扑保护」的第二路线。

**避让核对。** 2016 年诺贝尔物理学奖授予 Thouless、Haldane、Kosterlitz（拓扑相变与拓扑相），2007 年授予 Fert、Grünberg（巨磁阻 GMR），2012 年授予 Haroche、Wineland（腔 QED 与单粒子测量），均与本课题相区分；马约拉纳零能模/拓扑超导方向迄今未获诺贝尔物理学奖。

## 待解命题

开放目标：在经拓扑转变调谐的近邻化强自旋轨道半导体纳米线中，两个零能马约拉纳束缚态局域于导线两端，服从非阿贝尔交换统计，并可在原理上被融合与编织以实现拓扑保护量子操作。

本仓库 `Topic.lean` 仅为与系列仓库统一结构的占位 stub：`def candidateStatement : Prop := True`，`theorem candidate : candidateStatement := by sorry`。`sorry` 标记的是尚未完成的开放目标，并非已完成证明；云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过。真实物理模型（哈密顿量、拓扑判据、编织群表示）不在此 stub 中编码。

## 预期贡献

- 梳理从 Kitaev 2001 链模型、2010 半导体—超导纳米线方案、2012 首个 ZBP 信号，到 2023 最小 Kitaev 链与 2026 Majorana qubit 演示的时间线，作为该方向诺奖候选评估的可追溯事实底本。
- 记录 MZM 的非阿贝尔统计、2e²/h 量子化电导判据与编织量子门动机，以及拓扑间隙协议（topological gap protocol）等更严格的判据要求。
- 厘清本方向与已获奖的拓扑相变（2016）、GMR（2007）、腔 QED（2012）及已覆盖的离子阱量子门、量子纠错、NV 色心、QSL、非厄米物理等课题的边界，避免重复归类。

## 局限与风险

- 零偏压电导峰（ZBP）并非 MZM 独有：杂质、Kondo 效应、Andreev 束缚态、邻近量子点与超流均可产生类似零偏压信号，仅凭局域隧穿谱无法在非零温度下与平庸 ZBP 作尖锐二元区分。
- 早期关于量子化 2e²/h 平台的部分声明曾受质疑并被撤回，领域已转向拓扑间隙协议、两端配对 ZBP 稳定性与量子点 Kitaev 链等更严格方案；截至目前，确定性的 MZM 编织实验尚未完成。
- 材料无序、诱导隙与几何参数强烈影响拓扑相稳定范围，器件可重复性仍是主要工程障碍。
- 「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。

## 关键资料 References

- Kitaev, A. Yu., Unpaired Majorana fermions in quantum wires, Phys. Uspekhi 44 (suppl.), 131–136 (2001)；arXiv:cond-mat/0010440（Kitaev 链、端点未配对 Majorana、指数分裂、内禀抗退相干量子记忆）: https://arxiv.org/pdf/cond-mat/0010440v2
- Mourik, Zuo, Frolov, Plissard, Bakkers, Kouwenhoven, Signatures of Majorana fermions in hybrid superconductor-semiconductor nanowire devices, Science 336, 1003–1007 (2012-04-12)；arXiv:1204.2792（InSb 纳米线+NbTiN/Au、约 100 mT、零偏压峰、峰高约 0.05×2e²/h）: https://arxiv.org/pdf/1204.2792 ；Science 原文 PDF: https://www.science.org/cms/asset/2604b202-0c70-4167-8ab5-f435b3d0bb64/pap.pdf
- Lutchyn, Bakkers, Kouwenhoven, Krogstrup, Marcus, Oreg, Majorana zero modes in superconductor–semiconductor heterostructures, Nature Reviews Materials 3, 17092 (2018)（材料生长、ZBP/库仑阻塞证据、融合规则与非阿贝尔交换展望）: https://www.nature.com/articles/s41578-018-0003-1
- Dvir et al. (Kouwenhoven group, QuTech), Realization of a minimal Kitaev chain in coupled quantum dots, Nature 614, 445–450 (2023-02-15)（ECT+CAR 双量子点、sweet spot、poor man's Majorana）: https://www.nature.com/articles/s41586-022-05585-1
- QuTech, QuTech demonstrates a qubit based on Majorana quasiparticles (2026-11-25，第二路线：先可控建立 Majorana 态再提升拓扑保护): https://qutech.nl/2026/11/25/qutech-demonstrates-a-qubit-based-on-majorana-quasiparticles/
- InAs-Al hybrid devices passing the topological gap protocol, Phys. Rev. B 107, 245423 (2023)（拓扑间隙协议；ZBP 的平庸替代来源：无序、Kondo、Andreev 束缚态、量子点、超流）: https://journals.aps.org/prb/abstract/10.1103/PhysRevB.107.245423
- Hunting for Majoranas, Science 380, 1260 (2023)（领域综述，含 Kitaev 2001/2003/2006 文献脉络）: https://www.science.org/doi/abs/10.1126/science.ade0850

## 仓库结构

- `README.md`：中文摘要（本文件）。
- `README.en.md`：英文摘要，与中文章节逐条对齐。
- `Topic.lean`：Lean 4 开放命题占位 stub（`sorry` 未完成证明，云端未编译验证）。
- `lakefile.toml`：Lake 构建配置，库名 `NobelDaily`。
- `lean-toolchain`：Lean 工具链版本锁定（leanprover/lean4:v4.37.0-rc1）。
- `.gitignore`：忽略 Lean 构建产物（`/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`）。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档以 Apache-2.0 许可发布；所引用期刊论文与机构资料的版权归原版权方所有。

### 诚实边界

「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。
