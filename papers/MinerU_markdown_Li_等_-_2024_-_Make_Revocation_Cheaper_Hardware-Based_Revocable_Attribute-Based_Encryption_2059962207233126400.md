# Make Revocation Cheaper: Hardware-Based Revocable Attribute-Based Encryption

Xiaoguo Li:, Guomin Yang:, Tao Xiang;, Shengmin Xu§, Bowen Zhao¶, HweeHwa Pang:, Robert H. Deng: 

:Singapore Management University, {xiaoguoli, gmyang, hhpang, robertdeng}@smu.edu.sg 

;Chongqing University, txiang@cqu.edu.cn 

§Fujian Normal University, smxu1989@gmail.com 

¶Xidian University (Guangzhou Institute of Technology), bwinzhao@gmail.com 

Abstract—As an advanced one-to-many public key encryption system, attribute-based encryption (ABE) is widely believed to be a promising technology for achieving flexible and finegrained access control of encrypted data on untrusted storage servers (e.g., public cloud servers). However, user revocation in ABE is a critical but challenging problem, and designing efficient revocable ABE has been an active research topic in the past decade. Almost all the existing revocable ABE schemes incorporate a timestamp in the encryption algorithm such that revoked users cannot decrypt ciphertexts generated in future time intervals. To prevent revoked users from decrypting past ciphertexts, the storage server needs to perform a process called ciphertext delegation (Sahai et al., CRYPTO’12) that periodically updates the timestamp for all ciphertexts. As the number of ciphertexts could be huge in a storage system, ciphertext delegation could pose a huge computation overhead to the server. 

Motivated by the popularity of commodity Trusted Execution Environment (TEE) technologies, this paper initiates the study on hardware-based revocable ABE (HR-ABE) to eliminate the (unscalable) ciphertext delegation and prevent collusion attacks between an untrusted storage server and revoked users. We formalize this new notion and present an efficient HR-ABE construction that also supports outsourced decryption for resource-constrained data users. Furthermore, HR-ABE is also designed to address the potential secret leakage problem suffered by TEE (e.g., due to side-channel attacks) so that the leakage of secrets possessed by TEE does not lead to leakage of user data. We prove HR-ABE’s security formally and benchmark its performance experimentally. 

Index Terms—Attribute-based Encryption, Trusted Execution Environment, Data Sharing, Revocation 

# 1. Introduction

Attribute-based encryption (ABE) [14] is a one-to-many public key encryption system that enables flexible and finegrained access control of encrypted data on an untrusted storage server. There are two types of ABE, ciphertextpolicy ABE (CP-ABE) and key-policy ABE (KP-ABE) [35]. In CP-ABE, a key generation center (KGC) issues a private key to every data user (DU) based on their user attributes. Each data owner (DO) binds an access policy with a ciphertext such that a DU can decrypt a ciphertext only if the set of attributes associated with the DU’s private key satisfy the access policy in the ciphertext. KP-ABE operates in a dual manner where the positions of the policy and the attributes are swapped. Without loss of generality, we focus on CP-ABE, but our results can also be extended to KP-ABE. 

Despite many elegant ABE constructions being proposed in the literature [1], [9], [14], [29], [30], efficient user revocation remains as a critical but challenging problem. There exist two revocation mechanisms: direct [24], [34] and indirect [3] revocation. In direct revocation, a DO encrypts a file by explicitly specifying the revocation list (as a separate policy) such that revoked users cannot decrypt the ciphertext. Direct revocation does not affect the nonrevoked DUs; however, it requires all DOs to maintain the latest revocation list, which grows over time and affects the ciphertext size. The indirect revocation mechanism, first proposed for identity-based encryption (IBE) [7], has been more popular and extensively studied in the past decade (e.g., [12], [23], [30]). The general idea of indirect revocation is to embed a timestamp in the ciphertext and the KGC updates the private keys of non-revoked DUs periodically such that revoked DUs will not be able to obtain valid key updates to decrypt ciphertexts generated in any future time intervals. Some attractive features of the existing indirect revocation schemes include public broadcasting and logarithmic size (with respect to the number of DUs) key update for each time interval. 

Although the indirect revocation approach addresses the user revocation for future ciphertexts, the revoked DUs can still have the power to decrypt past ciphertexts they were originally allowed to. To mitigate this problem, Sahai et al. introduced the concept of ciphertext delegation [30], which allows the storage server to periodically update the timestamps in all ciphertexts. However, as the number of ciphertexts in a storage server is huge and all ciphertexts need to be updated at each time interval, the process could pose a huge workload to the server. 

In summary, the existing indirect revocation mechanisms for ABE have the following limitations: 

1) all non-revoked users periodically update their keys; 


TABLE 1: Performance comparison among existing revocable attribute-based encryption schemes


<table><tr><td>Scheme</td><td>Rev. type</td><td>Cipher delegation</td><td>Revocation cost</td><td>Key update size</td><td>Key size</td><td>Ciphertext size</td></tr><tr><td>[3]</td><td>Direct</td><td>Not supported</td><td>Not required</td><td>Not required</td><td><eq>O(4|A|) \cdot |G|</eq></td><td><eq>O(R(\log \frac{N}{R}+1)+|A|) \cdot |G|</eq></td></tr><tr><td>[30]</td><td>Indirect</td><td><eq>O(|A|\log |\Omega|\cdot|D|)</eq></td><td><eq>O((N-R)\cdot\log \frac{N}{R})\cdot|A|\cdot C_{\mathcal{E}}</eq></td><td><eq>O((N-R)\cdot\log \frac{N}{R})\cdot|G|</eq></td><td><eq>O(\log N|A|)\cdot|G|</eq></td><td><eq>O(\log T(|A|+1))\cdot|G|</eq></td></tr><tr><td>[12]</td><td>Indirect</td><td><eq>O(|\Omega|)\cdot|D|</eq></td><td><eq>O((N-R)\cdot\log \frac{N}{R})\cdot C_{\mathcal{E}}</eq></td><td><eq>O((N-R)\cdot\log \frac{N}{R})\cdot|G|</eq></td><td><eq>O(\log \frac{N}{R}|A|)\cdot|G|</eq></td><td><eq>O(3|A|+3)\cdot|G|</eq></td></tr><tr><td>HR-ABE</td><td>TEE</td><td>Not required</td><td><eq>O(R\log N)\cdot C_{\mathcal{H}}</eq></td><td>Not required</td><td><eq>O(2|A|)\cdot|G|</eq></td><td><eq>O(2|A|+4)\cdot|G|</eq></td></tr></table>


N : the number of all users; R: the number of revoked DUs; |Ω|: the universe of attribute; |A|: the size of attribute set; T : the maximum number of time periods; |D|: the number of all previous ciphertexts; |G|: the length of element in group $\mathbb { G } ; C _ { \mathcal { E } } \colon$ : the cost of exponentiation operation; $C _ { \mathcal { H } } \colon$ the cost of hash operation. 


2) the storage server needs to periodically perform (unscalable) ciphertext delegation to prevent revoked users from decrypting past ciphertexts. 

Our question. The Trusted Execution Environment (TEE) (e.g., Intel SGX [11], AMD TrustZone [16]) has become a popular and promising technology to provide confidentiality and integrity guarantee for secure protocol design. This motivates us to investigate the possibility of eliminating drawbacks of the above-mentioned revocation mechanisms using hardware technology. Since the host where a TEE is deployed could be malicious, we elaborate on two common knowledgeable TEE trust models. 

‚ Completely trusted TEE model [33]. In this model, users believe that the code inside an enclave is robust enough to prevent side channel attacks, so that the TEE guarantees both confidentiality and integrity of the internal state (code and data) of the enclave. 

‚ Transparent TEE model [19]. This model makes a very minimal trust assumption, namely the adversary who controls the TEE host is able to observe the entire state of an enclave except for the attestation signature key, such that the TEE only guarantees integrity of the internal state (code and data) of the enclave. 

Based on the two TEE trust models, this work aims to provide answers to the following two research questions: 

(1) Can we use commodity TEE technologies to build secure and practical revocable ABE systems that eliminate the drawbacks of the existing revocation mechanisms? 

(2) If the answer to the previous question is yes, what level of security can the hardware-based system achieve under different TEE trust models? 

# 1.1. Our Contributions

We initial the study and provide affirmative answers to the above questions by formalizing the notion of hardwarebased revocable ABE (HR-ABE) and proposing a concrete scheme that eliminates ciphertext delegation and key update. Specifically, our main results include two folds. 

‚ Under the completely trusted TEE model, we formulate a security model (sIND-ColA) for HR-ABE, which captures the collusion attacks. We show HR-ABE is provable security, even if collusion attacks happened between the cloud server and revoked DUs. 

‚ Under the transparent TEE model, we also formulate a security model (sIND-CTA) for HR-ABE that captures 

the Corrupted TEE Attacks (CTAs), in which malicious server can learn TEE’s internal state, including the user data, due to side-channel attacks [13], [27], [32]. We show that HR-ABE preserves semantic security against the malicious server, even if CTAs happened. 

We demonstrate that HR-ABE outperforms the existing pure crypto-based revocation solutions and benchmark HR-ABE’s performance. Table 1 presents a comparison between our HR-ABE and the existing revocable ABE schemes. As shown in the table, we stress that HR-ABE does not require ciphertext delegation or key update. 

# 1.2. Technical Overview

The use of TEE motivated us to first consider solutions for revocable attribute-based encryption based on a less powerful cryptographic primitive – proxy re-encryption (PRE [6]), in which a re-encryption key is involved to transform a ciphertext encrypted under a public key into a new ciphertext under a different key. In our case, we let TEE hold the reencryption key and then only transform ciphertexts for nonrevoked DUs. Unfortunately, the above straightforward idea does not work: if we let TEE manage the access policy, then we lose the ability to let data owner (DO) directly specify the access policy during encryption; if we allow DO to specify the access policy, CSP can arbitrarily tamper with the policy set by DO who is not supposed to apply any secret key in the encryption process. 

We observe that the outsourced ABE (OABE) [15] can be adapted for the purpose of user revocation. OABE was introduced to let a server (e.g., a cloud service provider, or CSP) perform most of the decryption workloads (also known as outsourced description) for end DUs. On one hand, OABE involves a key pair pTK, SKq, in which the CSP employs TK (transformation key) to cancel the attributebased access control layer in an ABE ciphertext and the DU keeps an SK (secret key) to recover the message. On the other hand, OABE is carefully designed to achieve replayable chosen-ciphertext attacks (RCCA) security [15] in the outsourced partial decryption setting, which ensures the CSP can only produce a legitimate transformed ciphertext containing the original message to the DU for decryption. 

To perform user revocation, a naive solution is to let CSP maintain a DU list and its corresponding transformation keys; CSP then removes a DU and his/her transformation key from the list when the DU is revoked. While this approach does not require ciphertext delegation, Collusion 

Attacks between CSP and revoked DUs could easily fail the revocation mechanism. 

1.2.1. Hardware-based Revocation Mechanism. A natural remedy to address the collusion attack is to perform the ciphertext transformation within a TEE deployed on the untrusted server. It is desirable to retain the main merit of OABE, i.e., reducing the workload for resource-constrained DUs. However, the ciphertext transformation (i.e., partial decryption for canceling the attribute-based access control layer) is the most expensive operation in ABE decryption. Given that the TEE needs to perform the transformation for a large number of ciphertexts from multiple DUs, the solution becomes unscalable because of TEE’s resource limits, $\mathrm { e . g . }$ , the available memory size in SGX is only about 90MB. 

Based on such an observation, our basic idea is to split the original ABE decryption key into three parts: a transformation key (TK), a revocation key (RK), and a decryption key (DK). We let TEE hold the RK and now the transformation process consists of two stages. (1) CSP employs TK to transform a ciphertext into a partially transformed ciphertext (PTC); (2) TEE checks that DU is not revoked (i.e., in the DU list) and utilizes RK to transform the PTC into a transformed ciphertext (TC). Finally, TC is sent to the DU for final decryption using DK. We call such a cryptographic building block ABE with two-stage outsourced decryption (ABE-2OD). In ABE-2OD, the most resource-intensive operations are offloaded from the TEE to CSP. Consequently, the TEE only needs to perform lightweight operations. 

1.2.2. ABE-2OD Construction. The syntax of ABE-2OD is similar to that of OABE [15], except that it now involves two transformation algorithms, i.e., Transform1 executed by the TK holder (CSP) and Transform2 run by the RK holder (TEE). Nonetheless, we cannot easily extend OABE to construct a secure ABE-2OD, as shown below. 

Our first attempt is to split the OABE DU secret key SK = z into two parts $( \mathbf { S } \mathbf { K } _ { 1 } = \boldsymbol { \gamma } , \mathbf { S } \mathbf { K } _ { 2 } = \boldsymbol { \beta } )$ , where $z = { \beta } { \cdot } { \gamma } .$ and then set $\mathrm { R K } = \mathrm { S K } _ { 1 }$ and $\mathrm { D K } = \mathrm { S K _ { 2 } }$ . However, the malicious CSP may submit arbitrary transformation queries to TEE. We observe that answering arbitrary transformation queries without checking PTC’s legitimacy may lead to leakage of the revocation key RK. Unlike the OABE scheme, in which DU can recover the message and check the ciphertext’s legitimacy (i.e., via OABE’s RCCA security), TEE in such a design holding $\mathrm { R K } = \mathrm { S K _ { 1 } }$ can only produce a TC, which needs to be sent to the DU (hence observable by the attacker) for the final decryption. In other words, TEE cannot recover the message and thus has no way to check whether a given PTC is a legitimate one while being invoked by the CSP to perform Transform2. 

To check a PTC’s legitimacy, our second attempt is to employ the “decrypt-then-reencypt” paradigm in TEE, which is built on OABE and a public key encryption (PKE) scheme. Let (TK, SK) be an OABE key pair and $( e k , d k )$ be a PKE key pair. Then the revocation key $\boldsymbol { \mathrm { R K } } = ( \boldsymbol { \mathrm { S K } } , e k )$ held by the TEE binds the attribute-based key TK with a DU’s final decryption key dk. Given an OABE ciphertext, after the first stage transformation done by CSP (with TK), TEE (with RK) recovers the original message using SK, and then re-encrypts the message using ek if the DU is not revoked. Although the above “decrypt-then-reencypt” design allows TEE to perform a sanity check on a PTC, it only works if we have full trust on TEE since the TEE essentially becomes a “super DU” who can decrypt and see all the messages. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/f87fe2d5455eaf85b2121953646e00cba1719812770703fbe496530c33cc1562.jpg)



Figure 1: Keys in ABE, OABE, and ABE-2OD. α is the master key. HK is a helper key that corresponds to RK held by the TEE.


However, there could be concerns raised by data owners/users when TEE can see all the messages, as CTA (described before) could happen in reality when TEE is deployed on a malicious host. As a result, CSP may learn TEE’s internal state, including the user data. The “decryptthen-reencrypt” approach loses all security protection under CTA, which is undesirable. Therefore, our goal is to design a secure ABE-2OD that TEE only serves the duty of revocation but does not see the user data (or weaken the security of OABE). Our final design of ABE-2OD circumvents the above-mentioned flaws. Figure 1 shows the high-level idea of our design. In Green’s OABE, an ABE private key PrivKα containing the master key α is split into $\mathrm { T K } _ { \alpha / z }$ and z. In our ABE-2OD, for checking the legitimacy of PTC, we set $\mathrm { D K } = \beta ,$ $\boldsymbol { \mathrm { R K } } = \left( \gamma _ { 1 } , \gamma _ { 2 } \right)$ and then hide the information of RK into $\mathrm { T K } = \mathrm { ( T K _ { 1 } }$ , TK2), which is related to RK (i.e., $\mathrm { T K } _ { \alpha / ( \beta \gamma _ { 1 } ) } , \ \mathrm { T K } _ { \alpha / ( \beta \gamma _ { 2 } ) } )$ . With such a method, a valid PTC calculatedsuch that udes two components . If the hidden relati $C _ { P 1 }$ and olds, $C _ { P 2 }$ $\dot { C } _ { P 1 } ^ { \gamma _ { 1 } } = C _ { P 2 } ^ { \gamma _ { 2 } }$ cancels out the term $1 / \gamma _ { 1 }$ in $C _ { P 1 }$ , which is then forwarded to DU for decryption using β. 

We give an intuitive analysis for the mechanics underlying the design that can achieve our objectives. (1) Each DU has a unique pair $( \gamma _ { 1 } , \gamma _ { 2 } )$ , which prevents PTCs calculated from inconsistent TKs from bypassing the legitimacy checking mechanism. (2) Only TEE holds the RK and is capable of verifying the relation. By checking the PTC’s legitimacy, RK is protected from being leaked when generating the corresponding TC. (3) The design handles corrupted TEE attacks because TEE only helps DU cancel out the blinding factor $\gamma _ { 1 } .$ , without ever accessing the sensitive message M . 

1.2.3. HR-ABE Construction. Our HR-ABE utilizes the above ABE-2OD as its main building block. Collusion attacks are prevented since ABE-2OD ensures that for any DU, without its RK (i.e., the help of TEE), no adversary can learn any information about the underlying message of a target ciphertext, even if both TK and DK are corrupted. 

While ABE-2OD looks intuitive to enable user revocation in an ABE system by allowing the TEE to hold RKs, the malicious CSP could launch rollback attacks by supplying a staled DU list to the TEE. Therefore, ensuring the integrity, especially the freshness, of the DU list is crucial for securing user revocation. We resist rollback attacks through two aspects: a signature from the KGC (signed on the latest DU list and a timestamp) and trusted replay-protection services provided by TEE (e.g., Intel SGX’s RPS module). 

To summarize, our HR-ABE system, built on top of an ABE-2OD, a signature scheme and TEE, answers the research question affirmatively. HR-ABE achieves DU revocation efficiently (i.e., no ciphertext delegation, no key update, lightweight transformation within TEE) and securely (i.e., resisting collusion attacks and corrupted TEE attacks). sMHT as the state. In our HR-ABE system, the DU list is utilized as the TEE state. Since the list contains all the unrevoked DUs, the cost of loading the entire DU list to TEE will become unaffordable in practice. By leveraging an signed Merkle hash tree (sMHT) as the state, we are able to reduce the size of a membership proof, i.e., checking whether a DU is in the latest DU list, to logarithmic size. 

# 1.3. Roadmap

The remainder of this paper is organized as follows. In Section 2, we present the related preliminaries. The detailed ABE-2OD and HR-ABE (including framework, definitions, construction, and security analysis) are presented in Section 3 and Section 4, respectively. After that, we describe how to use sMHT as the state in Section D and benchmark the performance in Section 5. Finally, we conclude the paper in Section 6. Besides, well-formed appendices are presented. 

# 2. Preliminaries

# 2.1. Signature Scheme

Definition 1. (Signature Scheme [17].) A signature scheme consists of three probabilistic algorithms $\Pi _ { S i g } = ( K e y G e n ,$ Sign, Ver) between a signer and a verifier. Specifically, $( v \bar { k } , s k ) \gets K e y G e n ( 1 ^ { \lambda } ) \colon$ The probabilistic key generation algorithm takes as input a security parameter 1λ. It generates a signing key sk and a verification key vk. $\sigma \gets S i g n ( s k , M ) .$ : The probabilistic signature calculation algorithm takes as inputs the signing key sk and a message M . It calculates a signature σ. $\{ 0 , 1 \}  V e r ( v k , M , \sigma ) :$ The deterministic signature verification algorithm takes as inputs vk, M , and σ. It outputs 1 if the signature is generated by Sign; otherwise, outputs 0. 

The existential unforgeability against chosen message attacks (EUF-CMA, [17]) is the standard security definition for digital signature schemes. In a nutshell, a signature scheme is said to be EUF-CMA secure if it is computationally infeasible for an attacker to produce a valid signature on a message that the attacker has not seen before, even if the attacker has access to a signature oracle that can produce signatures on arbitrary messages of the attacker’s choice. 

# 2.2. RCCA-secure OABE Scheme

LSSS access policy. Most of the attribute-based encryption schemes are based on the LSSS-style access policy, which is proved equivalent to the tree-style access policy [4]. For more details, please refer to Appendix A. Briefly, we represent an access policy as $( \mathbb { M } , \rho )$ and an attribute set as A. We denote by $A \vdash ( \mathbb { M } , \rho )$ that an attribute set A satisfies an access policy pM, ρq. 

Definition 2. (ABE with Outsourced Decryption (OABE) [15].) An OABE scheme is executed among a KGC, a proxy server, multiple DOs, and multiple DUs. It consists of five algorithms. Specifically, 

$( P K , M S K ) \gets S e t u p ( 1 ^ { \lambda } , \Omega ) .$ : The probabilistic setup algorithm takes as input a security parameter 1λ and an attribute universe Ω, KGC generates a public key PK and a master key MSK. 

$C \gets E n c ( P K , M , ( \mathbb { M } , \rho ) )$ : The probabilistic encryption algorithm takes as input a public key PK, a message M, and an LSSS-style policy $( \mathbb { M } , \rho )$ , DO outputs a ciphertext C. 

$( T K , S K ) \gets K e y G e n ( M S K , A ) .$ : The probabilistic key generation algorithm takes as input a master key MSK, and an attribute set $A \subset \Omega ,$ , KGC outputs a transformation key TK and a secret key SK. 

$\{ T C , \bot \} \gets T r a n s t o r m ( T K , C ) .$ : The deterministic transformation algorithm takes as input a transformation key TK and a ciphertext C, proxy server outputs a transformed ciphertext TC $i f A \vdash ( \mathbb { M } , \rho )$ and the error symbol K otherwise. 

$\{ M , \bot \} \gets D e c ( S K , T C )$ : The deterministic decryption algorithm takes as input a secret key SK and a transformed ciphertext TC, DU outputs a message M $i f A \vdash ( \mathbb { M } , \rho ) ,$ ; otherwise, it outputs an error symbol K. 

The replayable chosen-ciphertext attacks (RCCA) security is a weak variant of the classical CCA security [8]. RCCA has shown its importance in outsourced decryption because it captures the following security: given a ciphertext, the proxy server cannot change the underlying message in a meaningful way. In fact, RCCA provides confidentiality and integrity guarantees for the underlying message during transformation, which ensures the security of outsourced ciphertexts. Please refer to Section 2.2 in [15] for OABE’s RCCA security model. 

# 2.3. Trusted Execution Environment (TEE)

TEE performs confidential computing based on userdefined programs in an isolated secure enclave. In a nutshell, TEE offers several essential features. 

‚ Attestation: A client can build a secure channel with TEE by remote attestation. Without loss of generality, let ${ \mathrm { K } } _ { \mathrm { T E E } }$ be the symmetric key shared between the client and TEE. Furthermore, let $\Pi _ { A E } = ( \mathsf { E n d } , \mathsf { D e c } )$ be an authenticated encryption scheme, then the communication between TEE and KGC is encrypted by $\mathsf { E n c } ( \mathbf { K } _ { \mathrm { T E E } } , \cdot )$ and decrypted by DecpKTEE, ¨q. The client installs a program prog 1 via 

G.installpprogq. 

‚ Isolated execution: TEE executes the program 

$$
(\text { outp }, \Gamma) \leftarrow \mathcal {G}. \text { resume } (" p r o g", \text { inp })
$$

in the secure enclave. The execution within TEE is impervious to tampering by either software or physical attackers. After completing the execution, TEE sends the output, denoted as outp, along with a proof Γ, to the client. The proof Γ indicates that outp is indeed produced by the TEE. 

‚ Seal and unseal: Seal, accomplished via $\Pi _ { A E } . \mathsf { E n c } ( \mathsf { K } _ { \mathrm { T E E } } , \cdot )$ , denotes TEE encrypting a secret and storing it in non-volatile external storage. Unseal, achieved through $\Pi _ { A E } . \mathsf { D e c } ( \mathsf { K } _ { \mathrm { T E E } } , \cdot )$ , denotes TEE retrieving the secret from external storage. 

TEE provides trusted time service against rollback attacks. Any commodity TEE that provides this service can be utilized to deploy our HR-ABE system. For instance, Intel SGX uses converged security and management engine (CSME, e.g., protected real-time-clock), which is a dedicated firmware in the Platform Control Hub (PCH) [10]. By calling sgx get trusted time, a trusted timestamp can be obtained. Additionally, CSME also has a replay-protected storage (RPS). Using sgx create monotonic counter, we can store a counter value in RPS and retrieve the value from RPS by calling sgx read monotonic counter. 

Remark. While TEE ensures confidentiality protection on both input and output, it has been shown that commodity TEEs leak internal data (e.g., messages, states, intermediate results) due to side-channel attacks [13], [27], [32]. 

# 3. ABE-2OD: ABE with Two-Stage Outsourced Decryption

# 3.1. Syntax of ABE-2OD

Let P denote the policy space and $( \mathbb { M } , \rho ) \in \mathcal { P }$ represent an LSSS-style policy. Let Ω denote the attribute universe and $A \subset \Omega$ be a set of attributes. Let M be the message space and $M \in \mathcal { M }$ be a message to be encrypted. 

Definition 3. (ABE-2OD). An ABE-2OD scheme Π is defined by the following six algorithms over the policy space P, the attribute universe Ω, and the message space M. 

‚ $( P K , M S K ) \gets S e t u p ( 1 ^ { \lambda } , \Omega )$ : The probabilistic setup algorithm takes as input a security parameter 1λ and an attribute universe Ω. It outputs a public key PK and a master secret key MSK. 

‚ $C \gets E n c ( P K , M , ( \mathbb { M } , \rho ) )$ : The probabilistic encryption algorithm takes as input a public key PK, a message M P 

M, and an LSSS-style policy $( \mathbb { M } , \rho ) \in \mathcal { P }$ . It outputs a ciphertext C. 

‚ (TK, HK, DK) Ð KeyGen pMSK, Aq: The probabilistic key generation algorithm takes as input a master secret key MSK, and an attribute set $A \subset \Omega$ . It outputs a key triple (TK, HK, DK), where TK is the transformation key, HK is the helper key, and DK is the decryption key. 

‚ tPTC, Ku Ð Transform1 pTK, Cq: The first transformation algorithm takes as input a transformation key TK and a ciphertext C. It outputs a partially transformed ciphertext PTC $i f \ A \ \vdash \ ( \mathbb { M } , \rho )$ and the error symbol K otherwise. 

‚ tTC, Ku Ð Transform2 pHK, PTCq: The second transformation algorithm takes as input a helper key HK and a partially transformed ciphertext PTC. It outputs a transformed ciphertext TC or an error symbol K. 

‚ tM, Ku Ð Dec pDK, TCq: The decryption algorithm takes as input a decryption key DK and a transformed ciphertext TC. It outputs M or an error symbol K. 

Decryption correctness. ABE-2OD requires that for any λ, Ω, $\mathsf { \bar { \Psi } } A \in \Omega , \forall M \in \mathcal { M } , \forall ( \mathbb { M } , \rho ) \in \bar { \mathcal { P } }$ , (PK, MSK) Ð Setupp1λ, Ωq, C Ð Enc pPK, M, pM, ρqq, (TK, HK, DK) Ð KeyGen pMSK, Aq, PTC Ð Transform1 pTK, Cq, and TC Ð Transform2 pHK, PTCq, we have 

‚ If A $ pM, ρq, 

$$
\operatorname * {P r} [ \mathbf {D e c} (\mathrm{DK}, \mathrm{TC}) = M ] \geqslant 1 - n e g l (\lambda);
$$

‚ Otherwise $A \not \mapsto ( { \mathbb M } , \rho )$ 

$$
\operatorname * {P r} \left[ \mathbf {D e c} (\mathrm{DK}, \mathrm{TC}) = M \right] \leqslant n e g l (\lambda);
$$

where neglpλq is a negligible function. 

Transformation correctness. We remark that decryption correctness implies transformation correctness. The transformation correctness means that if (TK, HK, DK) are generated properly, then we have that 

$$
\operatorname * {P r} [ \text { Transform2(HK,PTC) } = \bot ] \leqslant n e g l (\lambda);
$$

# 3.2. Security Models of ABE-2OD

Intuition. In the OABE system presented by Green et al. [15] in Section 2.2, message confidentiality is ensured even if attackers have access to the corresponding TK. This means that attackers without the DK cannot gain any information about the message M. In ABE-2OD, the original ABE private key is split into three parts: TK, HK, and DK. If an attacker corrupts only one of the two keys (HK or DK), they will not be able to decrypt a ciphertext, even if $A \vdash ( \mathbb { M } , \rho )$ . More precisely, while DK provides decryption security, HK guarantees transformation security. 

‚ HK for transformation security. We define a formal security model, called sIND-CDA (selective indistinguishability against corrupted DK attack), which means attackers without HK learn nothing of M, even if both TK and DK are corrupted. To model the adversary’s capabilities, we permit it to query an $\mathcal { O } _ { \mathsf { C o r r u p t D K } }$ oracle (which allows the adversary to corrupt DKs) and an $\mathcal { O } _ { \mathsf { T r a n s f o r m } 2 }$ oracle (which allows the adversary to query a PTC, and then responds to the adversary a transformed result). 

‚ DK for decryption security. We define another formal security model, called sIND-CHA (selective indistinguishability against corrupted HK attack), which ensures that attackers without DK learn nothing of $M ,$ even if both TK and HK are corrupted. In order to model the adversary’s capabilities, we permit it to query an $\mathcal { O } _ { \mathsf { C o r r u p t H K } }$ oracle (which allows the adversary to corrupt HKs) and an $\mathcal { O } _ { \sf D e c }$ oracle (which allows the adversary to query a TC, and then responds to the adversary a decrypted result). 

Please refer to Appendix B.1 for detailed security models. Remark. Note that (TK, HK, DK) is said to be a consistent key tuple if it is generated from one invocation of algorithm KeyGen. Since PTC is generated from a ciphertext C and a transformation key TK, a real adversary may generate the PTC from a modified ciphertext $\mathbf { C } '$ or an inconsistent TK1. We stress that sIND-CDA implies the consistency of TK whereas sIND-CHA implies the non-modifiable of $\mathrm { { C } . }$ Specifically, (1) if PTC is generated from an inconsistent TK1, Transform2 outputs K with an overwhelming probability; (2) if PTC is generated from a modified ciphertext $\mathrm { { C } ^ { \prime } }$ , the probability that Dec outputs K is also close to 1. 

# 3.3. Design of ABE-2OD

Before presenting our design, we first briefly describe how Green’s OABE [15] works. $\mathbf { A } s$ shown in Figure 1, OABE involves a key pair $\left( \mathrm { T K } _ { \alpha / z } , \mathrm { S K } = z \right)$ . For decrypting a ciphertext, a transformation algorithm uses $\mathrm { T K } _ { \alpha / z }$ to cancel the attribute-based access control layer in the ciphertext and outputs a transformed ciphertext, which is an El Gamal ciphertext in the group $\mathbb { G } _ { T }$ and can be viewed as a ciphertext for the user who holds z as the private key. Finally, the decryption algorithm leverages z to recover the message. 

3.3.1. Naive Design. To achieve sIND-CDA, one naive solution, based on OABE, is to split the OABE’s $\mathrm { S K } = z$ into two parts $( \gamma , \beta )$ , where $z = \beta \cdot \gamma$ , and then set HK = γ and $\mathrm { D K } = \beta $ . Then Transform1 uses TK to cancel out the access policy layer and generates a $\mathrm { P T C } = ( C _ { 0 } , C _ { P } )$ . After that, the algorithm Transform2 uses γ to produce a $\mathrm { T C } =$ $( C _ { 0 } , C _ { P } ^ { \gamma } )$ , which then is decrypted by $\beta .$ . 

Arbitrary transformation queries. However, the naive solution cannot guarantee sIND-CDA security because the adversary may submit arbitrary queries to $\mathcal { O } _ { \mathsf { T r a n s f o r m 2 } }$ . For example, adversary can query a modified $\mathbf { P T C ^ { \prime } } = ( C _ { 0 } ^ { \prime } , C _ { P } ^ { \prime } =$ “ $h )$ , where h can be randomly or specifically chosen by the adversary and $\mathcal { O } _ { \mathsf { T r a n s f o r m } 2 }$ always outputs $( \dot { C _ { P } ^ { \prime } } ) ^ { \gamma } = h ^ { \gamma }$ to the adversary. In such a way, adversary can obtain many pairs of $( h , h ^ { \gamma } )$ , which may lead to the leakage of $\gamma .$ The absence of a legitimacy checking mechanism for PTC fundamentally causes the naive design to fail in achieving sIND-CDA. 

3.3.2. Concrete Construction. To avoid the leakage of HK, the algorithm Transform2 must check whether a given PTC is legitimate without performing a full decryption. Based on Green’s OABE [15], we present a concrete construction of ABE-2OD in Figure 2. Our approach to check a PTC’s legitimacy is by setting $\mathrm { H K } = \left( \gamma _ { 1 } , \gamma _ { 2 } \right)$ , which are chosen randomly in each invocation of KeyGen. The information of $( \gamma _ { 1 } , \gamma _ { 2 } )$ is bound into a pair of OABE transformation keys $\mathrm { T K } = \left( \mathrm { T K } _ { 1 } , \ \mathrm { T K } _ { 2 } \right)$ . With such an approach, a PTC consists of two components $\left( C _ { P 1 } , C _ { P 2 } \right)$ and the relation $C _ { P 1 } ^ { \gamma _ { 1 } } = C _ { P 2 } ^ { \gamma _ { 2 } }$ holds only if PTC is calculated from the TK, 

The ciphertext of our ABE-2OD is the same as Green’s RCCA OABE scheme. In detail, the access control layer $\{ D _ { i } , E _ { i } \} _ { i \in [ \ell ] }$ hides a secret (i.e., encryption randomness) s. Such a ciphertext is decrypted via three steps. 

‚ The first stage transformation. During Transform1, if $A \vdash ( \mathbb { M } , \rho )$ , its corresponding $\mathrm { T K } = \bar { \left( \mathrm { T K _ { 1 } , T K _ { 2 } } \right) }$ q, combined with the access policy layer $\{ D _ { i } , E _ { i } \} _ { i \in [ \ell ] }$ and the term $C ^ { \prime \prime } = g ^ { s }$ , can recover $C _ { P 1 }$ and $C _ { P 2 }$ correctly, which equal $e ( g , \bar { g } ) ^ { \alpha s / ( \beta \gamma _ { 1 } ) }$ and $e ( g , g ) ^ { \alpha s / ( \beta \gamma _ { 2 } ) }$ , respectively. In the end, it produces a $\nabla \mathrm { T C } \stackrel { \cdot } { = } \left( C , C ^ { \prime } , C _ { P 1 } , \bar { C } _ { P 2 } \right)$ , where C and $C ^ { \prime }$ remain unchanged. 

‚ The second stage transformation. Note that $C _ { P 1 }$ and $C _ { P 2 }$ contain $\gamma _ { 1 }$ and $\gamma _ { 2 }$ in their exponents. Since HK = $( \gamma _ { 1 } , \gamma _ { 2 } )$ , Transform2 can verify whether $C _ { P 1 } ^ { \gamma _ { 1 } } \ = \ C _ { P 2 } ^ { \gamma _ { 2 } }$ If the relation holds, it means that PTC is a legitimate one. After that, it is able to cancel out the $\gamma _ { 1 }$ in the exponent of $C _ { P 1 }$ and calculates a TC that consists of $( \bar { C } , \bar { C ^ { \prime } } , \bar { C } _ { P 1 } ^ { \gamma _ { 1 } } = e ( g , g ) ^ { \alpha s / \beta } )$ . 

‚ The final decryption. Obviously, TC is an El Gamal ciphertext in the group $\mathbb { G } _ { T } .$ , but also with RCCA security. Since $\mathrm { D K } = \beta ,$ algorithm Dec recovers and verifies the message M . 

# 3.4. Security Analysis

3.4.1. sIND-CDA. sIND-CDA reflects that given (TK, DK), attackers without corresponding HK learn nothing of M. 

From the construction, we can observe that only the party who holds HK can calculate the correct TC. Specifically, $C _ { P 1 } \ = \ e ( g , g ) ^ { \alpha s / ( \beta \gamma _ { 1 } ) }$ can also be treated as an El Gamal ciphertext under private key $1 / \gamma _ { 1 }$ . Hence, if no information of $\gamma _ { 1 }$ is leaked, $C _ { P 1 }$ appears like a random element of $\mathbb { G } _ { T }$ . 

On the other hand, our ABE-2OD does not leak $\gamma _ { 1 }$ to the adversary. First, Transform2 verifies the legitimacy of the PTC via checking $C _ { P 1 } ^ { \gamma _ { 1 } } = C _ { P 2 } ^ { \gamma _ { 2 } }$ . It ensures $\gamma _ { 1 }$ will not be leaked when performing Transform2 under the Knowledge of Exponent (KEA) assumption (refer to Appendix B for details). Secondly, the randomness $t _ { 1 }$ and $t _ { 2 }$ are leveraged to blind the $( \gamma _ { 1 } , \gamma _ { 2 } )$ in $\left( \mathrm  { T K } _ { 1 } , \mathrm { { T K } _ { 2 } \right) }$ , which ensures the adversary cannot obtain the information of $( \gamma _ { 1 } , \gamma _ { 2 } )$ from TKs. Lastly, the output $\begin{array} { r } { \mathbf { T C } = e ( g , g ) ^ { \alpha s / \beta } } \end{array}$ contains no information of $\gamma _ { 1 }$ . Therefore, the adversary cannot recover M from $C _ { P 1 } .$ even DK is leaked. Hence, our ABE-2OD achieves sIND-CDA, which is formally described in THEOREM 1. The detailed proof is deferred to Appendix B.2. 

Theorem 1. ABE-2OD presented in Figure 2 is sIND-CDA if Green’s OABE scheme (i.e., ΠOABE) is sIND-CPA secure. Specifically, let Π be the ABE-2OD scheme and A be an 

# ABE-2OD: OABE with two-stage transformation

# 1. pPK, MSKq Ð Setupp1λ, Ωq: // Setup

Let $\overline { { ( p , g , \mathbb { G } , \mathbb { G } _ { T } ) } }$ represents a bilinear map $e : \mathbb { G } \times \mathbb { G } \mapsto \mathbb { G } _ { T }$ , where p is the order of group G and g be a generator of G. The setup algorithm first chooses two random exponents $\alpha , a \in \mathbb { Z } _ { p }$ and three hash functions $H : \{ 0 , 1 \} ^ { * } \mapsto \{ 0 , 1 \} ^ { k } .$ , $H _ { 1 } : \{ 0 , 1 \} ^ { * } \mapsto \mathbf { \bar { G } } , H _ { 2 } : \{ 0 , 1 \} ^ { * } \mapsto \mathbb { Z } _ { p } .$ . Then it outputs the public key PK and the master secret key MSK as follows. 

$$
\mathrm{PK} = (g, e (g, g) ^ {\alpha}, g ^ {a}, H, H _ {1}, H _ {2}), \mathrm{MSK} = g ^ {\alpha}
$$

# 2. C Ð Enc $\big ( \mathrm { P K } , M \in \{ 0 , 1 \} ^ { k } , ( \mathbb { M } , \rho ) \big ) \colon / /$ Encrypt

The encryption algorithm chooses a random element $R \in \mathbb { G } _ { T }$ and a random vectors $\pmb { v } = ( s , y _ { 2 } , \cdot \cdot \cdot , y _ { n } ) \in \mathbb { Z } _ { p } ^ { n }$ where $s = H _ { 2 } ( { \dot { R } } , M )$ . For each $i \in [ \ell ] ,$ , it calculates $\lambda _ { i } = ( \mathbb { M } \cdot \pmb { v } ) _ { i }$ . In addition, the algorithm also chooses ℓ random numbers $r _ { 1 } , r _ { 2 } , \cdot \cdot \cdot , r _ { \ell } \in \mathbb { Z } _ { p }$ and outputs the ciphertext C, which consists of three layers. 

$$
\begin{array}{l} \boxed {\text { El   Gamal   layer }}: C = R \cdot e (g, g) ^ {\alpha s}, C ^ {\prime} = H (R) \oplus M, C ^ {\prime \prime} = g ^ {s}; \\ \boxed {\text {access policy layer}}: \left(D _ {1} = g ^ {r _ {1}}, E _ {1} = g ^ {a \lambda_ {1}} H _ {1} (\rho (1)) ^ {- r _ {1}}\right), \dots , \left(D _ {\ell} = g ^ {r _ {\ell}}, E _ {\ell} = g ^ {a \lambda_ {\ell}} H _ {1} (\rho (\ell)) ^ {- r _ {\ell}}\right). \\ \end{array}
$$

# 3. pTK, HK, DKq Ð KeyGen pMSK, Aq: // KeyGen

The key generation algorithm first chooses random numbers $t _ { 1 } , t _ { 2 } , \beta , \gamma _ { 1 } , \gamma _ { 2 } , \in \mathrm { ~ \mathbb { Z } } _ { p } ,$ and sets the decryption key $\mathrm { D K } = \dot { \boldsymbol { \beta } } ,$ the helper key $\mathrm { H K } = \left( \gamma _ { 1 } , \gamma _ { 2 } \right)$ , the transformation key $\mathrm { T K } = \left( \mathrm { T K } _ { 1 } , \mathrm { T K } _ { 2 } \right)$ , where 

$$
\mathbf {T K} _ {i} = \left(K _ {i} = (g ^ {\alpha}) ^ {\frac {1}{\beta \gamma_ {i}}} (g ^ {a}) ^ {\frac {t _ {i}}{\beta \gamma_ {i}}}, L _ {i} = g ^ {\frac {t _ {i}}{\beta \gamma_ {i}}}, \{K _ {y, i} = H _ {1} (y) ^ {\frac {t _ {i}}{\beta \gamma_ {i}}} \} _ {y \in A}\right); i \in \{1, 2 \}
$$

# 4. tPTC, Ku Ð Transform1 pTK, Cq: // Transform1

If A does not satisfy the access structure $\overline { { ( \mathbb { M } , \rho ) } } ,$ it outputs K. Otherwise, let ř $I = \{ i | \rho ( i ) \in A \}$ and it employs the method in Appendix. A to calculate $\{ \lambda _ { i } \} _ { i \in I }$ and $\{ w _ { i } \} _ { i \in I }$ such that $\begin{array} { r } { \sum _ { i \in I } { \dot { w } } _ { i } \lambda _ { i } = s . } \end{array}$ Finally, it calculates a partially transformed ciphertext $\mathrm { P T C } = ( C , C ^ { \prime } , \dot { C } _ { P 1 } , C _ { P 2 } )$ , where 

$$
C _ {P 1} = \frac {e (C ^ {\prime \prime} , K _ {1})}{\prod_ {i \in I} \left(e (E _ {i} , L _ {1}) e (D _ {i} , K _ {\rho (i) , 1})\right) ^ {w _ {i}}}, \qquad C _ {P 2} = \frac {e (C ^ {\prime \prime} , K _ {2})}{\prod_ {i \in I} \left(e (E _ {i} , L _ {2}) e (D _ {i} , K _ {\rho (i) , 2})\right) ^ {w _ {i}}};
$$

# 5. tTC, Ku Ð Transform2 pHK, PTCq: // Transform2

This algorithm is the second stage transformation, which is run within TEE. It first verifies whether $C _ { P 1 } ^ { \gamma _ { 1 } } = C _ { P 2 } ^ { \gamma _ { 2 } }$ holds. If not, it outputs K. Otherwise, TEE outputs a TC as follows. 

$$
\mathrm{TC} = \left(T = C, T ^ {\prime} = C ^ {\prime}, T ^ {\prime \prime} = C _ {P 1} ^ {\gamma_ {1}}\right);
$$

# 6. tM, Ku Ð Decrypt pDK, TCq: // Decrypt

The decryption algorithm calculates R “ T {pT 2qβ, M “ HpRq ‘ T 1 and $s = H _ { 2 } ( R , M )$ . If $T = R \cdot e ( g , g ) ^ { \alpha s }$ and $( T ^ { \prime \prime } ) ^ { \beta } = { \bf \ddot { \it e } } ( g , g ) ^ { \alpha s }$ , it outputs M ; otherwise it outputs K. 

Figure 2: Detailed construction of ABE-2OD. 

adversary for attacking Π, there exists a simulator B such that A’s advantage in breaking ABE-2OD’s sIND-CDA is bounded by Eq. (1). 

$$
\mathcal {A d v} _ {\Pi , \mathcal {A}} ^ {s I N D - C D A} \leqslant \mathcal {A d v} _ {\Pi_ {O A B E}, \mathcal {B}} ^ {s I N D - C P A} + q _ {T} \cdot \mathcal {A d v} _ {\mathcal {A}, \mathcal {E}} ^ {K E A}. \tag {1}
$$

where $A d V _ { \Pi _ { O A B E } , B } ^ { s I N D - C P A }$ is the advantages of B breaking ΠOABE’s CPA security, AdvKEAA,E $\mathsf { A d } \mathsf { V } _ { \mathcal { A } , \mathcal { E } } ^ { \mathsf { K E A } }$ is the advantage of breaking the KEA assumption, and qT is the number of queries to the $\mathcal { G } _ { T r a n s t o r m 2 ( \cdot , \cdot ) }$ oracle. 

# 3.4.2. sIND-CHA. sIND-CHA reflects that given (TK, HK), attackers without a valid DK learn nothing of M .

DK is considered valid if the triple (TK, HK, DK) is generated via ABE-2OD’s KeyGen from A such that A $ $( \mathbb { M } , \rho )$ , where pM, ρq is the access policy associated with the target ciphertext. Note that DK in our ABE-2OD essentially plays the same role as the user decryption key in the OABE scheme. Hence, the sIND-CHA of ABE-2OD is reduced to the RCCA security of Green’s OABE scheme. Specifically, from the attacker’s viewpoint, TC appears as an El Gamal ciphertext. Therefore, our ABE-2OD achieves sIND-CHA, which is formally described in THEOREM 2. The detailed proof is deferred to Appendix B.3. 

Theorem 2. ABE-2OD presented in Figure 2 is sIND-CHA if Green’s OABE scheme is RCCA secure. Specifically, let ΠOABE be Green’s OABE scheme, there exists a simulator B such that A’s advantage in breaking the sIND-CHA is 

upper-bound by Eq. (2). 

$$
\operatorname{Adv} _ {\Pi , \mathcal {A}} ^ {s I N D - C H A} \leqslant \operatorname{Adv} _ {\Pi_ {O A B E}, \mathcal {B}} ^ {R C C A}. \tag {2}
$$

where $A d V _ { \Pi _ { O A B E } , B } ^ { R C C A }$ vRCCAΠOABE,B is advantage of B breaking ΠOABE’s RCCA security. 

# 4. Hardware-based Revocable ABE

With the functionality and security features of ABE-2OD in mind, this section presents the Hardware-based Revocable ABE (HR-ABE) system. We give the system architecture of HR-ABE in Section 4.1, followed by its threat model and design goals in Section 4.2 and 4.3, respectively. Then, we describe the concrete construction in Section 4.4 and further discuss the features of our HR-ABE in Section 4.5. 

# 4.1. System Architecture

As shown in Figure 3, there are four types of entities involved in the HR-ABE framework. 

‚ A key generation center (KGC). The KGC is mainly responsible for system setup (e.g., generating and broadcasting public parameters/keys to others 1 , initializing all system modules 2 and user management (e.g., generating cryptographic keys for newly registered users or revoking users). Each user is associated with an attribute set A and three cryptographic keys: transformation key (TK), revocation key (RK), and decryption key (DK). A user list (UL) is maintained by KGC, which is updated whenever a user is registered or revoked. In detail, UL is defined as 

$$
\mathrm{UL} = \left\{I D, A _ {I D}, \mathrm{TK} _ {I D}, \mathsf {E n c} \left(\mathrm{K} _ {\text {TEE}}, \mathrm{RK} _ {I D}\right) \right\} _ {I D \in \mathcal {U}},
$$

where U denotes the set of legitimate DUs, $A _ { I D }$ is the attribute set associated with ID, TKID (resp., $\mathrm { R K } _ { I D } ,$ , $\mathrm { D K } _ { I D } )$ denotes the corresponding transformation key (resp., revocation key, decryption key) for user ID, and KKEE is a shared symmetric authenticated encryption key established through the remote attestation between KGC and the TEE module. 

KGC operates over time intervals of length T each (e.g., hours, days). At the beginning of each time interval, KGC deletes the revoked DUs and adds newly joined DUs. The new DU list is denoted as ULi and KGC generates a signed state $\mathsf { s t } _ { i }$ from $\mathrm { U L } _ { i }$ . 

$$
\mathbf {s t} _ {i} = \left(\sigma , \mathrm{UL} _ {i}, i\right),
$$

where σ is KGC’s signature on the time interval index i and $\mathrm { { U L } } _ { i }$ . KGC stores sti in the state module 3 . 

‚ Data owners (DOs). DOs encrypt messages and upload the ciphertexts to the storage module and each ciphertext is associated with an access policy 4 . 

‚ A cloud service provider (CSP). The CSP is abundant in computing and storage resources and consists of four modules. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/4fa25c51c89fb68ec0a08d6575440685d943d06f5af8e55f21b085f98eb46383.jpg)



Figure 3: Framework of HR-ABE


– Storage module is in charge of storing ciphertexts. Upon receiving a request for data access $^ { 5 }$ , storage module retrieves the requested ciphertext and then forwards both the ciphertext and the DU’s identity (i.e., ID) to the proxy module 6 . 

– State module maintains $\mathsf { s t } _ { i } ,$ where i is the index of the current time interval. 

– Proxy module undertakes partial decryption operations. Upon receiving a request containing a user $I D$ and a ciphertext, it retrieves $\mathsf { s t } _ { i }$ from the state module $^ { 7 }$ and transforms the ciphertext to a partially transformed ciphertext PTC using $I D ^ { \prime } s \mathrm { T K } _ { I D }$ (the first stage transformation, 8 ) if $I D$ is in the latest DU list; otherwise, it rejects the request. 

– TEE module, holding ${ \mathrm { K } } _ { \mathrm { T E E } }$ , provides trusted transformation services for unrevoked DUs. Note that KTEE can be used to recover $\mathrm { R K } _ { I D }$ . Upon receiving pID, PTCq, TEE retrieves $\mathsf { s t } _ { i }$ from the state module 9 and verifies $\mathsf { s t } _ { i } \mathsf { \bar { s } }$ integrity and freshness. After that, TEE checks whether ID is indeed in the latest DU list. If yes, TEE calculates a transformed ciphertext TC using $\mathrm { R K } _ { I D }$ and forwards it to DU 10 ; otherwise, TEE rejects the request. 

‚ Data users (DUs). Each DU holds the $\mathrm { D K } _ { I D }$ for executing the final decryption. 

# 4.2. Threat Model

The KGC and DOs are fully trusted. CSP in HR-ABE is considered malicious and can launch active attacks, such as rollback attacks, collusion (with malicious DUs) attacks and corrupted TEE attacks. We categorize DUs into three types: (1) revoked DUs, (2) unrevoked and unauthorized DUs whose attribute sets fail to satisfy an access policy, and (3) unrevoked and authorized DUs whose attribute sets meet the access policy. The first two types of DU are considered malicious and can collude with CSP. 

4.2.1. Rollback Attacks. Rollback attacks target breaking TEE state integrity or freshness. Specifically, CSP may attempt to modify the state of a time interval or provide a staled state to the TEE. Such attacks may reset the system to a previous state such that revoked DUs could decrypt ciphertexts illegally. Indeed, existing commodity TEEs provide mechanisms to resist rollback attacks, such as Intel SGX’s trusted time services [10], AMD SEV-SNP [2]. 

4.2.2. Collusion Attacks. CSP may collude with both revoked and unauthorized DUs and aim to break the confidentiality of HR-ABE. The collusion attacks between CSP and DUs could be in different forms. For example, given a target ciphertext, the CSP can transform it to a valid PTC and ask the TEE to perform the second stage transformation using the ID of an unrevoked but unauthorized DU, and subsequently attempts to decrypt the transformed ciphertext produced by the TEE using the decryption key of ID and that of an authorized but revoked DU. We define a formal security model, called selective indistinguishability against collusion attack (sIND-ColA), to capture the above intuitions under the completely trusted TEE model. Specifically, we introduce a corruption oracle in sIND-ColA that never reveal RKs to the adversary, which reflects the assumption that TEE provides internal state confidentiality. Appendix C.1 presents this detailed security model. 

4.2.3. Corrupted TEE Attacks. In addition to the above attacks, as the host of the TEE, a malicious CSP may also perform side-channel attacks [13], [27], [32] to observe some information inside the TEE, which is leaked during the TEE computation. Without loss of generality, the attacks that could lead to TEE internal information leakage are called corrupted TEE attacks (CTA). We define a formal security model, called selective indistinguishability against corrupted TEE attacks (sIND-CTA), to capture the security of HR-ABE under the transparent TEE model. Specifically, we let the corruption oracle in sIND-CTA reveal RKs to the adversary, which reflects the threat model that TEE does not provide internal state confidentiality as described before. Appendix C.2 presents the detailed security model. 

# 4.3. Design Goals

According to the system architecture and threat model, HR-ABE should achieve the following goals. 

‚ G1: Efficient revocation. An HR-ABE is said to be efficient if the following sub-goals are achieved. 

– G1-1: No ciphertext delegations and no key updates. CSP does not need to perform ciphertext delegation to prevent revoked DUs from decrypting past ciphertexts. Non-revoked DUs do not need to update their decryption keys periodically. 

– G1-2: Outsourced decryption. Instead of computing extensive bilinear map operations as in traditional ABE, DUs just decrypt an EL Gamal-like ciphertext. 

– G1-3: Lightweight transformation within TEE. The transformation within TEE only takes few cryptographic operations that are independent of the size of the access policy. 

‚ G2: Secure revocation against collusion attacks. CSP colluding with both revoked and unauthorized DUs cannot 

extract any useful information from target ciphertexts. HR-ABE should also resist rollback attacks to ensure that TEE only provides the second transformation services for non-revoked DUs. 

‚ G3: Semantic security against corrupted TEE attacks. Revocation key leakage does not lead to the loss of message confidentiality. In other words, HR-ABE achieves the same security level as the OABE system, when TEE is corrupted. 

Remark. HR-ABE is designed to resist either collusion attacks or corrupted TEE attacks, but not both. It is easy to see if an adversary gains access to the entire key tuple $( \mathrm { T K } _ { I D } , \mathrm { R K } _ { I D } , \mathrm { D K } _ { I D } )$ , which is the case when considering both attacks simultaneously, it is impossible to create an HR-ABE scheme that can preserve security. 

# 4.4. Construction

We now present our HR-ABE scheme from an ABE-2OD scheme and a signature scheme. In a nutshell, we use ABE-2OD to handle the key generation, encryption, two stages for transformation, and decryption operations of HR-ABE, and the signature scheme combined with TEE’s replayprotection service to ensure the integrity and freshness of the user list. Specifically, an HR-ABE system consists of four phases: system setup, encryption, state update, and decryption, as shown in Figure 5. 

4.4.1. System Setup Phase. The system setup phase generates public/private keys and initializes the modules of the whole system. Let Π1 be an ABE-2OD scheme and $\Pi _ { S i g }$ be a signature scheme. KGC generates the system secret key MSK, which includes three components: $\Pi _ { 1 } { \bf \ ' } _ { \bf s }$ master key $\mathbf { M S K } _ { 1 } , \boldsymbol { \Pi } _ { S i g } \mathbf { \hat { s } }$ singing key, and an authenticated encryption key KTEE between KGC and TEE. Two programs $\mathsf { p r o g } _ { 1 }$ and $\mathsf { p r o g } _ { 2 }$ are installed into TEE via 

$$
\mathcal {G}. \text { install } (\text { prog } _ {1}) \quad \text { and } \quad \mathcal {G}. \text { install } (\text { prog } _ {2}).
$$

We present details of the two programs in Figure 4. 

‚ prog synchronizes the starting time $t _ { 0 }$ between TEE and KGC. Note that $t _ { 0 }$ and the duration of a time interval T are stored in the replay-protected storage (RPS), which is a core module in TEE (e.g., Intel SGX) that provides trusted replay protection services. 

‚ prog provides transformation services for non-revoked DUs, which works in a “validate-then-transform” manner. Only a non-revoked DU can pass the validations (i.e., state freshness and integrity validation, and DU is non-revoked) and obtain a TC. 

4.4.2. Encryption Phase. DO specifies an LSSS-style policy, encrypts the message, and uploads the ciphertext to the storage module. Note that the ciphertexts in HR-ABE are identical to those in ABE-2OD. For practical deployment, HR-ABE could utilize hybrid encryption [20], i.e., HR-ABE only encrypts a symmetric key which encrypts the real data. 

# Enclave operations

{ ˚ ˚ prog1: synchronizes the time interval $* * /$ G.resumep“Synchronize”, T q 

TEE leverages sgx get trusted time() to extract a trusted timestamp $t _ { 0 }$ and then stores $t _ { 0 }$ and T into RPS via sgx create monotonic counter(). Finally, TEE returns $t _ { 0 }$ to KGC. 

$/ * * \mathsf { p r o g } _ { 2 } \colon$ provides transformation services ˚ ˚ { tTC, Ku Ð G.resumep“Transform2”, KTEE, sti, ID, PTCq 

Validation : 

(1) TEE calculates a trusted time interval index $\begin{array} { r l r } { i ^ { * } } & { { } \ = \ } & { \lfloor ( t _ { c u r } - \ t _ { 0 } ) / T \rfloor , } \end{array}$ , where $t _ { c u r }$ Ð sgx get trusted time(). If $i ^ { * } \bar { \neq } i ,$ TEE aborts. 

(2) TEE parses ${ \sf s t } _ { i } = ( \sigma , { \mathrm { U L } } _ { i } , i )$ and calculates 

$$
b _ {1} \leftarrow \Pi_ {S i g}. \mathbf {V e r} (v k, \langle \mathrm{UL} _ {i}, i \rangle , \sigma); \quad b _ {2} \leftarrow (I D \in \mathrm{UL} _ {i}).
$$

$$
\text {   If   } b _ {1} = 0 \text {   or   } b _ {2} = 0, \text {   it   aborts.   }
$$

Transform2 : 

TEE fetches $\mathsf { E n c } ( \mathbf { K } _ { \mathrm { T E E } } , \mathbf { R K } _ { I D } )$ from ULi and decrypts it to $\mathrm { R K } _ { I D }$ using ${ \tt K } _ { \mathrm { T E E } }$ . Finally, TEE outputs 

$$
\mathrm{TC} \leftarrow \Pi_ {1}. \text { Transform2 } (\mathrm{RK} _ {I D}, \mathrm{PTC}).
$$

Figure 4: Enclave operations in HR-ABE 

4.4.3. State Update Phase. KGC manages the DU list. Newly joining DU’s keys are produced by ABE-2OD’s key generation algorithm. At the beginning of a time interval (say i-th time interval), KGC signs DU list on time interval i and generates a new state ${ \sf s t } _ { i } = ( \sigma , \mathrm { U L } _ { i } , i )$ . KGC updates the state module with $( \sigma , \mathrm { U L } _ { i } , i )$ , which makes user registration and revocation effect. 

4.4.4. Decryption Phase. The decryption phase includes three sub-phases. Both CSP and TEE need to validate whether the DU is legitimate before executing the respective transformation algorithm. 

‚ The 1st transformation by proxy module. The proxy retrieves st from the state module and validates whether the DU is legitimate. If yes, the proxy generates a PTC via ABE-2OD’s Transform1 and forwards it to TEE. 

‚ The 2nd transformation by TEE module. TEE runs prog2 and produces a TC via ABE-2OD’s Transform2. 

‚ The final decryption by DU. The non-revoked DU recovers the message from TC via ABE-2OD’s Dec algorithm. 

# 4.5. Discussions

In this section, we discuss how HR-ABE thwarts attacks outlined in Section 4.2 and fulfills the design goals. 

4.5.1. HR-ABE Achieves G1. Since HR-ABE does not contain any timestamp in ciphertexts or decryption keys, it doesn’t require periodically updating all previous ciphertexts or DUs’ decryption keys. Instead of relying solely on cryptographic design, HR-ABE shifts the management of DUs to in-enclave design for achieving efficient DU revocation (i.e., G1-1). 

As for G1-2, in HR-ABE, $\mathrm { T K } _ { I D }$ held by CSP is for validating the access control, and $\mathrm { D K } _ { I D }$ maintained by DU is for decrypting a simple El Gamal ciphertext. Thus, HR-ABE validates the access control on CSP side and largely eliminates ABE decryption overhead for resourceconstrained DUs. HR-ABE achieves G1-3 because the computation within TEE only includes three exponentiations. 

4.5.2. Collusion Attack Resistance (G2). In the system setup phase, the KGC instructs TEE to store a trusted timestamp $t _ { 0 }$ and the duration of a time interval T in Intel SGX’s RPS [10]. Since RPS is replay-protected storage provided by TEE, no adversary can tamper with $t _ { 0 }$ or T . TEE also retrieves the current time via its protected realtime clock, hence the correctness of the time interval index i can be guaranteed. On the other hand, the KGC utilizes $\Pi _ { S i g }$ to sign both the latest DU list and the current time interval i. The unforgeability property of $\Pi _ { S i g }$ ensures that the TEE always uses the latest state to verify whether a DU is revoked or not. Therefore, our HR-ABE scheme is resistant to rollback attacks. 

Given that no rollback attack would happen, HR-ABE achieves collusion attack resistance based on two facts: (1) TEE only performs the second stage transformation for nonrevoked DUs, and (2) the adversary, who corrupts the CSP and revoked DUs simultaneously, cannot obtain the revocation key RK. Therefore, HR-ABE is resistant to collusion attacks. Furthermore, in case CSP asks the TEE to perform a transformation using the ID of an unrevoked DU and then attempts to decrypt the transformed ciphertext using the DK of an authorized but revoked DU. This type of collusion attack is infeasible because of our PTC legitimacy checking mechanism. Formally, we have the following result. The proof is detailed in Appendix C.3. 

Theorem 3. The HR-ABE scheme in Figure 5 is sIND-ColA secure if Π1 is sIND-CDA, $\Pi _ { S i g }$ is EUF-CMA, and $\Pi _ { A E }$ is CCA secure. Specifically, there exist simulators B, B1 and F, such that A’s advantage in breaking HR-ABE’s sIND-ColA security is upper-bounded by Eq. (3). 

$$
\operatorname{Adv} _ {\Pi^ {G}, \mathcal {A}} ^ {s I N D - C o l A} \leqslant \operatorname{Adv} _ {\Pi_ {S i g}, \mathcal {F}} ^ {E U F - C M A} + \operatorname{Adv} _ {\Pi_ {A E}, \mathcal {B} _ {1}} ^ {C C A} + \operatorname{Adv} _ {\Pi_ {1}, \mathcal {B}} ^ {s I N D - C D A}, \tag {3}
$$

Sigforgeability and where $A d \backslash _ { \Pi _ { S i g } , \mathcal { F } } ^ { E U F - C M A }$ $A d V _ { \Pi _ { A E } , B _ { 1 } } ^ { C C A }$ is the advantage of F breaks is the advantage of $\boldsymbol { B } _ { 1 }$ $\Pi _ { S i g }$ breaking ’s un-

4.5.3. Corrupted TEE Attack Resistance (G3). Our HR-ABE presented in Figure 5 achieves corrupted TEE attack resistance through ABE-2OD’s sIND-CHA security, which ensures that an adversary, whose attribute set does not satisfy the access policy associated with a specific ciphertext, learns 

# HR-ABE Construction

System setup phase : Let Π1 = (Setup, Enc, KeyGen, Transform1, Transform2, Dec) be an ABE-2OD scheme and ΠSig = (KeyGen, Sign, Ver) be a signature scheme. This phase consists of one algorithm, denoted as pMPK, MSK, st0, ULq Ð SetupGp1λ, Ω, T q, that works as follows. 

‚ KGC initializes TEE and shares a symmetric key KTEE via remote attestation. Then it loads programs prog1 and prog2 by G.installpprogiq, i P t1, 2u; Then KGC invokes the prog1 by G.resumep“Synchronize”, T q; 

‚ KGC sets MSK “ pMSK1, sk, KTEEq and MPK “ pPK1, vkq, where 

$$
\left(\mathrm{PK} _ {1}, \mathrm{MSK} _ {1}\right) \leftarrow \Pi_ {1}. \text { Setup } (1 ^ {\lambda}, \Omega) \quad \text { and } \quad (v k, s k) \leftarrow \Pi_ {S i g}. \text { KeyGen } (1 ^ {\lambda}).
$$

‚ KGC runs st0 Ð Update pMSK, UL, 0q and outputs pMPK, MSK, st0, ULq. 

Encryption phase : During the encryption phase, DOs encrypt messages, denoted as C Ð Enc pMPK, M, pM, ρqq and upload the ciphertexts to CSP’s storage module. It produces the ciphertext by straightforwardly invoking 

$$
\mathrm{C} \leftarrow \Pi_ {1}. \mathsf {E n c} \left(\mathrm{PK} _ {1}, M, (\mathbb {M}, \rho)\right).
$$

State update phase : This phase includes three algorithms: Join (i.e., new DUs registration and their key generation), 

Rev (i.e., DU revocation), and Update (i.e., making registrations or revocations effectiveness). Specifically, the three algorithms work as follows. 

‚ pUL, pTKID, RKID, DKIDqq Ð Join pMSK, UL, ID, Aq: KGC generates keys for ID and updates UL through 

$$
\left(\mathrm{TK} _ {I D}, \mathrm{HK} _ {I D}, \mathrm{DK} _ {I D}\right) \leftarrow \Pi_ {1}. \text {KeyGen} \left(\mathrm{MSK} _ {1}, A\right), \mathrm{UL} = \mathrm{UL} \cup \left\{I D, A, \mathrm{TK} _ {I D}, \mathsf {E n c} \left(\mathrm{K} _ {\text {TEE}}, \mathrm{RK} _ {I D}\right) \right\}, \mathrm{RK} _ {I D} = \mathrm{HK} _ {I D}.
$$

‚ UL Ð Rev pUL, IDq: KGC deletes the record associated with ID from UL and outputs an updated DU list UL. 

‚ sti Ð Update pMSK, UL, iq: KGC generates a new state sti “ pσ, ULi, iq of i-th time interval, where 

$$
\sigma \leftarrow \Pi_ {S i g}. \operatorname{Sign} (s k, \langle \mathrm{UL} _ {i}, i \rangle).
$$

Decryption phase : The decryption phase includes three algorithms, as in the ABE-2OD. 

‚ PTC Ð Transform1 (TKID, sti, ID, C): The proxy parses $\begin{array} { c c l } { { \sf s t } _ { i } } & { = } & { \left( \sigma , { \sf U L } _ { i } , i \right) } \end{array}$ and calculates $b _ { 1 } $ ΠSig.Verpvk, xULi, iy, σq and b2 Ð pID P ULiq. If b1 “ 0 or b2 “ 0, it aborts; otherwise, it fetches TKID from ULi and outputs a PTC via 

$$
\mathrm{PTC} \leftarrow \Pi_ {1}. \text { Transform1 } (\mathrm{TK} _ {I D}, \mathrm{C}).
$$

‚ TEE produces a TC by calling the prog2 that was installed into TEE during the system setup phase. 

$$
\mathrm{TC} \leftarrow \mathcal {G}. \text { resume } (" \text { Transform2 }", \mathrm{K} _ {\text { TEE }}, \mathrm{st} _ {i}, I D, \text { PTC }).
$$

‚ M Ð Dec pDKID, TCq: The DU decrypts TC to M by running 

$$
M \leftarrow \Pi_ {1}. \mathsf {D e c} \left(\mathrm{DK} _ {I D}, \mathrm{TC}\right).
$$

Figure 5: HR-ABE construction from ABE-2OD. 

nothing of the underlying message, even if the adversary obtains both TK and RK. Formally, we have the following Theorem. 

Theorem 4. The HR-ABE scheme in Figure 5 is sIND-CTA secure if Π1 is sIND-CHA. Specifically, there exists a simulator B such that A’s advantage in breaking HR-ABE’s sIND-CTA security is upper-bound by Eq. (4). 

$$
\mathcal {A d v} _ {\Pi^ {\mathcal {G}}, \mathcal {A}} ^ {s I N D - C T A} \leqslant \mathcal {A d v} _ {\Pi_ {1}, \mathcal {B}} ^ {s I N D - C H A}. \tag {4}
$$

The proof is straightforward and we omit this proof due to the page limit. 

# 4.6. sMHT as The State

The HR-ABE construction in Section 4.4 loads the entire DU list into TEE for state validation because the KGC’s signature is generated for the whole up-to-date DU list. Suppose we use a 32-bit number to present an identity ID and each attribute. Let N be the number of DUs, then the size of the DU list is 

$$
(3 2 + 3 2 \cdot | A | + (| A | + 2) \cdot | \mathbb {G} | + | \mathbb {Z} _ {p} |) \cdot N,
$$

where |A| is the number of attributes in set A, |G| and $\lvert \mathbb { Z } _ { p } \rvert$ are the length of each item in G and $\mathbb { Z } _ { p } ,$ respectively. Obviously, with the growth of the DU number in the system, the cost of loading the entire DU list to TEE will become unaffordable. We observe that the state module in HR-ABE is “plug-and-play”, and one can replace the implementation of the state module with any authenticated data structure (ADS [18]) for verifying $I D \in \operatorname { U L } _ { i } .$ In other words, the primitives (such as Merkle hash tree [26], Verkle tree [21]) for membership proof can be plugged into HR-ABE. For example, MHT is a binary hash tree that allows provers to generate a short membership proof. 

sMHT, also called signed tree head (SHT), is a popular technology in Google’s certificate transparency [22]. sMHT has the following complexity: let N be the size of UL, then the storage size of sMHT is OpN q, the proof size is ${ \cal O } ( \log N )$ . Besides, the time complexities of Build, Gen-Proof, and VerProof are OpN q, Oplog N q, and ${ \cal O } ( \log N )$ , respectively. By integrating sMHT into our HR-ABE, the data loaded into TEE for membership proof include only one element in UL and the corresponding proof Γ, which has a logarithmic size. Assuming ${ \bar { N } } = 1 { \bar { 0 } } ^ { 6 }$ , the input size of TEE for one decryption request is about 12Kb. Even for SGX with about 90MB usable memory, it can handle tens of thousands of requests. The detailed approach for integrating sMHT into HR-ABE is deferred to Appendix D. 

# 5. Performance Evaluation

# 5.1. Experimental Configuration

Baseline. To report the performance of HR-ABE, we compare HR-ABE with the baseline system in which TEE maintains the TKs and performs the entire OABE’s transformation algorithm (i.e., canceling the access control layer), and DU performs the final decryption. 

We implement HR-ABE and the baseline in C++ and conduct experiments on a server with 64-bit Ubuntu 20.04 LTS operating system, Intel Core i7-8700 CPU with 6 physical cores and two threads per core, totaling 12 threads, and 32GB of total memory. Type A elliptic curve (rbits: 512, qbits: 1024) in the symmetric setting (PBC library $^ 2 )$ is used in our implementation to evaluate the pairing operations. We use the Intel SGX in hardware mode 3 to implement TEE. All experiments are measured 20 times, and we take their average as the experimental result. In our experiments, we utilize multiple threads (denoted $N _ { \mathrm { t h r e a d } } .$ i.e., 1, 3, 6) to simulate non-TEE resources and one thread to simulate TEE (i.e., by setting TSCNum = 1 in the file “Envclave.configure.xml”). 

Access policy setup. Both the transformation and encryption algorithm in the baseline and HR-ABE depend on the complexity of the access policy. In our experiments, we use access policies in the form 

$$
A _ {1} \text { AND } A _ {2} \text { AND } \dots \text { AND } A _ {\ell}
$$

, where ℓ denotes the complexity of the access policy. 

2. https://crypto.stanford.edu/pbc/ 

3. https://github.com/intel/linux-sgx.git 


TABLE 2: Time cost (ms) v.s. the policy size


<table><tr><td rowspan="2">Policy size</td><td colspan="2">Baseline</td><td colspan="3">HR-ABE</td></tr><tr><td>Transform in TEE</td><td>Decryption by DU</td><td>Transform1 by CSP</td><td>Transform2 in TEE</td><td>Decryption by DU</td></tr><tr><td>10</td><td>166.17</td><td>7.62</td><td>225.23</td><td>3.22</td><td>7.61</td></tr><tr><td>20</td><td>324.36</td><td>7.61</td><td>430.15</td><td>3.23</td><td>7.61</td></tr><tr><td>30</td><td>482.97</td><td>7.62</td><td>637.71</td><td>3.22</td><td>7.62</td></tr></table>

Remark. We note that the baseline does not consider the transformation key security problem due to arbitrary transformation queries to TEE. 

Workload and performance metrics. We call a ciphertext decryption request a task and use $N _ { \mathrm { t a s k } }$ to denote the number of tasks. For both HR-ABE and the baseline, we measure the average latency. Note there are $N _ { \mathrm { t h r e a d } }$ threads to execute the non-TEE part and one thread to execute the TEE part. When $N _ { \mathrm { t a s k } } > N _ { \mathrm { t h r e a d } }$ , some of the tasks enter a waiting state and wait for the resource to become available. The duration of wait time (denoted $T _ { \mathrm { w a i t } } )$ directly affects system responsiveness. We define each task’s latency as $T _ { \mathrm { w a i t } } + T _ { \mathrm { e x e c u t e } } ,$ where $T _ { \mathrm { e x e c u t e } }$ is the task’s execution time. Let $T _ { i }$ denote the i-th task’s latency, then the workload’s average latency isř defined as $( \sum _ { i = 1 } ^ { N _ { \mathrm { t a s k } } } T _ { i } ) / { N _ { \mathrm { t a s k } } }$ . 

# 5.2. Performance Comparison with Baseline

We first benchmark the time cost of the transformation and decryption algorithms. Table 2 presents the performance when the policy size varies from 10 to 30. In the baseline, the transformation is run in TEE, and the transformation cost grows from 166 (ms) to 483 (ms). In HR-ABE, only the transform2 is run in TEE; the time cost for non-TEE (i.e., CSP) part grows from 225 to 638 (ms), and the time cost for TEE part is only about 3.2 (ms). Therefore our HR-ABE achieves a lightweight transformation in TEE. HR-ABE achieves lightweight decryption for end users, with a decryption cost of about 7.6 (ms). 

Note that the results shown in Table 2 only consider one thread and one task. In the following experiments, we will showcase how the performance of HR-ABE is impacted by the complexity of the policy (ℓ), as well as the number of tasks $( N _ { \mathrm { t a s k } } )$ and the number of threads $( N _ { \mathrm { t h r e a d } } )$ involved. 

(1) The effect of $N _ { \mathrm { t a s k } }$ . Figure 6 presents the performance when $N _ { \mathrm { t a s k } } = \{ 5 0 , 1 0 0 , 1 5 0 , 2 0 0 , 2 5 0 , 3 0 0 \}$ . In this experiment, we set $\ell \ = \ 1 0$ . The average latency is linear to the task numbers in both the baseline and HR-ABE. When $N _ { \mathrm { t h r e a d } } ~ = ~ 1$ , HR-ABE is slightly slower than the baseline, since our HR-ABE needs to calculate $C _ { P 1 }$ and $C _ { P 2 }$ , which cancels out the access policy layer two times. When $N _ { \mathrm { t a s k } } = 3 0 0$ , the average latency in HR-ABE is about 1.99- 3.76 times better than the baseline. 

(2) The effect of $N _ { \mathrm { t h r e a d } } .$ . Figure 7 presents the performance when $N _ { \mathrm { t h r e a d } } = \{ 1 , 3 , 6 \}$ . In this experiment, we set $\ell = \{ 1 0 , 2 0 , 3 0 \}$ and $N _ { \mathrm { t a s k } } = 2 0 0$ . On the one hand, when $N _ { \mathrm { t h r e a d } } = \{ 3 , 6 \}$ , HR-ABE is 3.71 – 4.14 times better. As a result, it shows that the greater the difference in computing power between TEE and non-TEE parts, the better the performance of HR-ABE. On the other hand, as the size of policy ℓ increases from 10 to 30, the performance gap between them becomes significantly wider. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/f1f391daf284482766334c5fb90b5b4a522887ce1c03e4d51a0463c793392268.jpg)



(a) Nthread “ 1


![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/574b21599bccfdc715970df2c7ffa5ec8168b53eb55f9937d6811f79a0e87096.jpg)



(b) Nthread “ 3


![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/3e2a59cf23ffe1fbb02163ebb74f1f6fc0d411d409b75d913ce02abece345413.jpg)



(c) Nthread “ 6



Figure 6: Comparisons between baseline and HR-ABE when number of tasks varies.


![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/2e5a41070e0edd7da6287db36a3ef3bb48b655dca17908bca561f4866bfd7e12.jpg)



(a) Policy size: 10


![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/ad92fdedcae46c4cd135c745a6dc2c3bd49d02c63df9e33ebaa3f4f879724496.jpg)



(b) Policy size: 20


![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/8d16b1dcdce48057c1b15431d3668a6b08a6ab3fd4c9d97d67b5cfca47bebe03.jpg)



(c) Policy size: 30



Figure 7: Comparisons between baseline and HR-ABE for different policy sizes.



TABLE 3: Revocation cost (ms) v.s. the numbers of DUs


<table><tr><td colspan="2">Scheme</td><td><eq>2^{10}</eq></td><td><eq>2^{12}</eq></td><td><eq>2^{14}</eq></td><td><eq>2^{16}</eq></td><td><eq>2^{18}</eq></td></tr><tr><td rowspan="2">SR-ABE</td><td>KGC</td><td>1217.10</td><td>1469.87</td><td>1822.06</td><td>1952.48</td><td>2191.37</td></tr><tr><td>CSP</td><td>1576.09</td><td>1898.30</td><td>2354.69</td><td>2530.42</td><td>2840.29</td></tr><tr><td rowspan="2">HR-ABE</td><td>KGC</td><td>0.67</td><td>0.70</td><td>0.73</td><td>0.75</td><td>0.76</td></tr><tr><td>CSP</td><td>0.15</td><td>0.16</td><td>0.19</td><td>0.21</td><td>0.22</td></tr></table>

In our experiment, the performance bottleneck comes from the CSP (225ms for policy size=10) instead of the TEE (3.2ms), since CSP needs to perform heavy computations, and we only used a PC to simulate the CSP. In a real cloud setting, the computation power of CSP is softwareonly and can be scaled up with increasing resources. 

# 5.3. Revocation Comparison with Prior Work

SR-ABE [12] is the state-of-the-art server-aided revocable ABE. As shown in TABLE 3, HR-ABE is much more efficient in user revocation than SR-ABE. Note that user revocation in SR-ABE requires both KGC and CSP to compute a large number of exponential operations, while user revocation in HR-ABE only requires KGC and CSP to perform some hash computations to update the sMHT. As the number of DUs varies from $2 ^ { 1 0 }$ to $2 ^ { 1 8 }$ , the costs for KGC and CSP in HR-ABE are capped at 0.756 (ms) and 0.22 (ms), respectively. 

# 6. Conclusion

While existing user revocation mechanisms in ABE present a challenge due to the unscalable key update and ciphertext delegation, this paper proposed hardware-based revocable ABE (HR-ABE) that eliminates periodic key updates and ciphertext delegation, and supports outsourced decryption so that both TEE and data users only perform lightweight computation. Another attractive feature of HR-ABE is that the TEE only enforces user revocation but cannot access the user data. We formalized the security models for HR-ABE and provided formal security proofs for the proposed scheme. Experimental benchmarks were also provided to demonstrate the performance of the proposed scheme under different settings. 

# Acknowledgements

This research was supported by the Singapore National Research Foundation under NCR Award Number NRF2018NCR-NSOE004-0001. It was also supported by the National Key R&D Program of China under Grant 2022YFB3103500, the Lee Kong Chian Chair Professor Fund, the AXA Research Fund, and the Lee Kong Chian Fellowship Fund. 

# References



[1] Shashank Agrawal and Melissa Chase. FAME: fast attribute-based message encryption. In CCS, 2017. 





[2] AMD. SEV-SNP: Strenthing vm isolation with integrity protection and more, 2020. 





[3] Nuttapong Attrapadung and Hideki Imai. Attribute-based encryption supporting direct/indirect revocation modes. In Conference on Cryptography and Coding, 2009. 





[4] Amos Beimel. Secure schemes for secret sharing and key distribution. Thesis of Technion-Israel Institute of technology, 1996. 





[5] Mihir Bellare and Adriana Palacio. The knowledge-of-exponent assumptions and 3-round zero-knowledge protocols. In CRYPTO, 2004. 





[6] Matt Blaze, Gerrit Bleumer, and Martin Strauss. Divertible protocols and atomic proxy cryptography. In EUROCRYPT, 1998. 





[7] Alexandra Boldyreva, Vipul Goyal, and Virendra Kumar. Identitybased encryption with efficient revocation. In CCS, 2008. 





[8] Ran Canetti, Hugo Krawczyk, and Jesper B Nielsen. Relaxing chosenciphertext security. In CRYPTO, 2003. 





[9] Ling Cheung and Calvin Newport. Provably secure ciphertext policy abe. In CCS, 2007. 





[10] Intel Corporation. Trusted time and monotonic counters with intel® software guard extensions platform services, 2017. 





[11] Victor Costan and Srinivas Devadas. Intel SGX explained. Manuscript, 2016. 





[12] Hui Cui, Robert H. Deng, Yingjiu Li, and Baodong Qin. Server-aided revocable attribute-based encryption. In ESORICS, 2016. 





[13] Shufan Fei, Zheng Yan, Wenxiu Ding, and Haomeng Xie. Security vulnerabilities of SGX and countermeasures: A survey. CSUR, 2021. 





[14] Vipul Goyal, Omkant Pandey, Amit Sahai, and Brent Waters. Attribute-based encryption for fine-grained access control of encrypted data. In CCS, 2006. 





[15] Matthew Green, Susan Hohenberger, and Brent Waters. Outsourcing the decryption of abe ciphertexts. In USENIX Security, 2011. 





[16] David Kaplan, Jeremy Powell, and Tom Woller. AMD memory encryption. White paper, 2016. 





[17] Jonathan Katz and Yehuda Lindell. Introduction to modern cryptography. 2020. 





[18] Igjae Kim, J Hyun Kim, Minu Chung, Hyungon Moon, and Sam H Noh. A log-structured merge tree-aware message authentication scheme for persistent key-value stores. In USENIX FAST, 2022. 





[19] Nishant Kumar, Mayank Rathee, Nishanth Chandran, Divya Gupta, Aseem Rastogi, and Rahul Sharma. Cryptflow: Secure tensorflow inference. In S&P, 2020. 





[20] Kaoru Kurosawa and Yvo Desmedt. A new paradigm of hybrid encryption scheme. In CRYPTO, 2004. 





[21] John Kuszmaul. Verkle trees. Verkle Trees, 1, 2019. 





[22] Ben Laurie, Adam Langley, and Emilia Kasper. Certificate transparency. Technical report, 2013. 





[23] Jin Li, Xiaofeng Chen, Jingwei Li, Chunfu Jia, Jianfeng Ma, and Wenjing Lou. Fine-grained access control system based on outsourced attribute-based encryption. In ESORICS, 2013. 





[24] Joseph K Liu, Tsz Hon Yuen, Peng Zhang, and Kaitai Liang. Timebased direct revocable ciphertext-policy attribute-based encryption with short revocation list. In ACNS, 2018. 





[25] Zhen Liu, Zhenfu Cao, and Duncan S Wong. Efficient generation of linear secret sharing scheme matrices from threshold access trees. Cryptology ePrint Archive, 2010. 





[26] Ralph Charles Merkle. Secrecy, authentication, and public key systems. Stanford University, 1979. 





[27] Kit Murdock, David Oswald, Flavio D Garcia, Jo Van Bulck, Daniel Gruss, and Frank Piessens. Plundervolt: Software-based fault injection attacks against intel SGX. In S&P, 2020. 





[28] Rafael Pass, Elaine Shi, and Florian Tramer. Formal abstractions for attested execution secure processors. In EUROCRYPT, 2017. 





[29] Yannis Rouselakis and Brent Waters. Practical constructions and new proof methods for large universe attribute-based encryption. In CCS, 2013. 





[30] Amit Sahai, Hakan Seyalioglu, and Brent Waters. Dynamic credentials and ciphertext delegation for attribute-based encryption. In CRYPTO, 2012. 





[31] Victor Shoup. Sequences of games: a tool for taming complexity in security proofs. cryptology eprint archive, 2004. 





[32] Stephan van Schaik, Marina Minkin, Andrew Kwong, Daniel Genkin, and Yuval Yarom. Cacheout: Leaking data on intel cpus via cache evictions. In S&P, 2021. 





[33] Pengfei Wu, Jianting Ning, Jiamin Shen, Hongbing Wang, and Ee-Chien Chang. Hybrid trust multi-party computation with trusted execution environment. In NDSS, 2022. 





[34] Shucheng Yu, Cong Wang, Kui Ren, and Wenjing Lou. Achieving secure, scalable, and fine-grained data access control in cloud computing. In INFOCOM, 2010. 





[35] Yinghui Zhang, Robert H. Deng, Shengmin Xu, Jianfei Sun, Qi Li, and Dong Zheng. Attribute-based encryption for cloud computing access control: A survey. CSUR, 2020. 



# A. Linear Secret Sharing Scheme (LSSS)

Definition 4. (LSSS [4].) A secret sharing scheme over a set of parties Ω is called linear if there exists an $\ell \times n$ matrix M and a label function $\rho : [ \ell ] \mapsto \Omega ^ { \ 4 }$ such that for any random vector $\pmb { v } = ( s , y _ { 2 } , \cdots , y _ { n } ) \in \mathbb { Z } _ { p } ^ { n }$ , where s represents the secret, we have that Mv shares the secret s to parties, and pMvqi belongs to the party $\rho ( i )$ . Usually, the secret scheme is denoted as a pair $( \mathbb { M } , \rho )$ . 

Let pM, ρq be a LSSS scheme, then for any authorized set $A \subset \Omega , ( 1 )$ there exists a set of valid shares $\lambda = \{ \lambda _ { i } \in$ $\mathbb { Z } _ { p } \} _ { i \in I } ,$ , where $I = \{ i : \rho ( i ) \in A \}$ ; and (2) there exists an efficient algorithm [25] to calculate a set of constants $\mathbf { \nabla } _ { \mathbf { w } } =$ $\{ w _ { i } \in \mathbb { Z } _ { p } \} _ { i \in I }$ to recover the secret from the valid shares by $\textstyle \sum _ { i \in I } w _ { i } { \bar { \lambda } } _ { i } = s$ . Here we only assume the existence of such constants. Refer to [25] for the detailed algorithm, which can be optimized in real implementations. 

# B. ABE-2OD Security Models and Proofs

Assumption 1. (KEA [5]). For any adversary A that takes $g ^ { 1 / x } , g ^ { { \bar { 1 / y } } }$ and returns $( u , v )$ with $\begin{array} { r l r } { v ^ { y } } & { { } = } & { u ^ { x } } \end{array}$ , then there exists an “extractor” E, which given same inputs as A and returns t such that $( g ^ { 1 / x } ) ^ { t } = u , \mathsf { \bar { ( } } g ^ { 1 / y } ) ^ { t } = v$ . Without loss of generality, we let 

$$
\mathcal {A} d v _ {\mathcal {A}, \mathcal {E}} ^ {\text { KEA }} (1 ^ {\lambda}) = \operatorname * {P r} [ \mathcal {E} (g ^ {1 / x}, g ^ {1 / y}, (g ^ {1 / x}) ^ {t}, (g ^ {1 / y}) ^ {t}) \neq t ].
$$

Specifically, KEA holds if for every adversary A there exists an extractor E and a negligible error function ν such that 

$$
\operatorname{Adv} _ {\mathcal {A}, \mathcal {E}} ^ {\text { KEA }} (1 ^ {\lambda}) \leqslant \nu (\lambda).
$$

4. For simplicity of description, we denote rℓs :“ t1, 2, ¨ ¨ ¨ , ℓu. 

# B.1. Security Models

We first describe the selective indistinguishability security experiment $\mathbf { E X P } _ { \Pi , \mathcal { A } } ^ { \mathrm { s I N D - A T K } } ( 1 ^ { \lambda } )$ between a challenger and a PPT adversary A in Figure 8. We define two security 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/207daf191bd8ccc7af1eb081dc4fa0b2796bdc33921203530db2b1b0789cbacd.jpg)



Figure 8: Experiment for ABE-2OD


models (i.e. ATK P {CDA, CHA}), which are different in the oracles allowed by A. 

$$
\mathcal {O} = \left\{ \begin{array}{l l} \{\mathcal {O} _ {\text {KeyGen}}, \mathcal {O} _ {\text {CorruptDK}}, \mathcal {O} _ {\text {Transform2}} \} & \text {ATK = CDA;} \\ \{\mathcal {O} _ {\text {KeyGen}}, \mathcal {O} _ {\text {CorruptDK}}, \mathcal {O} _ {\text {CorruptHK}}, \mathcal {O} _ {\text {Dec}} \} & \text {ATK = CHA;} \end{array} \right.
$$

sIND-CDA. To capture the adversasIND-CDA model follows the experiment $\mathbf { \check { E } X P } _ { \Pi , \mathcal { A } } ^ { \mathrm { s I N D - C D A } } ( 1 ^ { \lambda } )$ Specifically, these oracles are described as follows. 

‚ $\mathcal { O } _ { \mathsf { K e y G e n ( M S K , \cdot ) } }$ is a key generation oracle that allows A to query an attribute set $A _ { k } \ \subset \ \Omega .$ . For each query, it runs KeyGen pMSK, Akq to obtain the key triple (TKk, $\mathrm { H K } _ { k } , \mathrm { D K } _ { k } )$ and responds A with $\mathrm { T K } _ { k }$ . Besides, it records $T B [ k ] : = \left( A _ { k } , \mathrm { T K } _ { k } ^ { \bar { \phantom { } } } , \mathrm { H K } _ { k } , \mathrm { D K } _ { k } \right)$ and updates $k \gets k + 1$ . 

‚ OCorruptDKp¨q is a corruption oracle that allows A to query an index i. If T Bris is not defined, it outputs K; otherwise fetches $\left( { A _ { i } , \mathrm { T K } _ { i } , \mathbf { \bar { H } K } _ { i } , \mathbf { D } \mathbf { K } _ { i } } \right)$ and forwards $\mathrm { D K } _ { i } { \mathrm { ~ t o ~ } } A$ . 

‚ $\mathcal { O } _ { \mathsf { T r a n s f o r m } 2 ( \cdot , \cdot ) }$ is the second stage transformation oracle that allows A to query an index i and a partially transformed ciphertext PTC. If $T B [ i ]$ is not defined, it outputs K; otherwise, retrieves $A _ { i }$ and HKi. If the query is in the second query phase and $A \ \vdash \ ( \mathbb { M } ^ { * } , \rho ^ { * } )$ , it forwards K to A; otherwise, sends the transformed result of Transform2 pHKi, PTCq to A. 

Definition 5. (sIND-CDA for ABE-2OD). An ABE-2OD scheme is sIND-CDA if for any PPT adversary A, the following advantage is negligible. 

$$
\mathcal {A} d v _ {\Pi , \mathcal {A}} ^ {s I N D - C D A} (1 ^ {\lambda}) = \left| \operatorname * {P r} \left[ \boldsymbol {E X P} _ {\Pi , \mathcal {A}} ^ {s I N D - C D A} (1 ^ {\lambda}) = 1 \right] - \frac {1}{2} \right|.
$$

sIND-CHA. To capture the adversary’s ability, the sIND-CHA model follows the experiment $\mathbf { \check { E } X P } _ { \Pi , \mathcal { A } } ^ { \mathrm { s I N D - C H A } } ( 1 ^ { \lambda } )$ and allows A to query the set of oracle defined as above. Specifically, these oracles are described as follows. 

‚ $\mathcal { O } _ { \mathsf { K e y G e n ( M S K , \cdot ) } }$ is a key generation oracle that is the same as in sIND-CDA. 

‚ $\mathcal { O } _ { \mathsf { C o r r u p t H K } ( \cdot ) }$ is a corruption oracle that allows A to query an index i. If T Bris is not defined, it outputs K; otherwise fetches $\left( { A _ { i } , \mathrm { T K } _ { i } , \mathbf { \bar { H } K } _ { i } , \mathbf { D } \mathbf { K } _ { i } } \right)$ and forwards $\mathrm { H K } _ { i }$ to A. 

$\mathcal { O } _ { \mathsf { C o r r u p t D K } ( \cdot ) }$ is a corruption oracle that allows A to query an index $i . \mathrm { ~ I f ~ } T B [ i ]$ is not defined or $A \vdash ( \mathbb { M } ^ { * } , \rho ^ { * } )$ , it outputs K; otherwise it fetches $\left( { { A _ { i } } , \mathrm { { T K } } _ { i } , \mathrm { { H K } } _ { i } , \mathrm { { D K } } _ { i } } \right)$ from $T \dot { B ^ { \left[ i \right] } }$ and forwards DKi to A. 

‚ $\mathcal { O } _ { \sf D e c ( \cdot , \cdot ) }$ is a decryption oracle that allows A to query an index i and a transformed ciphertext TC. If $T B [ i ]$ is not defined, it outputs K; otherwise, retrieves $A _ { i }$ and DKi and calculates Out Ð Dec pDKi, TCq. If the query is in the second query phase, it forwards A a special symbol test if Out P $\left\{ M _ { 0 } , M _ { 1 } \right\}$ ; otherwise, it sends Out to A. 

Definition 6. (sIND-CHA for ABE-2OD). An ABE-2OD scheme is sIND-CHA if for any PPT adversary A, the following advantage is negligible. 

$$
\mathcal {A} d v _ {\Pi , \mathcal {A}} ^ {s I N D - C H A} (1 ^ {\lambda}) = \left| \operatorname * {P r} \left[ \boldsymbol {E X P} _ {\Pi , \mathcal {A}} ^ {s I N D - C H A} (1 ^ {\lambda}) = 1 \right] - \frac {1}{2} \right|.
$$

# B.2. Proof of THEOREM 1

Proof. Suppose there exists a PPT adversary A who has a non-negligible advantage in the game of sIND-CDA, we build a simulator B that calls A as a subroutine to break the Green’s OABE scheme (i.e., ΠOABE). The simulation consists of six phases and the details are as follows. 

Init. The simulator B runs a copy of A. A determines an LSSS-style policy $( \mathbb { M } ^ { * } , \rho ^ { * } )$ , which is then submitted by B for challenging. 

Setup. Receiving a public parameter PK from $\boldsymbol { \Pi } _ { \mathrm { O A B E } } \mathbf { \ ' } _ { \mathbf { S } }$ challenger, B forwards PK to the adversary, where 

$$
\mathrm{PK} = (g, e (g, g) ^ {\alpha}, g ^ {a}, H, H _ {1}, H _ {2}).
$$

Note that MSK is unknown to B. 

Query Phase 1. B initializes $T B : = \mathcal { O } , k : = 0 ,$ , and an H-list. Then B answers the queries from A as follows. 

$\mathcal { O } _ { \mathsf { K e y G e n ( M S K , \cdot ) } } \colon$ Receiving an attribute set A as input, B forwards A to ΠOABE’s key generation oracle and then obtains the transformation key $\mathrm { \bar { \tau } } _ { \mathrm { \bar { T K } } }$ in $\Pi _ { \mathrm { O A B E } }$ , i.e., there exist $( K ^ { \prime } , L ^ { \prime } , \{ K _ { y } ^ { \prime } \} _ { y \in A } )$ such that 

$$
\overline {{\mathrm{TK}}} = \left(\bar {K} = \left(K ^ {\prime}\right) ^ {\frac {1}{\beta}}, \bar {L} = \left(L ^ {\prime}\right) ^ {\frac {1}{\beta}}, \{\bar {K} _ {y} = \left(K _ {y} ^ {\prime}\right) ^ {\frac {1}{\beta}} \} _ {x \in A}\right)
$$

where $\beta$ is also unknown to B. Then B chooses random numbers $t _ { 1 } ^ { \prime } , t _ { 2 } ^ { \prime } , \gamma _ { 1 } , \gamma _ { 2 } \in \mathbb { Z } _ { p }$ , and simulates as follows. 

‚ If $A \mapsto ( \mathbb { M } ^ { * } , \rho ^ { * } )$ , B first queries $\Pi _ { \mathrm { O A B E } } \mathbf { \ ' } _ { \mathrm { s } }$ key generation OABoracle to obtain β. Then B extracts $( K ^ { \prime } , \bar { L ^ { \prime } } , \bar { \{ }  K _ { y } ^ { \prime } \} _ { y \in A } )$ from TK. Then Ď B calculates $\mathrm { T K } = \left( \mathrm { T K } _ { 1 } , \mathrm { T K } _ { 2 } \right)$ , where each TKi $( i \in \{ 1 , 2 \} )$ is defined 

$$
\begin{array}{l} K = \left(K ^ {\prime} \cdot (g ^ {a}) ^ {t _ {i} ^ {\prime}}\right) ^ {\frac {1}{\gamma_ {i} \beta}}, L = \left(L ^ {\prime} \cdot g ^ {t _ {i} ^ {\prime}}\right) ^ {\frac {1}{\gamma_ {i} \beta}}, \\ \{K _ {y} = \left(K _ {y} ^ {\prime} H _ {1} (y) ^ {t _ {i} ^ {\prime}}\right) ^ {\frac {1}{\gamma_ {i} \beta}} \} _ {y \in A}. \\ \end{array}
$$

Let t¯ be the randomness hidden in $\scriptstyle { \overline { { \mathrm { T K } } } } .$ , the randomness in TKi $( i \in \{ 1 , 2 \} )$ is $t _ { i } = \bar { t } + t _ { i } ^ { \prime }$ . Therefore it perfectly simulates the transformation key. Besides $\boldsymbol { B }$ sets $\mathrm { H K } =$ $( \gamma _ { 1 } , \gamma _ { 2 } )$ and $\mathrm { D K } = \beta$ . 

‚ Otherwise, $A \vdash ( \mathbb { M } ^ { * } , \rho ^ { * } )$ , B cannot query $\boldsymbol { \Pi } _ { \mathrm { O A B E } } \mathbf { \ ' } _ { \mathbf { S } }$ key generation oracle to obtain $\beta .$ . Instead, B chooses a random $\beta ^ { * }$ as the fake DK. B calculates $\mathrm { T K } = \left( \mathrm { T K _ { 1 } } , \mathrm { T K _ { 2 } } \right)$ , where each TK $( i \in \{ 1 , 2 \} )$ ) is defined 

$$
\begin{array}{l} K = \left(\bar {K} \cdot (g ^ {a}) ^ {t _ {i} ^ {\prime}}\right) ^ {\frac {1}{\gamma_ {i} \beta^ {*}}}, L = \left(\bar {L} \cdot g ^ {t _ {i} ^ {\prime}}\right) ^ {\frac {1}{\gamma_ {i} \beta^ {*}}}, \\ \left\{K _ {y} = \left(\bar {K} _ {y} ^ {\prime} H _ {1} (y) ^ {t _ {i} ^ {\prime}}\right) ^ {\frac {1}{\gamma_ {i} \beta^ {*}}} \right\} _ {y \in A}. \\ \end{array}
$$

Note that he randomness in $\Gamma { \bf K } _ { i } ~ ( i \in \{ 1 , 2 \} )$ is $t _ { i } = \bar { t } +$ $\beta \cdot t _ { i } ^ { \prime } .$ . Besides B sets $\mathrm { H K } = \left( \gamma _ { 1 } , \gamma _ { 2 } \right)$ and $\mathrm { D K } = \beta ^ { * }$ . The pair (TK, HK, DK) is not well-formed, but the (TK, DK) is properly distributed from A’s view. 

Finally, B sets T Brks :“ tA, TK, HK, DKu, $k \gets k + 1$ , and forwards TK to A. 

$\mathcal { O } _ { \mathsf { C o r r u p t D K } ( \cdot ) } .$ Receiving an index i from A, it outputs error symbol K if T Bris is not defined; otherwise it fetches DK from T Bris and forwards DK to A. 

$\mathcal { G } _ { \sf T r a n s t o r m 2 ( \cdot , \cdot ) }$ : Receiving an index i and a partially transformed ciphertext PTC, B answers A’s query as follows. 

‚ ${ \mathrm { I f ~ } } A \ { \mathrm { ~ ‰ ~ } } ( \mathbb { M } ^ { * } , \rho ^ { * } )$ , B fetches corresponding (TK, HK, DK) from TB. Since (TK, HK, DK) is a well-formed key tuple, B runs ABE-2DO’s Transform2 and sends the transformed result to A. 

‚ Otherwise, $A \ \vdash \ \left( \mathbb { M } ^ { * } , \rho ^ { * } \right)$ , B does not maintain the well-formed key tuple in this case. B also fetches corresponding (TK, H $\zeta = \left( \gamma _ { 1 } , \gamma _ { 2 } \right)$ , $\mathrm { D K } = \beta ^ { * } )$ from TB. Let $\mathrm { P T C } ~ = ~ \left( C , C ^ { \prime } , C _ { P 1 } , C _ { P 2 } \right)$ . In sIND-CDA, the relation $C _ { P 1 } ^ { \gamma _ { 1 } } = C _ { P 2 } ^ { \gamma _ { 2 } }$ always holds. Without loss of generality, let 

$$
C _ {P 1} = \left(e (g, g) ^ {\frac {\alpha s}{\beta \gamma_ {1}}}\right) ^ {t}, \quad C _ {P 2} = \left(e (g, g) ^ {\frac {\alpha s}{\beta \gamma_ {2}}}\right) ^ {t}.
$$

B also generates a random cipher $\hat { \mathrm { C } }$ via setting the randomness s “ 1 during encryption and uses the corresponding TK to generate a $\widehat { \mathrm { P T C } } = ( \widehat { C } , \widehat { C ^ { \prime } } , \widehat { C _ { P 1 } } , \widehat { C _ { P 2 } } )$ such that 

$$
\widehat {C _ {P 1}} = e (g, g) ^ {\frac {\alpha}{\beta \gamma_ {1}}}, \quad \widehat {C _ {P 2}} = e (g, g) ^ {\frac {\alpha}{\beta \gamma_ {2}}}.
$$

From KEA assumption, given $\begin{array} { r l } { \widehat { \mathrm { P T C } } } & { { } = } \end{array}$ $( C _ { P 1 } , C _ { P 2 } , \widehat { C _ { P 1 } } , \widehat { C _ { P 2 } } )$ , there exists an extractor that $\mathbf { \vec { e } X \tilde { \mathbf { \theta } } }$ tract s ¨ t from the tuple. B calculates $\overline { { C ^ { \prime \prime } } } = ( e ( g , g ) ^ { \alpha } ) ^ { \frac { s \cdot t } { \beta ^ { \ast } } }$ . Finally, B returns $( \bar { T } = C , T ^ { \prime } = C ^ { \prime } , T ^ { \prime \prime } = \bar { C } ^ { \prime \prime } )$ . 

Challenge. Receiving a message pair $( M _ { 0 } , M _ { 1 } )$ from A, B forwards $M _ { 0 }$ and $M _ { 1 }$ to $\Pi _ { \mathrm { O A B E } } \mathbf { \ ' } _ { \mathrm { s } }$ challenger, which responds by a ciphertext $C ^ { * }$ . Finally it passes $C ^ { * }$ to A. Note that the bit b of $\boldsymbol { \Pi } _ { \mathrm { O A B E } } \mathbf { \ ' } _ { \mathbf { S } }$ challenger is unknown to B. 

Query Phase 2. B continues to answer queries from A as in Query Phase 1, except that: in the $\mathcal { G } _ { \sf T r a n s t o r m 2 ( \cdot , \cdot ) }$ query, if $A \vdash ( \mathbb { M } ^ { * } , \rho ^ { * } )$ , it forwards K to ${ \mathcal { A } } .$ . 

Guess. Receiving a bit b1 from A, B eventually outputs the same bit $b ^ { \prime }$ as its guess. 

This ends the simulation. In case $A \ \vdash \ ( \mathbb { M } ^ { * } , \rho ^ { * } ) .$ , A always generates a proper TC for A. Obliviously, it perfectly simulates the game. We have 

$$
\mathsf {A d v} _ {\Pi , \mathcal {A}} ^ {\mathrm{sIND-CDA}} \leqslant \mathsf {A d v} _ {\Pi_ {\mathrm{OABE}}, \mathcal {B}} ^ {\mathrm{sIND-CPA}} + q _ {T} \cdot \mathsf {A d v} _ {\mathcal {A}, \mathcal {E}} ^ {\mathrm{KEA}},
$$

where $\mathsf { A d v } _ { \Pi _ { \mathrm { O A B E } } , B } ^ { \mathrm { s I N D - C P A } }$ is advantage of B wins $\boldsymbol { \Pi } _ { \mathrm { O A B E } } \mathbf { \ ' } _ { \mathbf { S } }$ CPA security game and $q _ { T }$ is the number of queries to the $\mathcal { G } _ { \sf T r a n s t o r m 2 ( \cdot , \cdot ) }$ oracle. Therefore, the advantage of breaking the sIND-CDA is negligible, which completes the proof. 

# B.3. Proof Sketch of THEOREM 2

Proof. ABE-2OD splits OABE’s secret key into two parts: γ-part $( \gamma _ { 1 } , \gamma _ { 2 } )$ and β-part. In case of corrupted HK attacks, we can view the $\beta$ as the secret key in OABE, and the combination of TK and γ-part as the transformation key in OABE. Therefore, ABE-2OD’s sIND-CHA security directly follows OABE’s RCCA security. □ 

# C. HR-ABE’s Security Models and Its Proofs

# C.1. The sIND-ColA model.

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/484c561ba145316543ccf8409231b24ecd71ff3b826e68344b0cf30f86a2c4bd.jpg)



Figure 9: Experiment of the sIND-ColA for HR-ABE


Figure 9 presents an experiment between a challenger and an adversary A for defining selective indistinguishabil-$\mathbf { E } \mathbf { \check { X } } \mathbf { P } _ { \Pi ^ { \mathcal { G } } , \mathcal { A } } ^ { \mathrm { s I N D - C o l A } }$ ollusion attacks (sIND-ColA). The experiment allows the adversary A to query a set of oracle $\mathcal { O } = \{ \mathcal { O } _ { \sf J o i n } , \mathcal { O } _ { \sf R e v } , \mathcal { O } _ { \sf U p d } , \mathcal { O } _ { \sf C o r r u p t } \}$ and $\mathcal { G } = \{ \mathcal { G } _ { \sf T r a n s f o r m 2 } \}$ . Let $A _ { I D }$ denote the attribute set of DU ID. We define 

$$
\begin{array}{l} T _ {s a t} := \{I D: I D \in \mathcal {U} \wedge A _ {I D} \vdash (\mathbb {M} ^ {*}, \rho^ {*}) \}, \\ T _ {c o r} := \{I D: I D \in \mathcal {U} \wedge I D ^ {\prime} s \text {   DK   was   corrupted } \}. \\ \end{array}
$$

A can adaptively query join oracle $\mathcal { O } _ { \mathsf { J o i n } } ,$ revocation oracle $\mathcal { O } _ { \mathsf { R e v } } ,$ and update oracle $\mathcal { O } _ { \sf U p d }$ to determine the set of DUs that are in the latest UL at each time interval. The corruption oracle $\mathcal { O } _ { \mathsf { C o r r u p t } }$ allows A to obtain the decryption key DK of a DU and GTransform2 is the transformation oracle that inputs A’s query pID, PTCq and outputs the transformed ciphertext TC to A. Specifically, these oracles are defined as follows. 

‚ $\mathcal { O } _ { \mathrm { J o i n ( M S K , U L , \cdot , \cdot ) } }$ is a join oracle that allows A to query an identity ID and an attribute set A. It runs pUL, pTK, RK, DKqq Ð Join pMSK, UL, ID, Aq, and sets $T B [ I D ] : = ( A , { \mathrm { T K } } , { \mathrm { R K } } , { \mathrm { D K } } )$ and returns TK to A. 

‚ $\mathcal { O } _ { \mathsf { R e v ( U L , \cdot ) } }$ is a revocation oracle that allows A to query an identity ID. For each query, it runs Rev pUL, IDq to obtain a new DU list UL. 

‚ $\mathcal { O } _ { \mathsf { U p d } ( \mathrm { M S K } , \mathrm { U L } , \cdot , \cdot ) }$ is a state update oracle that allows A to query a state $\mathsf { s t } _ { i - 1 }$ , and a time interval index i. For each query, it responds A with a new state sti at i-th time interval, where sti Ð Update $( \mathrm { M S K } , \mathfrak { s t } _ { i - 1 } , \mathrm { U L } , i )$ . 

‚ $\mathcal { O } _ { \mathsf { C o r r u p t } ( \cdot ) }$ is a corruption oracle that allows A to query an identity ID. If T BrIDs is not defined, it outputs error symbol K; otherwise it fetches pA, TK, RK, DKq Ð $T B [ I \dot { D } ]$ and forwards DK to A. If the query is in the second query phase and $A \vdash ( \mathbb { M } ^ { * } , \rho ^ { * } )$ , it outputs K. 

‚ $\mathcal { G } _ { \sf T r a n s t o r m 2 ( \cdot , \cdot ) }$ is the transformation oracle that allows A to query an ID and a PTC. It invokes Transform2 and forwards the result to A. 

Definition 7. (sIND-ColA for HR-ABE). An HR-ABE scheme is said to be sIND-ColA secure if for any PPT adversary A, the following advantage is negligible. 

$$
\mathcal {A} d v _ {\Pi^ {\mathcal {G}}, \mathcal {A}} ^ {s I N D - C o l A} (1 ^ {\lambda}) = \left| \operatorname * {P r} \left[ \boldsymbol {E X P} _ {\Pi^ {\mathcal {G}}, \mathcal {A}} ^ {s I N D - C o l A} (1 ^ {\lambda}) = 1 \right] - \frac {1}{2} \right|.
$$

# C.2. The sIND-CTA model.

Besides sIND-ColA presented in Section 4.2, HR-ABE needs a new security model to reflect the following intuition. 

Corrupted TEE attacks launched by any attacker have no help to obtain the actual message as long as unrevoked DUs’ decryption keys still keep private. 

$\mathbf{EXP}_{\Pi^{\mathcal{G}},\mathcal{A}}^{\mathrm{sIND-CTA}}(1^{\lambda})$ $(\mathbb{M}^{*},\rho^{*})\gets \mathcal{A}(1^{\lambda}); // Initialize$ $TB:=\emptyset;$ $(\mathrm{MPK},\mathrm{MSK},\mathrm{st}_{0},\mathrm{UL})\gets \mathrm{Setup}^{\mathcal{G}}(1^{\lambda},\Omega,T);$ // Setup $(M_0,M_1,\mathrm{st}_i)\gets \mathcal{A}^{\mathcal{O}}(\mathrm{MPK},\mathrm{st}_0);$ // Phase 1 $b\gets \{0,1\};$ $\mathrm{C}^{*}\gets \mathrm{Enc}(\mathrm{MPK},M_{b},(\mathbb{M}^{*},\rho^{*})); // Challenge$ Let $\boldsymbol {st} = \{\mathsf{st}_0,\mathsf{st}_1,\dots ,\mathsf{st}_i\}$ ; $b^{\prime}\gets \mathcal{A}^{\mathcal{O}}(\mathrm{MPK},\mathrm{C}^{*},\boldsymbol {st}); // Phase 2$ return 1 if $b^{\prime} = b$ , else return 0. 


Figure 10: Experiment of the sIND-CTA for HR-ABE


Figure 10 presents the experiments $\mathbf { E X P } _ { \Pi ^ { \mathcal { G } } , \mathcal { A } } ^ { \mathrm { s I N D - C T A } } ( 1 ^ { \lambda } )$ ND-C for tinguishability against corrupted TEE attacks (sIND-CTA), which is also run between a challenger and an adversary. Compared to sIND-ColA, the differences include two aspects. On one hand, sIND-CTA allows A to corrupt revocation keys via corruption oracle whereas sIND-COlA allows A to obtain decryption keys; on the other hand, sIND-CTA allows A to query a decryption oracle while sIND-ColA allows A to query the transformation oracle. Specifically, sIND-CTA allows A to query a set of oracle $\mathcal { \bar { O } } = \{ \mathcal { O } _ { \sf J o i n } , \mathcal { O } _ { \sf R e v } , \mathcal { O } _ { \sf U p d } , \mathcal { O } _ { \sf C o r r u p t } , \mathcal { O } _ { \sf D e c } \}$ . While $\mathcal { O } _ { \mathsf { J o i n } } , \mathcal { O } _ { \mathsf { R e v } }$ and $\mathcal { O } _ { \sf U p d }$ are same as in sIND-ColA, $\mathcal { O } _ { \mathsf { C o r r u p t } }$ and $\mathcal { O } _ { \sf D e c }$ in sIND-CTA are defined as follows. 

‚ $\mathcal { O } _ { \mathsf { C o r r u p t } ( \cdot ) }$ is a corruption oracle that allows A to query an identity ID. If T BrIDs is not defined, it outputs K; otherwise it fetches pA, TK, RK, DKq Ð T BrIDs. If A & 

$( \mathbb { M } ^ { * } , \rho ^ { * } )$ , it returns (RK, DK) to A; otherwise, it returns (RK, K) to A. 

‚ $\mathcal { O } _ { \sf D e c ( \cdot , \cdot ) }$ is a decryption oracle that allows A to query an identity ID, and a transformed ciphertext TC. If $T B [ I D ]$ is not defined, it outputs K; otherwise it fetches $( A , \mathbf { \bar { T K } } , \mathbf { \bar { R K } } , \mathbf { D K } ) \gets T B [ I D ]$ , and returns the result of DecpDK, TCq to A. If the query is in the second query phase and DecpDK, $\mathrm { T C } ) \in \{ M _ { 0 } , M _ { 1 } \}$ , it outputs a special symbol test to A. 

Definition 8. (sIND-CTA for HR-ABE). An HR-ABE scheme achieves sIND-CTA if for any PPT adversary A, the following advantage is negligible. 

$$
\mathcal {A} d v _ {\Pi^ {\mathcal {G}}, \mathcal {A}} ^ {s I N D - C T A} (1 ^ {\lambda}) = \left| \operatorname * {P r} \left[ \boldsymbol {E X P} _ {\Pi^ {\mathcal {G}}, \mathcal {A}} ^ {s I N D - C T A} (1 ^ {\lambda}) = 1 \right] - \frac {1}{2} \right|.
$$

# C.3. Proof of THEOREM 3

Proof. The proof applies the hybrid argument of games [31] and below we provide a proof sketch of THEOREM 3. We start the proof by defining three games: Game0, Game1, and Game2. Let $E _ { i }$ denotes the event that A wins in Gamei. In detail, the two games are defined as follows. 

‚ Game0. This game is the original sIND-COlA game. 

‚ Game1. This game is the same as Game0, except that if the adversary is able to provide a different state $\mathsf { s t } _ { i } ^ { * } =$ $( \sigma ^ { * } , \mathrm { U L } _ { i } ^ { * } , i ^ { * } )$ from that maintained by the challenger ${ \sf s t } _ { i } = ( \sigma , { \sf U L } _ { i } , i )$ then the challenger outputs a random bit and aborts the game. 

‚ Game2. This game is the same as Game1, except that the encryption of $\mathrm { R K s ~ ( e . g . , ~ E ( K _ { T E E } , R K ) ) }$ is replaced by random ciphertexts. 

Claim 1. If the signature scheme $\Pi _ { S i g }$ is EUF-CMA, the difference between the adversary’s advantage in Game0 and Game1 is negligible. 

Proof sketch. $\mathsf { G a m e } _ { \mathrm { 0 } }$ and Game1 are the same unless a forgery event (i.e., the adversary produces a forged signature $\sigma ^ { * } ~ \neq ~ \sigma$ for a modified $\mathrm { U L } _ { i } ^ { * } \ \ne \ \mathrm { U L } _ { i } ,$ which passes the verification) occurs, given that the freshness of a valid $\mathrm { { U L } } _ { i }$ is guaranteed by TEE’s replay protection mechanism. Therefore, there exists a forger $\mathcal { F }$ such that 

$$
\left| \operatorname * {P r} \left[ E _ {0} \right] - \operatorname * {P r} \left[ E _ {1} \right] \right| \leqslant \mathsf {A d v} _ {\Pi_ {S i g}, \mathcal {F}} ^ {\text { EUF   -   CMA }}.
$$

where $\mathsf { A d v } _ { \Pi _ { S i g } , \mathcal { F } } ^ { \mathrm { E U F - C M A } }$ is the advantage of F breaking $\Pi _ { S i g }$ 

Claim 2. $I f \ E n c ( K _ { T E E } , \cdot )$ (say $\Pi _ { A E } )$ is a secure authenticated encryption scheme [17], the difference between the adversary’s advantage in Game1 and Game2 is negligible. 

Proof sketch. Suppose there exists an adversary that has a non-negligible advantage for distinguishing Game1 and $\mathsf { G a m e } _ { 2 } ,$ it implies that the adversary can distinguish a real ciphertext and a random ciphertext, which contradicts the CCA security of $\Pi _ { A E }$ . Formally, there exists a simulator $\boldsymbol { B } _ { 1 }$ such that 

$$
\left| \operatorname * {P r} \left[ E _ {1} \right] - \operatorname * {P r} \left[ E _ {2} \right] \right| = \mathsf {A d v} _ {\Pi_ {A E}, \mathcal {B} _ {1}} ^ {\mathrm{CCA}}.
$$

$\mathsf { A d v } _ { \Pi _ { A E } , B _ { 1 } } ^ { \mathrm { C C A } }$ $\boldsymbol { B } _ { 1 }$ $\Pi _ { A E }$ 

# Claim 3. If the ABE-2OD scheme is $s I N D \ – C D A ,$ , the adversary’s advantage in Game2 is negligible.

Proof. Suppose there exists a PPT adversary A who has a non-negligible advantage in $\mathsf { G a m e _ { 2 } } .$ , we build a simulator B that calls A as a subroutine to win sIND-CDA of the ABE-2OD scheme $( \mathrm { i . e . , \Pi _ { 1 } ) }$ . The simulation consists of six phases and the details are as follows. 

Init. The simulator B runs a copy of A. A determines a policy $( \mathbb { M } ^ { * } , \rho ^ { * } )$ , which is submitted for challenging. 

Setup. Receiving a public parameter $\mathrm { P K } _ { 1 }$ from $\Pi _ { 1 } { \bf \ ' } _ { \bf s }$ sIND-CDA challenger, B first generates a random symmetric key ${ \tt K } _ { \mathrm { T E E } }$ , and constructs an initialized DU list UL. Besides, B also runs a copy of the simulated signature scheme $( v k , s k ) \gets \Pi _ { S i g } . \mathsf { K } \mathsf { \bar { e } } \mathsf { y } \mathsf { G } \mathsf { e } \mathsf { n } ( \mathrm { 1 } ^ { \lambda } )$ . Then B maintains the $\mathbf { M S K } \ = \ \left( \boldsymbol { \boxed { \cdot } } , s k , \mathbf { K } _ { \mathrm { T E E } } \right)$ privately, where $\because$ denotes unknown master secret key in Π1. B also maintains variables $\mathrm { U L } = \emptyset$ , and $\mathsf { s t } _ { \mathrm { 0 } }$ , which is produced in a similar way as in oracle $\mathcal { O } _ { \mathsf { U p d } ( \mathrm { M S K } , \mathrm { U L } , \cdot , \cdot ) }$ . Finally, B forwards pMPK, st0q to the adversary, where $\mathsf { \bar { M } P K } = ( \mathsf { P K } _ { 1 } , v k )$ . 

Query Phase 1. B initializes $T B = \varnothing , T _ { c o r } = \varnothing$ , and $T _ { s a t } = \emptyset$ . Then B answers the queries for A as follows. 

$\mathcal { O } _ { \mathrm { J o i n ( M S K , U L , \cdot , \cdot ) } } \colon$ Receiving an identity ID and an attribute set A as input, B first queries $\Pi _ { 1 } { \ ' } _ { \mathrm { s } }$ challenger with $( I D , A )$ to obtain the transformation key $\mathrm { T K } _ { 1 }$ . B corrupts the DK1 via querying $\Pi _ { 1 } \mathrm { ' s } ~ { \mathcal { O } } _ { \mathsf { C o r r u p t D K } }$ and records $T B [ \bar { I } D ] : = ( A , { \mathrm { T K } } , \bar { \perp } , \bar { \mathrm { D K } } )$ . Besides, B forwards TK to $\mathcal { A }$ and sets $\mathrm { U L } \gets \mathrm { U L } \cup \{ I D , \mathrm { T K } , \mathsf { E n c } ( \mathrm { K } _ { \mathrm { T E E } } , \mathbf { 0 } ) \}$ , where $\mathsf { E n c } ( \mathsf { K } _ { \mathrm { T E E } } , \mathbf { 0 } )$ denotes a random ciphertext. Furthermore, B records $T _ { s a t } = T _ { s a t } \cup \{ I D \} \mathrm { i f } A \vdash ( \mathbb { M } ^ { * } , \rho ^ { * } )$ . Note that RK is unknown to B because B cannot corrupt the helper keys in $\Pi _ { 1 } { \bf \ ' } _ { \bf s }$ sIND-CDA game. 

$\mathcal { O } _ { \mathsf { R e v ( U L , \cdot ) } } \colon$ Receiving an identity ID, B deletes the record associated to ID and sends the updated UL to A. 

$\mathcal { O } _ { \mathsf { U p d } ( \mathrm { M S K } , \mathrm { U L } , \cdot , \cdot ) } \colon$ Receiving a state $\mathsf { s t } _ { i - 1 }$ and a time interval index $\overline { { i , ~ } } B$ sets $\mathrm { U L } _ { i } ~ = ~ \mathrm { U I }$ L and signs a signature σ on ULi and the time interval index i. Finally it forwards ${ \sf s t } _ { i } = ( \sigma , { \mathrm { U L } } _ { i } , i )$ to A. 

$\mathcal { O } _ { \mathsf { C o r r u p t ( \cdot ) } } .$ Receiving an identity ID from A, it outputs error symbol K if T BrIDs is not defined; otherwise it fetches DK from $T B [ \bar { I } \bar { D } ]$ , records $T _ { c o r } = T _ { c o r } \cup \{ I D \}$ , and forwards DK to A. 

$\mathcal { G } _ { \sf T r a n s t o r m 2 ( \cdot , \cdot ) } \mathrm { : }$ Receiving an identity ID and a partially transformed ciphertext PTC, B checks whether $I D \in \operatorname { U L }$ . If not, B outputs K to A; otherwise, it submits PTC to $\Pi _ { 1 } { \bf \ ' } _ { \bf s }$ OTransform2 oracle and forwards response Out to A. Note that if ${ \mathsf { O u t } } = \perp$ , it implies the PTC is a non-legitimate one. 

Challenge. Receiving a message pair $( M _ { 0 } , M _ { 1 } )$ from $\mathcal { A } .$ B deletes all $I D \in T _ { c o r } \cap T _ { s a t }$ from UL and forwards the message pair to its challenger and obtains a ciphertext $C ^ { * }$ under $\bar { ( \mathbb { M } ^ { * } , \rho ^ { * } ) }$ . Finally it passes $C ^ { * }$ to A. 

Query Phase 2. B continues to answer queries from A by following the simulation in Query Phase 1, except that when answering $\mathcal { O } _ { \mathsf { C o r r u p t } ( \cdot ) }$ queries, B returns K for any queried $I D$ with attribute set $\mathbf { \Phi } ^ { \prime } \mathbf { \mathcal { A } } \vdash \left( \mathbb { M } ^ { * } , \rho ^ { * } \right)$ . 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8e819696-9ed5-47ff-962e-704dc0e5e167/c22c3373361ee1fc05bceb4935575a4de9b7cbfd151ee59f2a73b292b2f81079.jpg)



Figure 11: Merkle hash tree as a state


Guess. Receiving a bit b1 from A, B eventually outputs the same bit b1 as its guess. 

It completes the simulation perfectly. Therefore we have 

$$
\operatorname * {P r} \left[ E _ {2} \right] = \mathsf {A d v} _ {\Pi_ {1}, \mathcal {B}} ^ {\mathrm{sIND-CDA}} + \frac {1}{2}
$$

where $\mathsf { A d v } _ { \Pi _ { 1 } , B } ^ { \mathrm { s I N D - C D A } }$ is the adversary’s advantage in winning the $\mathrm { s I N D - C D A }$ game of an ABE-2OD scheme. 

Taking all claims together, we have that 

$$
\begin{array}{l} \operatorname * {P r} \left[ E _ {0} \right] \leqslant | \operatorname * {P r} \left[ E _ {0} \right] - \operatorname * {P r} \left[ E _ {1} \right] | + | \operatorname * {P r} \left[ E _ {1} \right] - \operatorname * {P r} \left[ E _ {2} \right] | + \operatorname * {P r} \left[ E _ {2} \right] \\ = \mathsf {A d v} _ {\Pi_ {S i g}, \mathcal {F}} ^ {\text { EUF - CMA }} + \mathsf {A d v} _ {\Pi_ {A E}, \mathcal {B} _ {1}} ^ {\text { CCA }} + \mathsf {A d v} _ {\Pi_ {1}, \mathcal {B}} ^ {\text { sIND - CDA }} + \frac {1}{2}. \\ \end{array}
$$

Therefore, the advantage of breaking sIND-COlA security is negligible. It completes the proof of THEOREM 3. 

# D. sMHT as The State

sMHT, also called signed tree head (SHT), is a popular technology in Google’s certificate transparency [22]. Figure 11 describes a toy example to exhibit how sMHT works. Let $H : \{ 0 , 1 \} ^ { * } \mapsto \{ 0 , 1 \} ^ { \dot { \lambda } }$ be a cryptographic hash function. Given any DU list UL, MHT is built in a bottom-up manner, where the leaf nodes are hash values of original elements in $\mathrm { U L } , \mathrm { e . g . } , h _ { 1 } = H \left( I D _ { 1 } , \mathrm { A _ { 1 } } , \mathrm { T K _ { 1 } } , \mathsf { E n c } \left( \bar { \mathbf { K _ { \mathrm { T E E } } } } , \mathrm { R K _ { 1 } } \right) \right)$ , and the internal nodes are hash values of their children, $\mathrm { e . g . }$ , $h _ { 1 - 2 } \ = \ H ( h _ { 1 } , h _ { 2 } )$ . Instead of signing the whole DU list, now only the root node $( \mathrm { i . e . , } h _ { 1 - 4 } )$ is signed by the KGC to ensure integrity of the DU list. Meanwhile, a time interval index i is also embedded into the signature to ensure the freshness of the state, i $. . , \sigma \gets \Pi _ { S i g } . \mathsf { \bar { S i g n } } ( s k , \langle h _ { 1 - 4 } , i \rangle )$ for the given example. With the sMHT, the membership proof includes the siblings of the nodes located at the path from the leaf to the root node (e.g., the nodes highlighted by the gray box in Figure 11). In such a way, TEE only takes the logarithmic-sized proof from the state module as input and then completes the integrity checking in a bottom-up manner by verifying the hash values in the path and the signature of the root node. For example, TEE calculates the hash values $h _ { 2 } = H \left( I D _ { 2 } , { \bf A } _ { 2 } , { \bf T K } _ { 2 } , \mathsf { E n c } \left( { \bf K } _ { \mathrm { T E E } } , { \bf R } { \bf K } _ { 2 } \right) \right)$ , $h _ { 1 - 2 } \ = \ H ( h _ { 1 } , h _ { 2 } ) , \ h _ { 1 - 4 } \ = \ H ( h _ { 1 - 2 } , h _ { 3 - 4 } )$ and verifies the signature by $\{ 0 , 1 \} \gets \Pi _ { S i g . } \mathsf { V e r } ( v k , \langle h _ { 1 - 4 } , i \rangle , \sigma )$ . 

# E. Meta-Review

The following meta-review was prepared by the program committee for the 2024 IEEE Symposium on Security and Privacy (S&P) as part of the review process as detailed in the call for papers. 

# E.1. Summary

The paper presents HR-ABE, a technique for revocation in attribute-based encryption that leverages the trusted execution environment of a machine to ensure that a revoked user is not able to access data that pre-dates their revocation without having to preform many costly re-encryptions. Instead, revoked users are flagged and known as revoked to the TEE. Data owner autonomy over data policies is maintained by splitting the ABE decryption key into a triple, including a revocation key, given to the TEE, a translation key, and a decryption key. The triple is used in a 2-stage outsourced ABE decryption mode to fulfil the revocation check function. The paper then shows the security and performance of this approach, and argues that it is a step forward in performance for ABE revocation. 

# E.2. Scientific Contributions

‚ Addresses a long-known Issue 

‚ Provides a valuable step forward in an established field 

# E.3. Reasons for Acceptance

1) This paper addresses the problem of revocation in ABE in a novel way – through use of a TEE to eliminate ciphertext delegation and key rollover/update. 

2) HR-ABE reduces the cost of revocation in cloudbased systems, and overall represents a more scalable approach to the adoption of ABE for confidentiality within such a system. 