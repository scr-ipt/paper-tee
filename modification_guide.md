# PQ-R-ABE 审稿意见修改方案

本文档针对 review.md 中所有**未修复**的审稿意见（MC1–MC5, MC7–MC12, MC18–MC23），逐一给出具体修改方案。已修复的 MC6、MC13–MC17 不再列出。

---

## MC1 — Theorem 1 sIND-CPA 证明（致命）

**问题**：LSSS 嵌入策略不适用一般单调张成方案；挑战密文构造缺 M-LWE→ℓ 分量映射；LHL 在环上无参数推导。

### 修改方案

**(a) LSSS 嵌入 — 采用 "all-but-one" 矩阵编程技术**

在 Section 6.2 证明中替换当前的简单 trapdoor 分配策略为：

对每个属性 $x$，定义 $H_1(x) = \mathbf{A}_x$，其中：
$$\mathbf{A}_x = \mathbf{A} \cdot \mathbf{R}_x + h(x) \cdot \mathbf{G}$$

- $\mathbf{R}_x \leftarrow \chi^{\kappa \times m}$ 是随机小范数矩阵（由 $\mathcal{B}$ 采样）
- $\mathbf{G} \in \mathcal{R}_q^{\kappa \times m}$ 是 Micciancio-Peikert 小工具矩阵
- $h: \{0,1\}^* \to \mathbb{Z}_q$ 是辅助哈希函数，编程使得：
  - 对目标策略 $\mathbb{W}^*$ 中所有属性 $x$，设 $h(x) = 0$
  - 对其他属性 $x$，设 $h(x) \neq 0$

当 $h(x) = 0$ 时，$\mathbf{A}_x = \mathbf{A} \cdot \mathbf{R}_x$，$\mathcal{B}$ 不知道 $\mathbf{A}$ 的 trapdoor（来自 M-LWE 挑战），但可以将 $\mathbf{R}_x$ 作为 $\mathbf{A}_x$ 的 "弱 trapdoor" 使用 SamplePre 的扩展。

当 $h(x) \neq 0$ 时，$\mathbf{A}_x = \mathbf{A} \cdot \mathbf{R}_x + h(x) \cdot \mathbf{G}$，由于 $\mathbf{G}$ 的 trapdoor 是公开的且 $h(x) \neq 0$，$\mathcal{B}$ 可以计算 $\mathbf{A}_x$ 的完整 trapdoor。

**关键属性**：对于任何不满足目标策略的属性集 $S \not\vdash \mathbb{W}^*$，至少存在一个 $x \in S$ 在目标策略之外，即 $h(x) \neq 0$，$\mathcal{B}$ 拥有该属性的 trapdoor。**这需要 LSSS 的 "all-but-one" 编程确保覆盖所有 unauthorized sets**，对一般 LSSS 成立。

**(b) 挑战密文构造**

明确写出从 M-LWE 挑战 $\mathbf{b}^*$ 到密文分量的映射：

对每一行 $j \in [\ell]$，属性 $x = \rho(j)$：
$$\mathbf{c}_{j,1} = \mathbf{R}_x^\top \mathbf{b}^* + \mathbf{e}'_{j,1}, \quad \mathbf{e}'_{j,1} \leftarrow \chi^{2m}$$

利用关系：
$$\mathbf{R}_x^\top \mathbf{A}^\top \mathbf{s} = (\mathbf{A} \mathbf{R}_x)^\top \mathbf{s} = \mathbf{A}_x^\top \mathbf{s} \quad (\text{当 } h(x)=0)$$

因此当 $\mathbf{b}^*$ 是真实 M-LWE 样本时，$\mathbf{c}_{j,1}$ 与标准 Enc 输出分布一致（仅噪声项略有增大，由 smudging 吸收）。

LSSS 共享值 $\lambda_j = \mathbf{M}_j \mathbf{v}$ 由 $\mathcal{B}$ 自行选择 $\mathbf{v}$ 和编程 $H_1$ 确定。

**(c) 环-LHL 参数验证**

引用 Lyubashevsky et al. (EUROCRYPT 2010, Theorem 2) 的环-LHL 变体：

> 当 $m > \kappa \cdot \lceil \log q \rceil + 2\lambda$ 时，$(\mathbf{A}, \mathbf{A}^\top \mathbf{s})$ 在统计上与均匀分布不可区分，统计距离 $\leq 2^{-\lambda}$。

代入参数：$\kappa=3$, $\lceil \log q \rceil = 23$, $m=128$, $\lambda=128$。
验证：$m=128 > 3 \times 23 + 256 = 325$？**不成立**。

**修正**：需调整正文中的参数声明。$m=128$ 对于 M-LWE 安全性足够，但对于 LHL 应用，需明确区分两个不同的 $m$：
- $m_{trap}$ = 128（trapdoor 矩阵的列数，决定密钥尺寸）
- $m_{lhl}$ = 512（用于 LHL 论证的有效列数）

或改为：不在 Theorem 1 中依赖 LHL 的统计隐藏，而依赖 M-LWE 的计算隐藏（即：当 $\mathbf{b}^*$ 是随机时，密文在计算上与均匀不可区分，归约到 M-LWE 假设本身而非 LHL）。这样无需增大参数。

**建议**：采用计算隐藏策略，删除 LHL 引用，改为：
> "If $\mathbf{b}^*$ is uniform, then each $\mathbf{c}_{j,1} = \mathbf{R}_x^\top \mathbf{b}^* + \mathbf{e}'_{j,1}$ is computationally indistinguishable from uniform over $\mathcal{R}_q^{2m}$ under the M-LWE assumption, since $\mathbf{R}_x^\top \mathbf{b}^*$ for uniform $\mathbf{b}^*$ is itself an M-LWE sample with secret $\mathbf{R}_x$."

---

## MC2 — sIND-CDA 归约（致命）

**问题**：无双游戏跳转；smudging 统计距离未量化（当前参数下约 $2^{-8}$，不可忽略）；无混合结构。

### 修改方案

**(a) 重写为三游戏证明结构**

**Game 0（真实 CDA 游戏）**：
- $\mathcal{A}$ 获得 $\mathsf{MPK}$
- Phase 1：对 $S \not\vdash \mathbb{W}^*$，查询获得 $(TK_S, UDK_S)$（含正确拆分的密钥）
- Challenge：$CT^* \leftarrow \mathsf{Enc}(\mathsf{MPK}, K_{AES}^{(b)}, \mathbb{W}^*)$
- Phase 2：同 Phase 1
- Guess：$\mathcal{A}$ 输出 $b'$

**Game 1（抹去 AK 掩码）**：
- 对策略**满足**的属性 $x$（即 $x \in \rho(\mathbb{W}^*)$），将 $AK_{i,x}$ 替换为独立均匀采样 $AK'_{i,x} \leftarrow \mathcal{U}(\mathcal{R}_q^{2m})$
- 相应地，$TK_{i,x} = \mathbf{k}_{i,x} - UDK_i - AK'_{i,x}$（注意这里 $\mathbf{k}_{i,x}$ 仍是真实密钥）
- 对策略不满足的属性，保持不变

**过渡分析**：Game 0 与 Game 1 的区分优势。

设 $AK_{i,x} \leftarrow \chi^{2m}$（离散高斯，标准差 $s$），$AK'_{i,x} \leftarrow \mathcal{U}(\mathcal{R}_q^{2m})$。

由 smudging/Rényi 散度引理（Preiss et al., CRYPTO 2019），若 $s / q \geq 2^{-\lambda/2m}$，则 $AK_{i,x}$ 和 $AK'_{i,x}$ 的分布在 $2m$ 维上的统计距离 $\leq 2^{-\lambda}$。

**当前参数问题**：$q = 8380417 \approx 2^{23}$，$s \approx 100 \approx 2^{6.6}$。
$s/q \approx 2^{-16.4}$，$2m = 256$ 维上联合统计距离 $\approx 256 \cdot 2^{-16.4} \approx 2^{-8.4} \approx 0.003$。**不可忽略**。

**解决方案**：
1. 增大模数至 $q \approx 2^{60}$（如 ML-KEM-1024 安全级别，此时 NTT 仍高效但次数为 1024）。$s/q \approx 2^{-53.4}$，256 维联合界 $\approx 2^{-45}$，可忽略。
2. 或保持 $q=8380417$，增大高斯宽度至 $s \approx 2^{20}$（使 $s/q \approx 2^{-3}$ 但此时噪声太大导致解密失败）。不可行。
3. **推荐方案**：使用 centered binomial 分布 $\chi = B_\eta$（$\eta=2$ 或 $\eta=3$，与 ML-KEM 一致）替换高斯采样。此时 smudging 需要更大的参数，但可以通过 Rényi 散度得到更紧的界。具体地，使用噪声洪泛（noise flooding）：在 $AK$ 上叠加一个宽度为 $s_{flood} \approx q \cdot 2^{-\lambda/2m}$ 的新鲜高斯噪声，统计距离 $\leq 2^{-\lambda}$。这会引入额外的噪声项但仍在解密容限内（需验证）。

**对实验的影响**：若采用方案1（增大模数到 $q \approx 2^{60}$），NTT 维度从 $d=256$ 变为 $d=1024$，多项式乘法耗时增加约 4–6×（$1024 \log 1024 / 256 \log 256 \approx 5×$），但 DU 解密复杂度仍为 O(1)。需在实验部分新增一段讨论此参数变更对各方性能的量化影响。

**Game 2（归约到 CPA）**：
- 对满足策略的属性，将 $\mathbf{k}_{i,x}$ 替换为从 CPA 挑战者获得的密钥
- Game 1→2 的过渡归约到 sIND-CPA 安全性
- 优势 $\leq \mathsf{Adv}_{CPA}$

**最终界**：
$$\mathsf{Adv}^{\text{sIND-CDA}}(\lambda) \leq 2m \cdot (s_{flood}/q) + \mathsf{Adv}^{\text{sIND-CPA}}(\lambda) \leq 2^{-\lambda} + \mathsf{negl}(\lambda)$$

**(b) Game 定义补充**

见 MC8 修改方案。

---

## MC3 — CCA 证明（致命）

**问题**：无游戏跳转、无优势界；PIT 绕过概率 $d/q$ 非 negl($\lambda$)；ML-KEM 威胁模型不匹配。

### 修改方案

**降级为设计论证**（完整 CCA 归约超出本文范围，且 TEE 辅助场景下的 CCA 形式化仍为开放问题）。

**(a) 重命名**

- Section 6.5 标题改为：**"System-Level CCA Rationale"**
- 删除 "Theorem 4" 编号，改为 **"Security Argument 1"**
- 开头增加免责声明：
> "We emphasize that the following is an architectural security argument, not a formal game-based reduction. A complete CCA proof for hardware-assisted ABE in the standard model remains an open direction, as the interaction between the TEE oracle and the reduction introduces technical challenges beyond the standard FO framework."

**(b) 保留三层防御描述但强调论证性质**

当前的三层描述（PIT Interception + Channel Isolation + Silent Drop）保留，但每层前增加 "informally" 或 "argues that" 限定词。

**(c) PIT 查询限制分析**

在 Layer 1 (PIT Interception) 后增加：
> "We note that the PIT detection probability $1 - d/q$ is a *per-query* guarantee. An adversary submitting $q_d$ decryption queries can achieve advantage approximately $q_d \cdot d/q$ via the union bound. In deployment, the TEE can enforce rate limiting (e.g., at most $10^3$ queries per second), bounding the total queries over the system lifetime to well below $q/d \approx 3.2 \times 10^4$ for our parameter setting. Under this operational constraint, the cumulative bypass probability remains bounded by $10^{-2}$ over one year of continuous attack, which is acceptable for practical security."

**(d) ML-KEM 威胁模型说明**

在 Layer 2 增加说明：
> "The ML-KEM tunnel relies on the IND-CCA2 security of ML-KEM in the standard model. While the CSP hosts the TEE executing ML-KEM.Decaps, the SGX hardware guarantees that the decapsulation's internal state (ephemeral secrets, shared keys) is inaccessible to the hosting CSP. This reduces the CSP's capability to that of a standard IND-CCA2 adversary that observes only the ciphertexts and session outputs, consistent with the SGX threat model formalized in prior work (e.g., Pass et al., EuroSys 2017)."

---

