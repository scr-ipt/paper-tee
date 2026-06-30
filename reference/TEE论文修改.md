原版中文大意：

云辅助 IoT 需要对外包数据实施细粒度访问控制。传统基于双线性配对的 CP-ABE 无法抵抗量子攻击，而现有格基 CP-ABE 对资源受限终端带来较高计算与存储开销。TEE 辅助方案要么缺乏后量子安全性，要么面临 EPC 内存墙和高代价撤销问题。本文提出 PQ-R-ABE，通过三方格密钥拆分、流式 Schwartz-Zippel PIT 验证、sMHT 撤销机制，实现云、TEE、终端协同的后量子访问控制，并证明 sIND-CDA 与 sIND-CHA 安全性。实验显示终端解密约 2.27 ms，撤销约 153.4 μs。

修改版中文：

云辅助 IoT 数据共享需要同时满足细粒度访问控制、后量子安全、不可信云验证和轻量级终端解密。现有配对型 CP-ABE 不具备后量子安全性，纯格基 CP-ABE 的解密与撤销开销通常随访问策略规模增长，而现有 TEE 辅助 ABE 仍依赖经典密码或难以在侧信道泄漏下安全持有格秘密。本文提出 PQ-R-ABE，一种端到端后量子、硬件辅助的属性访问控制框架。该框架将原生 M-LWE 密钥拆分为云、TEE 和终端三份，使任意真子集均无法恢复解密密钥，并在 TEE 泄漏时将安全性退化到 M-LWE 假设。为在受限 EPC 内验证云端聚合，本文设计流式 Schwartz-Zippel PIT 协议，并结合带签名的 sMHT 状态实现无密文膨胀的用户级和属性级撤销。实验表明，终端解密稳定为 2.27 ms，sMHT 撤销验证为 153.4 μs。

\begin{abstract}
Cloud-aided IoT data sharing requires fine-grained access control that remains secure against quantum adversaries, malicious cloud computation, and resource-constrained terminals. Pairing-based CP-ABE is not post-quantum secure, whereas existing lattice-based CP-ABE schemes incur policy-dependent decryption and revocation costs. Existing TEE-assisted ABE further remains tied to classical primitives or cannot safely host lattice secrets under side-channel leakage. This paper presents PQ-R-ABE, an end-to-end post-quantum, hardware-assisted attribute-based access-control framework. PQ-R-ABE splits each native M-LWE secret key into cloud, enclave, and terminal shares so that no proper subset reveals the decryption key, and TEE leakage degrades security to the underlying M-LWE assumption. To validate untrusted cloud aggregation within constrained enclave memory, we design a streaming Schwartz-Zippel PIT protocol and combine it with signed sparse Merkle states for fine- and coarse-grained revocation without ciphertext expansion. We prove sIND-CDA and sIND-CHA security and implement PQ-R-ABE on an SGX-enabled cloud instance. Experiments show policy-independent terminal decryption of 2.27 ms and sMHT revocation verification of 153.4 $\mu$s.
\end{abstract}

原版引言的问题：

现在的引言是“云 IoT → CP-ABE → 后量子 → 格基开销 → TEE → Li et al. → 我们迁移”的逻辑。这个逻辑能读懂，但不够 TIFS：它把文章包装成了一个系统架构迁移，而不是一个信息安全问题的解决。另一个问题是，前两段引用很多但层次略散，`FACOS/ESMAC/VDDPI/PQC_FL` 被放在第一段会打断 CP-ABE 主线。第三段对 Li et al. 的措辞太强，如 “excellent/elegant”，容易让审稿人觉得创新是在跟随已有架构。第四段的 side-channel 与 EPC memory wall 才是真正的 gap，但出现得偏晚。

修改版中文逻辑：

第一段先定义 TIFS 读者关心的问题：云辅助 IoT 的外包数据需要加密态细粒度访问控制，CP-ABE 是自然工具，但长期数据面临量子威胁，必须转向后量子访问控制。

第二段梳理格基 ABE：LWE/R-LWE/M-LWE 提供后量子基础，已有工作覆盖可表达性、策略更新、多授权、撤销等，但核心问题没有解决，即终端解密和撤销通信仍随策略规模或格维度增长。

第三段引入 TEE：TEE 可以把重计算交给云端并验证执行，但已有 TEE-ABE 多依赖配对、ECDH 或经典安全信道；直接把格秘密放进 TEE 又会在侧信道下造成灾难性泄漏，而且格多项式聚合会触发 EPC 内存瓶颈。

第四段给出明确 gap：现有方案尚未同时实现后量子安全、恶意云可验证聚合、TEE 泄漏下的优雅退化、终端策略无关解密和无密文膨胀撤销。

第五段列贡献：三方 M-LWE 密钥拆分、流式 PIT+sMHT、端到端后量子安全与实验验证。

新版 LaTeX 引言：

\section{Introduction}

Cloud-aided Internet of Things (IoT) systems increasingly outsource data storage and access enforcement to cloud or edge infrastructures~\cite{CloudSecurity2015, IoTSecurity2015}. Since the cloud is not necessarily trusted, data confidentiality and authorization should be enforced cryptographically rather than only by server-side access-control logic. Ciphertext-Policy Attribute-Based Encryption (CP-ABE) is a natural primitive for this purpose, as it enables one-to-many fine-grained decryption according to expressive access policies~\cite{BSW07, Waters11}. However, most classical CP-ABE constructions rely on bilinear pairings over elliptic-curve groups and are therefore vulnerable to large-scale quantum attacks. For long-lifecycle IoT data, the recent standardization of module-lattice post-quantum primitives such as ML-KEM and ML-DSA further highlights the need to redesign attribute-based access control on post-quantum foundations~\cite{FIPS203, FIPS204}.

Lattice-based ABE provides a promising path toward post-quantum fine-grained access control. Its security can be based on LWE~\cite{Regev09} and structured variants such as R-LWE~\cite{Lyubashevsky13} and M-LWE. Existing surveys and theoretical results have established the feasibility and expressiveness of lattice-based ABE, including constructions for rich access structures and Boolean circuits~\cite{Survey2024, ABE2023, attribute2023}. Recent schemes further extend lattice ABE with revocation, policy update, key-policy, puncturable, and multi-authority functionalities~\cite{RLABE, RLPABE2025, PULABE2024, keypolicy2024, puncturable2024, PMABE2025, multiauthority2025}. Nevertheless, these constructions still leave a practical bottleneck for cloud-aided IoT: decryption usually requires high-dimensional matrix or polynomial operations whose cost grows with the access policy size $\ell$, while revocation often introduces update keys, punctured ciphertexts, or communication costs tied to the lattice dimension. Thus, post-quantum security is obtained at the price of a workload that is difficult to sustain on resource-constrained terminals.

Hardware-assisted cryptography offers another design direction. Trusted Execution Environments (TEEs), such as Intel SGX~\cite{SGX2013}, can isolate sensitive computation inside an enclave and have been used to accelerate or protect outsourced access-control systems~\cite{IBBE_SGX_2018, hPRESS2021, FACOS2024, ESMAC2023, VDDPI2026}. In the ABE setting, Li et al.~\cite{Li2024Make} showed that splitting decryption among the cloud, TEE, and user terminal can substantially reduce terminal overhead under malicious-cloud and side-channel-aware models. Other TEE-assisted data-sharing schemes improve revocation, key hosting, cloud-edge deployment, or application integration~\cite{RevokAll2025, TABE2024, SSIDB2024, AACS2025, IoMT2026}. However, most of these designs still rely on pairing-based ABE, ECDH-style channels, or classical trust assumptions, and thus cannot be directly migrated to the post-quantum setting. Recent evaluations of post-quantum primitives inside TEEs also indicate that naively embedding lattice operations into enclaves may trigger significant memory and performance bottlenecks~\cite{KEM_TEE_2025, PQC_FL_2025}.

A direct combination of lattice ABE and TEE offloading is therefore insufficient. First, native lattice secret keys satisfy algebraic decryption relations. If such a key is stored in the enclave, a microarchitectural side-channel attack such as Foreshadow~\cite{Foreshadow2018} may expose the secret and collapse the whole access-control mechanism. A post-quantum TEE-assisted ABE scheme must instead ensure graceful degradation: even if the enclave-held state is leaked, the adversary should not obtain the native decryption key or the plaintext. Second, outsourced lattice aggregation involves large vectors and polynomials over $\mathcal{R}_q$, while the SGX Enclave Page Cache is limited. Loading all aggregation data into the enclave for deterministic verification would be inefficient and may introduce additional leakage surfaces. Third, revocation should be enforced without re-encrypting existing ciphertexts or expanding the ciphertext size with every revoked user or attribute.

To address these challenges, we propose PQ-R-ABE, a hardware-assisted end-to-end post-quantum attribute-based data access-control framework for cloud-aided IoT. The design combines M-LWE-based CP-ABE, three-domain key splitting, streaming verification, and signed revocation states. Its main contributions are summarized as follows:

\begin{enumerate}
    \item \textbf{Post-Quantum TEE-Assisted ABE with 3-Way Key Splitting.}
    We design an M-LWE-compatible additive key-splitting mechanism that partitions each native attribute secret into cloud, TEE, and terminal shares. No proper subset of these shares reveals the native key. Consequently, terminal decryption becomes independent of the access policy size, while leakage of the TEE-held share only degrades security to the hardness of the underlying M-LWE problem rather than exposing the plaintext.

    \item \textbf{Streaming Verification and Revocation Without Ciphertext Expansion.}
    We introduce a streaming Schwartz-Zippel Polynomial Identity Testing (PIT) protocol~\cite{Schwartz80, Zippel79} to verify cloud-side lattice aggregation using constant enclave memory with respect to the policy size. We further combine this verification gate with a signed sparse Merkle Hash Tree (sMHT)~\cite{RFC6962}, enabling both user-level and attribute-level revocation through authenticated state synchronization without modifying existing ciphertexts.

    \item \textbf{Security Analysis and Practical Evaluation.}
    We formalize and prove sIND-CDA security against collusion-driven adversaries and sIND-CHA security under corrupted TEE states. We also construct an end-to-end post-quantum protection path using M-LWE-based access control, ML-DSA-authenticated state updates, ML-KEM-protected TEE-to-terminal channels, and AEAD-protected payloads. An SGX-based implementation shows that terminal decryption remains policy-independent at approximately 2.27 ms, while sMHT-based revocation verification takes 153.4 $\mu$s without ciphertext expansion.
\end{enumerate}


问题 1：期刊标识仍是 TDSC，需要改为 TIFS
\markboth{IEEE Transactions on Information Forensics and Security}%
{Sheng \MakeLowercase{\textit{et al.}}: PQ-R-ABE}

问题 2：标题中的 “Full-Link” 不够自然，建议改为更 TIFS 风格的安全访问控制标题
\title{PQ-R-ABE: Hardware-Assisted Post-Quantum Attribute-Based Access Control for Cloud-Aided IoT}

问题 3：摘要需要压缩，并降低过强的系统安全表述
\begin{abstract}
Cloud-aided IoT data sharing requires fine-grained access control that remains secure against quantum adversaries, malicious cloud computation, and resource-constrained terminals. Pairing-based CP-ABE is not post-quantum secure, whereas existing lattice-based CP-ABE schemes incur policy-dependent decryption and revocation costs. Existing TEE-assisted ABE further remains tied to classical primitives or cannot safely host lattice secrets under side-channel leakage. This paper presents PQ-R-ABE, an end-to-end post-quantum, hardware-assisted attribute-based access-control framework. PQ-R-ABE splits each native M-LWE secret key into cloud, enclave, and terminal shares so that no proper subset reveals the decryption key, and TEE leakage degrades security to the underlying M-LWE assumption. To validate untrusted cloud aggregation within constrained enclave memory, we design a streaming Schwartz-Zippel PIT protocol and combine it with signed sparse Merkle states for fine- and coarse-grained revocation without ciphertext expansion. We prove sIND-CDA and sIND-CHA security and implement PQ-R-ABE on an SGX-enabled cloud instance. Experiments show policy-independent terminal decryption of 2.27 ms and sMHT revocation verification of 153.4 $\mu$s.
\end{abstract}

问题 4：引言中 “excellent/elegant” 等主观表述要删，逻辑改成 TIFS 的 security/access-control 主线
\section{Introduction}

Cloud-aided Internet of Things (IoT) systems increasingly outsource data storage and access enforcement to cloud or edge infrastructures~\cite{CloudSecurity2015, IoTSecurity2015}. Since the cloud is not necessarily trusted, data confidentiality and authorization should be enforced cryptographically rather than only by server-side access-control logic. Ciphertext-Policy Attribute-Based Encryption (CP-ABE) is a natural primitive for this purpose, as it enables one-to-many fine-grained decryption according to expressive access policies~\cite{BSW07, Waters11}. However, most classical CP-ABE constructions rely on bilinear pairings over elliptic-curve groups and are therefore vulnerable to large-scale quantum attacks. For long-lifecycle IoT data, the standardization of module-lattice post-quantum primitives such as ML-KEM and ML-DSA further highlights the need to redesign attribute-based access control on post-quantum foundations~\cite{FIPS203, FIPS204}.

Lattice-based ABE provides a promising path toward post-quantum fine-grained access control. Its security can be based on LWE~\cite{Regev09} and structured variants such as R-LWE~\cite{Lyubashevsky13} and M-LWE. Existing surveys and theoretical results have established the feasibility and expressiveness of lattice-based ABE, including constructions for rich access structures and Boolean circuits~\cite{Survey2024, ABE2023, attribute2023}. Recent schemes further extend lattice ABE with revocation, policy update, key-policy, puncturable, and multi-authority functionalities~\cite{RLABE, RLPABE2025, PULABE2024, keypolicy2024, puncturable2024, PMABE2025, multiauthority2025}. Nevertheless, these constructions still leave a practical bottleneck for cloud-aided IoT: decryption usually requires high-dimensional matrix or polynomial operations whose cost grows with the access policy size $\ell$, while revocation often introduces update keys, punctured ciphertexts, or communication costs tied to the lattice dimension.

Hardware-assisted cryptography offers another design direction. Trusted Execution Environments (TEEs), such as Intel SGX~\cite{SGX2013}, can isolate sensitive computation inside an enclave and have been used to accelerate or protect outsourced access-control systems~\cite{IBBE_SGX_2018, hPRESS2021, FACOS2024, ESMAC2023, VDDPI2026}. In the ABE setting, Li et al.~\cite{Li2024Make} showed that splitting decryption among the cloud, TEE, and user terminal can substantially reduce terminal overhead under malicious-cloud and side-channel-aware models. Other TEE-assisted data-sharing schemes improve revocation, key hosting, cloud-edge deployment, or application integration~\cite{RevokAll2025, TABE2024, SSIDB2024, AACS2025, IoMT2026}. However, most of these designs still rely on pairing-based ABE, ECDH-style channels, or classical trust assumptions, and thus cannot be directly migrated to the post-quantum setting. Recent evaluations of post-quantum primitives inside TEEs also indicate that naively embedding lattice operations into enclaves may trigger significant memory and performance bottlenecks~\cite{KEM_TEE_2025, PQC_FL_2025}.

A direct combination of lattice ABE and TEE offloading is therefore insufficient. First, native lattice secret keys satisfy algebraic decryption relations. If such a key is stored in the enclave, a microarchitectural side-channel attack such as Foreshadow~\cite{Foreshadow2018} may expose the secret and collapse the whole access-control mechanism. A post-quantum TEE-assisted ABE scheme must instead ensure graceful degradation: even if the enclave-held state is leaked, the adversary should not obtain the native decryption key or the plaintext. Second, outsourced lattice aggregation involves large vectors and polynomials over $\mathcal{R}_q$, while the SGX Enclave Page Cache is limited. Loading all aggregation data into the enclave for deterministic verification would be inefficient and may introduce additional leakage surfaces. Third, revocation should be enforced without re-encrypting existing ciphertexts or expanding the ciphertext size with every revoked user or attribute.

To address these challenges, we propose PQ-R-ABE, a hardware-assisted end-to-end post-quantum attribute-based data access-control framework for cloud-aided IoT.

问题 5：贡献点里 “system-level CCA security” 说得过强，需要降为 CCA-oriented robustness
\item \textbf{Security Analysis and CCA-Oriented Robustness.}
We formalize and prove sIND-CDA security against collusion-driven adversaries and sIND-CHA security under corrupted TEE states. We also construct an end-to-end post-quantum protection path using M-LWE-based access control, ML-DSA-authenticated state updates, ML-KEM-protected TEE-to-terminal channels, and AEAD-protected payloads. Instead of claiming a standalone CCA-secure ABE reduction, we provide a system-level robustness argument showing how PIT validation, channel isolation, and terminal-side AEAD verification reduce malleability-based feedback in the deployed architecture.

问题 6：sIND-CDA / sIND-CHA 的 oracle 定义不一致，必须修正
\textbf{sIND-CDA Game (Collusion-Driven Attack).}
This game models a malicious CSP colluding with unauthorized or revoked users. The adversary $\mathcal{A}$ declares a target access policy $\mathbb{W}^*=(\mathbf{M}^*,\rho^*)$ and receives $\mathsf{MPK}$. It may adaptively query the following oracles under the restriction that the union of queried user attributes does not satisfy $\mathbb{W}^*$:
\begin{itemize}
    \item $\mathcal{O}_{\mathsf{KeyGen}}(ID,S)$: returns the cloud-side transformation keys $TK_{ID,S}$ and the terminal-side mask $UDK_{ID}$ for a user whose attribute set is $S$, while the TEE-held masks remain sealed.
    \item $\mathcal{O}_{\mathsf{CorruptDU}}(ID)$: returns $UDK_{ID}$ for a corrupted terminal.
\end{itemize}
The adversary submits two equal-length challenge messages $(K_0,K_1)$ and receives $CT^*\leftarrow \mathsf{Enc}(\mathsf{MPK},K_b,\mathbb{W}^*)$ for a random bit $b$. The advantage is $\mathsf{Adv}^{\mathsf{sIND\text{-}CDA}}_{\mathcal{A}}(\lambda)=|\Pr[b'=b]-1/2|$.

\textbf{sIND-CHA Game (Corrupted TEE Attack).}
This game models side-channel leakage from the TEE. The adversary $\mathcal{A}$ receives $\mathsf{MPK}$ and may query:
\begin{itemize}
    \item $\mathcal{O}_{\mathsf{KeyGen}}(ID,S)$: returns $TK_{ID,S}$ and the sealed TEE state for a user with attributes $S$, but not $UDK_{ID}$.
    \item $\mathcal{O}_{\mathsf{CorruptTEE}}(ID)$: returns the unsealed TEE masks $AK_{ID,S}$ for the queried user.
\end{itemize}
The adversary is not allowed to corrupt the corresponding terminal mask $UDK_{ID}$ for a challenged authorized user. Security requires that even with $(TK,AK)$, the adversary cannot distinguish the encrypted payload key without the terminal-held $UDK$. The advantage $\mathsf{Adv}^{\mathsf{sIND\text{-}CHA}}_{\mathcal{A}}(\lambda)$ is defined analogously.

问题 7：PIT 只验证 `y_PTC` 不够，应绑定最终解密相关聚合量
\item[(4)] \textbf{Algebraic Verification:}
The enclave verifies that all aggregation components used in final decryption are consistently derived from the same row set and weights. Let $v_{\mathbf{C}}$, $v_{c_2}$, and $v_y$ denote the streamed evaluations of $\mathbf{C}_{agg}$, $c_{agg,2}$, and $y_{PTC}$ at $\alpha$, respectively. The enclave checks:
\[
v_{\mathbf{C}} \stackrel{?}{=} \sum_{j\in S_{used}} w_j v_{\mathbf{c}_{j,1}},
\quad
v_{c_2} \stackrel{?}{=} \sum_{j\in S_{used}} w_j v_{c_{j,2}},
\quad
v_y \stackrel{?}{=} \sum_{j\in S_{used}} w_j \langle v_{\mathbf{c}_{j,1}}, v_{TK_{i,\rho(j)}} \rangle \pmod q .
\]
If any equality fails, the TEE rejects the request.
改变了 TEE 的验证逻辑，相当于把原来的 PIT 从“只验证 `y_PTC` 聚合正确”加强为“同时验证 `C_agg`、`c_agg,2`、`y_PTC` 三个最终解密相关分量
**不改方案，只降安全表述**。把它描述为当前 PIT 主要验证云端 `y_PTC` 聚合关系；对 `C_agg` 和 `c_agg,2` 的恶意篡改不会泄露明文，但可能导致 AEAD 失败和拒绝服务。因此不声称完整 CCA，只说 CCA-oriented robustness。
\textbf{Layer 1: PIT Interception.}
The TEE verifies the core algebraic relation between the outsourced transformation result $y_{PTC}$ and the corresponding ciphertext-key products. This prevents a malicious CSP from fabricating a valid-looking transformed component without following the prescribed aggregation procedure. We note that the current PIT check is designed for transformation-result validation rather than a full deterministic verification of every transmitted aggregation component. Malformed auxiliary components that survive this layer do not reveal plaintext information, but they may cause decryption failure at the terminal and are eventually rejected by AEAD verification.
最后一句改成：
Collectively, these layers do not constitute a formal CCA reduction for the ABE primitive itself. Rather, they provide CCA-oriented robustness by limiting useful decryption feedback from malformed ciphertexts: invalid transformations are either rejected by the TEE or lead to terminal-side AEAD failure without exposing plaintext.



问题 8：`System-Level CCA Rationale` 标题和正文要降级
\subsection{CCA-Oriented Robustness Rationale}
We emphasize that this subsection provides an architectural robustness argument rather than a standalone game-based CCA proof for the underlying ABE primitive. Native lattice ABE schemes typically rely on transformations such as Fujisaki-Okamoto to obtain formal CCA security, which would add nontrivial overhead to terminal-side decryption. Our design instead reduces practical malleability and decryption-feedback risks through a hardware-enforced validation pipeline. The TEE validates the algebraic consistency of outsourced aggregation before releasing any transformed result, the TEE-to-DU channel hides intermediate values from the cloud, and the terminal silently drops payloads that fail AEAD verification.

问题 9：Full-link post-quantum 表述过满，SGX attestation 仍可能依赖经典密码，需要加 caveat
\subsection{End-to-End Post-Quantum Security Synthesis}
The framework aims to provide post-quantum protection across the cryptographic protocol path, including access-control encryption, state authentication, secure channels, and payload protection. We distinguish this protocol-level post-quantum design from current commercial SGX attestation mechanisms, which may still rely on classical public-key primitives. In deployment, such hardware attestation can be instantiated through hybrid attestation or replaced by future post-quantum TEE attestation without changing the core PQ-R-ABE construction.

问题 10：实验参数里 “AES-256 equivalent” 与 ML-KEM-768 / ML-DSA-65 不一致，需要改严谨
To align the implementation with standardized post-quantum primitives, we instantiate the communication and signature layers with ML-KEM-768 and ML-DSA-65, corresponding to NIST security level 3. The symmetric payload layer uses AES-256-GCM, which preserves a 128-bit post-quantum security margin against Grover-style exhaustive search. Therefore, the implementation should be interpreted as a level-3 post-quantum prototype with a 256-bit symmetric payload key, rather than as a uniform NIST level-5 instantiation.

问题 11：功能安全对比表中 “chosen-ciphertext” 表述过强，应改为 sIND-CDA/sIND-CHA + robustness
By integrating an M-LWE-based ABE construction with a hardware trust anchor, PQ-R-ABE supports malicious-cloud deployment, collusion resistance, corrupted-TEE resilience, and CCA-oriented robustness at the system level.
ours：\textbf{sIND-CDA / sIND-CHA}
Li et al：sIND-CDA / sIND-CHA

问题 12：Related Work 需要更贴 TIFS，突出 TIFS 近作与本文差异
`Lattice-Based CP-ABE and Revocation` 小节末尾加入：
Several recent TIFS works are particularly relevant to our design target. Puncturable ABE from lattices~\cite{puncturable2024} and RLP-ABE~\cite{RLPABE2025} improve revocation for encrypted data sharing, while switchable-attribute KP-ABE~\cite{keypolicy2024} enriches fine-grained access semantics. These schemes strengthen post-quantum access control, but their decryption or update costs remain coupled with policy size, lattice dimension, or puncturing materials. In contrast, PQ-R-ABE focuses on reducing terminal-side decryption to a policy-independent operation and enforcing revocation through authenticated state synchronization rather than ciphertext modification.

`Hardware-Assisted Data Sharing` 小节中关于 TEE-ABE 的段落可替换为：
Recent TIFS systems also show that hardware assistance is effective for practical encrypted data sharing. RevokAll~\cite{RevokAll2025} supports hardware-assisted revocable data sharing for cloud-edge traffic, and FACOS~\cite{FACOS2024} uses TEE-based verification in on-chain/off-chain fine-grained access control. These works demonstrate the practicality of TEE-assisted access enforcement, but they do not provide a post-quantum lattice-ABE construction with corrupted-enclave degradation and low-memory verification of outsourced lattice aggregation. PQ-R-ABE addresses this gap by combining M-LWE-based access control, three-way key splitting, and streaming PIT verification inside the enclave.


一致性检查：
- **全文不能再出现 TDSC**  
    包括 `markboth`、cover letter、投稿系统里选的 manuscript type。
- **不要再声称 formal CCA security**  
    全文统一改成 `CCA-oriented robustness` / `system-level robustness`，避免“没有 CCA game 还说 CCA secure”。
- **sIND-CDA / sIND-CHA 的 oracle 要自洽**  
    尤其是 CHA 不能一边说攻击者拿不到 `UDK`，一边在 oracle 里给了 `UDK`。
- **PIT 不要扩展成实验没做过的版本**  
    按你刚才的顾虑，建议只改表述，不改方案。写清楚 PIT 验证核心 transformation result，辅助分量篡改最终由 AEAD silent drop 拦住，不要夸成完整验证所有分量。
- **“全链路后量子”要加 caveat**  
    当前 SGX attestation 可能仍依赖经典密码，所以要说 protocol-level post-quantum / compatible with PQ attestation，不要绝对化。
- **参数安全级别别写错**  
    ML-KEM-768 / ML-DSA-65 是 NIST Level 3，不要写成 AES-256 equivalent 的全系统级别。
- **摘要、引言、贡献、结论口径一致**  
    摘要里降调了，结论也要跟着降调，不能结论又说 “achieve system-level CCA security”。