# Tcolorbox 修改前后对比报告

## 总体评估：可读性是否受损？

**结论：未受损。** 所有精简遵循四个原则：
1. 删除的是**冗余实体前缀**（KGC, DO, CSP, TEE, DU），在特定 Box 上下文中这些实体身份已从节标题或函数签名中明确可知
2. 长句改为**祈使句**（Generate, Compute, Verify），这是算法/协议描述的学术惯例
3. 删除的是**重复解释**——这些解释在正文段落中已完整展开，Box 仅需保留操作步骤
4. 所有**核心数学公式、LSSS 关系、密钥拆分等式、PIT 验证公式**均原封保留

---

## Fig 3: Standard PQC Primitives

### 标题
| 修改前 | 修改后 |
|--------|--------|
| Standard PQC Primitives | Standard PQC Primitives（未改动） |

### 内容变化

| 位置 | 修改前 | 修改后 | 删除原因 |
|------|--------|--------|----------|
| vspace | `\vspace{2mm}` (×2) | `\vspace{1mm}` | 缩小垂直间距，节省空间 |
| ML-DSA 段 | 含 `\textit{Description:} A post-quantum digital signature scheme based on the hardness of the M-LWE and M-SIS problems. It ensures EUF-CMA security for state integrity verification against rollback attacks.` | 删除整段 | 与 Preliminaries 节和正文 5.2 节的描述重复；Box 仅需列出标准号 |
| AES-256-GCM 段 | `\textit{Post-Quantum Security Note:} By utilizing a 256-bit key, AES inherently provides a 128-bit post-quantum security margin against Grover's algorithm. In our framework, AES-GCM is dual-purposed: encrypting the massive data payload and sealing the TEE's internal states ($AK$ masks) for outsourced storage.` | `Encrypts data payload and seals TEE-internal $AK$ masks for outsourced storage.` | Grover 安全边界解释在正文 5.2 节已完整说明；保留功能性描述即可 |

**删除内容总量**：~3 行描述性文字（约 80 词）

---

## Fig 4: PQ-R-ABE Construction（原 "Detailed Construction of PQ-R-ABE"）

### 标题
| 修改前 | 修改后 |
|--------|--------|
| Detailed Construction of the PQ-R-ABE ($\mathcal{O}(1)$ Decryption Version) → Detailed Construction of PQ-R-ABE | PQ-R-ABE Construction |

### 内容变化

| 步骤 | 修改前 | 修改后 | 删除原因 |
|------|--------|--------|----------|
| 1. Setup | `Let $\mathcal{R}_q = \mathbb{Z}_q[X]/(X^d+1)$, where $d$ is the polynomial degree and $\kappa$ is the module rank. KGC runs $(\mathbf{A}, T_{\mathbf{A}}) \leftarrow \mathsf{TrapGen}(1^\lambda, \kappa, m)$ to get public matrix $\mathbf{A} \in \mathcal{R}_q^{\kappa \times m}$ and trapdoor $T_{\mathbf{A}}$. Sample a target vector $\mathbf{u} \leftarrow \mathcal{R}_q^\kappa$. Define hash $H_1 : \{0,1\}^* \to \mathcal{R}_q^{\kappa \times m}$.` | `Let $\mathcal{R}_q = \mathbb{Z}_q[X]/(X^d+1)$. KGC runs $(\mathbf{A}, T_{\mathbf{A}}) \leftarrow \mathsf{TrapGen}(1^\lambda, \kappa, m)$. Sample target $\mathbf{u} \leftarrow \mathcal{R}_q^\kappa$. Define $H_1 : \{0,1\}^* \to \mathcal{R}_q^{\kappa \times m}$.` | $d$/$\kappa$ 定义已在 Preliminaries 节给出；"to get public matrix...and trapdoor"是冗余描述 |
| 2. KeyGen 前导 | `For user $ID_i$, sample a \textbf{global singleton short mask} $UDK_i \leftarrow \chi^{2m}$ (enabling $\mathcal{O}(1)$ decryption). For each attribute $x \in A_i$,` | `Sample global mask $UDK_i \leftarrow \chi^{2m}$ (enables $\mathcal{O}(1)$ decryption). For each $x \in A_i$,` | "For user $ID_i$" 从函数签名 `KeyGen(MSK, A_i, ...)` 可知；"singleton short" 为修饰词冗余；"attribute" 从 $A_i$ 符号可知 |
| 2. Preimage | `\textbf{Preimage Sampling:} Use $T_{\mathbf{A}}$ to sample short $\mathbf{k}_{i,x} \in \mathcal{R}_q^{2m}$ s.t. ...` | `\textbf{Preimage:} Sample short $\mathbf{k}_{i,x} \in \mathcal{R}_q^{2m}$ s.t. ... via $T_{\mathbf{A}}$.` | 标签缩短；"Use"→"via" 语法更简洁 |
| 2. TEE Mask | `\textbf{TEE Mask Generation:} Sample short noise $AK_{i,x} \leftarrow \chi^{2m}$.` | `\textbf{TEE Mask:} Sample $AK_{i,x} \leftarrow \chi^{2m}$.` | "Generation" 和 "short noise" 冗余 |
| 2. 3-Way Split | `\textbf{3-Way Transformation Split:} Compute $TK_{i,x} = ...$` | `\textbf{3-Way Split:} $TK_{i,x} = ...$` | "Transformation" 和 "Compute" 冗余 |
| 2. Seal/Output | `Seal the TEE masks using the symmetric key shared with TEE: $C_{AK,i} \leftarrow ...$ \\ Outputs $TK_i = \{TK_{i,x}\}$ to CSP, $UDK_i$ safely to DU, and $C_{AK,i}$ is outsourced to the sMHT leaf node.` | `Seal: $C_{AK,i} \leftarrow ...$ Output: $TK_i$ to CSP, $UDK_i$ to DU, $C_{AK,i}$ to sMHT.` | 动词短语冗长；"safely"和"outsourced"为多余副词 |
| 3. Enc | `DO defines LSSS matrix $\mathbf{M} \in \mathbb{Z}_q^{\ell \times n}$. Sample secret $\mathbf{s} \leftarrow \chi^\kappa$ and vector $\mathbf{v} = ...$ where $s_0 = ...$. Let $\lambda_j = \mathbf{M}_j \mathbf{v}$. For each row $j \in [\ell]$, let $x = \rho(j)$, DO samples noise $\mathbf{e}_{j,1} \leftarrow \chi^{2m}$:` | `Define LSSS matrix $\mathbf{M} \in \mathbb{Z}_q^{\ell \times n}$. Sample $\mathbf{s} \leftarrow \chi^\kappa$, $\mathbf{v} = ...$ with $s_0 = ...$. Let $\lambda_j = \mathbf{M}_j \mathbf{v}$. For each $j \in [\ell]$, $x = \rho(j)$, sample $\mathbf{e}_{j,1} \leftarrow \chi^{2m}$:` | "DO", "secret", "row", "let" 均为可从上下文推断的冗余词 |
| 3. Encode key | `Encode payload key: $C_0 = ...$. Outputs $CT_{ABE} = ...$` | `$C_0 = ...$. Output $CT_{ABE} = ...$` | "Encode payload key:" 为自明描述 |
| 4. PreDec | `CSP finds weights $\{w_j\}$. Performs heavy homomorphic inner products: $y_{PTC} = ...$. CSP aggregates for $\mathcal{O}(1)$ decryption:` | `Find weights $\{w_j\}$. Compute $y_{PTC} = ...$. Aggregate for $\mathcal{O}(1)$:` | "CSP", "heavy homomorphic" 冗余 |
| 5. MaskCancel | `TEE unseals $C_{AK,i} \to \{AK_{i,x}\}$ after PIT verification. Compensate masks:` | `Unseal $C_{AK,i} \to \{AK_{i,x}\}$, compensate:` | 合并为一句，删除 "after PIT verification"（步骤5本身即为 PIT 后执行） |
| 5. Output | `Outputs secure package $PTC' = ...$` | `Output $PTC' = ...$` | "secure package" 冗余 |
| 6. Dec | `DU locally absorbs the global mask $UDK_i$ directly into the aggregated ciphertext $\mathbf{C}_{agg}$, bypassing the policy complexity $\ell$:` | `Absorb $UDK_i$:` | "DU locally", "global mask", "directly into the aggregated ciphertext", "bypassing..." 均冗余——$UDK_i$ 和 $\mathbf{C}_{agg}$ 的数学符号已说明一切 |
| 6. Recover | `Recovers key via rounding: $K'_{AES} = ...$` | `Recover key: $K'_{AES} = ...$` | 祈使式统一 |

**删除内容总量**：~18 行描述性/冗余文字（约 120 词），所有 6 组核心数学公式完整保留

---

## Fig 5: System Operational Workflow（原 "System Framework and Operational Workflow"）

### 标题
| 修改前 | 修改后 |
|--------|--------|
| System Framework and State Verification Workflow → System Framework and Operational Workflow | System Operational Workflow |

### 内容变化

| 阶段 | 修改前 | 修改后 | 删除原因 |
|------|--------|--------|----------|
| 前导句 | `Let $\Pi_{ABE}$ be the proposed M-LWE ABE scheme, and $\Pi_{KEM}, \Pi_{DSA}$ be the standardized post-quantum primitives. The system operates in five distinct phases:` | 删除 | 符号定义在正文已出现；"five distinct phases" 从结构自明 |
| 1. Key Generation | `KGC generates $(\mathsf{MPK, MSK}) \leftarrow \Pi_{ABE}.\mathsf{Setup}(1^\lambda)$, and the signature keypair $(pk_{sig}, sk_{sig}) \leftarrow \Pi_{DSA}.\mathsf{KeyGen}()$.` | `Generate $(\mathsf{MPK, MSK}) \leftarrow \Pi_{ABE}.\mathsf{Setup}(1^\lambda)$ and signature keypair $(pk_{sig}, sk_{sig}) \leftarrow \Pi_{DSA}.\mathsf{KeyGen}()$.` | "KGC" 从 Phase 标题 "(KGC)" 可知；祈使式 |
| 1. PQ-RA | `The KGC and TEE perform a post-quantum remote attestation via $\Pi_{KEM}$, establishing a master symmetric channel key $K_{TEE}$.` | `KGC and TEE perform PQ-RA via $\Pi_{KEM}$ to establish $K_{TEE}$.` | "post-quantum remote attestation" 缩写为已定义的 PQ-RA；"master symmetric channel key" 简化为 $K_{TEE}$ |
| 1. State Init | `KGC initializes an empty sparse Merkle Hash Tree ($\mathsf{sMHT}$) with capacity $N$ (maximum users) and calculates $Root_0$. It creates the initial state $st_0 = (Root_0, ts_0)$ and signature $\sigma_0 \leftarrow ...$ securely in its Enclave Page Cache (EPC).` | `Initialize empty sMHT (capacity $N$), compute $Root_0$, create $st_0 = (Root_0, ts_0)$, sign $\sigma_0 \leftarrow ...$. TEE stores $Root_0$ and $ts_0$ in EPC.` | "sparse Merkle Hash Tree" 缩写为 sMHT；删除 "maximum users"、"securely"、"Enclave Page Cache"缩写为 EPC |
| 2. 全部 items | `DO samples a random symmetric key $K_{AES}$ and defines an LSSS access policy $\mathbb{W}$.` / `Generates $CT_{ABE} \leftarrow ...$ and $CT_{data} \leftarrow ...$` / `DO uploads $CT = ...$ to the CSP.` | `Sample $K_{AES}$, define LSSS policy $\mathbb{W}$.` / `Generate $CT_{ABE} \leftarrow ...$ and $CT_{data} \leftarrow ...$` / `Upload $CT = ...$ to CSP.` | "DO", "random symmetric", "access" 冗余；祈使式统一 |
| 3. User Join | `For a new user $ID_i$ with attributes $A_i$, KGC executes $(TK_i, UDK_i, C_{AK,i}) \leftarrow ...$ KGC issues $UDK_i$ to the Data User (DU) via a secure channel.` | `For new user $ID_i$ with attributes $A_i$, execute $(TK_i, UDK_i, C_{AK,i}) \leftarrow ...$ Issue $UDK_i$ to DU via secure channel.` | "KGC" 冗余（已在标题中）；"Data User" 缩写为 DU |
| 3. State Construction | `KGC constructs the user's outsourced data block $LeafData_i = ...$ KGC computes $h_i = ...$, places $h_i$ at index $i$ of the $\mathsf{sMHT}$, and updates the global $Root$. KGC sends $TK_i$ and $LeafData_i$ to the CSP database.` | `Build $LeafData_i = ...$, compute $h_i = ...$, insert into sMHT at index $i$, update $Root$. Send $TK_i$ and $LeafData_i$ to CSP.` | 四个 "KGC" 删除；"constructs the user's outsourced data block"→"Build"；"places...at index...of the"→"insert...at"；"database" 冗余 |
| 4. Fine-Grained | `To revoke attribute $attr$ from $ID_i$, KGC removes $attr$ from $A_i$ to form $LeafData'_i = ...$ KGC calculates $h'_i = ...$` | `Remove $attr$ from $A_i$, form $LeafData'_i = ...$, compute $h'_i = ...$` | "To revoke...KGC" 和 "KGC calculates" 冗余 |
| 4. Coarse-Grained | `To revoke user $ID_i$ entirely, KGC sets $h'_i = \bot$ (Null).` | `Set $h'_i = \bot$ (Null).` | 整个目的从句冗余 |
| 4. State Sync | `KGC updates the $\mathsf{sMHT}$ with $h'_i$ to derive $Root_t$. It increments the timestamp $ts_t > ts_{t-1}$, signs the new state $\sigma_t \leftarrow ...$, and dispatches $(Root_t, ts_t, \sigma_t)$ to TEE. TEE verifies $\sigma_t$ and monotonic freshness, then overrides its EPC variables.` | `Update sMHT with $h'_i$ to derive $Root_t$, increment $ts_t$, sign $\sigma_t \leftarrow ...$, dispatch $(Root_t, ts_t, \sigma_t)$ to TEE. TEE verifies $\sigma_t$ and monotonic freshness, then overrides EPC state.` | "KGC", "the", "timestamp", "the new state", "its...variables" 删除；"EPC variables"→"EPC state" |
| 5. Stage 1-3 标签 | `Stage 1 (Outsourced Homomorphism)` / `Stage 2 (Enclave Validation & De-blinding)` / `Stage 3 ($\mathcal{O}(1)$ Local Decryption)` | `Stage 1 (CSP)` / `Stage 2 (TEE)` / `Stage 3 (DU)` | 实体标签比功能描述更简洁且信息等价 |
| 5. Stage 1 | `CSP computes the partially aggregated $PTC \leftarrow ...$, fetches $LeafData_i$, generates the Merkle inclusion proof $\pi_i$ corresponding to the current tree state, and sends $(PTC, LeafData_i, \pi_i)$ to TEE.` | `Compute $PTC \leftarrow ...$, fetch $LeafData_i$, generate Merkle proof $\pi_i$, send $(PTC, LeafData_i, \pi_i)$ to TEE.` | 删除 "CSP"、"partially aggregated"、"the...inclusion"、"corresponding to the current tree state" |
| 5. Stage 2 | `TEE verifies $\pi_i$ against $Root_t$ to confirm the freshness of $LeafData_i$ (preventing rollback). It strictly enforces $S_{used} \subseteq A_i$ (enforcing revocation). TEE then executes the Schwartz-Zippel PIT to verify $PTC$. If all checks pass, TEE extracts $C_{AK,i}$ from $LeafData_i$, unseals it to obtain $AK$, and generates $PTC' \leftarrow ...$ for dispatch to DU.` | `Verify $\pi_i$ against $Root_t$, enforce $S_{used} \subseteq A_i$, execute Schwartz-Zippel PIT on $PTC$, unseal $C_{AK,i} \to AK$, generate $PTC' \leftarrow ...$ for DU.` | 大量冗余：4 个 "TEE"、"(preventing rollback)"、"(enforcing revocation)"、"to confirm the freshness of"、"strictly"、"then"、"If all checks pass, TEE extracts...from..., unseals it to obtain"→"unseal...→" |
| 5. Stage 3 | `DU absorbs its local $UDK_i$ into $PTC'$ to recover $K_{AES}$, and subsequently decrypts $CT_{data}$.` | `Absorb $UDK_i$ into $PTC'$, recover $K_{AES}$, decrypt $CT_{data}$.` | "DU", "its local", "subsequently" 删除 |

**删除内容总量**：~40 行描述性文字（约 200 词），所有协议步骤和关键操作完整保留

---

## Fig 6: Enclave Operations（原 "Intra-Enclave Operations via SGX Primitives"）

### 标题
| 修改前 | 修改后 |
|--------|--------|
| Detailed Enclave Operations via Intel SGX Primitives → Intra-Enclave Operations via SGX Primitives | Enclave Operations |

### 内容变化

| 位置 | 修改前 | 修改后 | 删除原因 |
|------|--------|--------|----------|
| Notation | `\texttt{sgx\_read\_rand} = hardware TRNG; \texttt{sgx\_tcrypto} = intra-enclave crypto library; $\mathsf{PQ\_Unseal}(\cdot)$ = AES-256-GCM wrapped unsealing.` | `\texttt{sgx\_read\_rand} = HW TRNG; \texttt{sgx\_tcrypto} = enclave crypto lib; $\mathsf{PQ\_Unseal}(\cdot)$ = AES-256-GCM unseal.` | 缩写 |
| ECALL1 (1) | `\textbf{Signature Verification:} Enclave validates the ML-DSA signature from KGC:` (后跟 display math) `If $b = 0$, abort execution.` | `\textbf{Signature Verification:}` (后跟 inline math) `$b \leftarrow ...$; abort if $b = 0$.` | Display math 改 inline；"Enclave validates...from KGC" 删除（从公式自明）；"abort execution"→"abort if $b=0$" |
| ECALL1 (2) | `\textbf{Hardware Monotonicity Check:} Enclave reads the hardware-bound monotonic counter via \texttt{...}. If $ts_t \leq \texttt{mc\_val}$, abort (rollback attack).` | `\textbf{Monotonicity Check:} Read \texttt{...}; abort if $ts_t \leq \texttt{mc\_val}$ (rollback).` | "Hardware" + "Enclave reads the hardware-bound" 冗余；"rollback attack"→"rollback" |
| ECALL1 (3) | `\textbf{State Commit:} Overwrites the authenticated $Root_t$ within the isolated Enclave Page Cache (EPC) and advances the hardware counter: \texttt{...}.` | `\textbf{State Commit:} Overwrite $Root_t$ in EPC, \texttt{...}.` | "the authenticated"、"within the isolated"、"Enclave Page Cache"→"EPC"、"advances the hardware counter:" 删除 |
| ECALL2 Phase A (1) | `Enclave parses $Leaf_i = ...$ It computes the Merkle root upwards utilizing the proof $\pi_i$. If computed root $\neq Root_t$ (stored in EPC), abort.` | `Parse $Leaf_i = ...$, compute Merkle root via $\pi_i$; abort if $\neq Root_t$ (stored in EPC).` | "Enclave"、"upwards"、"utilizing"、"It"、"computed root" 删除 |
| ECALL2 Phase A (2) | `\textbf{Attribute Policy Check:} Evaluates $S_{used} \subseteq A_i$. If false, returns $\perp$ (Fine-grained attribute revocation strictly enforced natively without CSP intervention).` | `\textbf{Attribute Policy Check:} Verify $S_{used} \subseteq A_i$; return $\perp$ if false.` | 括号内长解释删除（原理在正文 5.5 节已详细说明） |
| ECALL2 Phase B (1) | `\textbf{Entropy Generation:} Enclave calls \texttt{sgx\_read\_rand(\&challenge\_buffer, size)} to sample a true random scalar $\alpha \leftarrow \mathbb{Z}_q$ derived from physical CPU thermal noise.` | `\textbf{Entropy Generation:} Sample $\alpha \leftarrow \mathbb{Z}_q$ via \texttt{sgx\_read\_rand} (hardware TRNG).` | API 参数细节、"true random"、"derived from physical CPU thermal noise" 删除 |
| ECALL2 Phase B (2) | `\textbf{Stream Evaluation:} Instead of importing massive $\mathcal{O}(d)$ polynomial arrays into the constrained EPC, the enclave uses standard pointer arithmetic to read externally hosted polynomials $\mathbf{c}_{j,1}(X)$, $TK_{i,\rho(j)}(X)$, and $y_{PTC}(X)$.` | `\textbf{Stream Evaluation:} Stream polynomials $\mathbf{c}_{j,1}(X), TK_{i,\rho(j)}(X), y_{PTC}(X)$ from untrusted memory via pointer arithmetic, avoiding EPC loading.` | "Instead of importing massive...into the constrained EPC"、"the enclave uses standard"、"externally hosted" 合并为简洁描述 |
| ECALL2 Phase B (4) | `\textbf{Algebraic Verification:} Executes the Schwartz-Zippel PIT using simple scalar arithmetic:` | `\textbf{Algebraic Verification:} Schwartz-Zippel PIT check:` | "Executes the...using simple scalar arithmetic" 压缩 |
| ECALL2 Phase C (1) | `\textbf{Unseal:} Enclave retrieves the TEE masks bounded to this specific CPU by invoking the PQ-enhanced unsealing API:` | `\textbf{Unseal:} Retrieve TEE masks via PQ-enhanced unsealing:` | "Enclave"、"bounded to this specific CPU"、"by invoking the...API" 删除 |
| ECALL2 Phase C (2) | `\textbf{Cancel:} Computes the partially decrypted payload $y'_{PTC} = ...$ The unsealed $AK$ array is immediately zeroized from EPC via \texttt{memset\_s()}.` | `\textbf{Cancel:} Compute $y'_{PTC} = ...$; zeroize $AK$ via \texttt{memset\_s()}.` | 两句话合并；"partially decrypted payload"、"unsealed...array"、"immediately...from EPC" 删除 |
| ECALL2 Phase C (3) | `\textbf{Dispatch:} The final payload is encapsulated using the established ML-KEM session key and securely transferred to the DU.` | `\textbf{Dispatch:} Encapsulate $PTC'$ via ML-KEM session key, transfer to DU.` | "The final payload"→"$PTC'$"；"established"、"securely"、"the" 删除 |

**删除内容总量**：~20 行描述性文字（约 120 词），所有 ECALL 逻辑和公式完整保留

---

## 可读性分析

### 未受损的方面
- **数学完整性**：所有等式（$\mathbf{A}_x \cdot \mathbf{k}_{i,x} = \mathbf{u} \pmod q$、$TK_{i,x} = \mathbf{k}_{i,x} - UDK_i - AK_{i,x}$、Schwartz-Zippel PIT 验证式、LSSS 重构式等）完全保留
- **逻辑链条**：Setup → KeyGen → Enc → PreDec → MaskCancel → Dec 的 6 步算法流程完全清晰
- **ECALL 操作步骤**：每个 `\item` 的操作逻辑完整，仅删除了修饰性语言
- **协议阶段**：Fig 5 的 5 个阶段及其子步骤的因果顺序保持不变

### 改善的方面
- **信息密度提升**：删除冗余后，单位面积内有效信息量增加
- **视觉紧凑性**：Box 垂直高度显著减小，降低跨页断裂概率
- **术语一致性**：统一使用缩写（sMHT, EPC, PQ-RA, PIT），与正文缩写一致
- **祈使式统一**：Generate/Compute/Verify 风格统一，符合学术算法描述的 IEEE 惯例

### 潜在的谨慎点
- Fig 5 Phase 4 的 State Sync 项目合并了多个操作（update/increment/sign/dispatch/verify），若读者不熟悉协议流程，可能需要参考正文段落。正文 5.4 节已对此详细展开
- Fig 6 ECALL1 Item (1) 的 display math 改为 inline math，在极端窄栏中可能略微拥挤，但公式仅为单行赋值，可接受
- Fig 4 Step 6 的 "Absorb $UDK_i$" 省略了吸收目标 $\mathbf{C}_{agg}$，但此信息出现在下一行公式 $y_{final}=y'_{PTC} + \langle \mathbf{C}_{agg}, UDK_i \rangle$ 中，不造成歧义

### 总结
修改遵循"正文已解释的内容不在 Box 中重复"原则，删除了约 520 词的冗余描述，同时保留所有数学公式和操作逻辑。Box 标题从 5-7 词短语缩短为 2-4 词核心术语。可读性未受损，信息密度和排版紧凑性显著提升。
