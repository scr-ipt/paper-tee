# PQ-R-ABE Security Proofs — Extracted from main.tex (Current Version)

> Reference papers consulted:
> - **SP'24**: Li et al., "Make Revocation Cheaper" — ABE-2OD sIND-CDA/CHA proofs (Appendix B), HR-ABE sIND-ColA/CTA proofs (Appendix C)
> - **Eurocrypt'21**: Datta et al., "Decentralized Multi-Authority ABE for DNFs from LWE" — Rigorous LWE-based CP-ABE reduction with LHL-trapdoor programming

---

## Preliminaries (from Section 3.1)

**M-LWE Definition.** The Decisional M-LWE$_{\kappa, d, q, \chi}$ problem: no PPT adversary can distinguish with non-negligible advantage between samples $(\mathbf{A}, \mathbf{A}^\top \mathbf{s} + \mathbf{e})$ with $\mathbf{s}, \mathbf{e} \leftarrow \chi^\kappa$ and uniformly random samples over $\mathcal{R}_q^{\kappa \times \kappa} \times \mathcal{R}_q^\kappa$.

**Ring.** $\mathcal{R}_q = \mathbb{Z}_q[X]/(X^d+1)$, with $d=256$, $q=8380417$, $\kappa=3$, $m=128$.

**Error distribution.** $\chi$ = centered binomial (ML-KEM standard) or discrete Gaussian (width $s \approx 100$).

---

## Section 6.1: Hardness Assumption

The security of our framework is rooted in the Decisional M-LWE problem, formally defined in Section 3.1. For the security proofs below, we recall the standard Decisional M-LWE$_{\kappa, d, q, \chi}$ assumption: no PPT adversary can distinguish with non-negligible advantage between samples $(\mathbf{A}, \mathbf{A}^\top \mathbf{s} + \mathbf{e})$ with $\mathbf{s}, \mathbf{e} \leftarrow \chi^\kappa$ and uniformly random samples over $\mathcal{R}_q^{\kappa \times \kappa} \times \mathcal{R}_q^\kappa$.

---

## Section 6.2: Theorem 1 — sIND-CPA Security of the Base ABE Scheme

**Theorem 1.** *If the Decisional M-LWE assumption holds over $\mathcal{R}_q$, the underlying base M-LWE-ABE scheme is selectively indistinguishable under chosen-plaintext attacks (sIND-CPA) in the Random Oracle Model (ROM).*

**Proof (current sketch).** Suppose a PPT adversary $\mathcal{A}$ wins the sIND-CPA game with a non-negligible advantage $\epsilon$. We construct a simulator $\mathcal{B}$ that utilizes $\mathcal{A}$ as a sub-routine to solve the Decisional M-LWE problem. $\mathcal{B}$ receives an M-LWE challenge instance $(\mathbf{A}^*, \mathbf{b}^*)$ from its challenger and aims to determine whether $\mathbf{b}^*$ is a valid M-LWE sample or a uniform random vector.

**1. Initialization:** $\mathcal{A}$ declares its target access policy $\mathbb{W}^* = (\mathbf{M}^*, \rho^*)$, where $\mathbf{M}^*$ is an $\ell \times n$ LSSS matrix.

**2. Setup:** $\mathcal{B}$ embeds the M-LWE challenge matrix $\mathbf{A}^*$ into the public matrix $\mathbf{A}$ of the master public key $\mathsf{MPK}$. $\mathcal{B}$ then sends $\mathsf{MPK} = (\mathbf{A}, \mathbf{u}, H_1)$ to $\mathcal{A}$. Note that $\mathcal{B}$ does not possess the trapdoor for $\mathbf{A}$.

**3. Random Oracle Queries:** $\mathcal{A}$ may query the hash oracle $H_1$ for attributes $x$. $\mathcal{B}$ maintains a list $L_{H1}$ and responds as follows:
- **If $x \in \rho^*(\mathbb{W}^*)$:** $\mathcal{B}$ samples a matrix $\mathbf{h}_x \in \mathcal{R}_q^{\kappa \times m}$ uniformly and records it. In this case, $\mathcal{B}$ does not know the trapdoor for the resulting matrix.
- **If $x \notin \rho^*(\mathbb{W}^*)$:** $\mathcal{B}$ executes $(\mathbf{A}_x, T_x) \leftarrow \mathsf{TrapGen}(1^\lambda)$, sets $H_1(x) = \mathbf{A}_x$, and stores the trapdoor $T_x$ privately. This transition is statistically transparent to $\mathcal{A}$ as the output of $\mathsf{TrapGen}$ is close to uniform.

**4. Phase 1 Key Queries:** $\mathcal{A}$ queries for secret keys corresponding to attribute set $S$, where $S \not\vdash \mathbb{W}^*$. For any $x \in S$:
- By the properties of LSSS, for any set $S$ not satisfying the policy, there exists at least one attribute $x \in S$ for which $\mathcal{B}$ has generated a trapdoor $T_x$.
- $\mathcal{B}$ invokes the $\texttt{SamplePre}$ algorithm using $T_x$ to generate the native short secret key $\mathbf{k}_{i,x}$ satisfying $[\mathbf{A} \parallel H_1(x)] \mathbf{k}_{i,x} = \mathbf{u} \pmod q$. The Gaussian distribution of the output ensures the simulation is indistinguishable from the real key generation.

**5. Challenge:** $\mathcal{A}$ submits $M_0, M_1$. $\mathcal{B}$ samples $b \in \{0,1\}$ and constructs the challenge ciphertext $CT^*$ by embedding $\mathbf{b}^*$:
- If $\mathbf{b}^*$ is a **real M-LWE sample**, the algebraic structure of $CT^*$ is identical to that of the real encryption algorithm.
- If $\mathbf{b}^*$ is a **uniform random vector**, by the Leftover Hash Lemma (LHL), the ciphertext components appear uniformly random over $\mathcal{R}_q$, effectively hiding the payload key $M_b$ information-theoretically.

**6. Phase 2 and Guess:** $\mathcal{A}$ performs further restricted queries. Finally, $\mathcal{A}$ outputs a guess $b'$. $\mathcal{B}$ outputs 1 (real) if $b' = b$, and 0 (random) otherwise. The advantage of $\mathcal{B}$ in solving the M-LWE problem is equivalent to the advantage of $\mathcal{A}$ breaking the ABE scheme. Since the M-LWE problem is hard, Theorem 1 is proven.

---

## Section 6.3: Theorem 2 — sIND-CDA Security

**Theorem 2.** *If the base M-LWE-ABE is sIND-CPA secure, our lattice key splitting architecture is sIND-CDA secure.*

**Proof (current sketch).** We construct a simulator $\mathcal{B}$ interacting with a CPA challenger.

1. **Key Simulation:** When $\mathcal{A}$ queries for attributes that **do not satisfy** the policy, $\mathcal{B}$ fetches the native key from the CPA challenger and performs the splitting logic. For attributes that **satisfy** the policy (simulating collusion), $\mathcal{B}$ samples $TK^*$ and $UDK^*$ independently and uniformly from $\mathcal{R}_q^{2m}$.

2. **Indistinguishability Analysis:** In a real execution, $\mathbf{k}_{i,x} = TK_{i,x} + AK_{i,x} + UDK_i \pmod q$. Since $AK_{i,x} \leftarrow \chi^{2m}$ is sampled independently from a high-entropy error distribution and used only once per attribute, it acts as an additive mask over $\mathcal{R}_q$: the sum $TK_{i,x} + UDK_i = \mathbf{k}_{i,x} - AK_{i,x}$ is statistically close to uniform whenever $AK_{i,x}$ is unknown, by the smudging lemma over the ring. Consequently, the combination $(TK, UDK)$ reveals no information about $\mathbf{k}_{i,x}$ to any adversary lacking $AK_{i,x}$.

Therefore, $\mathsf{Adv}_{\mathcal{A}}^{\text{sIND-CDA}}(\lambda) \leq \mathsf{Adv}_{\mathcal{B}}^{\text{sIND-CPA}}(\lambda) \leq \mathsf{negl}(\lambda)$.

---

## Section 6.4: Theorem 3 — sIND-CHA Security

**Theorem 3.** *The proposed framework achieves sIND-CHA security even under a compromised TEE state.*

**Proof (current sketch).** The reduction is symmetric to Theorem 2. Even if $AK$ is exposed, the global mask $UDK_i \leftarrow \chi^{2m}$ remains strictly isolated. Given the relation $\mathbf{k}_{i,x} = (TK_{i,x} + AK_{i,x}) + UDK_i \pmod q$, the unknown $UDK_i$ serves as an additional random masking factor. Since $UDK_i$ is independently sampled from the high-entropy error distribution $\chi^{2m}$, the sum $TK_{i,x} + AK_{i,x} = \mathbf{k}_{i,x} - UDK_i$ is statistically close to uniform over $\mathcal{R}_q^{2m}$ by the smudging lemma. Hence the joint distribution of $(TK, AK)$ carries no information about $\mathbf{k}_{i,x}$ without $UDK_i$, ensuring that confidentiality degrades to the base CPA security of the underlying lattice primitives rather than collapsing entirely.

---

## Section 6.5: Theorem 4 — System-Level CCA Robustness

**Theorem 4.** *Under the assumption of TEE execution integrity, the framework provides system-level CCA robustness. The advantage of any PPT adversary $\mathcal{A}$ in gaining valid decryption feedback via ciphertext malleability is negligible.*

**Proof (current — architectural argument).** We define an enhanced CCA game where $\mathcal{A}$ has access to a TEE decryption oracle $\mathcal{O}_{TEE}$. Any attempt to inject noise $\Delta$ into $CT^*$ is neutralized via three layers:

1. **PIT Interception:** The validity of lattice ciphertext aggregation relies on the homomorphic relation $\mathbf{y}_1 = \sum w_j \mathbf{C}_{j,1}$. Any modification $\Delta$ breaks this linearity. The Schwartz-Zippel PIT evaluates this at a random scalar $\alpha$, and the probability of a forgery passing is bounded by $d/q$. Upon failure, the TEE aborts the query.

2. **Mask-Extraction Prevention & Channel Isolation:** A critical attack vector in the TEE-assisted setting is differential analysis: if the TEE outputs $PTC'$ in plaintext, a malicious CSP can submit multiple queries with crafted ciphertexts, collect the corresponding $y'_{PTC}$ values, and compute differences $y'_{PTC} - y_{PTC} = \sum w_j \langle \mathbf{c}_{j,1}, AK_{i,\rho(j)} \rangle$ to build a system of linear equations over $\mathcal{R}_q$. With $\mathcal{O}(m)$ queries, the CSP can solve for the secret $AK$ matrix via Gaussian elimination. To prevent this, our architecture encapsulates $PTC'$ within an ML-KEM/AES-GCM session tunnel between the TEE and DU, ensuring that even if a query passes the PIT check, the intermediate algebraic state remains inaccessible to $\mathcal{A}$.

3. **Terminal Silent Drop:** Errors resulting from malleability attacks that survive PIT and tunnel isolation will ultimately fail the AEAD (AES-GCM) authentication tag check at the terminal. The DU silently drops invalid payloads, providing zero leakage bits to the adversary.

Thus, the CCA game effectively reduces to a CPA game.

---

## Issues to Address (from review.md MC1–MC3)

### MC1: Theorem 1 (sIND-CPA) Gaps

1. **LSSS embedding underspecified.** The simple binary trapdoor presence/absence strategy fails for general monotone span programs. Need: "all-but-one" programming à la Waters PKC 2011 or Datta et al. Eurocrypt 2021 (§2.2).

2. **Challenge ciphertext construction incomplete.** No explicit mapping from M-LWE vector $\mathbf{b}^* \in \mathcal{R}_q^\kappa$ to $\ell$ ciphertext components. Need: matrix decomposition via $\mathbf{R}_x^\top \mathbf{b}^*$ with small-norm $\mathbf{R}_x$.

3. **LHL parameter verification.** The ring-LHL requires $m_{lhl} > \kappa \lceil \log q \rceil + 2\lambda$ (Datta et al., Lemma 3.4). With $m=128$, $\kappa=3$, $\lceil \log q \rceil=23$, $\lambda=128$: $128 > 3 \times 23 + 256 = 325$ **fails**. Need: either increase $m$ or switch to computational hiding (M-LWE assumption directly).

### MC2: Theorem 2 (sIND-CDA) Lacks Formal Structure

1. **No game-hopping.** Needs: Game 0 (real CDA) → Game 1 (smudge AK) → Game 2 (reduce to CPA). Each transition needs explicit advantage bounds.

2. **Smudging unquantified.** With $q=8380417$, $s \approx 100$: $s/q \approx 2^{-16.4}$. Over $2m=256$ dims: $\approx 2^{-8.4}$ — not negligible. Need: noise flooding or larger modulus.

3. **CPA challenger interaction missing.** Must show how split keys $(TK, UDK)$ are simulated from CPA oracle that only returns whole secret keys.

### MC3: Theorem 4 (CCA) Is Architectural, Not Proven

1. No game transitions, no distinguishing bounds, no reduction.
2. PIT bypass $d/q$ is constant (not negl in $\lambda$) — needs rate-limiting argument.
3. ML-KEM IND-CCA2 vs. CSP-hosted-TEE threat model mismatch.

**Recommendation**: Downgrade Theorem 4 to "Security Argument 1" / "System-Level CCA Rationale".

---

## Reference Proof Structures

### SP'24 — Appendix B.2: sIND-CDA Proof for ABE-2OD

**Structure** (to be adapted to M-LWE):

```
Init:    A declares target policy (M*, ρ*)
Setup:   B receives PK from Π_OABE challenger, forwards to A
         (MSK unknown to B)

Query Phase 1:
  O_KeyGen(S):
    If S ⊭ (M*,ρ*):
      Forward S to Π_OABE key oracle → obtain TK_OABE
      Choose random γ₁,γ₂,β → compute TK = (TK₁,TK₂)
      Set HK=(γ₁,γ₂), DK=β
    Else S ⊨ (M*,ρ*):
      Choose random β* → compute fake TK (well-distributed from A's view)
      Set HK=(γ₁,γ₂), DK=β*  (key tuple is NOT well-formed, but (TK,DK) is properly distributed)
  
  O_CorruptDK(i): Return DK from TB
  
  O_Transform2(i, PTC):
    If S ⊭ (M*,ρ*): Use well-formed key to compute TC normally
    Else S ⊨ (M*,ρ*): Use KEA extractor + fake β* to simulate TC

Challenge: Forward (M₀,M₁) to Π_OABE challenger → receive C* → forward to A

Query Phase 2: Same as Phase 1

Guess: A outputs b', B outputs same b'

Advantage: Adv^{sIND-CDA} ≤ Adv^{sIND-CPA}_{OABE} + q_T · Adv^{KEA}
```

### Datta et al. Eurocrypt'21 — CP-ABE Reduction

**Key programming technique** (to be adapted):

For each attribute $u$, the hash $H_1(u) = \mathbf{H}_u$ is programmed as:
$$\mathbf{H}_u = \mathbf{A} \cdot \mathbf{R}_u + \sum_{j=1}^{s_{max}} h_{u,j} \cdot \mathbf{B}_j$$

where $\mathbf{R}_u$ is a small-norm matrix (for statistical hiding via LHL-with-trapdoors, Lemma 3.4), and $\mathbf{B}_j$ encode the challenge LSSS policy rows. This "all-but-one" programming ensures:
- For rows in the challenge policy: $\mathbf{H}_u$ has a special structure that cancels out the secret $\mathbf{s}$ in the ciphertext
- For rows not in the challenge policy: $\mathbf{B}$-components vanish, leaving a known trapdoor via $\mathbf{R}_u$

The reduction uses a hybrid argument with $s_{max}$ steps, each step replacing one $\mathbf{B}_j$ component from real to simulated using the LWE assumption.
