# Paper Section-by-Section Outline & Directives

## Abstract (200-250 words)
- **Sentence 1-2 (Background):** IoT data sharing needs fine-grained access control, but classical CP-ABE is vulnerable to quantum attacks, and existing lattice-based ABEs are too heavy for terminals.
- **Sentence 3 (Gap):** Existing hardware-assisted schemes either lack post-quantum security or struggle with the TEE memory wall and expensive ciphertext-based revocation.
- **Sentence 4-5 (Proposed Solution):** We propose PQ-R-ABE, a hardware-assisted, full-link post-quantum architecture. Highlight the 3-way key splitting and Streaming Schwartz-Zippel PIT to bypass the SGX EPC limit.
- **Sentence 6-7 (Results):** Mention sIND-CDA and sIND-CHA security. State that terminal decryption is reduced to strict $\mathcal{O}(1)$ taking only $\approx 2.27$ ms, and sMHT revocation takes $153.4 \mu s$ without ciphertext expansion.

## 1. Introduction
- **Paragraph 1: The Post-Quantum IoT Challenge.** Contextualize data sharing. Mention classical pairs are broken by Shor's. Need MLWE-based CP-ABE, but it introduces massive computational overhead for IoT devices.
- **Paragraph 2: Flaws in Existing PQ-ABE.** Point out the "matrix multiplication disaster" in lattice schemes. Direct reference to ``. Emphasize that traditional decryption overhead scales linearly with policy complexity $\ell$, creating a terminal bottleneck.
- **Paragraph 3: The Revocation & Hardware Dilemma.** Discuss how current revocation (puncturing or updating) causes ciphertext expansion ``. Introduce TEE as a solution ``, but critique its 128MB EPC memory limit and vulnerability to side-channel key extraction. 
- **Paragraph 4: Our Contributions.** Bullet points: 1) ABE-KEM-DEM framework with 3-way key splitting. 2) Streaming PIT and hardware-anchored anti-rollback sMHT ($O(1)$ revocation). 3) Rigorous security under Malicious CSP and empirical $O(1)$ terminal decryption.

## 2. Related Work
- **Subsection 2.1: Lattice-Based CP-ABE and Revocation.**
  - Detail the evolution from LWE to R-LWE/M-LWE.
  - Criticize `` for requiring high-dimensional matrix sampling $O(|U|)$ and severe decryption overhead $\ell(3nm+m^2)$.
  - Criticize `` for the "pseudo-scalar" trap where decryption remains $\mathcal{O}(\ell)$.
  - Conclude that pure cryptographic revocation involves unacceptable communication overhead.
- **Subsection 2.2: Hardware-Assisted Data Sharing.**
  - Discuss TEE/SGX applications in cryptography ``.
  - Analyze `` as state-of-the-art TEE revocation, but point out their reliance on non-PQ bilinear pairings or vulnerabilities if the TEE is compromised (single point of failure).
  - Highlight our distinction: combining M-LWE with TEE streaming verification, achieving post-quantum security while surviving TEE side-channel leaks (graceful degradation).

## 8. Conclusion
- Summarize the PQ-R-ABE architecture.
- Reiterate the mathematical beauty of the 3-way split acting as an OTP over $\mathcal{R}_q$, securing the system against collusion and TEE side-channels.
- Highlight the real-world viability demonstrated by the microsecond revocation ($153.4 \mu s$) and millisecond constant terminal decryption ($2.27$ ms).