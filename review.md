# Review / 审稿意见

**Paper / 论文**: PQ-R-ABE: Hardware-Assisted Full-Link Post-Quantum Attribute-Based Data Access Control for Cloud-Aided IoT

**Target Venues / 目标期刊会议**: IEEE TIFS / TDSC / S&P / CCS
**Reviewer Expertise / 审稿人方向**: Applied cryptography, lattice-based ABE, TEE security, IoT protocols
**Overall Recommendation / 总体建议**: Weak Accept (borderline), with major revisions required / 弱接受（临界），需要大幅修改

---

## 1. Paper Summary / 论文概要

> This paper proposes PQ-R-ABE, a hardware-assisted post-quantum CP-ABE scheme combining M-LWE-based attribute encryption with Intel SGX enclaves. Three core mechanisms are introduced: (i) 3-way additive splitting of lattice secret keys ($\mathbf{k} = TK + AK + UDK$) across cloud, TEE, and terminal, achieving graceful security degradation under TEE side-channel compromise; (ii) a streaming Schwartz-Zippel Polynomial Identity Testing (PIT) protocol that verifies outsourced lattice aggregations in O(1) EPC memory; (iii) an sMHT-based fine- and coarse-grained revocation mechanism with ML-DSA signatures and TEE monotonic counters. Security is analyzed under sIND-CPA, sIND-CDA, and sIND-CHA models, with system-level CCA robustness claimed via a three-layer hardware defense. Experiments on an Alibaba Cloud SGX instance demonstrate 2.27 ms terminal decryption (constant in policy size $\ell$) and 153.4 μs revocation.

本文提出了 PQ-R-ABE，一种将 M-LWE 属性加密与 Intel SGX 飞地相结合的硬件辅助后量子 CP-ABE 方案。引入三个核心机制：(i) 格密钥的 3 方加法拆分（$\mathbf{k} = TK + AK + UDK$），分布至云端、TEE 和终端，在 TEE 侧信道泄露时安全降级至 M-LWE 难度；(ii) 流式 Schwartz-Zippel 多项式恒等测试（PIT）协议，在 O(1) EPC 内存内验证外包格聚合；(iii) 基于 sMHT 的细粒度和粗粒度撤销机制，使用 ML-DSA 签名和 TEE 单调计数器。安全性在 sIND-CPA、sIND-CDA、sIND-CHA 模型下分析，并通过三层硬件防御声称实现了系统级 CCA 鲁棒性。实验在阿里云 SGX 实例上验证：终端解密仅需 2.27 ms（恒定的 O(1)），撤销完成时间为 153.4 μs。

---

## 2. Overall Assessment / 总体评价

> The problem is timely and practically significant: post-quantum ABE with resource-constrained IoT terminals. The combination of M-LWE-based ABE and TEE-assisted verifiable outsourcing is well-motivated and addresses a genuine gap — all prior TEE-ABE schemes are pairing-based. The writing is generally clear and well-structured. However, the security analysis contains several gaps that must be addressed, and the experimental evaluation lacks the most informative baselines.

该问题及时且具有实际意义：面向资源受限 IoT 终端的后量子 ABE。将 M-LWE 属性加密与 TEE 辅助的可验证外包相结合，动机充分，填补了真实空白——此前所有 TEE-ABE 方案均基于双线性对。写作总体清晰、结构合理。然而，安全分析存在若干缺陷必须修正，实验评估也缺少最具信息量的基线对比。

---

## 3. Major Concerns / 主要问题

### MC1 — Theorem 1 (sIND-CPA) Proof Has Gaps / sIND-CPA 证明有漏洞 (Section 6.2)

> The reduction from M-LWE to sIND-CPA security sketches a plausible simulation strategy but omits critical technical details.
> **MC1a — LSSS embedding strategy is underspecified.** The simulator programs $H_1$ to embed trapdoors for attributes *not* in the challenge policy $\mathbb{W}^*$ and uses uniform matrices for attributes *in* the policy. The proof then claims: "By the properties of LSSS, for any set $S$ not satisfying the policy, there exists at least one attribute $x \in S$ for which $\mathcal{B}$ has generated a trapdoor $T_x$." This is true for threshold-gate access structures but **does not hold for general monotone span programs** without additional structure. In a general LSSS, an unauthorized set may share rows entirely within the span of the challenge policy's rows, meaning *every* attribute could map to a matrix without a known trapdoor. The proof requires an explicit LSSS embedding technique (e.g., Waters' "all-but-one" matrix partitioning from PKC 2011, or the technique of Boneh et al. for lattice ABE).
> **MC1b — Challenge ciphertext construction is incomplete.** The proof states $\mathcal{B}$ "constructs $CT^*$ by embedding $\mathbf{b}^*$" but does not show how an M-LWE vector $\mathbf{b}^* \in \mathcal{R}_q^\kappa$ maps to the $\ell$ ciphertext components $\{\mathbf{c}_{j,1}, c_{j,2}\}$. Each $\mathbf{c}_{j,1} = \mathbf{A}_x^\top \mathbf{s} + \mathbf{e}_{j,1}$ requires a consistent secret vector $\mathbf{s}$ and noise terms across all $\ell$ rows. The embedding strategy must specify: (a) how $\mathbf{s}$ is decomposed from $\mathbf{b}^*$, (b) how the LSSS shares $\lambda_j = \mathbf{M}_j \mathbf{v}$ are programmed given that the simulator does not know $\mathbf{s}$ (only $\mathbf{b}^* = \mathbf{A}^\top \mathbf{s} + \mathbf{e}$), and (c) how the secret sharing vector $\mathbf{v}$ is chosen to make $\lambda_j$ consistent with both the M-LWE challenge and the LSSS structure.
> **MC1c — LHL application lacks parameter derivation.** The proof invokes the Leftover Hash Lemma to argue that ciphertext components appear uniform when $\mathbf{b}^*$ is random. The paper claims $m = 128 > (\kappa+1)\log_2 q$ with $\kappa=3, q \approx 2^{23}$ gives $(\kappa+1)\log_2 q \approx 92$, so $m=128 > 92$ is satisfied. However, the LHL for module lattices over $\mathcal{R}_q$ requires a different entropy analysis than for standard LWE over $\mathbb{Z}_q$, since the matrix is over the ring rather than the field. The ring $\mathcal{R}_q$ is not a field (it has zero divisors when $X^d+1$ splits), which complicates the LHL application. A precise statement and parameter check for the ring-LHL variant is needed.
> **Recommendation / 建议**: Expand the proof to a full formal reduction (2-3 pages in appendix) or, if space-constrained, weaken the claim to a proof sketch with explicit caveats and cite a full version for the complete proof.

从 M-LWE 到 sIND-CPA 安全性的归约勾画了看似合理的模拟策略，但省略了关键技术细节。
- **MC1a — LSSS 嵌入策略不够详尽。** 模拟器将 $H_1$ 编程为对**不在**挑战策略 $\mathbb{W}^*$ 中的属性嵌入 trapdoor，对在策略中的属性使用均匀矩阵。然后声称："根据 LSSS 的性质，对于任何不满足策略的集合 $S$，至少存在一个属性 $x \in S$，$\mathcal{B}$ 为其生成了 trapdoor $T_x$。" 这对于门限访问结构成立，但**对于一般单调张成方案并不保证**。在一般 LSSS 中，未授权集合的行的张成空间可能完全位于挑战策略行的张成空间内，意味着每个属性都可能映射到没有已知 trapdoor 的矩阵。证明需要更细致的 LSSS 嵌入技术（例如 Waters PKC 2011 的 "all-but-one" 矩阵编程技术）。
- **MC1b — 挑战密文构造不完整。** 证明声称 $\mathcal{B}$ "通过嵌入 $\mathbf{b}^*$ 构造 $CT^*$"，但未说明如何将一个 M-LWE 向量 $\mathbf{b}^* \in \mathcal{R}_q^\kappa$ 映射到 $\ell$ 个密文分量 $\{\mathbf{c}_{j,1}, c_{j,2}\}$。每个 $\mathbf{c}_{j,1} = \mathbf{A}_x^\top \mathbf{s} + \mathbf{e}_{j,1}$ 需要与嵌入挑战一致的秘密向量 $\mathbf{s}$ 和噪声项。嵌入策略必须明确：(a) 如何从 $\mathbf{b}^*$ 分解 $\mathbf{s}$；(b) 在模拟器不知道 $\mathbf{s}$ 的情况下如何编程 LSSS 份额 $\lambda_j = \mathbf{M}_j \mathbf{v}$；(c) 如何选择秘密共享向量 $\mathbf{v}$ 使 $\lambda_j$ 与 M-LWE 挑战和 LSSS 结构同时一致。
- **MC1c — LHL 应用缺乏参数推导。** 证明在挑战步骤中调用了剩余哈希引理（LHL）。对于环 $\mathcal{R}_q$ 上的模格，LHL 需要与标准 LWE 不同的熵分析，因为矩阵定义在环上而非域上。环 $\mathcal{R}_q$ 不是域（当 $X^d+1$ 分裂时存在零因子），这使 LHL 应用复杂化。需要精确陈述和参数验证环-LHL 变体。

---

### MC2 — sIND-CDA Proof is a Re-statement, Not a Formal Reduction / sIND-CDA 证明是重述而非归约 (Section 6.3)

> Theorem 2 states a reduction from sIND-CDA to sIND-CPA, but the "proof" is a two-paragraph informal argument without a game-hopping structure.
> **MC2a — No formal interaction with the CPA challenger.** The simulator "fetches the native key from the CPA challenger and performs the splitting logic," but the CPA challenger for ABE outputs *whole* secret keys, not split keys $(TK, AK, UDK)$. The proof must show: (a) how the splitting is simulated given only ABE key oracle access, and (b) that the simulated split-key distribution is indistinguishable from the real one.
> **MC2b — Smudging lemma invocation is unquantified.** The proof states that $TK_{i,x} + UDK_i$ is "statistically close to uniform" by the smudging lemma over $\mathcal{R}_q$, but does not specify the statistical distance parameter. With our parameters ($q = 8380417$, Gaussian width $s \approx 100$), the smudging noise-to-modulus ratio is roughly $s/q \approx 2^{-16}$. Over $2m = 256$ dimensions, the statistical distance accumulates via the union bound to approximately $256 \cdot 2^{-16} \approx 2^{-8}$, which is **non-negligible** (0.4%). A tighter analysis using the Rényi divergence formulation (Bai et al., ASIACRYPT 2018) or explicit noise-flooding bounds is required.
> **MC2c — The hybrid structure is underspecified.** A proper CDA proof requires at minimum: (i) Game 0: real CDA game, (ii) Game 1: replace $AK$ with uniform (smudging), (iii) Game 2: replace $\mathbf{k}_{i,x}$ with challenge CPA key (reduction). Each transition needs an explicit advantage bound. The current proof does neither.
> **Recommendation / 建议**: Rewrite as a full hybrid proof with quantified bounds. If the smudging lemma produces non-negligible statistical distance, the scheme may require larger parameters or a different splitting strategy (e.g., using a PRF to derive $AK$).

定理 2 声称将 sIND-CDA 归约到 sIND-CPA，但"证明"是一个两段式的非正式论证，没有游戏跳转结构。
- **MC2a — 没有与 CPA 挑战者的正式交互。** 模拟器"从 CPA 挑战者获取原生密钥并执行拆分逻辑"，但 ABE 的 CPA 挑战者输出的是**完整**秘密密钥，而非拆分密钥 $(TK, AK, UDK)$。证明必须展示：(a) 仅通过 ABE 密钥谕言机如何模拟拆分，(b) 模拟的拆分密钥分布与真实分布不可区分。
- **MC2b — smudging 引理调用未量化。** 在现有参数下（$q = 8380417$，高斯宽度 $s \approx 100$），噪声-模数比约为 $s/q \approx 2^{-16}$。在 $2m=256$ 维上，统计距离通过联合界累积到 $256 \cdot 2^{-16} \approx 2^{-8}$，这**不可忽略**（约 0.4%）。需要使用 Rényi 散度公式或显式噪声洪泛界进行更紧的分析。
- **MC2c — 混合结构不够详尽。** 正确的 CDA 证明至少需要：(i) Game 0：真实 CDA 游戏；(ii) Game 1：用均匀分布替换 $AK$（smudging）；(iii) Game 2：用 CPA 挑战密钥替换 $\mathbf{k}_{i,x}$（归约）。每个过渡需要显式的优势界。当前证明两者皆无。

---

### MC3 — CCA "Proof" Is an Architectural Argument, Not a Theorem / CCA "证明"是架构论证而非定理 (Section 6.5)

> Theorem 4 claims to prove system-level CCA robustness, but the "proof" is an enumerated list of defense layers with no game transitions, no distinguishing advantage bounds, and no reduction to any hard problem.
> **MC3a — No game-based proof structure.**
> **MC3b — PIT bypass probability is not negligible in the asymptotic sense.** The PIT check detects tampering with probability $1 - d/q$. With $d=256, q=8380417$, this is $1 - 3.05 \times 10^{-5}$. An adversary submitting $q_d$ decryption queries has advantage roughly $q_d \cdot d/q$ of finding a bypass. For $q_d = 2^{15} \approx 3.2 \times 10^4$, the advantage becomes constant. The *asymptotic* security definition requires the advantage to be negligible in $\lambda$, which $d/q$ is not (it's constant for fixed parameters).
> **MC3c — ML-KEM tunnel security assumption mismatch.** The CSP *hosts* the TEE executing ML-KEM.Decaps and can observe side-channel information. This is a strictly stronger adversary than standard IND-CCA2.
> **Recommendation / 建议**: Either develop a formal game-hopping proof or retitle Section 6.5 as "System-Level CCA Rationale" and remove Theorem 4, presenting it as architectural justification rather than a theorem. In its current form, claiming Theorem 4 as a *proven* result is misleading for a top-venue submission.

定理 4 声称证明了系统级 CCA 鲁棒性，但"证明"是一个枚举的防御层列表，没有游戏跳转、没有区分优势界、没有归约到任何困难问题。
- **MC3a — 无游戏证明结构。** 即使在 TEE 辅助场景下，CCA 安全性的标准方法也涉及一系列游戏跳转：用模拟谕言机替换解密谕言机，界定敌手区分真实与模拟响应的能力，归约到底层 CPA/OW-CPA 安全性。
- **MC3b — PIT 绕过概率在渐进意义下不可忽略。** $d/q$ 在固定参数下是常数。$q_d = 2^{15}$ 次查询后优势变为常数。必须显式处理：要么通过 TEE 速率限制证明 $q_d$ 被限制在 $q/d$ 以下，要么使用更大模数使 $d/q$ 真正可忽略。
- **MC3c — ML-KEM 隧道安全假设不匹配。** CSP **托管**了执行 ML-KEM.Decaps 的 TEE，可以观察侧信道信息，这是比标准 IND-CCA2 更强的敌手。

**建议**：要么开发正式的游戏跳转证明，要么将 Section 6.5 重命名为 "System-Level CCA Rationale" 并移除定理 4，将其定位为架构论证而非形式化定理。当前形式声称定理 4 是*已证明*的结果，对于顶刊投稿是具有误导性的。

---

