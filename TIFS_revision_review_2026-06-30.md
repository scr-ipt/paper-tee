# TIFS 摘要与引言修改审阅说明

本文档记录本轮对 `main.tex` 的修改、修改理由、中文对照和一致性检查结果，供作者复审。正文修改集中在摘要、引言以及与摘要/引言口径直接相关的安全、实验和结论表述。

## 一、总体审阅结论

`reference/TEE论文修改.md` 中的大部分建议是必要且可行的。核心问题不是单纯润色，而是投稿口径需要从“系统架构迁移”调整为更适合 TIFS 的“后量子访问控制、恶意云验证、TEE 泄漏退化、轻量终端解密”的安全问题叙事。

最关键、必须修改的是：标题和期刊标识、摘要和引言主线、贡献点中的 CCA 表述、sIND-CDA/sIND-CHA oracle 自洽性、PIT 验证范围、SGX attestation 的后量子 caveat、实验参数安全级别、功能对比表和结论口径。

问题 7 的处理采用“只改描述，不改方案”：没有把 PIT 扩展成未实验的三分量完整验证，而是明确当前 PIT 验证的是核心 transformation result `y_{PTC}` 与 ciphertext-key products 的代数关系；辅助聚合分量若被篡改，不声称由 PIT 全部捕获，而是说明其不会泄露明文，最终会导致终端 AEAD 失败或拒绝服务。

## 二、已修改内容与理由

### 1. 标题与期刊标识

修改位置：`main.tex`

修改内容：
- 标题改为 `PQ-R-ABE: Hardware-Assisted Post-Quantum Attribute-Based Access Control for Cloud-Aided IoT`。
- `\markboth` 改为 `IEEE Transactions on Information Forensics and Security`。

理由：
- 删除原标题中偏营销化、范围过满的表述。
- 与目标期刊 TIFS 对齐，避免页眉仍显示旧期刊名称。

### 2. 摘要重写

修改内容：
- 摘要从“系统架构 + 全链路后量子”改为“云辅助 IoT 数据共享需要后量子、恶意云可验证、轻量终端的细粒度访问控制”。
- 降低过强安全声称：保留 sIND-CDA/sIND-CHA，删除完整 CCA 或全系统绝对后量子暗示。
- PIT 表述改为验证核心云端 transformation，而不是宣称完整验证所有聚合分量。

理由：
- TIFS 审稿更关注安全问题定义、攻击面和证明口径。摘要需要先说清安全缺口，再说方案机制和实验结果。

摘要中文对照：

云辅助 IoT 数据共享需要细粒度访问控制，并且该访问控制需要同时面对量子攻击者、恶意云计算和资源受限终端。基于配对的 CP-ABE 不具备后量子安全性，而现有格基 CP-ABE 往往带来随访问策略增长的解密和撤销开销。现有 TEE 辅助 ABE 也通常仍依赖经典密码，或无法在侧信道泄漏场景下安全持有格秘密。本文提出 PQ-R-ABE，一个端到端后量子、硬件辅助的属性访问控制框架。PQ-R-ABE 将每个原生 M-LWE 秘密密钥拆分为云、 enclave 和终端三份，使任意真子集都无法恢复解密密钥；当 TEE 发生泄漏时，安全性退化到基础 M-LWE 假设。为在受限 enclave 内存中验证不可信云的核心 transformation，本文设计流式 Schwartz-Zippel PIT 协议，并结合带签名的稀疏 Merkle 状态，在不扩展密文的情况下支持细粒度和粗粒度撤销。本文证明 sIND-CDA 和 sIND-CHA 安全性，并在 SGX 云实例上实现 PQ-R-ABE。实验表明，终端解密与策略规模无关，耗时 2.27 ms；sMHT 撤销验证耗时 153.4 微秒。

### 3. 引言重写

修改内容：
- 第一段：从云辅助 IoT 的不可信云访问控制问题切入，说明 CP-ABE 的自然性和后量子迁移必要性。
- 第二段：集中梳理格基 ABE 的可行性与功能扩展，再指出终端解密和撤销仍与策略规模、格维度或 puncturing 材料耦合。
- 第三段：引入 TEE 辅助访问控制，但删除对已有工作的主观评价，改为客观说明其仍依赖配对、ECDH 或经典信任假设。
- 第四段：提前放大真正 gap：原生格秘密不能直接放入 TEE；EPC 内存墙限制外包聚合验证；撤销不应导致密文重加密或密文膨胀。
- 第五段和贡献点：改为三项贡献，分别对应三方 M-LWE key splitting、streaming PIT + sMHT、安全分析与 CCA-oriented robustness。

理由：
- 原引言能读懂，但更像“把 Li et al. 的架构迁移到格密码”的系统论文。新引言将贡献包装为一个明确的信息安全问题：如何在后量子访问控制中同时解决恶意云、TEE 泄漏、EPC 约束和终端轻量化。

引言中文对照：

云辅助 IoT 系统越来越多地把数据存储和访问执行外包给云或边缘基础设施。由于云并不必然可信，数据机密性和授权不应只依赖服务器端访问控制逻辑，而应由密码机制强制执行。CP-ABE 是解决这一问题的自然工具，因为它支持按照表达性访问策略进行一对多细粒度解密。然而，大多数经典 CP-ABE 构造依赖椭圆曲线群上的双线性配对，因此会受到大规模量子攻击威胁。对于生命周期较长的 IoT 数据，ML-KEM 和 ML-DSA 等模格后量子标准为格密码提供了实际部署路径，也推动属性访问控制在后量子基础上进行相应重构。

格基 ABE 为后量子细粒度访问控制提供了有前景的路径。其安全性可以基于 LWE 以及 R-LWE、M-LWE 等结构化变体。现有综述和理论结果已经证明了格基 ABE 的可行性和表达能力，包括支持丰富访问结构和布尔电路的构造。近期方案进一步加入撤销、策略更新、KP-ABE、puncturable ABE 和多授权等功能。不过，这些方案对云辅助 IoT 仍留下一个实践瓶颈：解密通常需要高维矩阵或多项式运算，其成本随访问策略规模增长；撤销也往往引入 update key、punctured ciphertext 或与格维度相关的通信开销。因此，后量子安全是以资源受限终端难以承受的工作量为代价获得的。

硬件辅助密码提供了另一条设计路径。Intel SGX 等 TEE 可以把敏感计算隔离在 enclave 中，并已被用于加速或保护外包访问控制系统。在 ABE 场景中，Li 等人的工作表明，将解密拆分到云、TEE 和用户终端之间，可以在恶意云和侧信道感知模型下降低终端开销。其他 TEE 辅助数据共享方案也改善了撤销、密钥托管、云边部署和应用集成。然而，多数方案仍依赖配对型 ABE、ECDH 风格信道或经典信任假设，无法直接迁移到后量子场景。近期 TEE 内后量子原语评估和边缘 IoT 后量子系统也表明，后量子部署必须考虑 CPU、内存和受限终端开销，不能简单地把格计算搬进 enclave。

因此，直接组合格基 ABE 和 TEE 外包是不够的。首先，原生格秘密密钥满足代数解密关系。如果将这样的密钥直接存入 enclave，Foreshadow 等微架构侧信道攻击可能暴露秘密并导致访问控制机制整体失效。后量子 TEE 辅助 ABE 必须实现优雅退化：即使 enclave 内状态泄漏，攻击者也不能得到原生解密密钥或明文。其次，外包格聚合涉及 $\mathcal{R}_q$ 上的大向量和多项式，而 SGX EPC 内存有限。把所有聚合数据加载进 enclave 做确定性验证效率低，也可能引入额外泄漏面。第三，撤销应在不重加密已有密文、不随撤销用户或属性扩展密文大小的情况下执行。

为解决这些挑战，本文提出 PQ-R-ABE，一个面向云辅助 IoT 的硬件辅助端到端后量子属性访问控制框架。该设计结合 M-LWE CP-ABE、三域密钥拆分、流式验证和带签名的撤销状态。主要贡献如下：

1. 后量子 TEE 辅助 ABE 与三方密钥拆分：设计 M-LWE 兼容的加性 key splitting，将每个原生属性秘密拆成云、TEE 和终端三份。任意真子集都无法恢复原生密钥。终端解密因此与访问策略规模无关；TEE 份额泄漏时，安全性仅退化到 M-LWE 困难性，而不暴露明文。

2. 无密文膨胀的流式验证与撤销：设计流式 Schwartz-Zippel PIT，用相对于策略规模的常数 enclave 内存验证核心外包 transformation 关系。再结合带签名的 sMHT，通过认证状态同步支持用户级和属性级撤销，无需修改已有密文。

3. 安全分析与 CCA-oriented robustness：形式化并证明 sIND-CDA 和 sIND-CHA 安全性；同时使用 M-LWE 访问控制、ML-DSA 状态认证、ML-KEM TEE-DU 信道和 AEAD payload 保护构建协议级后量子保护路径。本文不声称底层 ABE 具有独立 CCA reduction，而是给出系统级鲁棒性论证，说明 PIT validation、channel isolation 和 terminal-side AEAD 如何降低畸形密文带来的有用反馈。

### 4. Related Work 调整

修改内容：
- 在 `Lattice-Based CP-ABE and Revocation` 小节加入 TIFS 近作对比：puncturable ABE、RLP-ABE、switchable-attribute KP-ABE。
- 在 `Hardware-Assisted Data Sharing` 小节加入 RevokAll 与 FACOS 的差异化说明。

理由：
- 目标是投 TIFS，需要更明确地和 TIFS 近作建立上下文，并指出本文不是泛泛的 TEE 系统，而是面向后量子 lattice-ABE、TEE 泄漏退化和低内存 transformation validation 的组合问题。

### 5. SGX / 后量子口径降调

修改内容：
- 在 SGX 预备知识和安全综合小节中加入 caveat：当前商用 SGX attestation 可能仍依赖经典公钥原语。
- 将后量子声称限定为 `cryptographic protocol path` / `protocol-level post-quantum design`。

理由：
- 如果绝对声称全系统后量子，而 attestation 仍使用经典机制，会被审稿人抓住。现在的表述更严谨：核心 PQ-R-ABE 构造可以配合 hybrid attestation 或未来 PQ TEE attestation。

### 6. PIT 表述降调

修改内容：
- 将“验证外包 lattice aggregation 的完整正确性”改为“验证核心 transformation result `y_{PTC}` 与 ciphertext-key products 的代数关系”。
- 在 ECALL 2 和 CCA-oriented robustness 小节明确：辅助 aggregation components 不声称由当前 PIT 完整确定性验证。

理由：
- 避免把方案改成未实现、未实验的增强版 PIT。这样既回应了审稿风险，又保持方案与实验一致。

### 7. sIND-CDA / sIND-CHA oracle 修正

修改内容：
- CDA oracle：`KeyGen(ID,S)` 返回 cloud-side `TK` 和 terminal-side `UDK`，TEE masks 保持 sealed；`CorruptDU(ID)` 返回终端 mask。
- CHA oracle：`KeyGen(ID,S)` 返回 `TK` 和 sealed TEE state，但不返回 `UDK`；`CorruptTEE(ID)` 返回 unsealed TEE masks `AK`。
- 证明中的 oracle 名称同步修正，避免 `CorruptDK` / `CorruptDU` 混用。

理由：
- 原文本中 CHA 的叙述和 oracle 暴露信息不完全一致。新定义保证“TEE 泄漏但终端 UDK 不泄漏”的模型自洽。

### 8. CCA 表述降级

修改内容：
- 小节标题改为 `CCA-Oriented Robustness Rationale`。
- 删除“实现系统级 CCA 安全”的强表述，改为“架构鲁棒性论证，而不是底层 ABE 的 standalone game-based CCA proof”。
- 最终结论改为：这些层次提供 CCA-oriented robustness，限制畸形密文产生有用 decryption feedback。

理由：
- 当前论文没有完整 CCA game 和 reduction。直接声称 CCA security 风险很高，降级为 robustness 更可防守。

### 9. 功能安全对比表修正

修改内容：
- Li et al. 和 Ours 的 security model 改为 `sIND-CDA / sIND-CHA`。
- 正文说明改为：PQ-R-ABE 支持 malicious-cloud deployment、collusion resistance、corrupted-TEE resilience 和 system-level CCA-oriented robustness。

理由：
- 避免“chosen-ciphertext security”一类过强表述，也避免把本文安全模型写窄成只有 sIND-CDA。

### 10. 实验参数安全级别修正

修改内容：
- 将 ML-KEM-768 / ML-DSA-65 说明为 NIST security category 3。
- 明确 NIST category 不是简单的单一 bit-security 数字，而是按 generic block-cipher/hash-function attack cost 进行分类。
- AES-256-GCM 说明为对 Grover 穷举保留约 128-bit post-quantum margin。
- 结论中不再写全系统等价于 256-bit 安全级别，而写使用 ML-KEM-768、ML-DSA-65 和 AES-256-GCM。

理由：
- ML-KEM-768 / ML-DSA-65 与 NIST category 3 对应，不能写成统一 category 5 或全系统 256-bit 等价。AES-256-GCM 的“量子下约 128-bit margin”只适用于对称密钥穷举口径，不能直接改写为 KEM/签名的 NIST category。

### 11. 结论口径同步

修改内容：
- 删除过强架构描述。
- 将 PIT 描述改为验证核心 outsourced transformation relation。
- 将 CCA 相关结论改为 CCA-oriented robustness rationale。
- 将实验参数描述与正文参数小节统一。

理由：
- 摘要、引言、贡献、实验和结论必须口径一致，否则审稿人会认为安全声明前后矛盾。

### 12. 引言参考文献检查与修正

检查结论：
- 引言和紧随其后的 Related Work 中新增、前移的引用均能在 `refs.bib` 中找到，没有缺失 cite key。
- 需要修改的不是大规模换文献，而是让引用支撑的论断更精确，避免把某些文献用于承载过强或不完全对应的结论。

具体修正：
- 将第一段 FIPS 引用所在句改为：ML-KEM 和 ML-DSA 的标准化说明模格密码已有实际部署路径，并由此“motivating analogous redesigns of attribute-based access control”。理由是 FIPS 203/204 直接标准化的是 ML-KEM/ML-DSA，不是 ABE；不能让读者误解为 NIST 标准直接覆盖本文 ABE 方案。
- 在第二段为 M-LWE 增加 `langlois2015worst` 引用。理由是原句只给 R-LWE 配了基础引用，M-LWE 也应有 module-lattice worst-case/average-case reduction 相关依据。
- 将第三段关于 TEE 内 PQC 开销的句子改得更保守：`KEM_TEE_2025` 和 `PQC_FL_2025` 现在支撑的是“TEE/edge-IoT 后量子部署必须考虑 CPU、内存和受限终端开销”，不再让它们承担“直接证明 lattice ABE 聚合会造成显著内存瓶颈”的过强结论。
- 将 Related Work 中对 `TABE2024` 和 `SSIDB2024` 的描述改为更贴合题名和摘要的表述：`TABE2024` 聚焦 TEE-based key hosting，`SSIDB2024` 使用 TEE 辅助 IoT data sharing with CP-ABE and blockchain。理由是原来的 `ECDH-dependent` 和 `single-enclave trust concentration` 对 `TABE2024` 的承载过窄，容易被要求给出更直接证据。
- 将 `SSIDB2024` 的 BibTeX 类型从 `@article` 改为 `@INPROCEEDINGS`。理由是该条目实际有 `booktitle={2024 IEEE International Symposium on Parallel and Distributed Processing with Applications (ISPA)}`，不是期刊论文；若保持 `@article`，IEEE bibliography 输出可能不规范。
- 对引言和 Related Work 中涉及的方案名/缩写做 BibTeX 大小写保护，例如 `RevokAll`、`SSIDB`、`IoT`、`CP-ABE`、`IoMT`、`TEE`、`FACOS`、`ESMAC`、`VDDPI`、`AACS`、`SGX`、`ABE`、`LWE`。理由是 IEEEtran bibliography style 会自动小写未保护的 title 字段，若不保护会把 `SSIDB` 输出成 `Ssidb`、`AACS` 输出成 `Aacs`，影响参考文献专业性。

不建议修改的部分：
- `CloudSecurity2015` 和 `IoTSecurity2015` 仍可保留作为云和 IoT 安全背景综述；虽然年份较早，但只承担背景性论断。
- `BSW07`、`Waters11`、`Regev09`、`Lyubashevsky13`、`Schwartz80`、`Zippel79`、`RFC6962` 属于基础性引用，不受摘要/引言重写影响。
- TIFS 近作 `puncturable2024`、`RLPABE2025`、`keypolicy2024`、`RevokAll2025`、`FACOS2024` 的引入是必要的，因为它们帮助建立目标期刊上下文和本文差异化。

## 三、一致性检查结果

检查范围：`main.tex`

已通过：
- 旧期刊标识已从 `main.tex` 删除，页眉改为 TIFS。
- 标题不再使用原有过强的“全链路”式措辞。
- 引言及 Related Work 中新增引用均有对应 bib 条目，且已修正 FIPS、M-LWE、TEE 内 PQC 开销、`SSIDB2024` 条目类型和相关 bib 标题缩写大小写保护问题。
- 未再声称底层 ABE 具有独立 CCA security；统一为 `CCA-oriented robustness` / `system-level robustness`。
- sIND-CDA / sIND-CHA oracle 已区分 `UDK` 与 `AK`，CHA 不再向攻击者暴露 challenged authorized user 的 terminal mask。
- PIT 未扩展为未实验的完整三分量验证；已明确只验证核心 `y_{PTC}` transformation relation。
- 后量子表述加入 SGX attestation caveat，限定为 protocol-level post-quantum path。
- ML-KEM-768 / ML-DSA-65 标为 NIST security category 3，并区分了该 category 与 AES-256-GCM 的 Grover margin。
- 摘要、引言、贡献点、功能表、实验参数和结论的安全口径已统一。

注意：
- 仓库中的历史笔记、参考材料和论文原文 markdown 仍可能包含旧投稿目标、旧标题或旧安全表述。这些文件不是本轮修改后的 manuscript 正文，因此未主动改动。

## 四、编译与检查

执行命令：

```bash
xelatex -interaction=nonstopmode main.tex
```

结果：
- 编译成功，输出 `main.pdf`，共 17 页。
- 日志中存在 IEEEtran/XeTeX 字体替换警告、少量 underfull/overfull box，以及 bibliography 中一个希腊字母字符的缺字形提示；未出现 LaTeX error。
