# Core Context: PQ-R-ABE Framework
**Paper Title:** A Secure Attribute-Based Data Access Control for Cloud-Aided IoT Using TEE and M-LWE (Or similar variations)
**Target:** CCF-A Journal/Conference (IEEE TIFS / TDSC / S&P)

## 1. System Architecture & Threat Model
- **Entities:** KGC (Trusted), DO (Trusted), CSP (Fully Malicious), TEE/Intel SGX (Honest execution but Side-Channel Vulnerable), DU (Constrained IoT terminal).
- **Paradigm Shift:** Computation Offloading with Hardware-Rooted Trust. Cloud (CSP) does heavy $\mathcal{O}(N^2)$ polynomial aggregation; TEE validates it in $O(1)$ memory; DU performs simple scalar rounding.
- **Threat Model:** We abandon "Honest-but-Curious". The system resists Malicious CSP tampering, Collusion-Driven Attacks (sIND-CDA), and Channel-Hiding Attacks (sIND-CHA) where TEE masks are leaked.

## 2. The Four Core Innovations (The "Secret Sauce")
1. **3-Way Lattice Key Splitting:** Native key $\mathbf{k} = TK + AK + UDK \pmod q$. Provides an information-theoretic One-Time Pad (OTP) over the polynomial ring $\mathcal{R}_q$. Ensures graceful degradation to baseline M-LWE security even if TEE's side-channel is compromised.
2. **Streaming Schwartz-Zippel PIT:** Bypasses SGX's 128MB EPC memory wall. Instead of loading massive lattice matrices, TEE evaluates polynomials via Horner's rule using a true-random hardware challenge $\alpha \leftarrow \mathbb{Z}_q$, preventing CSP malleability with $1-d/q$ probability.
3. **ABE-KEM-DEM Tunnel (Feedback Isolation):** Discards standard Fujisaki-Okamoto (FO) transforms. TEE encapsulates the verified payload $PTC'$ via ML-KEM. This prevents CCA linear-algebra extraction attacks and forces a "Silent Drop" of tampered ciphertexts at the terminal.
4. **Zero-Ciphertext-Expansion Revocation:** Uses a signed sparse Merkle Hash Tree (sMHT). TEE verifies the hardware monotonic counter and ML-DSA signature ($153.4 \mu s$). Achieves fine-grained revocation WITHOUT re-encrypting massive historical ciphertexts.

## 3. Experimental Benchmarks (Must be cited accurately)
- **Parameters:** $d=256, q=8380417, \kappa=3, m=128$, achieving AES-256 equivalent post-quantum security.
- **Terminal Decryption (DU):** Strict $\mathcal{O}(1)$ complexity, completely independent of access policy $\ell$. Consistently takes $\approx 2.27$ ms even at $\ell=100$.
- **Revocation:** TEE check requires only $153.4 \mu s$.
- **Storage:** DU only stores a compact mask of $0.18$ MB.

## 4. Tone and Style (Crucial)
- Tone: Highly formal, objective, strict academic deduction.
- Prohibited words: pioneering, groundbreaking, revolutionize, seamless, state-of-the-art.
- Verbose math descriptions must be avoided in text; refer directly to formulas and algebraic dimensions (e.g., $\mathcal{O}(1)$, $m \times n$).