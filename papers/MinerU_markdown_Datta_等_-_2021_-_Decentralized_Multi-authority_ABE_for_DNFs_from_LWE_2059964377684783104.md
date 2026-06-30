# Decentralized Multi-Authority ABE for DNFs from LWE

Pratish Datta1, Ilan Komargodski12, and Brent Waters13 

1 NTT Research pratish.datta@ntt-research.com, 2 Hebrew University of Jerusalem ilank@cs.huji.ac.il, 3 University of Texas at Austin bwaters@cs.utexas.edu 

May 4, 2021 

# Abstract

We construct the first decentralized multi-authority attribute-based encryption (????-??????) scheme for a non-trivial class of access policies whose security is based (in the random oracle model) solely on the Learning With Errors (LWE) assumption. The supported access policies are ones described by ?????? formulas. All previous constructions of ????-?????? schemes supporting any non-trivial class of access policies were proven secure (in the random oracle model) assuming various assumptions on bilinear maps. 

In our system, any party can become an authority and there is no requirement for any global coordination other than the creation of an initial set of common reference parameters. A party can simply act as a standard ABE authority by creating a public key and issuing private keys to different users that reflect their attributes. A user can encrypt data in terms of any ?????? formulas over attributes issued from any chosen set of authorities. Finally, our system does not require any central authority. In terms of efficiency, when instantiating the scheme with a global bound ?? on the size of access policies, the sizes of public keys, secret keys, and ciphertexts, all grow with ??. 

Technically, we develop new tools for building ciphertext-policy ABE (????-??????) schemes using LWE. Along the way, we construct the first provably secure ????-?????? scheme supporting access policies in ????1 that avoids the generic universal-circuit-based key-policy to ciphertext-policy transformation. In particular, our construction relies on linear secret sharing schemes with new properties and in some sense is more similar to ????-?????? schemes that rely on bilinear maps. While our ????-?????? construction is not more efficient than existing ones, it is conceptually intriguing and further we show how to extend it to get the ????-?????? scheme described above. 

# Table of Contents

1 Introduction . 1 

1.1 Our Contributions 3 

1.2 Related Work 4 

2 Technical Overview . . 5 

2.1 The New Linear Secret Sharing Scheme . . 5 

2.2 The CP-ABE Scheme . 7 

2.3 The MA-ABE Scheme . . 10 

3 Preliminaries 11 

3.1 Notations 11 

3.2 Lattice and LWE Preliminaries . 12 

3.2.1 Lattice Trapdoors . 13 

3.2.2 Learning With Errors . 18 

3.3 The Notion of CP-ABE for Linear Secret Sharing Schemes . 19 

3.4 The Notion of MA-ABE for Linear Secret Sharing Schemes 20 

4 Linear Secret Sharing Schemes with Linear Independence . . 22 

4.1 Background on Linear Secret Sharing Schemes . . 22 

4.2 Our Non-Monotone Linear Secret Sharing Scheme for NC1 23 

4.3 A “Zero-Out” Lemma . . 28 

5 Our Ciphertext-Policy ABE Scheme . . 30 

5.1 Correctness 32 

5.2 Security Analysis 34 

6 Our Multi-Authority ABE Scheme . 56 

6.1 Correctness 58 

6.2 Security Analysis 59 

# 1 Introduction

Attribute-based encryption (ABE) is a generalization of traditional public-key encryption [DH76, RSA78, Gam85, Reg05] that offers fine-grained access control over encrypted data based on the credentials (or attributes) of the recipients. ABE comes in two avatars: ciphertext-policy and keypolicy. In a ciphertext-policy ABE (CP-ABE), as the name suggests, ciphertexts are associated with access policies and keys are associated with attributes. In a key-policy ABE (KP-ABE), the roles of the attribute sets and the access policies are swapped, i.e., ciphertexts are associated with attributes and keys are associated with access policies. In both cases, decryption is possible only when the attributes satisfy the access policy. 

Since its inception by Sahai and Waters and Goyal et al. [SW05,GPSW06], ABE has become a fundamental cryptographic primitive with a long list of potential applications. Therefore, naturally designing ABE schemes has received tremendous attention by the cryptographic community resulting in a long sequence of works achieving various trade-offs between expressiveness, efficiency, security, and underlying assumptions [GPSW06,BSW07,OSW07,Wat09,LOS+10,LW10, OT10, AFV11, LW11b, Wat11, LW12, OT12, Wat12, Boy13, GGH+13, GVW13, Att14, BGG+14, Wee14,CGW15,Att16,BV16,ABGW17,GKW17,CGKW18,Att19,AMY19,GWW19,KW19,Tsa19, AY20b, BV20, GW20, LL20]. 

Most of the aforementioned works base their security on cryptographic assumptions related to bilinear maps. It is very natural to seek for constructions based on other assumptions. First, this is important from a conceptual perspective as not only more constructions increase our confidence in the existence of a scheme, but constructions using different assumptions often require new techniques which in turn improves our understanding of the primitive. Second, this is important in light of the known attacks on group-based constructions by quantum computers [Sho94]. Within this general goal, we currently have a handful of ABE schemes (that go beyond Identity-Based Encryption) [AFV11,Boy13,GVW13,BGG+14,GV15,BV16,AMY19,Tsa19,BV20] which avoid bilinear maps as their underlying building blocks. 

All of these works derive their security from the hardness of the learning with errors (LWE) problem, which is currently also believed to be hard against quantum computers [MR04, Reg05, GPV08, Pei09, MP13]. However, one striking fact is that all existing LWE-based ABE schemes (mentioned above) are designed in the key-policy setting. To date, the natural dual problem of constructing CP-ABE schemes based on the LWE assumption is essentially completely open. 

The only known way to realize an LWE based CP-ABE scheme is to convert either of the circuit-based KP-ABE schemes of [GVW13, BGG+14, BV16] into a CP-ABE scheme by using a universal circuit to represent an access policy as an attribute and an attribute set as a circuit. However, this transformation will inherently result with a CP-ABE for a restricted class of access policies and with parameters that are far from ideal. Concretely, for any polynomials $s , d$ in the security parameter, it allows to construct a CP-ABE for access policies with circuits of size ?? and depth ??. Moreover, the size of a ciphertext generated with respect to some access policy ?? will be $| f | \cdot \mathsf { p o l y } ( \lambda , s , d )$ (no matter what KP-ABE we start off with). That is, even if an ?? being encrypted has a very small circuit, the CP-ABE ciphertext would scale with the worst-case bounds $s , d .$ 1 

Open Problem 1: Improve (even modestly) upon the universal-circuit based CP-ABE construction described above while assuming only LWE. 

There have been few recent exciting attempts towards this problem [AY20b, BV20, AWY20]. In fact, the attempts $_ \mathrm { g o }$ all the way and construct a succinct CP-ABE, where there is no global size bound ?? and ciphertexts are of size independent of ??. Agrawal and Yamada [AY20b] designed a succinct CP-ABE scheme for all ${ \mathsf { N C } } ^ { 1 }$ circuits. However, the security of their scheme relies not only on the LWE assumption, but also on generic bilinear groups. Very recently, Agrawal, Wichs, and Yamada [AWY20], presented a related construction together with a proof of security in the standard model, relying on LWE and a particular knowledge assumptions on bilinear groups. Brakerski and Vaikuntanathan [BV20] employ techniques inspired by lattice-based cryptographic constructions to get a construction for all polynomial-time computable functions, but unfortunately their scheme lacks a security proof. Most recently, [AY20a] constructed a CP-ABE scheme based on LWE that still requires a universal circuit size bound but the sizes of ciphertexts and keys are independent of it. 

Multi-Authority Attribute-Based Encryption: Recall that in a standard ABE scheme, keys can only be generated and issued by a central authority. A natural extension of this notion, introduced by Chase [Cha07] and termed multi-authority ABE (MA-ABE), allows multiple parties to play the role of an authority. In an MA-ABE, there are multiple authorities which control different attributes and each of them can issue secret keys to users possessing attributes under their control without any interaction with the other authorities in the system. Specifically, given a ciphertext generated with respect to some access policy, a user possessing a set of attributes satisfying the access policy can decrypt the ciphertext by pulling the individual secret keys it obtained from the various authorities controlling those attributes. The security requires the usual collusion resistance against unauthorized users with the important difference that now some of the attribute authorities may be corrupted and therefore may collude with the adversarial users. 

To date, there are only a few works which have dealt with the problem of constructing MA-ABE schemes. After few initial attempts [Cha07, LCLS08, MKE08, CC09, MKE09] that had various limitations, Lewko and Waters [LW11a] were able to design the first truly decentralized MA-ABE scheme in which any party can become an authority and there is no requirement for any global coordination other than the creation of an initial trusted setup. In their scheme, a party can simply act as an authority by publishing a public key of its own and issuing private keys to different users that reflect their attributes. Different authorities need not even be aware of each other and they can join the system at any point of time. There is also no bound on the number of attribute authorities that can ever come into play during the lifetime of the system. Their scheme supports all access policies computable by ${ \mathsf { N C } } ^ { 1 }$ circuits and their security is proven in the random oracle model and further relies on assumptions on bilinear groups (similarly to all previous MA-ABE constructions). Later, Rouselakis and Waters [RW15] provided further efficiency improvements over [LW11a], albeit they rely, in addition to a random oracle, on a non-standard ??-type assumption. 

Open Problem 2: Is there a truly decentralized MA-ABE for some non-trivial class of access policies assuming hardness of LWE (and in the random oracle model)? 

There has been few recent attempts at this problem, as well [WFL19,Kim19]. Both constructions [Kim19, WFL19] assume a central authority which generates the public and secret keys for all the attribute authorities in the system. Thus all authorities that will ever exist in the system are forever fixed once setup is complete which runs counter to the truly decentralized spirit of [LW11a]. Additionally, both schemes guarantee security only against a bounded collusion of parties. In fact, the scheme of Kim [Kim19] is built in a new model, called the “OT model”, which is incapable of handling even bounded collusion.4 In this sense, both constructions suffer from related limitations to the early MA-ABE constructions [Cha07, LCLS08, MKE08, CC09, MKE09] describe above. The differences between the two constructions are that the scheme of Wang et al. [WFL19] supports ${ \mathsf { N C } } ^ { 1 }$ access policies, while the scheme due to Kim [Kim19] support arbitrary bounded depth circuits. 

# 1.1 Our Contributions

In this paper, we make progress with respect to Open Problem 2, stated above. We construct a new MA-ABE scheme supporting an unbounded number of attribute authorities for access policies captured by DNF formulas. Our scheme is proven secure in the random oracle model and relies on the hardness of the LWE problem. 

Theorem 1.1 (Informal): There exist a decentralized MA-ABE scheme for access policies captured by DNF formulas under the LWE assumption. Our scheme is (statically) secure against an arbitrary collusion of parties in the random oracle model and assuming the LWE assumption with subexponential modulus-to-noise ratio. 

Similarly to [LW11a, RW15], in our MA-ABE scheme any party can become an authority at any point of time and there is no bound on the number of attribute authorities that can join the system or need for any global coordination other than the creation of an initial set of common reference parameters created during a trusted setup. We prove the security of our MA-ABE scheme in the static security model introduced by Rouselakis and Waters [RW15] where all of the ciphertexts, secret keys, and corruption queries must be issued by the adversary before the public key of any attribute authority is published. 

Towards obtaining Theorem 1.1, we make conceptual contribution towards Open Problem 1. We present the first provably secure direct CP-ABE construction which avoids the generic universal-circuit-based key-policy to ciphertext-policy transformation. In particular, our approach deviates from all previous LWE-based expressive ABE constructions [GVW13, BGG+14, GV15,BV16,AMY19,Tsa19,BV20] that are in turn based on techniques inspired by fully homomorphic encryption [GSW13, GGH15]. In contrast, our CP-ABE is based on useful properties of linear secret sharing schemes and can be viewed as the LWE analog of the CP-ABE scheme of Waters [Wat11] which relies on the decisional bilinear Diffie-Hellman assumption. 

Theorem 1.2 (Informal): There exist a CP-ABE scheme supporting all access policies in NC1. The scheme is selectively secure assuming the LWE assumption with subexponential modulus-tonoise ratio. 

Our CP-ABE scheme achieves the standard selective security where the adversary must disclose its ciphertext query before the master public key is published but is allowed to make secret key queries adaptively throughout the security experiment. Again, Theorem 1.2 does not improve upon previously known constructions in any parameter. It is in fact worse in several senses: it only supports ${ \mathsf { N C } } ^ { 1 }$ access policies and it requires the LWE assumption to hold with subexponential modulus-to-noise ratio. However, the new construction is interesting not only because we show how to generalize it to get the new MA-ABE scheme from Theorem 1.1, but also because we introduce a conceptually new approach and develop several interesting tools and proof techniques. 

One highlight is that we distill a set of properties of linear secret sharing schemes (LSSS) which makes them compatible with LWE-based constructions. Specifically, we instantiate both of our CP-ABE and MA-ABE schemes with such LSSS schemes. In the security model of CP-ABE we are able to construct such a compatible LSSS for all ${ \mathsf { N C } } ^ { 1 }$ while in the (much harder) security model of MA-ABE we are only able to get such a scheme for DNFs. The properties that we need are: 

– Small reconstruction coefficients: The reconstruction coefficients of the LSSS must be small, say {0, 1}. This property of LSSS secret sharing schemes was recently formally defined by [BGG+18]. They observed that a well-known construction by Lewko and Waters [LW11a] actually results with an LSSS with this property for all access structures in NC1. 

– Linear independence for unauthorized rows: This property says that rows of the share generating matrix that correspond to an unauthorized set of parties are linearly independent. Agrawal et al. [ABN+21] recently observed that the aforementioned construction by Lewko and Waters [LW11a], when applied on DNF access structures, results with a share generating matrix that has this property as well (see also Section 1.2). 

Both of our constructions, the CP-ABE as well as the MA-ABE, are actually designed to work with any access structure that has an LSSS with the above two properties. 

Theorem 1.3 (Informal): Consider a class of access policies ℙ that has an associated LSSS with the above two properties. Then, there exists a CP-ABE and an MA-ABE supporting access policies from the class ℙ. Both schemes are secure assuming the LWE assumption with subexponential modulus-to-noise ratio and the MA-ABE scheme also requires a random oracle. 

To obtain Theorem 1.2 we design a new (non-monotone) LSSS for all ${ \mathsf { N C } } ^ { 1 }$ that has the above two properties. This is summarized in the following theorem. 

Theorem 1.4 (Informal): There exists a non-monotone LSSS scheme for all NC1 circuits satisfying the small reconstruction coefficients and linear independence for unauthorized rows properties. 

By non-monotone, we mean that an attribute and its negation are treated separately (both having corresponding shares) and it is implicitly assumed that the attacker will never see shares corresponding to both the positive and the negative instances of the same attribute. This can be enforced in case of CP-ABE due to its centralized nature and this when combined with Theorem 1.3 implies Theorem 1.2. However, in MA-ABE attackers can get hold of the master secret key of any attribute authority and generate secret keys corresponding to both the attribute under control and its negation, and so non-monotone LSSS does not seem to suffice. We therefore settle for the (monotone) LSSS scheme for DNFs to obtain Theorem 1.1 (see further discussion in Section 2.3 and Remark 6.1). 

# 1.2 Related Work

Secret sharing schemes with the above two properties were used before, although somewhat implicitly. Boyen [Boy13] suggested a lattice-based KP-ABE scheme for NC1. Soon after the publication of his work, a flaw was found and a recent work of Agrawal et al. [ABN+21] shows an attack which is based on identifying a subset of attributes which correspond to rows of the policy matrix that non-trivially span the 0 vector (i.e., linearly dependent rows). Concurrently to Boyen’s work, Gorbunov, Vaikuntanathan, and Wee [GVW13] had a different approach which (provably) gives a lattice-based KP-ABE scheme for circuits of any arbitrary polynomial size. In one of their variants (which relies on quasi-polynomial hardness of LWE; see Section 7 in [GVW13]), they obtain a scheme which supports all LOGSPACE computation (which contains NC1). Implicitly, their construction relies on a (non-monotone) secret sharing scheme for LOGSPACE with the above two properties (i.e., linear independence of unauthorized shares and small reconstruction coefficients).5 Using this secret sharing scheme, our CP-ABE from Theorem 1.2 could be made to support LOGSPACE. 

# 2 Technical Overview

In this section we provide a high level overview of our main ideas and techniques. In a very high level, our CP-ABE construction is composed of two main conceptual ideas: 

1. A linear non-monotone secret sharing scheme with small reconstruction coefficients and a linear independence guarantee: We design a new linear non-monotone secret sharing scheme for all access structures that can be described by a Boolean formula, namely ${ \mathsf { N C } } ^ { 1 }$ access structures. The new secret sharing scheme possesses two properties which turns out to be key for our correctness and security proof. The first property states that it is possible to reconstruct a shared secret using only coefficients that come from {0, 1}. An LSSS with this property is called {0, 1}-LSSS [BGG+18]. The second property, called the linear independence property, says that the shares held by any unauthorized set, not only are independent of the secret, but are also linearly independent among each other. We give an overview of the new construction in Section 2.1 

2. An LWE-based direct construction of CP-ABE: We show how to leverage any {0, 1}-LSSS with the above extra property to get a CP-ABE scheme. Conceptually, to some extent the construction can be viewed as a “translation” of Waters’ [Wat11, Section 6] construction of a CP-ABE scheme under the Decisional Bilinear Diffie-Hellman (DBDH) Assumption into the LWE regime. However, since we are basing the construction of the LWE assumption, the details and implementation are completely different and much more involved. We will give an overview of this part in Section 2.2. 

Combining the two parts, we obtain a CP-ABE scheme for all ${ \mathsf { N C } } ^ { 1 }$ assuming the LWE assumption. The CP-ABE scheme we design is already amenable for extension to the multi-authority setting. We briefly discuss the main idea in the extension to MA-ABE in Section 2.3. 

# 2.1 The New Linear Secret Sharing Scheme

Our goal is to construct a linear secret sharing scheme with {0, 1} reconstruction coefficients where the shares of unauthorized parties are linearly independent. Recall first that an access structure ?? is a partition of the universe of possible subsets of ?? parties into two sets, one is called authorized and its complement is called unauthorized. The partition is monotone in the sense that if some subset of parties is unauthorized, one can make it authorized only by adding more parties to it. A secret sharing scheme is a method by which it is possible to “split” a given secret into “shares” and distributes them among parties so that authorized subsets would be able to jointly recover the secret while others would not. Linear secret sharing schemes (LSSS) [KW93] are a subset of all possible schemes where there is an additional structural guarantee about the reconstruction procedure: For an authorized subset of parties to reconstruct the secret, all is needed is to compute a linear function over its shares. 

Every linear secret sharing scheme can be described by a share generating matrix. This is a matrix $M \in \mathbb { Z } _ { q } ^ { \ell \times d }$ where each row is associated to some party. A set of parties is qualified if and only if when we restrict ?? to rows of this set, we get a subspace that spans the vector $( 1 , 0 , \ldots , 0 )$ . For a secret $z \in \mathbb { Z } _ { q } .$ , computing $M \cdot v ^ { \top }$ , where $\pmb { v } \in \mathbb { Z } _ { q } ^ { d }$ is a vector whose first entry is ?? and the rest are uniformly random, gives a vector of ℓ shares of the secret ??. Here, we need a more specialized share generating matrix with an additional property. Specifically, we need that for any unauthorized set of parties, restricting ?? to those rows, results with a set of linearly independent vectors. We construct such a share generating matrix for access structure given as a Boolean formula. 

To see the challenge, it is useful to recall the standard construction of a share generating matrix for Boolean formulas, as adapted from the secret sharing scheme of [BL88] by Lewko and Waters [LW11a, Appendix G]. Given a Boolean formula, the share generating matrix is constructed by labeling the wires of the formula from the root to the leaves. The labels of the leaves will form the rows of the share generating matrix. We first label the root node of the tree with the vector (1) (a vector of length 1). Then, we go down the levels of the tree one by one, labeling each node with a vector determined by the vector assigned to its parent node. Throughout the process, we maintain a global counter variable ?? which is initialized to 1. Consider a gate ?? with output wire ?? whose label is ?? and two input wires ??, ?? . If ?? is an OR gate, we associate with ?? the label ${ \pmb u } = { \pmb w }$ and with ?? the label $\mathbf { \nabla } v = w$ (and do not change ??). If ?? is an AND gate, we associate with ?? the label $\pmb { u } = \pmb { w } \Vert \ b 1$ and associate with ?? the label ${ \pmb v } = { \bf 0 } \| - 1$ , where 0 denoted a length ?? vector of 0s. We now increment the value of ?? by 1. Eventually all vectors are padded with 0s in the end to the length of the longest one. 

Let us mention that this scheme already has several appealing properties. First, the entries of the share generating matrix are from $\{ - 1 , 0 , 1 \}$ . Moreover, it is already a {0, 1}-LSSS, namely, when reconstructing a secret using the shares corresponding to an authorized set, the coefficients used are only from {0, 1}. Nevertheless, a property that we need yet the above construction does not satisfy is linear independence. Consider, for instance, the formula $( A \lor B ) \land C$ . Here, an adversary controlling ?? and ?? cannot recover the secret, yet the rows corresponding to ?? and ?? in the share generating matrix are identical and thereby linearly dependent. The more intuitive way to see the problem is that during the reconstruction process, since we are dealing with an OR gate, we can choose to continue “either from the left or from the right” and in both cases we will see the same computation. Nevertheless, it is not hard to verify that when considering only DNF formulas, this construction already results with linearly independent rows for unqualified sets. 

We next describe our new secret sharing scheme and argue that the rows corresponding to any unauthorized set are linearly independent. We make our task a little bit easier by allowing every wire in the formula have two associated labels. (This is why our scheme is a non-monotone LSSS.) The first is for “satisfying” the wire, i.e., the 1-label, and the other is for not satisfying it, i.e., the 0-label. (Whereas above we only had a label for satisfying the wire and hence it is a monotone LSSS.) Our procedure is similar to the one above in the sense that it also labels wires from the root to the leaves and the leaf’ labels form the rows of the share generating matrix. Since we have two labels per wire, we first label the root node of the tree with the vector (1,0) and (0,1). Our global counter ?? is initialized to 2. 

Consider a gate ?? with output wire ?? whose labels are ??1, ??0, and two input wires ??, ?? . We associate with ?? the labels ${ \mathbf { } } { \mathbf { } } { \mathbf { } } u _ { 1 } , { \mathbf { } } u _ { 0 }$ and with ?? the label ${ \boldsymbol { v } } _ { 1 } , { \boldsymbol { v } } _ { 0 }$ . If ?? is an AND gate, we set 

$$
\boldsymbol {u} _ {1} = \boldsymbol {0} \| 1, \quad \boldsymbol {u} _ {0} = \boldsymbol {w} _ {0}, \quad \boldsymbol {v} _ {1} = \boldsymbol {w} _ {1} \| - 1, \quad \boldsymbol {v} _ {0} = \boldsymbol {w} _ {0} \| - 1
$$

If ?? is an OR gate, we set 

$$
\boldsymbol {u} _ {1} = \boldsymbol {w} _ {1}, \quad \boldsymbol {u} _ {0} = \boldsymbol {0} \| 1, \quad \boldsymbol {v} _ {1} = \boldsymbol {w} _ {1} \| - 1, \quad \boldsymbol {v} _ {0} = \boldsymbol {w} _ {0} \| - 1
$$

We increment the value of ?? by 1 and pad all vectors with 0s in the end to be of size ??. 

Correctness and security of the construction (which can be proven by induction) say that for every wire in the formula, if it can be successfully satisfied, then there is a linear combination to recover the 1-label of that wire but not the 0-label. Analogously, if it cannot be satisfied, then there is also a linear combination to recover the 0-label of that wire but not the 1-label. Also, it is not hard to verify that, as with the previous construction, the matrix contains only values from $\{ - 1 , 0 , 1 \}$ and the reconstruction coefficients needed to recover the secret for an authorized set are from {0, 1}. 

For the new linear independent property, let us focus for now on a single gate ?? and assume that it is an OR gate. Observe that ${ \pmb w } _ { 1 }$ can only be reconstructed using either $\mathbf { \delta } \mathbf { u } _ { 1 }$ or using ${ \pmb u } _ { 0 } + { \pmb v } _ { 1 }$ . As opposed to the “attack” we suggested before, now to continue the computation in the reconstruction phase, there is only one valid way, depending on the available shares. To see this more precisely, one needs to consider the 4 possible cases: (1) ??, ?? are satisfied, (2) ?? is satisfied but ?? is not, (3) ?? is not satisfied but ?? is, and (4) both ??, ?? are unsatisfied. Checking each case separately one can get convinced that there is exactly one way to compute the corresponding label of the output wire. An analogous case analysis can be done also for the case where ?? is an AND gate. This idea can be generalized and formalized to show that the vectors held by an attacker who controls an unauthorized must be linearly independent. 

# 2.2 The ????-?????? Scheme

Here we describe our CP-ABE scheme. This serves as a warm up for our full MA-ABE scheme and includes most of the technical ideas. We discuss briefly the additional technicalities that arise in the multi-authority setting towards the end of the section. Note that the problem of constructing CP-ABE schemes directly has traditionally been much more challenging compared to its KP-ABE counterpart. Let us highlight two challenges: 

The first challenge is of course to prevent collusion attacks by users, that is, to somehow “bind” the key components of a particular user corresponding to the various attributes it possesses so that those key components cannot be combined with the key components possessed by other users. 

– The second and more serious challenge is (in the selective model) how to embed a complex access policy in a short number of parameters. 

In order to prove selective security, the standard strategy is to follow a “partitioning” technique where the reduction algorithm sets up the master public key such that it knows all the secret keys that it needs to give out, yet it cannot give out secret keys that can trivially decrypt the challenge ciphertext. In the context of KP-ABE, the challenge ciphertext is associated with an attribute set and therefore the public parameters for each attribute can be simply treated differently depending whether it is in the challenge attribute set or not. In CP-ABE, the situation is much more complicated as ciphertexts are associated with access policies which essentially encode a huge (maybe exponential size) set of authorized subsets of attributes. Consequently, there is no simple “on or off” method of programming this information into the master public key. While techniques have eventually been developed to overcome this challenge in the bilinear map world, devising the LWE analogs has remained elusive. One of the main technical contributions of our paper is a method for directly embedding an LSSS access policy into the master public key within the LWE-based framework in our reduction. 

For concreteness, in what follows we assume that the LSSS access policy used in our CP-ABE scheme was generated using our transformation described above. Moreover, we assume that there is a public bound $s _ { \mathrm { m a x } }$ on the number of columns in the matrix (which translates to a bound on the size of the Boolean formula while using our Boolean formula LSSS transformations above). We further assume that the row labeling function is injective, i.e., each attribute corresponds to exactly one row. In the precise description of the scheme we use several different noise distributions with varying parameters. Some of them are used to realize the standard noise smudging technique at various steps of the security proof. In order to keep the exposition simple, we will ignore such noise smudging and just use a single noise distribution, denoted noise. By default, vectors are thought of as row vectors. 

Setup: For each attribute ?? in the system, sample $A _ { u } \in \mathbb { Z } _ { q } ^ { n \times m }$ together a trapdoor $\pmb { T } _ { \pmb { A } _ { u } }$ , and another uniformly random matrix $\pmb { H _ { u } } \gets \mathbb { Z } _ { q } ^ { n \times m }$ . Additionally sample $\ b { y }  \mathbb { Z } _ { \ b { q } } ^ { n }$ . Output 

$$
\mathsf {P K} = (\pmb {y}, \{\pmb {A} _ {u} \}, \{\pmb {H} _ {u} \}), \qquad \mathsf {S K} = \{\pmb {T} _ {\pmb {A} _ {u}} \}
$$

Key Generation for attribute set ??: Let $\hat { \pmb { t } } \gets \mathsf { n o i s e } ^ { m - 1 }$ and $\pmb { t } = ( 1 , \pmb { \hat { t } } ) \in \mathbb Z ^ { m }$ . This vector ?? will intuitively serve as the linchpin that will tie together all the secret key components of a specific user. For each attribute $u \in U$ , using $\pmb { T } _ { \pmb { A } _ { u } }$ , sample a short vector $\tilde { k } _ { u }$ such that $A _ { u } \tilde { k } _ { u } ^ { \top } =$ $\mathbf { \nabla } H _ { u } t ^ { \top }$ and output 

$$
\mathsf {S K} = (\{\tilde {\boldsymbol {k}} _ {u} \}, \boldsymbol {t})
$$

Encryption of ?????? $\mathbf { \Xi } \in \ \{ \mathbf { 0 } , { \bf 1 } \}$ given matrix ?? : Assume that $\rho$ is a function that maps between row indices of ?? and attributes, that is, $\rho ( i )$ is the attribute associated with the ??th row in ?? . The procedure samples $\pmb { s }  \mathbb Z _ { q } ^ { n }$ and $v _ { 2 } , \ldots , v _ { s _ { \operatorname* { m a x } } }  \mathbb { Z } _ { q } ^ { m }$ and computes 

$$
\boldsymbol {c} _ {i} = \boldsymbol {s} \boldsymbol {A} _ {\rho (i)} + \text { noise }
$$

$$
\hat {\boldsymbol {c}} _ {i} = M _ {i, 1} (\boldsymbol {s} \boldsymbol {y} ^ {\top}, \overbrace {0 , \dots , 0} ^ {m - 1}) + \left[ \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} \boldsymbol {v} _ {j} \right] - \boldsymbol {s} \boldsymbol {H} _ {\rho (i)} + \text {noise}
$$

and outputs the ciphertext 

$$
\mathsf {C T} = \left(\left\{\boldsymbol {c} _ {i} \right\} _ {i \in [ \ell ]}, \left\{\hat {\boldsymbol {c}} _ {i} \right\} _ {i \in [ \ell ]}, C = \operatorname{MSB} (\boldsymbol {s y} ^ {\top}) \oplus \operatorname{msg}\right).
$$

Decryption: Assume that the available attributes are qualified to decrypt. Let ?? be the set of row indices corresponding to the available attributes and let $\{ w _ { i } \} _ { i \in I } \in \{ 0 , 1 \} \subset \mathbb { Z } _ { q }$ be the reconstruction coefficients. For each $i \in I$ , let $\rho ( i )$ be the attribute associated with the ??th row. The procedure computes 

$$
K ^ {\prime} = \sum_ {i \in I} w _ {i} \left(\boldsymbol {c} _ {i} \tilde {\boldsymbol {k}} _ {\rho (i)} ^ {\top} + \hat {\boldsymbol {c}} _ {i} \boldsymbol {t} ^ {\top}\right)
$$

and outputs 

$$
\operatorname{msg} ^ {\prime} = C \oplus \operatorname{MSB} \left(K ^ {\prime}\right).
$$

# Correctness

Consider a ciphertext CT w.r.t some matrix ?? and a key for a set of attributes ?? that satisfies ?? . By construction it is enough to show that ${ \mathsf { M S B } } ( K ^ { \prime } ) = { \mathsf { M S B } } ( s y ^ { \top } )$ with all but negligible probability. Here, for simplicity, we shall ignore small noise-like terms. Expanding $\{ c _ { i } \} _ { i \in I }$ and $\{ \hat { c } _ { i } \} _ { i \in I } .$ we get 

$$
\begin{array}{l} K ^ {\prime} \approx \sum_ {i \in I} w _ {i} \boldsymbol {s} \boldsymbol {A} _ {\rho (i)} \tilde {\boldsymbol {k}} _ {\rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} M _ {i, 1} (\boldsymbol {s y} ^ {\top}, 0, \dots , 0) \boldsymbol {t} ^ {\top} + \sum_ {i \in I, j \in \{2, \dots , s _ {\max} \}} w _ {i} M _ {i, j} \boldsymbol {v} _ {j} \boldsymbol {t} ^ {\top} \\ - \sum_ {i \in I} w _ {i} \boldsymbol {s} \boldsymbol {H} _ {\rho (i)} \boldsymbol {t} ^ {\top} \\ \end{array}
$$

First, observe that each $w _ { i } \in \{ 0 , 1 \}$ since the reconstruction coefficients in our secret sharing scheme are guaranteed to be Boolean. 

Now, recall that for each $u \in U .$ , we have $\pmb { A } _ { u } \tilde { \pmb { k } } _ { u } ^ { \top } = \pmb { H } _ { u } \pmb { t } ^ { \top }$ . Therefore, for each $i \in I ,$ it holds that 

$$
\boldsymbol {A} _ {\rho (i)} \tilde {\boldsymbol {k}} _ {\rho (i)} ^ {\top} = \boldsymbol {H} _ {\rho (i)} \boldsymbol {t} ^ {\top}.
$$

Hence, 

$$
\begin{array}{l} K ^ {\prime} \approx \sum_ {i \in I} w _ {i} \boldsymbol {s} \boldsymbol {H} _ {\rho (i)} \boldsymbol {t} ^ {\top} + \sum_ {i \in I} w _ {i} M _ {i, 1} (\boldsymbol {s y} ^ {\top}, 0, \dots , 0) \boldsymbol {t} ^ {\top} + \sum_ {i \in I, j \in \{2, \dots , s _ {\max} \}} w _ {i} M _ {i, j} \boldsymbol {v} _ {j} \boldsymbol {t} ^ {\top} \\ - \sum_ {i \in I} w _ {i} \boldsymbol {s} \boldsymbol {H} _ {\rho (i)} \boldsymbol {t} ^ {\top} \\ = \sum_ {i \in I} w _ {i} M _ {i, 1} (\boldsymbol {s y} ^ {\top}, 0, \dots , 0) \boldsymbol {t} ^ {\top} + \sum_ {i \in I, j \in \{2, \dots , s _ {\max} \}} w _ {i} M _ {i, j} \boldsymbol {v} _ {j} \boldsymbol {t} ^ {\top} \\ = \left(\sum_ {i \in I} w _ {i} M _ {i, 1}\right) (\boldsymbol {s y} ^ {\top}, 0, \dots , 0) \boldsymbol {t} ^ {\top} + \sum_ {j \in \{2, \dots , s _ {\max} \}} \left(\sum_ {i \in I} w _ {i} M _ {i, j}\right) \boldsymbol {v} _ {j} \boldsymbol {t} ^ {\top}. \\ \end{array}
$$

Recall that we have $\begin{array} { r } { \sum _ { i \in I } w _ { i } M _ { i , 1 } = 1 } \end{array}$ while for $1 < j \le s _ { \mathrm { m a x } }$ , it holds that $\begin{array} { r } { \sum _ { i \in I } w _ { i } M _ { i , j } = 0 . } \end{array}$ Also, recall that $\pmb { t } = ( 1 , \hat { \pmb { t } } )$ , and hence, $( \pmb { s } \pmb { y } ^ { \top } , 0 , \dots , 0 ) \pmb { t } ^ { \top } = \pmb { s } \pmb { y } ^ { \top }$ . Thus, 

$$
K ^ {\prime} \approx \pmb {s y} ^ {\top}.
$$

By choosing the noise magnitude carefully, we can make sure that $\mathsf { M S B } ( K ^ { \prime } ) = \mathsf { M S B } ( s y ^ { \top } )$ ), except with negligible probability. 

# Security

As mentioned, we prove that our scheme is selectively secure, namely, we require the challenge LSSS policy $( M , \rho )$ to be submitted by the adversary ahead of time before seeing the public parameters. The proof is obtained by a hybrid argument where we start off with the security game played with the real scheme as the first hybrid and end up with a hybrid where the game is played with a scheme where the challenge ciphertext is independent of the underlying message. 

In more detail, in the last hybrid we want to get rid of the secret ??. Recall that ?? appears in two places: (1) $c _ { i }$ and $( 2 ) \ \hat { \pmb { c } } _ { i }$ . Intuitively, the term $\mathbf { c } _ { i }$ looks like an LWE sample and indeed our goal is to use LWE to argue that ?? is hidden there. The challenge is that to use LWE we need to get rid of the trapdoor $\pmb { T } _ { \pmb { A } _ { \imath } }$ of $A _ { u }$ which is used in the key generation procedure to sample $\tilde { k } _ { u }$ . For $\hat { c } _ { i } ^ { \phantom { } } ,$ , our high level approach is to program $\pmb { H } _ { u }$ in such a way that it will cancel the terms that depend on ?? in $\hat { c } _ { i }$ . However, at the same time $\pmb { H } _ { u }$ is used in the sampling procedure of $\tilde { k } _ { u }$ , as well, and so (1) and (2) are actually related and need to be handled together. 

We program $\pmb { H } _ { u }$ as follows 

$$
\boldsymbol {H} _ {u} = M _ {\rho^ {- 1} (u), 1} \left[ \boldsymbol {y} ^ {\top} | \overbrace {\boldsymbol {0} ^ {\top} | \cdots | \boldsymbol {0} ^ {\top}} ^ {m - 1} \right] + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {\rho^ {- 1} (u), j} \boldsymbol {B} _ {j} + \boldsymbol {A} _ {u} \boldsymbol {R} _ {u},
$$

where $R _ { u } , B _ { 2 } , \ldots , B _ { s _ { \operatorname* { m a x } } }$ are matrices of the appropriate sizes and sampled from some distributions which we shall skip for now. Here we crucially use the fact that the row labeling function $\rho$ is injective to ensure that the above definition of $\pmb { H } _ { u }$ is unambiguous. One of the purposes of the $\scriptstyle { R _ { u } }$ matrices is to make sure that the programmed $\pmb { H } _ { u }$ is indistinguishable from the original $\pmb { H } _ { u }$ . We make use of an extended version of the leftover hash lemma, we call the “leftover hash lemma with trapdoors” (see Lemma 3.4), to guarantee this indistinguishability. This programming allows us to embed the challenge access policy into the master public key. Also notice that indeed the first term of $\pmb { H } _ { u }$ cancels out the dependence on ?? in $\hat { c } _ { i }$ . 

Let us go back to how the keys look like with this $\pmb { H _ { u } }$ . Recall that we chose $\tilde { k } _ { u }$ such that $\pmb { A } _ { u } \tilde { \pmb { k } } _ { u } ^ { \top } = \pmb { H } _ { u } \pmb { t } ^ { \top }$ . Our goal is to sample $\tilde { k } _ { u }$ directly and not through the trapdoor $\pmb { T } _ { \pmb { A } _ { u } }$ of $A _ { u }$ so that we can eventually do away with $\pmb { T } _ { \pmb { A } _ { u } }$ . To this end, we program ?? so that $\pmb { H } _ { u } \pmb { t } ^ { \top }$ is completely random. Note that once $\pmb { H } _ { u } \pmb { t } ^ { \top }$ becomes random, we would be able to directly sample $\tilde { k } _ { u }$ via the properties of lattice trapdoors. At a high level for this purpose, we use the $B _ { j }$ matrices, which we actually generate along with trapdoors. Observe that with our programming of the $\pmb { H } _ { u }$ matrices above, we have 

$$
\boldsymbol {H} _ {u} \boldsymbol {t} ^ {\top} = M _ {\rho^ {- 1} (u), 1} \left[ \boldsymbol {y} ^ {\top} | \overbrace {\boldsymbol {0} ^ {\top} | \cdots | \boldsymbol {0} ^ {\top}} ^ {m - 1} \right] \boldsymbol {t} ^ {\top} + \boxed {\sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {\rho^ {- 1} (u), j} \boldsymbol {B} _ {j} \boldsymbol {t} ^ {\top}} + \boldsymbol {A} _ {u} \boldsymbol {R} _ {u} \boldsymbol {t} ^ {\top}.
$$

Roughly, $\pmb { H } _ { u } \pmb { t } ^ { \top }$ would become uniformly random if we can make the boxed part above uniformly random. We plan to do this by first sampling some uniformly random vector $z _ { u }$ and then solving for $\{ B _ { j } \pmb { t } ^ { \top } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ such that $\begin{array} { r } { \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \left( B _ { j } \pmb { t } ^ { \top } \right) = z _ { u } } \end{array}$ . Note that once we have a solution for the above system of equations, we can use the trapdoor of the $B _ { j }$ matrices to sample an appropriate ?? and our goal will be accomplished. It is for solving the above system of linear equations that we use the fact that the corresponding rows of ?? are linearly independent and so the above system of linear equations is solvable. 

# 2.3 The ????-?????? Scheme

The MA-ABE scheme is a generalization of the above scheme and we avoid repeating the scheme here. Instead, let us go over our main ideas to overcome the technical challenges that prevented getting a collusion resistant decentralized MA-ABE scheme from LWE before this work. First, it is important to understand that a main challenge in CP-ABE constructions is collusion resistance. The standard technique to achieve collusion resistance in the literature is to tie together the different key components representing the different attributes of a user with the help of fresh randomness specific to that user. Such randomization would make the different key components of a user compatible with each other, but not with the parts of a key issued to another user. This is relatively easy to implement in the single-authority setting since there is only one central authority who is responsible to generate secret keys for users. 

In a multi-authority, we want to satisfy the simultaneous goals of autonomous key generation and collusion resistance. The requirement of autonomous key generation means that established techniques for key randomization cannot be applied since there is no one party to compile all the pieces together. Furthermore, in a decentralized MA-ABE system each component may come from a different authority, where such authorities have no coordination and are possibly not even aware of each other. In order to overcome the above challenge, we aim to adapt the high level design rationally of the previous bilinear-map-based decentralized MA-ABE schemes [RW15, LW11a] to not rely on one key generation call to tie all key components together and instead use the output of a public hash function applied on the user’s global identity, GID, as the randomness tying together multiple key components issued by different authorities. However, this means that the randomness responsible for tying together the different key components must be publicly computable, that is, even known to the attacker. Unfortunately, all the CP-ABE schemes realizable under LWE so far fail to satisfy this property. 

Importantly, and deviating from previous approaches, we design our CP-ABE scheme carefully so as to have this property. Observe that in our CP-ABE scheme above, the vector ?? is the one that is used to bind together different key components. A main feature of our CP-ABE scheme is that this vector ?? is actually part of the output of the key generation procedure. In particular, as we show, the system remains secure even when ?? is public and known to the attacker. 

The second challenge in making a CP-ABE scheme compatible for extension to the decentralized multi-authority setting is modularity. Very roughly speaking, the setup and key generation procedures should have the structure such that it should be possible to view their operations as well as their outputs, that is, the master public/secret key and the secret keys of the users as aggregates of individual modules each of which relates to exactly one of the attributes involved. This is important since in a decentralized MA-ABE system, authorities/attributes should be able to join the system at any point of time without requiring any prior coordination with a central authority or a system reset and there is no bound on the number of authorities/attributes that can ever come into existence. Any CP-ABE scheme obtained from an underlying KP-ABE scheme via the universal-circuit-based transformation inherently fails to achieve the above modularity property roughly because in such a system, the master key and the user keys all become associated with the descriptions of circuits rather than the attributes directly. Hence it is not surprising that no prior CP-ABE scheme realizable under LWE achieves the above modularity feature. In contrast, we design our CP-ABE scheme above in such a way that everything is modular and fits into the decentralized multi-authority setting. 

As is the design, the proof strategy for our MA-ABE scheme is also somewhat similar to the proof of the CP-ABE scheme. Although, since we are in the multi-authority setting, notation and various technical details become much more involved. For instance, the application of the linear independence property becomes much more delicate. Ignoring notational differences, one additional step we need to make for our proof to go through, is to somehow make the ciphertext components corresponding to corrupted authorities independent of the secret. This is because in our security model, we allow the adversary to generate the master keys for the corrupted authorities. Hence the simulator cannot hope to program any of the $\pmb { H } _ { u }$ matrices corresponding to the corrupted authorities and thereby cancel the secret present inside those ciphertext components as was possible in the single-authority scheme above. 

To solve this, we are inspired by a previous technique of Rouselakis and Waters [RW15] in the bilinear map world for handling the same problem and we adapt it for our setting. After applying the idea under their transformation we reach a hybrid world which is more similar to the CP-ABE one where we only need to deal with the ciphertext components corresponding to uncorrupted authorities. As an additional contribution, en route to adapting their lemma to our setting, we observe a non-trivial gap in their proof which we resolve (see Section 4.3 for more details). 

Lastly, let us explain why the new secret sharing scheme from Section 2.1 (see also Theorem 1.4) does not apply here. Since our LSSS from Section 2.1 is non-monotone, the share generating matrix has rows for both the positive and negative instances of an attribute. Now, in case of an MA-ABE for non-monotone LSSS, an attacker which corrupts an authority can generate keys for both the positive and negative instances of the attribute controlled by the authority and thus can get hold of both the rows of the LSSS matrix associated with both instances of that attribute. Unfortunately, in our LSSS, the linear independence property only holds when the set of unauthorized rows of an LSSS matrix does not include both the positive and negative instances of a particular attribute simultaneously. (Note that this is not an issue for our CP-ABE scheme since there is only one central authority which remains uncorrupted throughout the system.) We currently do not know of any non-monotone LSSS which achieves the linear independence property even when a set of unauthorized rows include both instances of the same attribute. We therefore settle for an LSSS which only considers attributes in their positive form, that is, monotone LSSS, and still satisfies the linear independence property for unauthorized rows. We use the direct construction of Lewko and Waters [LW11a] which was recently observed by Agrawal et al. $[ \mathrm { A B N ^ { + } 2 1 } ]$ to satisfy the linear independence property for unauthorized rows when implemented for the class of DNF formulas. 

# 3 Preliminaries

# 3.1 Notations

Throughout this paper we will denote the underlying security parameter by ??. A function negl : $\mathbb { N }  \mathbb { R }$ is negligible if it is asymptotically smaller than any inverse-polynomial function, namely, for every constant $c > 0$ there exists an integer $N _ { c }$ such that $\mathsf { n e g l } ( \lambda ) \leq \lambda ^ { - c }$ for all $\lambda > N _ { c }$ . We let $[ n ] = \{ 1 , \dots , n \}$ . 

Let PPT stand for probabilistic polynomial-time. For a distribution $x ,$ we write $x  \mathcal { X }$ to denote that ?? is sampled at random according to distribution ?? . For a set ??, we write $x \gets X$ to denote that ?? is sampled according to the uniform distribution over the elements of ??. We use bold lower case letters, such as ??, to denote vectors and upper-case, such as $M$ , for matrices. We assume all vectors, by default, are row vectors. The ??th row of a matrix is denoted $M _ { j }$ and analogously for a set of row indices $J ,$ we denote $M _ { J }$ for the submatrix of ?? that consists of the rows $M _ { j }$ for all $j \in J$ . For a vector ??, we let $\lVert \boldsymbol { v } \rVert$ denote its $\ell _ { 2 }$ norm and $\| \pmb { v } \| _ { \infty }$ denote its $\ell _ { \infty }$ norm. 

For an integer $q \geq 2$ , we let $\mathbb { Z } _ { q }$ denote the ring of integers modulo ??. We represent $\mathbb { Z } _ { q }$ as integers in the range $( - q / 2 , q / 2 ]$ . 

Indistinguishability: Two sequences of random variables $\mathcal { X } = \{ \mathcal { X } _ { \lambda } \} _ { \lambda \in \mathbb { N } }$ and $\mathcal { V } = \{ \mathcal { V } _ { \lambda } \} _ { \lambda \in \mathbb { N } }$ are computationally indistinguishable if for any non-uniform PPT algorithm ?? there exists a negligible function negl(·) such that $| \operatorname* { P r } [ \boldsymbol { A } ( 1 ^ { \lambda } , \boldsymbol { \mathcal { X } } _ { \lambda } ) = 1 ] - \operatorname* { P r } [ \boldsymbol { A } ( 1 ^ { \lambda } , \boldsymbol { \mathcal { V } } _ { \lambda } ) = 1 ] | \ \leq \ \mathsf { n e g l } ( \lambda )$ for all $\lambda \in \mathbb { N }$ . 

For two distributions ?? and $\mathcal { D } ^ { \prime }$ over a discrete domain ??, the statistical distance between ?? and $\mathcal { D } ^ { \prime }$ is defined as $\begin{array} { r } { \mathsf { S D } ( \mathcal { D } , \mathcal { D } ^ { \prime } ) = ( 1 / 2 ) \cdot \sum _ { \omega \in \varOmega } | \mathcal { D } ( \omega ) - \mathcal { D } ^ { \prime } ( \omega ) | } \end{array}$ . A family of distributions $\mathcal { D } =$ $\{ \mathcal { D } _ { \lambda } \} _ { \lambda \in \mathbb { N } }$ and $\mathcal { D } ^ { \prime } = \{ \mathcal { D } _ { \lambda } ^ { \prime } \} _ { \lambda \in \mathbb { N } } ,$ parameterized by security parameter ??, are said to be statistically indistinguishable if there is a negligible function negl(·) such that $\mathsf { S D } ( \mathcal { D } _ { \lambda } , \mathcal { D } _ { \lambda } ^ { \prime } ) \ \leq \ \mathsf { n e g l } ( \lambda )$ for all $\lambda \in \mathbb { N }$ . 

Smudging: The following lemma says that adding large noise “smudges out” any small values. This lemma was originally proven in [AJW11, Lemma 2.1] and we use a paraphrased version from [GKW18, Lemma 2.1]. Let us first define the notion of a ??-bounded distribution. 

Definition 3.1 (??-Bounded): For a family of distributions $\mathcal { D } = \{ \mathcal { D } _ { \lambda } \} _ { \lambda \in \mathbb { N } }$ over the integers and a bound $B = B ( \lambda ) > 0$ , we say that ?? is ??-bounded if for every $\lambda \in \mathbb { N }$ it holds that $\operatorname* { P r } _ { x  { } \mathcal { D } _ { \lambda } } [ | x | \leq B ( \lambda ) ] = 1$ . 

Lemma 3.1 (Smudging Lemma): Let $B _ { 1 } = B _ { 1 } ( \lambda )$ and $B _ { 2 } = B _ { 2 } ( \lambda )$ be positive and let $\mathcal { D } =$ $\{ \mathcal { D } _ { \lambda } \} _ { \lambda }$ be a ??1-bounded distribution family. Let $\mathcal { U } = \{ \mathcal { U } _ { \lambda } \} _ { \lambda }$ be the uniform distribution over $[ - B _ { 2 } ( \lambda ) , B _ { 2 } ( \lambda ) ]$ ]. The family of distributions $\mathcal { D } { + } \mathcal { U }$ and ?? are statistically indistinguishable if there exists a negligible function negl(·) such that for all $\lambda \in \mathbb { N }$ it holds that $B _ { 1 } ( \lambda ) / B _ { 2 } ( \lambda ) \le \mathsf { n e g l } ( \lambda )$ . 

Leftover hash lemma: We recall the well known leftover hash lemma, stated in a convenient form for our needs $( \mathrm { e . g . } , \mathrm { [ R e g 0 5 , A B B 1 0 a ] } )$ . 

Lemma 3.2 (Leftover Hash Lemma): Let ??: ℕ → ℕ, ?? : ℕ → ℕ, ?? > (??+1) log ??+??(log ??), and $k = k ( n )$ be some polynomial. Then, the following two distributions are statistically indistinguishable: 

$$
\mathcal {D} _ {1} \equiv \left\{\left(\boldsymbol {A}, \boldsymbol {A} \boldsymbol {R}\right) \mid \boldsymbol {A} \leftarrow \mathbb {Z} _ {q} ^ {n \times m}, \boldsymbol {R} \leftarrow \{- 1, 1 \} ^ {m \times k} \right\},
$$

$$
\mathcal {D} _ {2} \equiv \left\{(\boldsymbol {A}, \boldsymbol {S}) \mid \boldsymbol {A} \leftarrow \mathbb {Z} _ {q} ^ {n \times m}, \boldsymbol {S} \leftarrow \mathbb {Z} _ {q} ^ {n \times k} \right\}.
$$

# 3.2 Lattice and LWE Preliminaries

Here, we provide necessary background on lattices, the LWE assumption, and various useful tools that we use. 

Lattices: An ??-dimensional lattice ℒ is a discrete additive subgroup of $\mathbb { R } ^ { m }$ . Given positive integers $n , m , q$ and a matrix $\pmb { A } \in \mathbb { Z } _ { q } ^ { n \times m }$ , we let $\lambda _ { q } ^ { \perp } ( A )$ denote the lattice $\{ \pmb { x } \in \mathbb { Z } ^ { m } \mid \pmb { A } \pmb { x } ^ { \top } =$ $\mathbf { 0 } ^ { \top }$ mod $q \}$ . For $\pmb { u } \in \mathbb { Z } _ { q } ^ { n }$ , we let $\lambda _ { q } ^ { u } ( A )$ denote the coset $\{ \pmb { x } \in \mathbb { Z } ^ { m } \mid \pmb { A } \pmb { x } ^ { \top } = \pmb { u } ^ { \top }$ mod $q \}$ . 

Discrete Gaussians: Let ?? be any positive real number. The Gaussian distribution $\mathcal { D } _ { \sigma }$ with parameter ?? is defined by the probability distribution function $\rho _ { \sigma } ( \pmb { x } ) = \exp ( - \pi \| \pmb { x } \| ^ { 2 } / \sigma ^ { 2 } )$ . For any discrete set ${ \mathcal { L } } \subseteq \mathbb { R } ^ { m }$ , define $\begin{array} { r } { \rho _ { \sigma } ( \mathcal { L } ) = \sum _ { x \in \mathcal { L } } \rho _ { \sigma } ( x ) } \end{array}$ . The discrete Gaussian distribution $\mathcal { D } _ { \mathcal { L } , \sigma }$ over ℒ with parameter ?? is defined by the probability distribution function $\rho _ { \mathcal L , \sigma } ( { \pmb x } ) = \rho _ { \sigma } ( { \pmb x } ) / \rho _ { \sigma } ( { \pmb \mathcal L } )$ . 

The following lemma (e.g., [MR07, Lemma 4.4]) shows that if the parameter ?? of a discrete Gaussian distribution is small, then any vector drawn from this distribution will be short (with high probability). 

Lemma 3.3: Let ??, ??, ?? be positive integers with $m > n , q > 2$ . Let $A \in \mathbb { Z } _ { q } ^ { n \times m }$ be a matrix of dimensions $n \times m , \sigma = { \tilde { \Omega } } ( n )$ , and ${ \mathcal { L } } = \lambda _ { q } ^ { \perp } ( A )$ . Then, there is a negligible function negl(·) such that 

$$
\operatorname * {P r} _ {\boldsymbol {x} \leftarrow \mathcal {D} _ {\mathcal {L}, \sigma}} \left[ \| \boldsymbol {x} \| > \sqrt {m} \sigma \right] \leq \operatorname{negl} (n),
$$

where ‖??‖ denotes the $\ell _ { 2 }$ norm of ??. 

Truncated Discrete Gaussians: The truncated discrete Gaussian distribution over $\mathbb { Z } ^ { m }$ with parameter $\sigma ,$ denoted by $\widetilde { \mathcal { D } } _ { \mathbb { Z } ^ { m } , { \sigma } }$ , is the same as the discrete Gaussian distribution $\mathcal { D } _ { \mathbb { Z } ^ { m } , \sigma }$ except that it outputs 0 whenever the $\ell _ { \infty }$ norm exceeds $\sqrt { m } \sigma$ . Note that, by definition, $\mathcal { \widetilde { D } } _ { \mathbb { Z } ^ { m } , \sigma }$ is $\sqrt { m } \sigma -$ bounded. Also, by Lemma 3.3 we get that $\widetilde { \mathcal { D } } _ { \mathbb { Z } ^ { m } , { \sigma } }$ and $\mathcal { D } _ { \mathbb { Z } ^ { m } , \sigma }$ are statistically indistinguishable. 

# 3.2.1 Lattice Trapdoors

Lattices with trapdoors are lattices that are indistinguishable from randomly chosen lattices, but have certain “trapdoors” that allow efficient solutions to hard lattice problems. A trapdoor lattice sampler [Ajt99, GPV08, MP12], denoted LT = (TrapGen, SamplePre), consists of two algorithms with the following syntax and properties: 

– TrapGen $( 1 ^ { n } , 1 ^ { m } , q ) \mapsto ( A , T _ { A } )$ : The lattice generation algorithm is a randomized algorithm that takes as input the matrix dimensions ??, ??, modulus ??, and outputs a matrix $A \in \mathbb { Z } _ { q } ^ { n \times m }$ together with a trapdoor $T _ { A }$ . 

$\mathsf { S a m p l e P r e } ( A , T _ { A } , \sigma , \boldsymbol { \mathsf { u } } ) \mapsto s \colon$ The presampling algorithm takes as input a matrix ??, trapdoor $T _ { A }$ , a vector $\pmb { u } \in \mathbb { Z } _ { q } ^ { n }$ , and a parameter $\sigma \in \mathbb { R }$ (which determines the length of the output vectors). It outputs a vector $\pmb { { s } } \in \mathbb { Z } _ { q } ^ { m }$ such that $\pmb { A } \cdot \pmb { s } ^ { \top } = \pmb { u } ^ { \top }$ and $\| \pmb { s } \| \leq \sqrt { m } \cdot \sigma$ . 

Well-sampledness: Following Goyal et al. [GKW18], we further require that the aforementioned sampling procedures output well-sampled elements. That is, the matrix outputted by TrapGen looks like a uniformly random matrix, and the preimage outputted by SamplePre with a uniformly random vector/matrix is indistinguishable from a vector/matrix with entries drawn from an appropriate Gaussian distribution. These two properties are summarized next. 

Definition 3.2 (Well-Sampledness of Matrix): Fix any function $q \colon  { \mathbb { N } } \to  { \mathbb { N } }$ . The procedure TrapGen is said to satisfy the ??-well-sampledness of matrix property if for any PPT adversary ??, there exists a negligible function negl(·) such that for all $\lambda \in \mathbb { N }$ , 

$$
\operatorname{Adv} _ {\mathsf {L T}, \mathcal {A}} ^ {\text {matrix,} q} (\lambda) \triangleq \left| \operatorname * {P r} \left[ \operatorname{Exp} _ {\mathsf {L T}, \mathcal {A}} ^ {\text {matrix,} q} (\lambda) = 1 \right] - 1 / 2 \right| \leq \operatorname{negl} (\lambda),
$$

where $\mathsf { E x p } _ { \mathsf { L T } , \mathcal { A } } ^ { \mathsf { m a t r i x } , q } ( \lambda )$ matrix, is defined in Fig. 3.1. 

1. The adversary ?? receives input $1 ^ { \lambda }$ and sends $1 ^ { n } , 1 ^ { m } , 1 ^ { z }$ such that ?? $> n \log q ( \lambda ) + \lambda$ to the challenger. 

2. Upon receipt, the challenger first selects a random bit $\begin{array} { r l r } { b } & { { }  } & { \{ 0 , 1 \} } \end{array}$ . Next, it samples 

$\left\{ \left( A _ { i , 0 } , T _ { A _ { i , 0 } } \right) \right\} _ { i \in \left[ z \right] }$ ← ?????????????? $( 1 ^ { n } , 1 ^ { m } , q )$ and $\{ A _ { i , 1 } \} _ { i \in [ z ] }  \mathbb { Z } _ { q } ^ { n \times m }$ . It sends $\left\{ A _ { i , b } \right\} _ { i \in [ z ] }$ to ??. 

3. Finally, ?? outputs its guess $b ^ { \prime } \in \{ 0 , 1 \}$ . The experiment outputs 1 if and only if $b = b ^ { \prime }$ . 

Fig. 3.1. ExpLT,?? matrix,?? 

Definition 3.3 (Well-Sampledness of Preimage): Fix any function ?? : ℕ → ℕ and $\sigma : \mathbb { N } $ ℕ. The procedure SamplePre is said to satisfy the (??, ??)-well-sampledness property if for any stateful PPT adversary ??, there exists a negligible function negl(·) such that for all $\lambda \in \mathbb { N }$ , 

$$
\operatorname{Adv} _ {\mathrm{LT}, \mathcal {A}} ^ {\text {preimage}, q, \sigma} (\lambda) \triangleq \left| \operatorname * {P r} \left[ \operatorname{Exp} _ {\mathrm{LT}, \mathcal {A}} ^ {\text {preimage}, q, \sigma} (\lambda) = 1 \right] - 1 / 2 \right| \leq \operatorname{negl} (\lambda),
$$

where Ex LT,?? $\mathsf { E x p } _ { \mathsf { L T } , \mathcal { A } } ^ { \mathsf { p r e i m a g e } , q , \sigma }$ ppreimage,??,?? is defined in Fig. 3.2. 

1. The adversary ?? receives input $1 ^ { \lambda }$ and sends $1 ^ { n } , 1 ^ { m } , 1 ^ { z }$ such that $\sigma ( \lambda ) > \sqrt { n \cdot \log q ( \lambda ) \cdot \log m } + \lambda$ and $m > n \cdot \log q ( \lambda ) + \lambda$ to the challenger. 

2. Upon receipt, the challenger first selects a random bit $b \gets \{ 0 , 1 \}$ . Next, it samples $\{ ( A _ { i } , T _ { { \pmb A } _ { i } } ) \} _ { i \in [ z ] } $ ??????????????(1??, 1??, ??) and sends $\left\{ A _ { i } \right\} _ { i \in [ z ] } \tan \mathcal { A } .$ 

3. Then, ?? makes a ???????? (??) number of pre-image queries of the form $i \in [ z ]$ to the challenger and the challenger responds as follows: 

(a) It samples ?? ← ℤ???? , ??0 ← ??????????????????( $A _ { i } , T _ { { \bf A } _ { i } , \sigma , }$ ??), and $\pmb { u } _ { 1 }  \mathcal { D } _ { \mathbb { Z } , \sigma } ^ { m }$ . It sends ???? to ??. 

4. Finally, ?? outputs its guess $b ^ { \prime } \in \{ 0 , 1 \}$ }. The experiment outputs 1 if and only if $\begin{array} { r } { b = b ^ { \prime } . } \end{array}$ . 

Fig. 3.2. ExpLT,?? preimage,??,?? 

Both the above properties are satisfied by the gadget-based trapdoor lattice sampler presented in [MP12]. 

Enhanced trapdoor sampling: Let $q \colon \mathbb { N } \to \mathbb { N } , \sigma \colon \mathbb { N } \to \mathbb { R } ^ { + }$ be functions and $\mathsf { L T } = ( \mathsf { T r a p G e n }$ , SamplePre) be a trapdoor lattice sampler satisfying the ??-well-sampledness of matrix and $( q , \sigma ) .$ - well-sampledness of preimage properties. We describe enhanced trapdoor lattice sampling algorithms EnLT = (EnTrapGen, EnSamplePre) due to Goyal et al. [GKW18] (which are, in turn, reminiscent of the trapdoor extension algorithms of [CHKP10, ABB10b]). 

– EnTrapGen $( 1 ^ { n } , 1 ^ { m } , q ) \mapsto ( A , T _ { A } )$ : The trapdoor generation algorithm generates two matrices $A _ { 1 } \ \in \ \mathbb { Z } _ { q } ^ { n \times \lceil m / 2 \rceil }$ and $A _ { 2 } \ \in \ \mathbb { Z } _ { q } ^ { n \times \lfloor m / 2 \rfloor }$ as $( A _ { 1 } , T _ { A _ { 1 } } )  \mathsf { T r a p G e n } ( 1 ^ { n } , 1 ^ { \lceil m / 2 \rceil } , q ) , ( A _ { 2 } , T _ { A _ { 2 } } ) $ $\mathsf { T r a p G e n } ( 1 ^ { n } , 1 ^ { \lfloor m / 2 \rfloor } , q )$ . It appends both matrices column-wise to obtain a larger matrix ?? as $\pmb { A } = \left( A _ { 1 } | A _ { 2 } \right)$ and sets the associated trapdoor $T _ { A }$ to be the combined trapdoor information $T _ { A } = ( T _ { A _ { 1 } } , T _ { A _ { 2 } } )$ . 

– EnSample $\mathsf { P r e } ( A , T _ { A } , \sigma , Z ) \mapsto S \colon$ The pre-image sampling algorithm takes as input a matrix $\pmb { A } = \left( A _ { 1 } | A _ { 2 } \right)$ with trapdoor $T _ { A } = \left( T _ { A _ { 1 } } , T _ { A _ { 2 } } \right)$ , a parameter $\sigma = \sigma ( \lambda )$ , and a matrix $\boldsymbol { Z } \in \mathbb { Z } _ { q } ^ { n \times k }$ . It chooses a uniformly random matrix $\ b { W }  \mathbb { Z } _ { q } ^ { n \times k }$ and sets $Y = Z - W$ . Next, it computes matrices $S _ { 1 } , S _ { 2 } \in \mathbb { Z } ^ { \lceil m / 2 \rceil \times k }$ as $S _ { 1 } \gets \mathsf { S a m p l e P r e } ( A _ { 1 } , T _ { A _ { 1 } } , \sigma , W )$ and $S _ { 2 } \gets \mathsf { S a m p l e P r e } ( A _ { 2 } , T _ { A _ { 2 } } , \sigma , Y )$ . It computes the final output matrix $\pmb { S } \in \mathbb { Z } ^ { m \times k }$ by columnwise appending matrices $S _ { 1 }$ and $S _ { 2 }$ as $S = \left( S _ { 1 } | S _ { 2 } \right)$ . 

As shown by [GKW18, Section 7.3], the well-sampledness properties (Definition 3.2 and Definition 3.3) of EnLT are inherited from the same properties of the underlying LT. 

We show that the enhanced trapdoor sampling procedures EnLT satisfy another property (which as far as we know has not been used or formalized before). We refer this property as “leftover hash lemma with trapdoors”. Recall that in the original leftover hash lemma (Lemma 3.2 above) the matrix $A \in \mathbb { Z } _ { q } ^ { n \times m }$ appearing in the two indistinguishable distributions $\mathcal { D } _ { 1 }$ and $\mathcal { D } _ { 2 }$ is sampled uniformly at random. The “leftover hash lemma with trapdoors” property of EnLT basically states that the leftover hash lemma holds even when the matrix $A \in \mathbb { Z } _ { q } ^ { n \times m }$ is generated by the EnTrapGen algorithm and is not unifoormly random. 

Lemma 3.4 (Leftover Hash Lemma with Trapdoors): Let $n \colon \mathbb { N } \to \mathbb { N } , q \colon \mathbb { N } \to \mathbb { N } ,$ , and $m > 2 ( n + 1 ) \log q + \omega ( \log n )$ . Then, for any adversary ??, there exists a negligible function $\mathsf { n e g l } ( \cdot )$ such that for all $\lambda \in \mathbb { N } ,$ , 

$$
\operatorname{Adv} _ {\text {EnLT}, \mathcal {A}} ^ {\text {LHL - Trap}, q, \sigma} (\lambda) \triangleq \left| \operatorname * {P r} \left[ \operatorname{Exp} _ {\text {EnLT}, \mathcal {A}} ^ {\text {LHL - Trap}, q, \sigma} (\lambda) = 1 \right] - 1 / 2 \right| \leq \operatorname{negl} (\lambda),
$$

where Ex EnLT,?? $\mathsf { E x p } _ { \mathsf { E n L T } , \mathcal { A } } ^ { \mathsf { L H L - T r a p } , q , \sigma } ( \lambda )$ pLHL-Trap,??,??(??) is defined in Fig. 3.3. 

1. Setup Phase: The adversary ?? receives input $1 ^ { \lambda }$ and sends $1 ^ { n } , 1 ^ { m } , 1 ^ { z }$ such that $m \ > \ 2 ( n \ +$ 1) log $q ( \lambda ) + \lambda , \ \sigma > \sqrt { ( n + 1 ) \log q \log m } + \lambda$ , and $z = z ( \lambda )$ to the challenger. The challenger selects a random bit $b \gets \{ 0 , 1 \}$ , and proceeds as follows: 

(a) For $\begin{array} { r l r } { i } & { { } \in } & { { \bf \sigma } [ z ] , } \end{array}$ it samples $\begin{array} { r l } { ( A _ { i } , T _ { { \mathbf { } } A _ { i } } ) } & { { }  } \end{array}$ ?????????????? $\mathsf { a n } ( 1 ^ { n } , 1 ^ { m } , q ) , \ R _ { i } \ \gets \ \{ - 1 , 1 \} ^ { m \times m } ,$ and sets ${ S } _ { i , 0 } = { A } _ { i } { R } _ { i }$ . It also samples $S _ { i , 1 } \gets \mathbb { Z } _ { q } ^ { n \times m }$ . 

(b) It sends $( A _ { i } , S _ { i , b } ) _ { i \in [ z ] } \ { \mathrm { t o } } \ A .$ 

2. Query Phase: The adversary ?? makes ???????? (??) many pre-image queries of the form $( i , z ) \in [ z ] \times \dot { \mathbb { Z } } _ { q } ^ { n } .$ The challenger responds to each query by sampling $s \gets \mathsf { E n S a m p l e P r e } ( A _ { i } , T _ { A _ { i } } , \sigma , z )$ and sending ?? to ${ \mathcal { A } } .$ 

3. ?? outputs its guess $b ^ { \prime } \in \{ 0 , 1 \}$ . The experiment outputs 1 if and only if $\begin{array} { r } { b = b ^ { \prime } . } \end{array}$ . 

Fig. 3.3. Exp LHL-Trap,??,?? 

Proof: Our proof follows from a sequence of hybrid experiments. We start by defining a sequence of hybrid experiments such that the first and last experiments correspond to the original “leftover hash lemma with trapdoors” security game when the challenger chooses its challenge bit ?? to be 0 and 1, respectively. Finally, we show that the adversary’s advantage must be negligible between any two consecutive hybrids. 

For simplicity of notation, we shall prove the theorem assuming that $z ~ = ~ 1$ . The proof naturally generalizes to any other $z \in { \mathsf { p o l y } } ( \lambda )$ . 

Hybrid $H _ { 0 } ;$ : This corresponds to the original game with $b = 0$ . 

1. Setup phase: The adversary ?? sends $1 ^ { n }$ and $1 ^ { m }$ . The challenger selects a random bit $b $ $\{ 0 , 1 \}$ , and proceeds as follows: 

(a) It samples $( A _ { 1 } , T _ { A _ { 1 } } ) , ( A _ { 2 } , T _ { A _ { 2 } } ) \gets \mathsf { T r a p G e n } ( 1 ^ { n } , 1 ^ { m / 2 } , q )$ and sets $\pmb { A } = \left( A _ { 1 } | A _ { 2 } \right)$ 

(b) It samples $R _ { 1 } , R _ { 2 } \gets \{ - 1 , 1 \} ^ { m / 2 \times m }$ , sets $\pmb { R } = \binom { R _ { 1 } } { R _ { 2 } }$ and $\pmb { S } = \pmb { A } \pmb { R } = \pmb { A } _ { 1 } \pmb { R } _ { 1 } + \pmb { A } _ { 2 } \pmb { R } _ { 2 }$ 

(c) It sends $( A , S )$ to ??. 

2. Query phase: The adversary ?? makes poly(??) many pre-image queries $z \in \mathbb { Z } _ { q } ^ { n }$ . The challenger responds to each query as follows: 

(a) It samples $\pmb { w }  \mathbb { Z } _ { q } ^ { m }$ and computes $s _ { 1 } \gets \mathsf { S a m p l e P r e } ( A _ { 1 } , T _ { A _ { 1 } } , \sigma , w )$ 

(b) It sets $\pmb { y } ^ { \top } = \pmb { z } ^ { \top } - \pmb { A } _ { 1 } \pmb { s } _ { 1 } ^ { \top }$ (which is equal to $z ^ { \top } - w ^ { \top } )$ and computes $\pmb { s } _ { 2 } \gets \mathsf { S a m p l e P r e } ( A _ { 2 }$ $T _ { A _ { 2 } } , \sigma , y )$ . 

(c) It sends $\pmb { s } = \left( s _ { 1 } | \pmb { s } _ { 2 } \right)$ to ??. 

3. The adversary outputs a bit ??′. 

Hybrid $\pmb { H } _ { 1 }$ : This hybrid is identical to Hybrid $H _ { 0 }$ except that $s _ { 1 }$ is sampled to be a random Gaussian vector with parameter ?? for each query. 

2. Query phase: The adversary ?? makes poly(??) many pre-image queries $z \in \mathbb { Z } _ { q } ^ { n }$ . The challenger responds to each query as follows: 

(a) It samples $\boxed { s _ { 1 } \gets \mathcal { D } _ { \mathbb { Z } , \sigma } ^ { 1 \times m / 2 } } .$ 

This hybrid is statistically close to Hybrid $H _ { 0 }$ due to the well-sampledness of preimage property (Definition 3.3); see Claim 3.1. 

Hybrid $H _ { 2 } ;$ : This hybrid is identical to Hybrid $H _ { 1 }$ except that the challenger chooses $A _ { 1 }$ uniformly at random, instead of choosing it using TrapGen. 

1. Setup phase: The adversary ?? sends $1 ^ { n }$ and $1 ^ { m }$ . The challenger selects a random bit $b $ $\{ 0 , 1 \}$ , and proceeds as follows: 

(a) It samples $\bigg | A _ { 1 } \gets \mathbb { Z } _ { q } ^ { n \times m / 2 } \bigg | , ( A _ { 2 } , T _ { A _ { 2 } } ) \gets \mathsf { T r a p } { \mathsf { G e n } ( 1 ^ { n } , 1 ^ { m / 2 } , q ) }$ and sets $\pmb { A } = \left( A _ { 1 } | A _ { 2 } \right)$ . 

This hybrid is statistically close to Hybrid $H _ { 1 }$ due to the well-sampledness of matrix property (Definition 3.2); see Claim 3.2. 

Hybrid $H _ { 3 } { \mathrm { : } }$ : This hybrid is identical to Hybrid $H _ { 2 }$ except that the challenger chooses ?? by adding a uniformly random matrix $S ^ { \prime }$ to ${ \bf A } _ { 2 } R _ { 2 }$ (instead of $A _ { 1 } R _ { 1 } )$ . 

1. Setup phase: The adversary ?? sends 1?? and $1 ^ { m }$ . The challenger selects a random bit $b $ $\{ 0 , 1 \}$ , and proceeds as follows: 

(b) It samples $R _ { 1 } , R _ { 2 } \gets \{ - 1 , 1 \} ^ { m / 2 \times m }$ , sets $R \ = \ \binom { R _ { 1 } } { R _ { 2 } }$ , samples $S _ { 1 } \gets \mathbb { Z } _ { q } ^ { n \times m }$ , and sets ?? = ??1 + ??2??2 . 

This hybrid is statistically close to Hybrid $H _ { 2 }$ due to the leftover-hash lemma (Lemma 3.2); see Claim 3.3. 

Hybrid $H _ { 4 } { \mathrm { : } }$ This hybrid is identical to Hybrid $H _ { 3 }$ except that the challenger samples ?? uniformly random instead of adding ${ A _ { 2 } R _ { 2 } }$ to a uniformly random matrix (this is the same exact distribution for ??). 

1. Setup phase: The adversary ?? sends $1 ^ { n }$ and $1 ^ { m }$ . The challenger selects a random bit $b \gets$ $\{ 0 , 1 \}$ , and proceeds as follows: 

(b) It samples $R _ { 1 } , R _ { 2 } \gets \{ - 1 , 1 \} ^ { m / 2 \times m }$ , sets $\pmb { R } = \binom { \pmb { R } _ { 1 } } { \pmb { R } _ { 2 } }$ and samples $\boxed { S  \mathbb { Z } _ { q } ^ { n \times m } } .$ 

This hybrid is identically to Hybrid $H _ { 3 }$ since the difference is only syntactical; see Claim 3.4. 

Hybrid $H _ { 5 } ;$ : This hybrid is identical to Hybrid $H _ { 4 }$ except that the challenger chooses $\pmb { A } _ { 1 }$ using TrapGen instead of choosing it uniformly at random. 

1. Setup phase: The adversary ?? sends $1 ^ { n }$ and $1 ^ { m }$ . The challenger selects a random bit $b \gets$ {0, 1}, and proceeds as follows: 

(a) It samples $\boxed { ( A _ { 1 } , T _ { { \cal A } _ { 1 } } ) } , ( A _ { 2 } , T _ { { \cal A } _ { 2 } } ) $ TrapGen(1??, 1??/2, ??) and sets $\pmb { A } = \left( A _ { 1 } | A _ { 2 } \right)$ 

This hybrid is statistically close to Hybrid $H _ { 4 }$ due to the well-sampledness of matrix property (Definition 3.2); see Claim 3.5. 

Hybrid $H _ { 6 } { \mathrm { : } }$ : This hybrid is identical to Hybrid $H _ { 5 }$ except that $s _ { 1 }$ is sampled using EnSamplePre for each query instead of a random Gaussian vector. 

2. Query phase: The adversary ?? makes poly(??) many pre-image queries $z \in \mathbb { Z } _ { q } ^ { n }$ . The challenger responds to each query as follows: 

(a) It samples $\pmb { w }  \mathbb { Z } _ { q } ^ { m }$ and computes $\| s _ { 1 } \gets \mathsf { S a m p l e P r e } ( A _ { 1 } , T _ { A _ { 1 } } , \sigma , w ) \| .$ 

This hybrid is statistically close to Hybrid $H _ { 5 }$ due to the well-sampledness of preimage property (Definition 3.3); see Claim 3.6. 

# Analysis

For any adversary ?? and $x \in \{ 0 , \ldots , 6 \}$ , let $p _ { \mathcal { A } , x } \colon  { \mathbb { N } } \to [ 0 , 1 ]$ denote the function such that for all $\lambda \in \mathbb { N } , p _ { \mathcal { A } , x } ( \lambda )$ is the probability that ?? on input $1 ^ { \lambda }$ guesses the challenge bit correctly in the hybrid game Hybrid ??. By definition of the security game and the hybrids, $| p _ { \cdot 4 , 0 } - p _ { \cdot 4 , 6 } | =$ Ad $\mathsf { A d v } _ { \mathsf { L T } , \mathcal { A } } ^ { \mathsf { L H L - T r a p } , q } ( \lambda )$ vLHL-Trap,??LT,?? (??). Therefore, to bound AdvLHL-TLT,?? $\mathsf { A d v } _ { \mathsf { L T } , \mathcal { A } } ^ { \mathsf { L H L - T r a p } , q } ( \lambda )$ rap,??(??), it is sufficient to bound the difference between any two of the above consecutive hybrids. This is done in Claims 3.1–3.6 below. ⊓⊔ 

Claim 3.1: For any adversary ??, there exists a negligible function negl(·) such that for all $\lambda \in \mathbb { N }$ $| p _ { A , 0 } ( \lambda ) - p _ { A , 1 } ( \lambda ) | \le \mathsf { n e g l } ( \lambda )$ . 

Proof: Consider (for contradiction) an adversary ?? that distinguishes between Hybrid 0 and Hybrid 1 with probability $1 / p ( \lambda )$ for some polynomial $p ( \cdot )$ . We use this adversary to design another one ℬ that “breaks” the well-sampledness of preimage property (Definition 3.3). ℬ first executes ?? that outputs $1 ^ { n }$ and $1 ^ { m }$ and ℬ submits the parameters 1?? and $1 ^ { m / 2 }$ as input to its challenger. Then, ℬ gets from its challenger a matrix $\bar { \mathbf { A } } _ { 1 } \in \mathbb { Z } _ { q } ^ { n \times m / 2 }$ . ℬ additionally samples $A _ { 2 } \gets \mathsf { T r a p G e n } ( 1 ^ { n } , 1 ^ { m / 2 } , q )$ and $\pmb { R } \gets \{ - 1 , 1 \} ^ { m \times m }$ , and sets $S = A R$ , where $\pmb { A } = \left( A _ { 1 } | A _ { 2 } \right)$ . The pair (??, ??) is sent to ??. ?? now performs poly (??) many queries of the form $z \in \mathbb { Z } _ { q } ^ { n }$ . For each such query ??, ℬ does the following. It first performs a pre-image query to get $\scriptstyle { s _ { 1 } }$ from the challenger (which is either sampled using SamplePre or randomly from the appropriate Gaussian distribution). ℬ then samples $s _ { 2 } \gets \mathsf { S a m p l e P r e } ( A _ { 2 } , T _ { A _ { 2 } } , \sigma , y )$ for $\pmb { y } ^ { \top } = \pmb { z } ^ { \top } - \pmb { A } _ { 1 } \pmb { s } _ { 1 } ^ { \top }$ . ℬ then sends $\pmb { s } = \left( s _ { 1 } | \pmb { s } _ { 2 } \right)$ to ??. Eventually, ?? outputs a bit $b ^ { \prime }$ and this is the output of ℬ. From the description of ℬ, it is evident that when $s _ { 1 }$ is chosen from SamplePre then the view of $\mathcal { A }$ is identical to Hybrid 0 and when $s _ { 1 }$ is chosen from the appropriate Gaussian distribution then the view of ?? is identical to Hybrid 1. Therefore, the advantage of ℬ is the same as that of ??. ⊓⊔ 

Claim 3.2: For any adversary ??, there exists a negligible function negl(·) such that for all $\lambda \in \mathbb { N }$ , $| p _ { A , 1 } ( \lambda ) - p _ { A , 2 } ( \lambda ) | \le \mathsf { n e g l } ( \lambda )$ . 

Proof: Consider (for contradiction) an adversary ?? that distinguishes between Hybrid 1 and Hybrid 2 with probability $1 / p ( \lambda )$ for some polynomial $p ( \cdot )$ . We use this adversary to design another one ℬ that “breaks” the well-sampledness of matrix property (Definition 3.2). ℬ first executes ?? that outputs $1 ^ { n }$ and $1 ^ { m }$ and ℬ submits the parameters $1 ^ { n }$ and $1 ^ { m / 2 }$ as input to its challenger. Then, ℬ gets from its challenger a matrix $\mathbf { \bar { A } } _ { 1 } \in \mathbb { Z } _ { q } ^ { n \times m / 2 }$ (that is sampled either using TrapGen or uniformly at random). ℬ additionally samples $A _ { 2 } \gets \mathsf { T r a p G e n } ( 1 ^ { n } , 1 ^ { m / 2 } , q )$ and $\pmb { R } \gets \{ - 1 , 1 \} ^ { m \times m }$ , and sets $S = A R ,$ , where $\pmb { A } = \left( \pmb { A } _ { 1 } | \pmb { A } _ { 2 } \right)$ . The pair $( A , S )$ is sent to ??. ?? now performs poly (??) many queries of the form $z \in \mathbb { Z } _ { q } ^ { n }$ . For each such query ??, ℬ does the following. It first samples ??1 ← ??1×??/2ℤ,?? $s _ { 1 } \gets \mathcal { D } _ { \mathbb { Z } , \sigma } ^ { 1 \times m / 2 }$ Z, and then samples $s _ { 2 } \gets 5 a m p l e P r e ( A _ { 2 } , T _ { A _ { 2 } } , \sigma , y )$ for $\pmb { y } ^ { \top } = \pmb { z } ^ { \top } - \pmb { A } _ { 1 } \pmb { s } _ { 1 } ^ { \top }$ . ℬ then sends $\pmb { s } = \left( s _ { 1 } | \pmb { s } _ { 2 } \right)$ to ${ \mathcal { A } } .$ . Eventually, ?? outputs a bit $b ^ { \prime }$ and this is the output of ℬ. From the description of ℬ, it is evident that when $\pmb { A } _ { 1 }$ is chosen from TrapGen then the view of ?? is identical to Hybrid 1 and when $A _ { 1 }$ is chosen from the uniform distribution then the view of ?? is identical to Hybrid 2. Therefore, the advantage of ℬ is the same as that of ??. ⊓⊔ 

Claim 3.3: For any adversary ??, there exists a negligible function negl(·) such that for all $\lambda \in \mathbb { N }$ , $| p _ { \mathcal { A } , 2 } - p _ { \mathcal { A } , 3 } | \leq \mathsf { n e g l } ( \lambda )$ . 

Proof: Consider (for contradiction) an adversary ?? that distinguishes between Hybrid 2 and Hybrid 3 with probability $1 / p ( \lambda )$ for some polynomial $p ( \cdot )$ . We use this adversary to design another one ℬ that “breaks” the leftover hash lemma (Lemma 3.2). ℬ first executes ?? that outputs $1 ^ { n }$ and $1 ^ { m }$ and so ℬ will break the leftover hash lemma with parameters as in Lemma 3.2. Then, ℬ gets from its challenger a pair of matrices $( A _ { 1 } , S _ { 1 } )$ , where $A _ { 1 } \gets \mathbb { Z } _ { q } ^ { n \times m / 2 }$ and $S _ { 1 } \in \mathbb { Z } _ { q } ^ { n \times m }$ is either $S _ { 1 } = A _ { 1 } R _ { 1 }$ for $\pmb { R } _ { 1 }  \{ - 1 , 1 \} ^ { m / 2 \times m } \ \mathrm { o r } \ \pmb { S } _ { 1 }  \mathbb { Z } _ { q } ^ { n \times m }$ . ℬ then samples $A _ { 2 } \gets \mathsf { T r a p G e n } ( 1 ^ { n } , 1 ^ { m / 2 } , q )$ （2 and $R _ { 2 } \gets \{ - 1 , 1 \} ^ { m / 2 \times m }$ , and sets $S = S _ { \mathrm { 1 } } { + } A _ { \mathrm { 2 } } R _ { \mathrm { 2 } }$ . The pair $( A , S )$ is sent to $A . A$ now performs poly(??) many queries of the form $z \in \mathbb { Z } _ { q } ^ { n }$ . For each such query ??, ℬ does the following. It first samples $s _ { 1 } \gets \mathcal { D } _ { \mathbb { Z } , \sigma } ^ { 1 \times m / 2 }$ and then samples $s _ { 2 } \gets \mathsf { S a m p l e P r e } ( A _ { 2 } , T _ { A _ { 2 } } , \sigma , y )$ for $\pmb { y } ^ { \top } = \pmb { z } ^ { \top } - \pmb { A } _ { 1 } \pmb { s } _ { 1 } ^ { \top }$ . ℬ then sends $\pmb { s } = \left( s _ { 1 } | \pmb { s } _ { 2 } \right)$ to ??. Eventually, ?? outputs a bit ??′ and this is the output of ℬ. From the description of $B .$ , it is evident that when $S _ { 1 } = A _ { 1 } R _ { 1 }$ then the view of ?? is identical to Hybrid 2 and when $S _ { 1 }$ is chosen from the uniform distribution then the view of ?? is identical to Hybrid 3. Therefore, the advantage of ℬ is the same as that of ??. ⊓⊔ 

Claim 3.4: For any adversary ?? and any $\lambda \in \mathbb { N } , p _ { A , 3 } ( \lambda ) = p _ { A , 4 } ( \lambda )$ . 

Proof: The difference between the two hybrids is merely syntactical. Whether we sample ?? uniformly at random from $\mathbb { Z } _ { q } ^ { n \times m }$ or by adding a uniformly random matrix from $\mathbb { Z } _ { q } ^ { n \times m }$ to $A _ { 2 } R _ { 2 }$ results with an independent uniformly random matrix. ⊓⊔ 

Claim 3.5: For any adversary ??, there exists a negligible function negl(·) such that for all $\lambda \in \mathbb { N }$ $| p _ { A , 4 } ( \lambda ) - p _ { A , 5 } ( \lambda ) | \le \mathsf { n e g l } ( \lambda )$ . 

Proof: The proof of this claim is similar to the proof of Claim 3.2. 

Claim 3.6: For any adversary ??, there exists a negligible function negl(·) such that for all $\lambda \in \mathbb { N }$ , $| p _ { A , 5 } ( \lambda ) - p _ { A , 6 } ( \lambda ) | \le \mathsf { n e g l } ( \lambda )$ . 

Proof: The proof of this claim is similar to the proof of Claim 3.1. 

# 3.2.2 Learning With Errors

Assumption 1 (Learning With Errors (LWE) [Reg05]): For a security parameter $\lambda \in \mathbb { N }$ , let $n \colon \mathbb { N } \to \mathbb { N } , q \colon \mathbb { N } \to \mathbb { N }$ , and $\sigma \colon  { \mathbb { N } } \to  { \mathbb { R } } ^ { + }$ be functions of ??. The Learning with Errors (LWE) assumption $\mathsf { L W E } _ { n , q , \sigma }$ , parametrized by $n = n ( \lambda ) , q = q ( \lambda ) , \sigma = \sigma ( \lambda )$ , states that for any PPT adversary ??, there exists a negligible function negl(·) such that for any $\lambda \in \mathbb { N }$ , 

$$
\mathsf {A d v} _ {\mathcal {A}} ^ {\mathsf {L W E} _ {n, q, \sigma}} (\lambda) \triangleq \left| \operatorname * {P r} \left[ 1 \leftarrow \mathcal {A} ^ {\mathcal {O} _ {1} ^ {s} (\cdot)} (1 ^ {\lambda}) \mid s \leftarrow \mathbb {Z} _ {q} ^ {n} \right] - \operatorname * {P r} \left[ 1 \leftarrow \mathcal {A} ^ {\mathcal {O} _ {2} (\cdot)} (1 ^ {\lambda}) \right] \right| \leq \mathsf {n e g l} (\lambda),
$$

where the oracles $\mathcal { O } _ { 1 } ^ { s } ( \cdot )$ and $\mathcal { O } _ { 2 } ( \cdot )$ are defined as follows: $\mathcal { O } _ { 1 } ^ { s } ( \cdot )$ has $\pmb { { s } } \in \mathbb { Z } _ { q } ^ { n }$ hardwired, and on each query it chooses $\mathbf { \sigma } _ { a } \gets \mathbb { Z } _ { q } ^ { n } , e \gets \mathcal { D } _ { \mathbb { Z } , \sigma }$ and outputs $( \mathbf { 4 } , s \mathbf { 4 } ^ { \top } + e$ mod $q )$ , and $\mathcal { O } _ { 2 } ( \cdot )$ on each query chooses $\mathbf { \Delta } a \gets \mathbb { Z } _ { q } ^ { n } , u \gets \mathbb { Z } _ { q }$ and outputs $( \pmb { a } , u )$ . 

Regev [Reg05] showed that if there exists a PPT adversary that can break the LWE assumption, then there exists a PPT quantum algorithm that can solve some hard lattice problems in the worst case. Given the current state of the art of lattice problems [MR04, Reg05, GPV08, Pei09, BLP+13, MP13], the LWE assumption is believed to be true for any polynomial $n ( \cdot )$ and any functions $q ( \cdot ) , \sigma ( \cdot )$ such that for all $\lambda \in \mathbb { N } , n = n ( \lambda ) , q = q ( \lambda ) , \sigma = \sigma ( \lambda )$ satisfy the following constraints: 

$$
2 \sqrt {n} <   \sigma <   q <   2 ^ {n}, \quad n \cdot q / \sigma <   2 ^ {n ^ {\epsilon}}, \quad \mathrm{and} 0 <   \epsilon <   1 / 2
$$

# 3.3 The Notion of ????-?????? for Linear Secret Sharing Schemes

A ciphertext-policy attribute-based encryption (CP-ABE) scheme $\mathsf { C P \mathrm { - } A B E } = ( \mathsf { S e t u p } , \mathsf { K e y G e n } _ { \mathrm { : } }$ , Enc, Dec) for access structures captured by linear secret sharing schemes (LSSS) over some finite field $\mathbb { Z } _ { q }$ with $q = q ( \lambda )$ consists of four procedures with the following syntax. 

– $\mathsf { S e t u p } ( 1 ^ { \lambda } , \mathbb { U } ) \mapsto ( \mathsf { P K } , \mathsf { M S K } )$ : The setup algorithm takes in the security parameter ?? in unary and attribute universe description ??, and outputs public parameters PK and a master secret key MSK. We assume that PK includes the description of the attribute universe ??. 

$- \mathsf { K e y G e n } ( \mathsf { M S K } , U ) \mapsto \mathsf { S K }$ : The key generation algorithm takes as input the master secret key MSK and a set of attributes $U \subseteq \mathbb { U } ,$ , and outputs a private key SK. We assume that the secret key implicity contains the attribute set ?? . 

$\mathbf { \Sigma } - \mathsf { E n c } ( \mathsf { P K } , \mathsf { m s g } , ( M , \rho ) ) \mapsto \mathsf { C T }$ : The encryption algorithm takes in the public parameters PK, a message msg, and an LSSS access policy $( M , \rho )$ such that ?? is a matrix over $\mathbb { Z } _ { q }$ and $\rho$ is a row-labeling function that assigns to each row of ?? an attribute in ??. The algorithm outputs a ciphertext CT. We assume that the ciphertext implicitly contains $( M , \rho )$ . 

$\mathbf { \Sigma } - \mathsf { D e c } ( \mathsf { P K } , \mathsf { C T } , \mathsf { S K } ) \mapsto \mathsf { m s g } ^ { \prime }$ : The decryption algorithm takes in the public parameters PK, a ciphertext CT generated with respect to some LSSS access policy $( M , \rho )$ , and a secret key SK for some set of attributes $U \subset \mathbb { U }$ . It outputs a message msg′ when the attributes in ?? satisfies the LSSS access policy $( M , \rho )$ , i.e., when the vector $( 1 , 0 , \ldots , 0 )$ lies in the linear span of those rows of the access matrix ?? which are mapped by $\rho$ to some attribute in ?? . Otherwise, decryption fails. 

Correctness: A CP-ABE scheme for LSSS-realizable access structures is said to be correct if for every $\lambda \in \mathbb N$ , every attribute universe ??, every message msg, every LSSS access policy $( M , \rho )$ , and every subset of attributes $U \subseteq \mathbb { U }$ which satisfy the access policy, it holds that 

$$
\Pr \left[ \begin{array}{c} (\text {PK}, \text {MSK}) \leftarrow \text {Setup} (1 ^ {\lambda}, \mathbb {U}) \\ \text {SK} \leftarrow \text {KeyGen} (\text {MSK}, U) \\ \text {CT} \leftarrow \text {Enc} (\text {PK}, \text {msg}, (\boldsymbol {M}, \rho)) \\ \text {msg} ^ {\prime} = \text {Dec} (\text {PK}, \text {CT}, \text {SK}) \end{array} \right] = 1.
$$

Security: We start by defining the selective notion of security for CP-ABE for LSSS-realizable access structures by the following game between a challenger and an attacker. 

Setup Phase: The adversary receives the security parameter $1 ^ { \lambda }$ and commits on an LSSS access policy $( M , \rho )$ . The challenger runs the Setup algorithm and gives the public parameters, PK, to the adversary. 

Key Query Phase 1: The adversary makes a polynomial number of secret key queries to the challlenger. For each secrey key query the adversary sends some set of attributes $U \subseteq \mathbb { U }$ with the restriction that ?? does not satisfy the policy $( M , \rho )$ . The challenger replies with the corresponding secret key $\mathsf { S K } \gets \mathsf { K e y G e n } ( \mathsf { M S K } , U )$ . 

Challenge Phase: The challenger chooses a random bit $b \gets \{ 0 , 1 \}$ and encrypts ?? w.r.t. the committed policy $( M , \rho )$ as $\mathsf { C T } \gets \mathsf { E n c } ( \mathsf { P K } , b , ( M , \rho ) )$ . The ciphertext CT is given to the adversary. 

Key Query Phase 2: This phase proceeds in the same way as phase 1. 

Guess: The adversary eventually outputs a guess $b ^ { \prime }$ of ??. 

The advantage of an adversary ?? in this game is defined as: 

$$
\operatorname{Adv} _ {\mathcal {A}} ^ {\text { CP - ABE,SEL - CPA }} (\lambda) \triangleq \left| \operatorname * {P r} [ b = b ^ {\prime} ] - 1 / 2 \right|.
$$

Definition 3.4 (Selective security for CP-ABE for LSSS): A CP-ABE scheme for LSSSrealizable access structures is selectively secure if for any PPT adversary ?? there exists a negligible function negl(·) such that for all $\lambda \in \mathbb { N }$ , we have $\mathsf { A d v } _ { \mathcal { A } } ^ { \mathsf { C P - A B E , S E L - C P A } } ( \lambda ) \leq \mathsf { n e g l } ( \lambda )$ . 

We also define a relaxed notion of selective security for CPABE schemes for LSSS-realizable access structures. We call this new notion “selective security under linear independence restriction”. In this notion, we modify the Key Query Phases in the above game as follows: 

Relaxed Key Query Phases: The adversary makes a polynomial number of secret key queries to the challenger. For each secret key query the adversary sends some set of attributes $U \subseteq \mathbb { U }$ with the restriction that ?? does not satisfy the policy $( M , \rho )$ and moreover, the rows of the access matrix ?? labeled by attributes in ?? , i.e. the rows of ?? having indices in $\rho ^ { - 1 } ( U )$ must be linearly independent. The challenger replies with the corresponding secret key $\mathsf { S K } \gets \mathsf { K e y G e n } ( \mathsf { M S K } , U )$ . 

We define the advantage of an adversary ?? in this game as: 

$$
\operatorname{Adv} _ {\mathcal {A}} ^ {\text { CP - ABE,SEL - LI - CPA }} (\lambda) \triangleq \left| \operatorname * {P r} [ b = b ^ {\prime} ] - 1 / 2 \right|.
$$

Definition 3.5 (Selective security under linear independence restriction for CP-ABE for LSSS): A CP-ABE scheme for LSSS-realizable access structures is selectively secure under linear independence restriction if the advantage $\mathsf { A d v } _ { \mathcal { A } } ^ { \mathsf { C P - A B E , S E L - L I - C P A } } ( \lambda )$ of any PPT adversaries ?? in the above modified game is at most negligible. 

# 3.4 The Notion of ????-?????? for Linear Secret Sharing Schemes

A multi-authority attribute-based encryption (MA-ABE) system $\mathsf { M A } { \mathsf { A } } { \mathsf { B } } { \mathsf { E } } = ( { \mathsf { G l o b a l } } { \mathsf { S e t u p } } ,$ , AuthSetup, KeyGen, Enc, Dec) for access structures captured by linear secret sharing schemes LSSS over some finite field $\mathbb { Z } _ { q }$ with $q = q ( \lambda )$ consists of five procedures with the following syntax. We denote by ???? the authority universe and by ??ℐ?? the universe of global identifiers of the users. Additionally, we assume that each authority controls just one attribute, and hence we would use the words ‘authority" and ‘attribute" interchangeably. This definition naturally generalizes to the situation in which each authority can potentially control an arbitrary number of attributes (see [RW15]). 

– GlobalSetup $( 1 ^ { \lambda } ) \mapsto { \mathsf { G P } }$ : The global setup algorithm takes in the security parameter ?? in unary and outputs the global public parameters GP for the system. We assume that GP includes the descriptions of the universe of attribute authorities ???? and universe of the global identifiers of the users ??ℐ??. 

$- \mathsf { A u t h S e t u p } ( \mathsf { G P } , u ) \mapsto ( \mathsf { P K } _ { u } , \mathsf { S K } _ { u } )$ : The authority $u \in \mathcal { A } \mathcal { U }$ calls the authority setup algorithm during its initialization with the global parameters GP as input and receives back its public and secret key pair $\mathsf { P K } _ { u } , \mathsf { S K } _ { u }$ . 

$- \mathsf { K e y G e n } ( \mathsf { G P } , \mathsf { G I D } , \mathsf { S K } _ { u } ) \mapsto \mathsf { S K } _ { \mathsf { G I D } , u } \ :$ : The key generation algorithm takes as input the global parameters GP, a user’s global identifier $\mathsf { G l D } \in \mathcal { G T D }$ , and a secret key $\mathsf { S K } _ { u }$ of an authority $u \in \mathcal { A U }$ . It outputs a secret key $\mathsf { S K } _ { \mathsf { G I D } , u }$ for the user. 

– $\mathsf { - } \mathsf { E n c } ( \mathsf { G P } , \mathsf { m s g } , ( M , \rho ) , \{ \mathsf { P K } _ { u } \} ) \mapsto \mathsf { C T }$ : The encryption algorithm takes in the global parameters GP, a message msg, an LSSS access policy $( M , \rho )$ such that ?? is a matrix over $\mathbb { Z } _ { q }$ and $\rho$ is a row-labeling function that assigns to each row of ?? an attribute/authority in ${ \mathcal { A } } { \mathcal { U } } ,$ and the set $\{ \mathsf { P K } _ { u } \}$ of public keys for all the authorities in the range of $\rho .$ . It outputs a ciphertext CT. We assume that the ciphertext implicitly contains $( M , \rho )$ . 

$- \mathsf { D e c } ( \mathsf { G P } , \mathsf { C T } , \{ \mathsf { S K } _ { \mathsf { G P } , u } \} ) \mapsto \mathsf { m s g } ^ { \prime }$ : The decryption algorithm takes in the global parameters GP, a ciphertext CT generated with respect to some LSSS access policy $( M , \rho )$ , and a collection of keys $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \}$ corresponding to user ID-attribute pairs $( \mathsf { G } | \mathsf { D } , U )$ possessed by a user with global identifier GID. It outputs a message $\mathsf { m s g ^ { \prime } }$ when the collection of attributes associated with the secret keys $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \}$ satisfies the LSSS access policy $( M , \rho )$ , i.e., when the vector $( 1 , 0 , \ldots , 0 )$ is contained in the linear span of those rows of ?? which are mapped by $\rho$ to some attribute/authority $u \in \mathcal { A } \mathcal { U }$ such that the secret key $\mathsf { S K } _ { \mathsf { G I D } , u }$ is possessed by the user with global identifier GID. Otherwise, decryption fails. 

Correctness: An MA-ABE scheme for LSSS-realizable access structures is said to be correct if for every $\lambda \in \mathbb { N } ,$ , every message msg, and $\mathsf { G l D } \in \mathcal { G T D }$ , every LSSS access policy $( M , \rho )$ , and every subset of authorities $U \subseteq A u$ controlling attributes which satisfy the access structure it holds that 

$$
\Pr \left[ \begin{array}{c} \mathrm{GP} \leftarrow \text {GlobalSetup} (1 ^ {\lambda}) \\ \forall u \in U: \mathrm{PK} _ {u}, \mathrm{SK} _ {u} \leftarrow \text {AuthSetup} (\mathrm{GP}, u) \\ \text {msg} ^ {\prime} = \text {msg} | \forall u \in U: \mathrm{SK} _ {\mathrm{GID}, u} \leftarrow \text {KeyGen} (\mathrm{GP}, \mathrm{GID}, \mathrm{SK} _ {u}) \\ \text {CT} \leftarrow \text {Enc} (\mathrm{GP}, \text {msg}, (\boldsymbol {M}, \rho), \{\mathrm{PK} _ {u} \}) \\ \text {msg} ^ {\prime} = \text {Dec} (\mathrm{GP}, \text {CT}, \{\mathrm{SK} _ {\mathrm{GID}, u} \} _ {u \in U}) \end{array} \right] = 1.
$$

Security: We follow Rouselakis and Waters [RW15] and define static security for multiauthority CP-ABE systems for LSSS-realizable access structures by the following game between a challenger and an attacker. Here, all queries done by the attacker are sent to the challenger immediately after seeing the global public parameters. We also allow the adversary to corrupt (and thus fully control) a certain set of authorities chosen after seeing the global public parameters and that set of corrupted authorities remains the same until the end of the game. 

The game consists of the following phases: 

Global setup: The challenger calls GlobalSetup(1??) to get and send the global public parameters $\mathsf { G P }$ to the attacker. 

Adversary’s queries: The adversary responds with: 

(a) A set $\mathcal { C } \subset A u$ of corrupt authorities and their respective public keys $\{ \mathsf { P K } _ { u } \} _ { u \in \mathcal { C } }$ , which it might have created in a malicious way. 

(b) A set $\mathcal { N } \subset \mathcal { A } \mathcal { U }$ of non-corrupt authorities, ${ \mathrm { i . e . , ~ } } { \mathcal { C } } \cap { \mathcal { N } } = \emptyset$ , for which it requests the public keys. 

(c) A set $\mathcal { Q } = \{ ( \mathsf { G } \mathsf { I D } , U ) \}$ of secret key queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct and each $U \subset { \mathcal { N } }$ . 

(d) A challenge LSSS access policy $( M , \rho )$ with $\rho$ labeling each row of ?? with authorities/attributes in $( { \mathcal { C } } \cup { \mathcal { N } } )$ subject to the restriction that for each pair $( \mathsf { G l D } , U ) \in \mathcal { Q } .$ , the rows of ?? labeled by authorities/attributes in $( \mathcal { C } \cup U )$ are unauthorized with respect to $( M , \rho )$ . 

Challenger’s replies: The challenger flips a random coin $b \gets \{ 0 , 1 \}$ and replies with the following: 

(a) The public keys $\mathsf { P K } _ { u } \gets \mathsf { A u t h S e t u p } ( \mathsf { G P } , u )$ for all $u \in { \mathcal { N } } .$ . 

(b) The secret keys $\mathsf { S K } _ { \mathsf { G I D } , u } \gets \mathsf { K e y G e n } ( \mathsf { G P } , \mathsf { G I D } , \mathsf { S K } _ { u } )$ for all $( \mathsf { G I D } , U ) \in \mathcal { Q } , u \in U$ 

(c) The challenge ciphertext $\mathsf { C 7 } \gets \mathsf { E n c } ( \mathsf { G P } , b , ( M , \rho ) , \{ \mathsf { P K } _ { u } \} _ { u \in \mathcal { C } \cup \mathcal { N } } ) .$ 

Guess: The adversary outputs a guess ??′ for ??. 

The advantage of an adversary ?? in this game is defined as: 

$$
\operatorname{Adv} _ {\mathcal {A}} ^ {\text { MA - ABE,ST - CPA }} (\lambda) \triangleq \left| \operatorname * {P r} [ b = b ^ {\prime} ] - 1 / 2 \right|.
$$

Definition 3.6 (Static security for MA-ABE for LSSS): A MA-ABE scheme for LSSSrealizable access structures is statically secure if for any PPT adversary ?? there exists a negligible function negl(·) such that for all $\lambda \in \mathbb { N }$ , we have $\mathsf { A d v } _ { \mathcal { A } } ^ { \mathsf { M A - A B E , S T - C P A } } ( \lambda ) \leq \mathsf { n e g l } ( \lambda )$ . 

Analogously to our CP-ABE definition, we also define a relaxed notion of static security, which we call the “static security under linear independence restriction”. In this notion, we modify the Item (d) in the above game as follows: 

Relaxed Item (d): A challenge LSSS access policy $( M , \rho )$ with $\rho$ labeling the rows of ?? with authorities/attributes in $( { \mathcal { C } } \cup { \mathcal { N } } )$ subject to the restriction that for all pairs $( \mathsf { G l D } , U ) \in \mathcal { Q } .$ , the rows of ?? labeled by authorities/attributes in $( { \mathcal { C } } \cup U )$ are unauthorized with respect to $( M , \rho )$ , and moreover, the rows of ?? labeled by the authorities/attributes in $( { \mathcal { C } } \cup U ) , i . e .$ , the rows of ?? having indices in $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ are linearly independent. 

We define the advantage of an adversary ?? in this game as: 

$$
\operatorname{Adv} _ {\mathcal {A}} ^ {\text { MA - ABE,ST - LI - CPA }} (\lambda) \triangleq \left| \operatorname * {P r} [ b = b ^ {\prime} ] - 1 / 2 \right|.
$$

Definition 3.7 (Static security under linear independence restriction for MA-ABE for LSSS): An MA-ABE scheme for LSSS-realizable access structures is statically secure under linear independence restriction if the advantage $\mathsf { A d v } _ { \mathcal { A } } ^ { \mathsf { M A - A B E , S T - L I - C P A } } ( \lambda )$ of any PPT adversaries ?? in the above modified game is at most negligible. 

Remark 3.1 (Static security (under linear independence restriction) of MA-ABE for LSSS in the Random Oracle Model): We additionally consider the aforementioned notions of security in the random oracle model. In this context, we assume a global hash function H published as part of the global public parameters and accessible by all the parties in the system. In the security proof, we will model H as a random oracle programmed by the challenger. In the security game, therefore, we let the adversary ?? submit a collection of H-oracle queries to the challenger immediately after seeing the global public parameters, along with all the other queries it makes in the static security (under linear independence restriction) game as described above. 

# 4 Linear Secret Sharing Schemes with Linear Independence

In this section, we first provide the necessary definitions and properties of linear secret sharing schemes. Then, we present a new linear secret sharing scheme for all non-monotone access structures realizable by ${ \mathsf { N C } } ^ { 1 }$ circuits. This new secret sharing scheme has some interesting properties which we crucially utilize while designing our CP-ABE scheme for all ${ \mathsf { N C } } ^ { 1 }$ circuits under the LWE assumption. Finally, we state and prove an extension of the zero-out lemma [RW15, Lemma 1]. The role of this lemma in the security proof of our MA-ABE scheme is analogous to [RW15, Lemma 1] in the security proof of their proposed MA-ABE construction. Along the way, we also identify an important gap in the proof of [RW15, Lemma 1] and provide a fix. 

# 4.1 Background on Linear Secret Sharing Schemes

A secret sharing scheme consists of a dealer who holds a secret and a set of ?? parties. Informally, the dealer “splits” the secret into “shares” and distributes them among the parties. Subsets of parties which are “authorized” should be able to jointly recover the secret while others should not. The description of the set of authorized sets is called the access structure. 

Definition 4.1 (Access Structures): An access structure on ?? parties associated with numbers in [??] is a set ${ \mathbb { A } } \subseteq 2 ^ { [ n ] } \setminus \emptyset$ of non-empty subsets of parties. The sets in ?? are called the authorized sets and the sets not in ?? are called the unauthorized sets. An access structure is called monotone if $\forall B , C \in 2 ^ { [ n ] } { \mathrm { ~ i f ~ } } B \in { \mathbb { A } }$ and $B \subseteq C$ , then $C \in \mathbb { A }$ . 

A secret sharing scheme for a monotone access structure $\mathbb { A }$ is a randomized algorithm that on input a secret ?? outputs ?? shares $\mathsf { s h } _ { 1 } , \ldots , \mathsf { s h } _ { n }$ such that for any $A \in \mathbb { A }$ the shares $\{ { \sf s h } _ { i } \} _ { i \in A }$ determine ?? and other sets are independent of ?? (as random variables). 

Non-monotone secret sharing: A natural generalization of the above notion that captures all access structures (rather than only monotone ones) is called non-monotone secret sharing. Concretely, a non-monotone secret sharing scheme for an access structure ?? is a randomized algorithm that on input a secret ?? outputs 2?? shares viewed as ?? pairs $( \mathsf { s h } _ { 1 , 0 } , \mathsf { s h } _ { 1 , 1 } ) , \hdots , ( \mathsf { s h } _ { n , 0 } , \mathsf { s h } _ { n , 1 } )$ such that for any $A \in \mathbb { A }$ the shares $\{ \mathsf { s h } _ { i , 1 } \} _ { i \in A } \cup \{ \mathsf { s h } _ { i , 0 } \} _ { i \notin A }$ determine ?? and other sets are independent of ??. 

We will be interested in a subset of all (non-monotone) secret sharing schemes where the reconstruction procedure is a linear function of the shares [KW93]. These are known as linear (non-monotone) secret sharing schemes. 

Definition 4.2 (Linear (non-monotone) secret sharing schemes): Let $q \in \mathbb { N }$ be a prime power and [??] be a set of parties. A non-monotone secret-sharing scheme ?? with domain of secrets $\mathbb { Z } _ { q }$ realizing access structure ?? on parties [??] is linear over $\mathbb { Z } _ { q }$ if 

1. Each share $\mathsf { s h } _ { i , b }$ for $i \in [ n ]$ and $b \in \{ 0 , 1 \}$ of a secret $z \in \mathbb { Z } _ { q }$ forms a vector with entries in $\mathbb { Z } _ { q }$ 

2. There exists a matrix $\dot { M } \in \mathbb { Z } _ { q } ^ { \ell \times d }$ , called the share-generating matrix, and a function $\rho \colon [ \ell ] $ [2??], that labels the rows of ?? with a party index from [??] or its corresponding negation, represented as another party index from $\{ n + 1 , \ldots , 2 n \}$ , which satisfy the following: During the generation of the shares, we consider the vector $\pmb { v } = ( z , r _ { 2 } , . . . , r _ { d } ) \in \mathbb { Z } _ { q } ^ { d } ,$ . Then the vector of ℓ shares of the secret ?? according to ?? is equal to $\mathbf { s } \mathbf { h } = \pmb { M } \cdot \pmb { v } ^ { \top } \in \mathbb { Z } _ { q } ^ { \ell \times 1 }$ . For $i \in [ n ]$ and $b \in \{ 0 , 1 \}$ , the share $\mathbf { s h } _ { i , b }$ consists of all $\mathsf { \pmb { s h } } _ { j }$ values for which $\rho ( j ) = n \cdot ( 1 - b ) + i$ (so the first ?? shares correspond to the “1 shares” and the last ?? shares correspond to the “0 shares”). We will be referring to the pair $( M , \rho )$ as the LSSS policy of the access structure ??. 

It is well known that the above method of sharing a secret satisfies the desired correctness and security of a non-monotone secret sharing scheme as defined above $( \mathrm { e . g . , ~ [ K W 9 3 ] ) }$ . For an LSSS policy $( M , \rho )$ , where $M \ \in \ \mathbb { Z } _ { q } ^ { \ell \times d }$ and $\rho \colon [ \ell ] \  \ [ 2 n ]$ , and a set of parties $S \subseteq [ n ]$ , let $\widehat { S } \ = \ S \cup \{ i \in \{ n + 1 , \ldots , 2 n \} \mid i - n \not \in S \} \ \subset \ [ 2 n ]$ . We denote $M _ { \widehat { S } }$ the submatrix of ?? that consists of all the rows of ?? that “belong” to ?? according to $\rho \ { \mathrm { ( i . e . } }$ ̂︀, rows ?? for which $\rho ( j ) \in \widehat { S } )$ . 

??−1 Correctness means that if $S \subseteq [ n ]$ is authorized, the vector $( 1 , \overbrace { 0 , \ldots , 0 } ) \in \mathbb { Z } _ { q } ^ { d }$ is in the span of the rows of $M _ { \widehat { S } }$ . Security means that if $S \subseteq [ n ]$ is unauthorized, the vector $( 1 , 0 , \ldots , 0 )$ is not in ̂︀the span of the rows of $M _ { \widehat { S } }$ . Also, in the unauthorized case, there exists a vector $\pmb { d } \in \mathbb { Z } _ { q } ^ { d } ,$ , such that its first component $d _ { 1 } = 1$ and $\pmb { M } _ { \widehat { S } } \pmb { d } ^ { \top } = \mathbf { 0 }$ , where 0 is the all 0 vector. 

{0, 1}-LSSS: A special subset of all linear secret sharing schemes are ones where the reconstruction coefficients are always binary $\mathrm { \Delta [ B G G ^ { + } 1 8 }$ , Definition 4.13]. We call such LSSS a {0, 1}-LSSS. This property of LSSS secret sharing schemes was recently formally defined by $\mathrm { [ B G G ^ { + } 1 8 ] }$ . They observed that a well-known construction by Lewko and Waters [LW11a] actually results with an LSSS with this property for all access structures in ${ \mathsf { N C } } ^ { 1 }$ . 

On sharing vectors: The above sharing and reconstruction methods directly extend to sharing a vector $z \in \mathbb { Z } _ { q } ^ { m }$ of dimension $m \in \mathbb { N }$ rather than just scalars. 

# 4.2 Our Non-Monotone Linear Secret Sharing Scheme for $\mathbf { N C ^ { 1 } }$

We introduce a new non-monotone linear secret sharing scheme for all access structures that can be described by ${ \mathsf { N C } } ^ { 1 }$ circuits. The new scheme has some useful properties for us which we summarize next: 

– The entries in the corresponding policy matrix are small, i.e., coming from $\{ - 1 , 0 , 1 \}$ . 

– Reconstruction of the secret can be done by small coefficients, i.e., coming from {0, 1}. 

– The rows of the corresponding policy matrix that correspond to an unauthorized set are linearly independent. 

Remark 4.1: Let us mention that the well-known construction of Lewko and Waters [LW11a] actually results with an LSSS with these properties for all access structures described by DNF formulas. This was recently observed by $[ \mathrm { A B N ^ { + } 2 1 } ]$ . As opposed to our construction, this construction is a monotone LSSS, not a non-monotone one. 

The construction: We are given an access structure ?? described by an ${ \mathsf { N C } } ^ { 1 }$ circuit. This circuit can be described by a Boolean formula of logarithmic depth that consists of (fan-in 2) AND, OR, and (fan-in 1) NOT gates. We further push the NOT gates to the leaves using De Morgan laws, and from now on we assume that internal nodes only constitute of OR and AND gates and leaves are labeled either by variables or their negations. In other words, we assume that we are given a monotone Boolean formula consisting only of AND and OR gates. We would like to highlight that even if we are starting off with a monotone Boolean formula, the LSSS secret sharing scheme we are going to construct would be a non-monotone one. More precisely, the algorithm associates with each input variable $x _ { i }$ of the monotone Boolean formula two vector shares $\mathsf { s h } _ { i , 0 }$ and $\mathsf { s h } _ { i , 1 }$ . This is done in a recursive fashion starting from the root by associating with each internal wire ?? two labels ${ \pmb w } _ { 1 }$ and $\pmb { w } _ { 0 }$ (and the labels of the leaves correspond to the shares). The labels of the root ?? are $\pmb { w } _ { 1 } = ( 1 , 0 , \dots , 0 )$ and ${ \pmb w } _ { 0 } = ( 0 , 1 , 0 , \dots , 0 )$ , both of which are of dimension $\tilde { k } \triangleq k + 2$ , where ?? is the number of gates in the formula. We maintain a global counter variable ?? which is initialized to 2 and is increased by one after labeling each gate. We shall traverse the tree from top (root) to bottom (leaves) and within a layer from left to right. Consider a gate whose output wire ?? labels are $_ { w _ { 1 } , w _ { 0 } }$ and denote its children wires, ?? and $v ,$ , with corresponding labels (to be assigned) ${ \mathbf { } } { \mathbf { } } { \mathbf { } } u _ { 1 } , { \mathbf { } } u _ { 0 }$ and ${ \boldsymbol { v } } _ { 1 } , { \boldsymbol { v } } _ { 0 }$ , respectively. The assignment is done as follows, depending on the type of the gate connecting ?? and ?? to ??: 

AND gate: $\begin{array} { r } { \pmb { u } _ { 1 } = 0 ^ { c } \| 1 \| 0 ^ { \tilde { k } - c - 1 } , \quad \pmb { u } _ { 0 } = \pmb { w } _ { 0 } , \quad \pmb { v } _ { 1 } = \pmb { w } _ { 1 } - \pmb { u } _ { 1 } , \quad \pmb { v } _ { 0 } = \pmb { w } _ { 0 } - \pmb { u } _ { 1 } . } \end{array}$ 

$\begin{array} { r } { \mathrm { O R \ g a t e } ; \ u _ { 1 } = w _ { 1 } , \quad u _ { 0 } = 0 ^ { c } \| 1 \| 0 ^ { k - c - 1 } , \quad v _ { 1 } = w _ { 1 } - u _ { 0 } , \quad v _ { 0 } = w _ { 0 } - u _ { 0 } . } \end{array}$ 

An example: Consider the monotone Boolean formula $( A \land B ) \lor ( C \land D )$ . The 1-label of the root is $( 1 , 0 , 0 , 0 , 0 )$ and the 0-label is (0, 1, 0, 0, 0). The 1-label of the left child of the OR gate is (1, 0, 0, 0, 0) and the 0-label is (0, 0, 1, 0, 0). The 1-label of the right child of the OR gate is $( 1 , 0 , - 1 , 0 , 0 )$ and the 0-label is $( 0 , 1 , - 1 , 0 , 0 )$ . Therefore, the resulting policy is 

$$
\boldsymbol {M} = \begin{array}{c} A _ {1} \\ A _ {0} \\ B _ {1} \\ B _ {0} \\ C _ {1} \\ C _ {0} \\ D _ {1} \\ D _ {0} \end{array} \left( \begin{array}{c c c c c} 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & - 1 & 0 \\ 0 & 0 & 1 & - 1 & 0 \\ 0 & 0 & 0 & 0 & 1 \\ 0 & 1 & - 1 & 0 & 0 \\ 1 & 0 & - 1 & 0 & - 1 \\ 0 & 1 & - 1 & 0 & - 1 \end{array} \right)
$$

The following lemma follows by induction on the number of gates in the formula. Recall that for $S \subseteq [ n ]$ , we let $\widehat { S } = S \cup \{ i \in \{ n + 1 , \ldots , 2 n \} \mid i - n \not \in S \} \subset [ 2 n ]$ and let $M _ { \widehat { S } }$ be the submatrix that consists of all the rows of ?? that “belong” to $\widehat { S }$ according to $\rho .$ . 

Lemma 4.1: For any access structure ?? which is described by a Boolean formula, the above process for generating the matrix ?? results with 

1. A non-monotone {0, 1}-LSSS for ??, namely 

(a) For any authorized set of parties $S \subseteq [ n ]$ , there is a linear combination of the rows of $M _ { \widehat { S } }$ that results with $( 1 , 0 , \ldots , 0 ) \in \mathbb { Z } _ { q } ^ { d }$ ̂︀. Moreover, the coefficients in this linear combination are from {0, 1}. 

(b) For any unauthorized set of parties $S \subseteq [ n ]$ , no linear combination of the rows of $M _ { \widehat { S } }$ results in $( 1 , 0 , \ldots , 0 ) \in \mathbb { Z } _ { q } ^ { d }$ . Also, there exists a vector $\pmb { d } \in \mathbb { Z } _ { q } ^ { d }$ ̂︀, such that its first component ${ \pmb d } _ { 1 } = 1 \ a n d \ { \pmb M } _ { \widehat { \cal S } } { \pmb d } ^ { \top } = { \pmb 0 } ,$ where 0 is the all 0 vector. 

̂︀2. For any unauthorized set of parties $S \subseteq [ n ]$ , all of the rows of $M _ { \widehat { S } }$ are linearly independent. 

Proof: We first prove Item 1 of the lemma, namely that the resulting scheme is a {0, 1}-LSSS. To this end, we prove a more general claim, essentially generalizing the first item of the lemma for all wires in the formula. In our generalization, given a Boolean formula with ?? gates, the labels of the output wire, denoted ${ \boldsymbol { w } } _ { 1 } , { \boldsymbol { w } } _ { 0 }$ are fixed to be arbitrary linearly independent vectors in that they have at least ?? 0s in their suffix. (In comparison, in our scheme above, we set ??1, ??0 to be the vectors $( 1 , 0 ) , ( 0 , 1 )$ followed by exactly $k \ 0 \mathrm { s } . )$ Denote the dimension of ${ \mathbf { } } w _ { 1 } , { \mathbf { } } w _ { 0 }$ by $d ,$ where $d > k + 1$ . The rest of the details of the scheme remain the same—namely, upon every new gate we use an “unused dimension” out of the last ?? and use the above rules to compute the new associated labels. We claim that with this new scheme, we have that for any set $S \subseteq [ n ]$ : 

1. if ?? satisfies ??, then 

(a) ${ \pmb w } _ { 1 }$ is in the span of the rows of $M _ { \widehat { S } }$ and the linear combination has {0, 1} coefficients 

(b) $\pmb { w } _ { 0 }$ ̂︀is not in the span of the rows of $M _ { \widehat { S } }$ 

2. if ?? does not satisfy ??, then 

(a) $\pmb { w } _ { 0 }$ is in the span of the rows of $M _ { \widehat { S } }$ and the linear combination has {0, 1} coefficients 

(b) ${ \pmb w } _ { 1 }$ ̂︀is not in the span of the rows of $M _ { \widehat { S } }$ 

Clearly, if we prove the above for the more general scheme, it immediately implies Item 1 of the lemma. We prove these properties of the more general scheme by induction on the number of gates in the formula. For a formula with one gate these properties follow directly from our construction. We therefore assume that they hold for all formulas with at most ?? gates and prove it for a formula with $k + 1$ gates. 

Assume that the labels of the output wire are ${ \mathbf { } } w _ { 1 } , { \mathbf { } } w _ { 0 }$ , both of dimension ??. If the root gate is an AND gate, then the labels of the left and right input wires are 

$$
\boldsymbol {u} _ {1} = 0 ^ {d - (k + 1)} \| 1 \| 0 ^ {k}, \quad \boldsymbol {u} _ {0} = \boldsymbol {w} _ {0}, \quad \boldsymbol {v} _ {1} = \boldsymbol {w} _ {1} - \boldsymbol {u} _ {1}, \quad \boldsymbol {v} _ {0} = \boldsymbol {w} _ {0} - \boldsymbol {u} _ {1}.
$$

If $S \subseteq [ n ]$ satisfies $w ,$ then ?? also satisfies the wires ?? and ?? and therefore by the induction hypothesis we can recover $\mathbf { \delta u } _ { 1 }$ and ${ \pmb v } _ { 1 }$ . So, we can compute $\pmb { u } _ { 1 } + \pmb { v } _ { 1 } = \pmb { w } _ { 1 }$ . Moreover, since the coefficients used to recover $\mathbf { \delta u } _ { 1 }$ and ${ \pmb v } _ { 1 }$ are all from $\{ 0 , 1 \}$ , the same is true for ${ \pmb w } _ { 1 }$ . Also, it is immediate that ??0 is not in the span of the rows of $M _ { \widehat { S } }$ since otherwise we could have obtained both ${ \pmb u } _ { 0 } \ ( = { \pmb w } _ { 0 } )$ ) and $\mathbf { \delta } \mathbf { u } _ { 1 }$ ̂︀although it is impossible by the induction hypothesis. 

If $S \subseteq [ n ]$ does not satisfy $w ,$ , then either it satisfies ?? but not $v ,$ or ?? but not $u ,$ or neither of them. We analyze each case separately: 

$\_ \ u$ is satisfied but ?? is not: The available vectors span ${ \mathbf { } } u _ { 1 } , v _ { 0 }$ with small coefficients but not ${ \mathbf { } } { \mathbf { } } { \mathbf { } } u _ { 0 } , v _ { 1 }$ . Using $\mathbf { \delta u } _ { 1 }$ and ${ \pmb v } _ { 0 }$ one can recover $\pmb { u } _ { 1 } + \pmb { v } _ { 0 } = \pmb { w } _ { 0 }$ , as needed. Additionally, since ${ \pmb v } _ { 1 }$ is not in the span of the rows of $M _ { \widehat { S } }$ but $\mathbf { \delta u } _ { 1 }$ is, it is directly implied that $\pmb { u } _ { 1 } + \pmb { v } _ { 1 } = \pmb { w } _ { 1 }$ is not in the span of the rows of $M _ { \widehat { S } } ,$ ̂︀, as needed. 

̂︀– ?? is not satisfied but ?? is: The available vectors span ${ \mathbf { } } { \mathbf { } } { \mathbf { } } u _ { 0 } , v _ { 1 }$ with smll coefficients but not ${ \mathbf { } } u _ { 1 } , v _ { 0 }$ . Using ??0 one can directly recover $\mathbf { \delta } \mathbf { \boldsymbol { u } } _ { 0 } = \mathbf { \delta } \mathbf { \boldsymbol { w } } _ { 0 }$ . Additionally, since $\mathbf { \delta u } _ { 1 }$ is not in the span of the rows of $M _ { \widehat { S } }$ but ${ \pmb v } _ { 1 }$ is, it is directly implied that $\pmb { u } _ { 1 } + \pmb { v } _ { 1 } = \pmb { w } _ { 1 }$ is not in the span of the rows of $M _ { \widehat { S } }$ ̂︀, as needed. 

– neither ?? nor ?? are satisfied: The available vectors span ${ \mathbf { } } { \mathbf { } } { \mathbf { } } u _ { 0 } , v _ { 0 }$ with small coefficients but not ${ \mathbf { } } u _ { 1 } , v _ { 1 }$ . Using ??0 one can directly recover $\mathbf { \delta } \mathbf { \boldsymbol { u } } _ { 0 } = \mathbf { \delta } \mathbf { \boldsymbol { w } } _ { 0 }$ . Additionally, since ${ \pmb v } _ { 1 }$ is not in the span of the rows of $M _ { \widehat { S } }$ but $\mathbf { \boldsymbol { u } } _ { 0 } - \mathbf { \boldsymbol { v } } _ { 0 } = \mathbf { \boldsymbol { u } } _ { 1 }$ is, it is directly implied that $\pmb { u } _ { 1 } + \pmb { v } _ { 1 } = \pmb { w } _ { 1 }$ is not in the ̂︀span of the rows of $M _ { \widehat { S } }$ , as needed. 

We proceed with the proof in case the root gate is an OR gate. The proof is analogous and we give it for completeness. If the root gate is an OR gate, then the labels of the left and right input wires are 

$$
\pmb {u} _ {1} = \pmb {w} _ {1}, \quad \pmb {u} _ {0} = 0 ^ {d - (k + 1)} \| 1 \| 0 ^ {k}, \quad \pmb {v} _ {1} = \pmb {w} _ {1} - \pmb {u} _ {0}, \quad \pmb {v} _ {0} = \pmb {w} _ {0} - \pmb {u} _ {0}.
$$

If $S \subseteq [ n ]$ satisfies $w ,$ then either it satisfies ?? but not ??, or ?? but not $u ,$ or both of them. We analyze each case separately: 

– ?? is satisfied but ?? is not: The available vectors span ${ \mathbf { } } u _ { 1 } , v _ { 0 }$ with small coefficients but not ${ \mathbf { } } { \mathbf { } } { \mathbf { } } u _ { 0 } , v _ { 1 }$ . Using $\mathbf { \delta } \mathbf { u } _ { 1 }$ directly one can recover $\mathbf { \pmb { u } } _ { 1 } = \mathbf { \pmb { w } } _ { 1 }$ . Additionally, since $\mathbf { \delta } \mathbf { u } _ { 0 }$ is not in the span of the rows of $M _ { \widehat { S } }$ but ${ \pmb v } _ { 0 }$ is, it is directly implied that $\pmb { u } _ { 0 } + \pmb { v } _ { 0 } = \pmb { w } _ { 0 }$ is not in the span of the rows of $M _ { \widehat { S } }$ ̂︀, as needed. 

̂︀– ?? is not satisfied but ?? is: The available vectors span ${ \mathbf { } } u _ { 0 } , v _ { 1 }$ with small coefficients but not ${ \mathbf { } } u _ { 1 } , v _ { 0 }$ . Using ${ \mathbf { } } { \mathbf { } } { \mathbf { } } u _ { 0 } , v _ { 1 }$ one can recover $\pmb { u } _ { 0 } + \pmb { v } _ { 1 } = \pmb { w } _ { 1 }$ with small coefficients, as needed. Additionally, since ??0 is not in the span of the rows of $M _ { \widehat { S } }$ but $\mathbf { \delta } \mathbf { u } _ { 0 }$ is, it is directly implied that $\mathbf { \boldsymbol { u } } _ { 0 } + \mathbf { \boldsymbol { v } } _ { 0 } = \mathbf { \boldsymbol { w } } _ { 0 }$ is not in the span of the rows of $M _ { \widehat { S } } ,$ ̂︀ as needed. 

̂︀– both ?? and ?? are satisfied: The available vectors span ${ \mathbf { } } u _ { 1 } , v _ { 1 }$ with small coefficients but not ${ \mathbf { } } { \mathbf { } } u _ { 0 } , v _ { 0 }$ . Using $\mathbf { \delta u } _ { 1 }$ directly one can recover $\mathbf { \delta } \mathbf { u } _ { 1 } = \mathbf { \delta } \mathbf { w } _ { 1 }$ . Additionally, since ${ \pmb v } _ { 0 }$ is not in the span of the rows of $M _ { \widehat { S } }$ but $\boldsymbol { \mathbf { \mathit { u } } } _ { 1 } - \boldsymbol { \mathbf { \mathit { v } } } _ { 1 } = \boldsymbol { \mathbf { \mathit { u } } } _ { 0 }$ is, it is directly implied that $\pmb { u } _ { 0 } + \pmb { v } _ { 0 } = \pmb { w } _ { 0 }$ is not in the ̂︀span of the rows of $M _ { \widehat { S } }$ , as needed. 

If $S \subseteq [ n ]$ does not satisfy ??, then ?? does not satisfy the wires $u , v$ and therefore by the induction hypothesis we can recover ${ \mathbf { } } u _ { 0 } , v _ { 0 } . { \mathrm { ~ S o } }$ , we can compute $\pmb { u } _ { 0 } + \pmb { v } _ { 0 } = \pmb { w } _ { 0 }$ . Moreover, since the coefficients used to recover $\mathbf { \delta } \mathbf { u } _ { 0 }$ and ${ \pmb v } _ { 0 }$ are all from $\{ 0 , 1 \}$ by the induction hypothesis, the same is true for $\pmb { w } _ { 0 }$ . Also, it is immediate that $\pmb { w } _ { 1 }$ is not in the span of the rows of $M _ { \widehat { S } }$ since otherwise we could have obtained at least one of $\mathbf { \delta } \mathbf { u } _ { 1 }$ and ${ \pmb v } _ { 1 }$ ̂︀although it is impossible by the induction hypothesis. 

Item 2. We now proceed with the proof of Item 2 in the lemma. Here, we will use induction again but this time $^ { 6 6 } \mathrm { { \dot { 1 } n } }$ reverse”. Number the gates from 1 to $k + 1$ as follows: the root gate is numbered 1 and then we number in increasing order level-by-level and within each level we number from left to right. Denote by $g$ the $( k + 1 ) ^ { \mathrm { t h } }$ gate, i.e., the rightmost gate at the layer immediately above the input layer of the formula, and let $w _ { g }$ be its output wire and let $u _ { g } , v _ { g }$ be its left and right input wires, respectively. Denote $F ^ { \prime }$ the formula without the gate ?? where ?? becomes an input wire. 

First, consider sharing a secret (using our scheme) according to ?? and then sharing the same secret according to $F ^ { \prime }$ . By description, the resulting associated vectors of each wire, when we share via ?? are of dimension $k + 3$ , while when we share via $F ^ { \prime }$ are $k + 2$ . Nevertheless, one can think of the latter vectors as of dimension $k + 3$ by just adding a 0 at the end. Now, by our construction, the associated labels of each wire which appear in both $F$ and $F ^ { \prime }$ (including $w _ { g } )$ are identical. The only difference is therefore in the additional labels associated with the wires $u _ { g }$ and $v _ { g } .$ . Let the associated labels of $w _ { g }$ be ${ \pmb w } _ { { \pmb g } _ { 1 } } , { \pmb w } _ { { \pmb g } _ { 0 } }$ , and of $u _ { g }$ and $v _ { g }$ be $\mathbf { \Delta } u _ { g _ { 1 } } , u _ { g _ { 0 } }$ , and ${ \boldsymbol { v } } _ { g _ { 1 } } , { \boldsymbol { v } } _ { g _ { 0 } } ,$ respectively. 

Let $S \subseteq [ n ]$ be an unauthorized set for ?? . Assume first that ?? is an AND gate: 

1. If ?? satisfies $g _ { \mathrm { { ; } } }$ , then the available vectors include $u _ { g _ { 1 } } , v _ { g _ { 1 } }$ . Let $S ^ { \prime }$ correspond to the input to the formula $F ^ { \prime }$ using the set $S$ with ${ \pmb w } _ { { \pmb g } _ { 1 } } = { \pmb u } _ { { \pmb g } _ { 1 } } + { \pmb v } _ { { \pmb g } _ { 1 } }$ instead of $\mathbf { \boldsymbol { u } } _ { g _ { 1 } } , \mathbf { \boldsymbol { v } } _ { g _ { 1 } }$ separately. Consider any linear combination of the associated vectors of $S$ and let $\alpha , \beta$ be the scalars multiplying $u _ { g _ { 1 } } , v _ { g _ { 1 } }$ , respectively, in that linear combination. To get 0 (the all 0 vector), it must hold that $\alpha = - \beta$ as $u _ { g _ { 1 } } , v _ { g _ { 1 } }$ are the only two vectors with non-zero values in the last dimension. Now, using the fact that $\pmb { w } _ { g _ { 1 } } = \pmb { u } _ { g _ { 1 } } + \pmb { v } _ { g _ { 1 } }$ together with the fact that 0 is not in the span of the associated vectors of $S ^ { \prime } ~ ( \mathrm { b y }$ the induction hypothesis), the claim holds. 

2. If ?? does not satisfy $^ { g , }$ then the available vectors include either of the following: 

(a) $\mathbf { \nabla } \mathbf { \boldsymbol { u } } _ { g _ { 1 } } , \mathbf { \nabla } \mathbf { \boldsymbol { v } } _ { g _ { 0 } } \mathrm { . }$ Let $S ^ { \prime }$ correspond to the input to the formula $F ^ { \prime }$ using the set ?? with ${ \pmb w } _ { { \pmb g } _ { 0 } } =$ ${ \pmb u } _ { { \pmb g } _ { 1 } } + { \pmb v } _ { { \pmb g } _ { 0 } }$ instead of ${ \mathbf { } } u _ { g _ { 1 } } , v _ { g _ { 0 } }$ separately. Consider any linear combination of the associated vectors of ?? and let $\alpha , \beta$ be the scalars multiplying ${ \mathbf { } } u _ { g _ { 1 } } , v _ { g _ { 0 } }$ , respectively, in that linear combination. To get 0 (the all 0 vector), it must hold that $\alpha = - \beta$ as ${ \mathbf { } } u _ { g _ { 1 } } , v _ { g _ { 0 } }$ are the only two vectors with non-zero values in the last dimension. Now, using the fact that ${ \pmb w } _ { { \pmb g } _ { 0 } } = { \pmb u } _ { { \pmb g } _ { 1 } } + { \pmb v } _ { { \pmb g } _ { 0 } }$ together with the fact that 0 is not in the span of the associated vectors of $\bar { S } ^ { \prime } \ ( \mathrm { b y }$ the induction hypothesis), the claim holds. 

(b) ${ \mathbf { } } u _ { g _ { 0 } } , v _ { g _ { 1 } }$ : Let $S ^ { \prime }$ correspond to the input to the formula $F ^ { \prime }$ using the set ?? with ${ \pmb w } _ { { \pmb g } _ { 0 } } = { \pmb u } _ { { \pmb g } _ { 0 } }$ instead of $u _ { g _ { 0 } } , v _ { g _ { 1 } }$ separately. Consider any linear combination of the associated vectors of ?? and let $\alpha , \beta$ be the scalars multiplying ${ \mathbf { } } u _ { g _ { 0 } } , v _ { g _ { 1 } }$ , respectively, in that linear combination. To get 0 (the all 0 vector), it must hold that $\beta = 0$ as ${ \pmb v } _ { { \pmb g } _ { 1 } }$ is the only vector with a non-zero value in the last dimension. Now, using the fact that ${ \pmb w } _ { { \pmb g } _ { 0 } } = { \pmb u } _ { { \pmb g } _ { 0 } }$ together with the fact that 0 is not in the span of the associated vectors of $S ^ { \prime } ~ ( \mathrm { b y }$ the induction hypothesis), the claim holds. 

(c) ${ \mathbf { } } u _ { g _ { 0 } } , v _ { g _ { 0 } } .$ Let $S ^ { \prime }$ correspond to the input to the formula $F ^ { \prime }$ using the set $S$ with ${ \pmb w } _ { { \pmb g } _ { 0 } } = { \pmb u } _ { { \pmb g } _ { 0 } }$ instead of ${ \mathbf { } } u _ { g _ { 0 } } , v _ { g _ { 0 } }$ separately. Consider any linear combination of the associated vectors of ?? and let $\alpha , \beta$ be the scalars multiplying $u _ { g _ { 0 } } , v _ { g _ { 0 } } ,$ , respectively, in that linear combination. To get 0 (the all 0 vector), it must hold that $\beta = 0$ as ${ \pmb v } _ { { \pmb g } _ { 0 } }$ is the only vector with a non-zero value in the last dimension. Now, using the fact that ${ \pmb w } _ { { \pmb g } _ { 0 } } = { \pmb u } _ { { \pmb g } _ { 0 } }$ together with the fact that 0 is not in the span of the associated vectors of $S ^ { \prime }$ (by the induction hypothesis), the claim holds. 

Assume now that ?? is an OR gate: 

1. If ?? satisfies $^ { g , }$ then the available vectors include either of the following: 

(a) $\mathbf { \Delta } u _ { g _ { 1 } } , v _ { g _ { 0 } } \mathrm { . ~ }$ Let $S ^ { \prime }$ correspond to the input to the formula $F ^ { \prime }$ using the set ?? with ${ \pmb w } _ { { \pmb g } _ { 1 } } = { \pmb u } _ { { \pmb g } _ { 1 } }$ instead of ${ \mathbf { } } u _ { g _ { 1 } } , v _ { g _ { 0 } }$ separately. Consider any linear combination of the associated vectors of ?? and let $\alpha , \beta$ be the scalars multiplying ${ \mathbf { } } u _ { g _ { 1 } } , v _ { g _ { 0 } }$ , respectively, in that linear combination. To get 0 (the all 0 vector), it must hold that $\beta = 0$ as ${ \pmb v } _ { { \pmb g } _ { 0 } }$ is the only vector with a non-zero value in the last dimension. Now, using the fact that ${ \pmb w } _ { { \pmb g } _ { 1 } } = { \pmb u } _ { { \pmb g } _ { 1 } }$ 1 together with the fact that 0 is not in the span of the associated vectors of $S ^ { \prime }$ (by the induction hypothesis), the claim holds. 

(b) $\mathbf { \nabla } \mathbf { \boldsymbol { u } } _ { g _ { 0 } } , \mathbf { \nabla } \mathbf { \boldsymbol { v } } _ { g _ { 1 } } \colon$ Let $S ^ { \prime }$ correspond to the input to the formula $F ^ { \prime }$ using the set ?? with ${ \pmb w } _ { { \pmb g } _ { 1 } } =$ ${ \pmb u } _ { { \pmb g } _ { 0 } } + { \pmb v } _ { { \pmb g } _ { 1 } }$ instead of ${ \mathbf { } } u _ { g _ { 0 } } , v _ { g _ { 1 } }$ separately. Consider any linear combination of the associated vectors of ?? and let $\alpha , \beta$ be the scalars multiplying ${ \mathbf { } } u _ { g _ { 0 } } , v _ { g _ { 1 } }$ , respectively, in that linear combination. To get 0 (the all 0 vector), it must hold that $\alpha = - \beta$ as ${ \mathbf { } } u _ { g _ { 0 } } , v _ { g _ { 1 } }$ are the only vectors with a non-zero value in the last dimension. Now, using the fact that ${ \pmb w } _ { { \pmb g } _ { 1 } } =$ ${ \pmb u } _ { { \pmb g } _ { 0 } } + { \pmb v } _ { { \pmb g } _ { 1 } }$ together with the fact that 0 is not in the span of the associated vectors of $S ^ { \prime }$ (by the induction hypothesis), the claim holds. 

(c) $u _ { g _ { 1 } } , v _ { g _ { 1 } }$ : Let $S ^ { \prime }$ correspond to the input to the formula $F ^ { \prime }$ using the set $S$ with ${ \pmb w } _ { { \pmb g } _ { 1 } } = { \pmb u } _ { { \pmb g } _ { 1 } }$ instead of $\boldsymbol { \mathbf { \mathit { u } } } _ { g _ { 1 } } , \boldsymbol { \mathbf { \mathit { v } } } _ { g _ { 1 } }$ separately. Consider any linear combination of the associated vectors of ?? and let $\alpha , \beta$ be the scalars multiplying $u _ { g _ { 1 } } , v _ { g _ { 1 } }$ , respectively, in that linear combination. To get 0 (the all 0 vector), it must hold that $\beta = 0$ as ${ \pmb v } _ { { \pmb g } _ { 1 } }$ is the only vector with a non-zero value in the last dimension. Now, using the fact that ${ \pmb w } _ { { \pmb g } _ { 1 } } = { \pmb u } _ { { \pmb g } _ { 1 } }$ together with the fact that 0 is not in the span of the associated vectors of $S ^ { \prime }$ (by the induction hypothesis), the claim holds. 

2. If ?? does not satisfy $^ { g , }$ then the available vectors include ${ \mathbf { } } u _ { g _ { 0 } } , v _ { g _ { 0 } }$ . Consider any linear combination of the associated vectors of ?? and let $\alpha , \beta$ be the scalars multiplying ${ \pmb u } _ { g _ { 0 } } , { \pmb v } _ { g _ { 0 } }$ , respectively, in that linear combination. To get 0 (the all 0 vector), it must hold that $\alpha = - \beta$ as ${ \pmb u } _ { g _ { 0 } } , { \pmb v } _ { g _ { 0 } }$ are the only vectors with a non-zero value in the last dimension. Now, using the fact that ${ \pmb w } _ { { \pmb g } _ { 0 } } = { \pmb u } _ { { \pmb g } _ { 0 } } + { \pmb v } _ { { \pmb g } _ { 0 } }$ together with the fact that 0 is not in the span of the associated vectors of $S ^ { \prime } ~ \mathrm { ( b y }$ the induction hypothesis), the claim holds. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8db3bedc-1883-4826-900d-32126edc5c93/9b8fa477bc3b6475e51b09f9df94a6ab34c774ced3fdf75f94429acc205518b0.jpg)


# 4.3 A “Zero-Out” Lemma

We prove a lemma which states that any access policy $( M , \rho )$ and any subset of rows in ?? which correspond to an unauthorized set, can be translated into another access policy $( M ^ { \prime } , \rho )$ where some of the columns of the unauthorized set are zeroed-out. Such a lemma previously appeared in [RW15, Lemma 1] but we observe a non-trivial gap in their proof; see details in Remark 4.2 below. Our proof solved this gap. Additionally, for convenience, we state the lemma in a slightly more general form than [RW15] by handling secrets which are vectors (while in [RW15] the secret was a scalar). 

Lemma 4.2: Let $( M , \rho )$ be an access policy, where $M \in \mathbb { Z } _ { q } ^ { \ell \times d }$ . Let ${ \mathcal { C } } \subset [ \ell ]$ be a non-authorized subset of row indices of ?? . Let $c \in \mathbb { N }$ be the dimension of the subspace spanned by the rows of ?? corresponding to indices in ??. Then, there exists an access policy $( M ^ { \prime } , \rho )$ such that the following holds: 

– The matrix $M ^ { \prime } = ( M _ { i , j } ^ { \prime } ) _ { \ell \times d } \in \mathbb { Z } _ { q } ^ { \ell \times d }$ satisfies $M _ { i , j } ^ { \prime } = 0$ for all $( i , j ) \in \mathcal { C } \times [ d - c ]$ . 

– For any subset $s \subset [ \ell ]$ , if the rows of ?? having indices in ?? are linearly independent, then so are the rows of ?? ′ with indices in ??. 

– For any $m \in \mathbb { N } ,$ the distribution of the shares $\{ \mathsf { s h } _ { x } \} _ { x \in [ \ell ] }$ sharing a secret $z \in \mathbb { Z } _ { q } ^ { m }$ generated with the matrix ?? is the same as the distribution of the shares {︀????′?? }︀??∈[ℓ] $\left\{ \mathsf { s h } _ { x } ^ { \prime } \right\} _ { x \in [ \ell ] }$ sharing the same secret ?? generated with the matrix $M ^ { \prime }$ . 

In the proof of Lemma 4.2 we use the following claim. 

Claim 4.1: Let $\pmb { T } \in \mathbb { Z } _ { q } ^ { d \times d }$ be a matrix such that: 

– The first row of ?? is $( 1 , 0 , \ldots , 0 ) \in \mathbb { Z } _ { q } ^ { d } .$ 

– The lower right sub-matrix $\pmb { T } ^ { \prime } \in \mathbb { Z } _ { q } ^ { ( d - 1 ) \times ( d - 1 ) }$ of ?? is of full rank $( i . e .$ , has rank $d - 1 )$ 

Then, for any access policy $( M , \rho )$ , the access policy $( M ^ { \prime } , \rho )$ , where $M ^ { \prime } = M \mathbf { T } \in \mathbb { Z } _ { q } ^ { \ell \times d }$ , satisfies: 

– For any subset $s \subset [ \ell ]$ , if the rows of ?? having indices in ?? are linearly independent, then so are the rows of ?? ′ with indices in ??. 

– For any $m \in \mathbb { N }$ , the distribution of the shares $\{ \mathsf { s h } _ { x } \} _ { x \in [ \ell ] }$ sharing a secret $z \in \mathbb { Z } _ { q } ^ { m }$ generated with the matrix ?? is the same as the distribution of the shares {︀????′?? }︀??∈[ℓ] $\left\{ \mathsf { s h } _ { x } ^ { \prime } \right\} _ { x \in [ \ell ] }$ sharing the same secret ?? generated with the matrix ?? ′. 

Proof: We start by proving the second item of the claim. The proof is very similar to the proof of [RW15, Theorem 2]. We give it here for completeness. Consider the distribution of shares $\left\{ \mathsf { s h } _ { x } ^ { \prime } \right\} _ { x \in [ \ell ] }$ . By definition of LSSS, it is true that $( \mathbf { s h } _ { x } ^ { \prime } ) ^ { \top } = ( M \mathbf { T } _ { i } ) \pmb { v } ^ { \top }$ , where $M T _ { x }$ is the $x ^ { \mathrm { t h } }$ row of ???? and $v \in ( \mathbb { Z } _ { q } ^ { m } ) ^ { d }$ is a uniformly random vector conditioned on its first entry being ??. (Note that we slightly abuse notation here and view ?? as a vector with ?? entries, each of which is by itself a vector with ?? entries from $\mathbb { Z } _ { q }$ . Also, when we write $\pmb { v } ^ { \top }$ here, we mean a vector formed by stacking the ?? vector entries of ?? one on the other without transposing the entries themselves.) This implies that $( \mathsf { \pmb { s h } } _ { x } ^ { \prime } ) ^ { \top } = M _ { x } ( \pmb { T v } ^ { \top } )$ , where $M _ { x }$ is the $x ^ { \mathrm { t h } }$ row of ?? . Since $\mathbf { \delta T } ^ { \prime } \mathrm { s }$ first row is $( 1 , 0 , \ldots , 0 )$ , it holds that the first coordinate of $\mathbf { \nabla } _ { \mathbf { \boldsymbol { T } } \mathbf { \boldsymbol { v } } ^ { \intercal } }$ is ??. Next we argue that the remaining coordinates of $\mathbf { \nabla } T v ^ { \top }$ are uniformly random vectors from $\mathbb { Z } _ { q } ^ { m }$ . Indeed, consider the $x ^ { \mathrm { t h } }$ coordinate for $x \in \{ 2 , \ldots , d \}$ . It is equal to $T _ { x , 1 } z + T _ { x } ^ { \prime } v ^ { \prime \top }$ , where $\pmb { T } _ { x } ^ { \prime } \in \mathbb { Z } _ { q } ^ { d - 1 }$ is the $x ^ { \mathrm { t h } }$ row of $\pmb { T } ^ { \prime }$ and $\pmb { v } ^ { \prime } \in ( \mathbb { Z } _ { q } ^ { m } ) ^ { d - 1 }$ is the vector ?? without the first coordinate. Since $\mathbf { \boldsymbol { v } } ^ { \prime }$ is uniformly random and $\pmb { T } ^ { \prime }$ is full rank, we get that $\pmb { T } _ { x } ^ { \prime } \pmb { v } ^ { \prime \top }$ is uniformly random. Thus, $\mathbf { \nabla } T v ^ { \top }$ is distributed exactly as $\pmb { v } ^ { \top }$ and so the shares $\{ \mathsf { s h } _ { x } \} _ { x \in [ \ell ] }$ and $\left\{ \mathsf { s h } _ { x } ^ { \prime } \right\} _ { x \in \left[ \ell \right] }$ have the same distribution. 

We proceed with the proof of the first item. We prove the contrapositive: if a subset of rows of $M ^ { \prime }$ comprises of linearly dependent vectors, then the same row indices in ?? are also linearly dependent. Consider such a set $s \subset [ \ell ]$ in $M ^ { \prime }$ for which there are scalars $\{ w _ { x } \} _ { x \in { \mathcal { S } } }$ not all of which are zeroes such that $\textstyle \sum _ { x \in S } w _ { x } M _ { x } ^ { \prime } = \mathbf { 0 }$ . Therefore, $\begin{array} { r } { \sum _ { x \in \mathcal { S } } w _ { x } M _ { x } \pmb { T } = \mathbf { 0 } } \end{array}$ and since $_ { \pmb { T } }$ is full rank thanks to the fact that $\pmb { T } ^ { \prime }$ is so and the first row of $_ { \pmb { T } }$ is $\overline { { ( 1 , 0 , \ldots , 0 ) } } \in \mathbb { Z } _ { q } ^ { d } .$ , we can multiply both sides by $\pmb { T } ^ { - 1 }$ and get that $\begin{array} { r } { \sum _ { x \in \mathcal { S } } w _ { x } M _ { x } = \mathbf { 0 } } \end{array}$ . This completes the proof of Claim 4.1. ⊓⊔ 

Proof (of Lemma 4.2): To convert the matrix ?? to the target matrix ?? ′, we proceed in two steps, where in each step we apply Claim 4.1 (so that items 2 and 3 in the lemma follow directly and we will only need to argue that item 1 holds). Concretely, we first construct a matrix $\hat { \pmb { T } } \in \mathbb { Z } _ { q } ^ { d \times d }$ with the first row of $\hat { T }$ being $( 1 , 0 , \ldots , 0 ) \in \mathbb { Z } _ { q } ^ { d }$ and the lower right $( d - 1 ) \times ( d - 1 )$ sub-matrix of $\hat { T }$ having full rank $d - 1$ , such that $\hat { M } = \bar { ( M _ { i , j } ) } _ { \ell \times d } = M \hat { T }$ satisfies $\hat { M } _ { i , 1 } = 0$ for all $i \in \mathcal { C }$ . Next, we will construct another matrix $\tilde { \pmb { T } } \in \mathbb { Z } _ { q } ^ { d \times d }$ with the same properties as $\hat { T }$ such that $M ^ { \prime } = \hat { M } \tilde { \pmb { T } }$ satisfies $M _ { i , j } ^ { \prime } = 0$ for all $( i , j ) \in \mathcal { C } \times [ d - c ]$ . 

Step (I) Constructing $\hat { T } { : } ; $ Since the rows $\{ M _ { i } \} _ { i \in \mathcal { C } }$ of the matrix ?? are unauthorized with respect to the access policy $( M , \rho )$ , there must exist some vector $\pmb { d } \in \mathbb { Z } _ { q } ^ { d }$ such that $d _ { 1 } = 1$ and $M _ { i } \cdot d = 0$ for all $i \in \mathcal { C }$ . Such a vector $\pmb { d } \in \mathbb { Z } _ { q } ^ { d }$ can be determined in polynomial time through linear algebra operations. Construct the matrix $\hat { \pmb { T } } \in \mathbb { Z } _ { q } ^ { d \times d }$ by setting $d ^ { \top }$ as its first column $\hat { \pmb { T } } _ { 1 } ^ { \top }$ , the remaining ?? − 1 entries of its first row as 0, and any full rank matrix ??^′ ∈ ℤ(??−1)×(??−1)?? $d - 1$ $\hat { \pmb { T } } ^ { \prime } \in \mathbb { Z } _ { q } ^ { ( d - 1 ) \times ( d - 1 ) }$ as its lower right sub-matrix. Clearly, $\hat { T }$ satisfies all the properties stipulated in Claim 4.1. It holds that the matrix $\hat { M } = M \hat { T }$ satisfies that for all $i \in \mathcal { C } , \hat { M } _ { i , 1 } = M _ { i } \hat { \pmb { T } } _ { 1 } ^ { \top } = M _ { i } \pmb { d } ^ { \top } = 0$ . 

Step (II) Constructing $\tilde { \pmb { T } } { : } \mathrm { : : }$ Let $\hat { M } _ { i _ { 1 } } , \ldots , \hat { M } _ { i _ { c } }$ be the first ?? linearly independent rows ?? in ??. These rows form a basis of size ?? of the relevent subspace and they can be computed from the rows having indices in $\mathcal { C }$ in polynomial time through linear algebra operations. We extend this basis to one of size ?? spanning the whole space $\mathbb { Z } _ { q } ^ { d }$ as follows. First we add the vector ${ \pmb u } =$ $( 1 , 0 , \ldots , 0 ) \in \mathbb { Z } _ { q } ^ { d }$ to the set (since the rows of $\hat { M }$ having indices in ?? are unauthorized, ?? is not in the subspace spanned by these rows and hence this is a valid choice). We then continue by picking $d - c - 1$ vectors $\pmb { w } _ { 1 } , \dotsc , \pmb { w } _ { d - c - 1 } \in \mathbb { Z } _ { q } ^ { d }$ such that the set $\left\{ \pmb { u } , \pmb { w } _ { 1 } , \ldots , \pmb { w } _ { d - c - 1 } , \hat { M } _ { i _ { 1 } } , \ldots , \hat { M } _ { i _ { c } } \right\}$ is a basis of $\mathbb { Z } _ { q } ^ { d }$ . Using linear algebra operations this can be done in polynomial time as well. Finally, we construct the matrix $\tilde { \pmb { T } }$ as 

$$
\tilde {\boldsymbol {T}} = \tilde {\boldsymbol {T}} ^ {\prime - 1} = \left( \begin{array}{c} \boldsymbol {u} \\ \boldsymbol {w} _ {1} - w _ {1, 1} \boldsymbol {u} \\ \vdots \\ \boldsymbol {w} _ {d - c - 1} - w _ {d - c - 1, 1} \boldsymbol {u} \\ \hat {\boldsymbol {M}} _ {i _ {1}} \\ \vdots \\ \hat {\boldsymbol {M}} _ {i _ {c}} \end{array} \right) ^ {- 1} \in \mathbb {Z} _ {q} ^ {d \times d},
$$

where for all $i \in [ d - c - 1 ] , w _ { i , 1 }$ denotes the first entry of the vector ${ \pmb w } _ { i }$ . The matrix $\tilde { \pmb { T } } ^ { \prime }$ is invertible since $\left\{ \pmb { u } , \pmb { w } _ { 1 } , \ldots , \pmb { w } _ { d - c - 1 } , \hat { M } _ { i _ { 1 } } , \ldots , \hat { M } _ { i _ { c } } \right\}$ forms a basis of $\mathbb { Z } _ { q } ^ { d }$ and so does the set of vectors $\left\{ \pmb { u } , \pmb { w } _ { 1 } - \pmb { w } _ { 1 , 1 } \pmb { u } , \dots , \pmb { w } _ { d - c - 1 } - \pmb { w } _ { d - c - 1 , 1 } \pmb { u } , \hat { M } _ { i _ { 1 } } , \dots , \hat { M } _ { i _ { c } } \right\}$ . 

We now argue that the matrix $\tilde { \pmb { T } }$ constructed above satisfies all the requirements stipulated in Claim 4.1. This can be done by computing the inverse of the matrix $\tilde { \pmb { T } } ^ { \prime }$ which we do using the 

following blockwise inversion formula: 

$$
\left( \begin{array}{c c} \boldsymbol {A} & \boldsymbol {B} \\ \boldsymbol {C} & \boldsymbol {D} \end{array} \right) ^ {- 1} = \left( \begin{array}{c c} \boldsymbol {A} ^ {- 1} + \boldsymbol {A} ^ {- 1} \boldsymbol {B} (\boldsymbol {D} - \boldsymbol {C A} ^ {- 1} \boldsymbol {B}) ^ {- 1} \boldsymbol {C A} ^ {- 1} & - \boldsymbol {A} ^ {- 1} \boldsymbol {B} (\boldsymbol {D} - \boldsymbol {C A} ^ {- 1} \boldsymbol {B}) ^ {- 1} \\ - (\boldsymbol {D} - \boldsymbol {C A} ^ {- 1} \boldsymbol {B}) ^ {- 1} \boldsymbol {C A} ^ {- 1} & (\boldsymbol {D} - \boldsymbol {C A} ^ {- 1} \boldsymbol {B}) ^ {- 1} \end{array} \right). \tag {4.1}
$$

Now, if we parse $\tilde { \cal T } ^ { \prime } = \left( { A B \atop C D } \right)$ , where $\pmb { A } \in \mathbb { Z } _ { q } ^ { 1 \times 1 } , \pmb { B } \in \mathbb { Z } _ { q } ^ { 1 \times ( d - 1 ) } , \pmb { C } \in \mathbb { Z } _ { q } ^ { ( d - 1 ) \times 1 }$ , and $\textbf { \textit { D } } \in$ $\mathbb { Z } _ { q } ^ { ( d - 1 ) \times ( d - 1 ) }$ , we have $\pmb { A } = [ 1 ] , \pmb { B } = ( 0 , \dots , 0 ) \in \mathbb { Z } _ { q } ^ { 1 \times ( d - 1 ) } , \pmb { C } = ( 0 , \dots , 0 ) ^ { \top } \in \mathbb { Z } _ { q } ^ { ( d - 1 ) \times 1 }$ , and ?? the lower right sub-matrix of $\tilde { \pmb { T } } ^ { \prime }$ belonging to $\mathbb { Z } _ { q } ^ { ( d - 1 ) \times ( d - 1 ) }$ . Then, by Eq. (4.1), we get 

$$
\tilde {\boldsymbol {T}} = \tilde {\boldsymbol {T}} ^ {\prime - 1} = \left( \begin{array}{c c} 1 & 0 \ldots 0 \\ 0 & \\ \vdots & \boldsymbol {D} ^ {- 1} \\ 0 & \end{array} \right).
$$

As $D ^ { - 1 }$ is of full rank thanks to the fact that ?? consisting of the vectors $\left\{ w _ { 1 } \right. \mathrm { ~ - ~ }$ $w _ { 1 , 1 } \pmb { u } , \dotsc , \pmb { w } _ { d - c - 1 } - w _ { d - c - 1 , 1 } \pmb { u } , \hat { M } _ { i _ { 1 } } , \dotsc , \hat { M } _ { i _ { c } } \}$ without their first entries is of full rank (since the vectors $\{ \pmb { w } _ { 1 } - \pmb { w } _ { 1 , 1 } \pmb { u } , \dotsc , \pmb { w } _ { d - c - 1 } - \pmb { w } _ { d - c - 1 , 1 } \pmb { u } , \hat { M } _ { i _ { 1 } } , \dotsc , \hat { M } _ { i _ { c } } \}$ are linearly independent and their first entries are all zeroes), $\tilde { \pmb { T } }$ satisfies all the requirements of Claim 4.1. 

Now, consider the matrix $M ^ { \prime } = ( M _ { i , j } ^ { \prime } ) _ { \ell \times d } = \hat { M } \tilde { T }$ . We will show that $M _ { i , j } ^ { \prime } = 0$ for all $( i , j ) \in \mathcal { C } \times [ d - c ]$ . We know that for any fixed $i \in \mathcal { C }$ , the $i ^ { \mathrm { t h } }$ row, $\hat { M } _ { i }$ , of the matrix $\hat { M }$ is a linear combination of the row vectors $\left\{ \hat { M } _ { i _ { 1 } } , \hdots , \hat { M } _ { i _ { c } } \right\}$ , i.e., $\begin{array} { r } { \hat { M } _ { i } = \sum _ { t \in [ c ] } \gamma _ { t } \hat { M } _ { i _ { t } } } \end{array}$ , where $\{ \gamma _ { t } \} _ { t \in [ c ] } \subset \mathbb { Z } _ { q }$ Also, notice that for all $t \in [ c ]$ , we have 

$$
\begin{array}{l} (\overbrace {0 , \ldots , 0} ^ {d - c}, \overbrace {0 , \ldots , 0} ^ {t - 1}, 1, \overbrace {0 , \ldots , 0} ^ {c - t}) \tilde {\boldsymbol {T}} ^ {\prime} = \hat {\boldsymbol {M}} _ {i _ {t}} \\ \Longrightarrow \hat {M} _ {i _ {t}} \tilde {T} ^ {\prime - 1} = (\overbrace {0 , \dots , 0} ^ {d - c}, \overbrace {0 , \dots , 0} ^ {t - 1}, 1, \overbrace {0 , \dots , 0} ^ {c - t}) \\ \Longrightarrow \hat {M} _ {i _ {t}} \tilde {\boldsymbol {T}} = (\overbrace {0 , \dots , 0} ^ {d - c}, \overbrace {0 , \dots , 0} ^ {t - 1}, 1, \overbrace {0 , \dots , 0} ^ {c - t}). \\ \end{array}
$$

Therefore, for all $i \in { \mathcal { C } }$ , 

$$
\pmb {M} _ {i} ^ {\prime} = \hat {\pmb {M}} _ {i} \tilde {\pmb {T}} = \sum_ {t \in [ c ]} \gamma_ {t} \hat {\pmb {M}} _ {i _ {t}} \tilde {\pmb {T}} = \sum_ {t \in [ c ]} \gamma_ {t} (\overbrace {0 , \ldots , 0} ^ {d - c}, \overbrace {0 , \ldots , 0} ^ {t - 1}, 1, \overbrace {0 , \ldots , 0} ^ {c - t}).
$$

Hence, it follows that for all $( i , j ) \in \mathcal { C } \times [ d - c ] , M _ { i , j } ^ { \prime } = 0$ . This completes the proof of Lemma 4.2. 

Remark 4.2 (Gap in [RW15]): In [RW15, Proof of Lemma 1, Appendix $\mathrm { A l }$ , the analog of our matrix $\tilde { \pmb { T } }$ is defined as the inverse of a matrix $\tilde { \pmb { T } } ^ { \prime }$ that has ?? stacked vectors. To compute their $\tilde { \pmb { T } }$ they use the block-wise inversion formula (Eq. (4.1)) and assume that the ?? block (lower left) is all 0s which could be (and actually is) false in their case. We overcome this gap by performing an additional transformation, namely, “Step (I) Constructing $\hat { \pmb { T } } ^ { \dagger }$ , and by defining our $\tilde { \pmb { T } } ^ { \prime }$ (and thereby $\tilde { \pmb { T } } )$ in Step (II) slightly differently than that in [RW15]. These two steps indeed make sure that the ?? block is all 0s. 

# 5 Our Ciphertext-Policy ABE Scheme

In this section, we present our ciphertext-policy ABE (CP-ABE) scheme supporting access structures represented by ${ \mathsf { N C } } ^ { 1 }$ circuits. The scheme is associated with a fixed attribute universe ?? and we will use the transformation described in Section 4.2 to represent the access structures as non-monotone LSSS. More precisely, we only design a CP-ABE scheme for LSSS access policies $( M , \rho )$ with properties stipulated in Lemma 4.1, that is, we construct a CP-ABE scheme forLSSS access policies $( M , \rho )$ such that the entries of ?? come from $\{ - 1 , 0 , 1 \}$ as well as reconstruction only involves coefficients coming from {0, 1}, and prove the scheme to be selectively secure under linear independence restriction as per Definition 3.5. It then follows directly from Lemma 4.1, that our CP-ABE scheme actually achieves the standard notion of selective security as per Definition 3.4 when implemented for the class of all access structures represented by ${ \mathsf { N C } } ^ { 1 }$ circuits. Further, we will assume that all LSSS access policies $( M , \rho )$ used in our scheme correspond to matrices ?? with at most $s _ { \mathrm { m a x } }$ columns and an injective row-labeling function $\rho , \mathrm { i . e . }$ , an attribute is associated with at most one row of $M . ^ { 6 }$ Since our Boolean formula to LSSS transformation from Section 4.2 generates a new column in the resulting LSSS matrix for each gate in the underlying Boolean formula, the bound $s _ { \mathrm { m a x } }$ on the number of columns in our CP-ABE construction naturally translates to a bound on the circuit size of the supported ${ \mathsf { N C } } ^ { 1 }$ access policies at implementation. Also, in our scheme description below, we assume for simplicity of presentation that both the encryption and the decryption algorithms receive an access policy directly in its LSSS representation. However, we note that in the actual implementation, the encryption and decryption algorithms should instead take in the circuit representation of the access policy and deterministically compute its LSSS representation using our transformation algorithm from Section 4.2. This is because, without the circuit description of an access policy, the decryption algorithm may not be able to efficiently determine the {0, 1} reconstruction coefficients needed for a successful decryption. 

First, we provide the parameter constraints required by our correctness and security proof. Fix any $0 < \epsilon < 1 / 2$ . For any $B \in  { \mathbb { N } }$ , let $\mathcal { U } _ { B }$ denote the uniform distribution on $\mathbb { Z } \cap [ - B , B ]$ , i.e., integers between $\pm B$ . The Setup algorithm chooses parameters $n , m , \sigma , q$ and noise distributions ??lwe, $\chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathrm { b i g } }$ , satisfying the following constraints: 

Now, we describe our CP-ABE construction. 

$\mathsf { S e t u p } ( \mathbf { 1 } ^ { \lambda } , s _ { \operatorname* { m a x } } , \mathbb { U } )$ : The setup algorithm takes in the security parameter ?? encoded in unary, the maximum width $s _ { \mathrm { m a x } } ~ = ~ s _ { \mathrm { m a x } } ( \lambda )$ of an LSSS matrix supported by the scheme, and the attribute universe ?? associated with the system. It first chooses an LWE modulus ??, dimensions $n , m$ , and also distributions $\chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } }$ as described above. Next, it chooses a vector $\ b { y }  \mathbb { Z } _ { q } ^ { n }$ and a sequence of matrices $\{ \pmb { H _ { u } } \} _ { u \in \mathbb { U } }  \mathbb { Z } _ { q } ^ { n \times m }$ . Then, it samples pairs of matrices with trapdoors $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } } $ EnTrapGen $( 1 ^ { n } , 1 ^ { m } , q )$ . Finally, it outputs 

$$
\mathsf {P K} = \left(n, m, q, \chi_ {\text {lwe}}, \chi_ {1}, \chi_ {2}, \chi_ {\text {big}}, \boldsymbol {y}, \{\boldsymbol {A} _ {u} \} _ {u \in \mathbb {U}}, \{\boldsymbol {H} _ {u} \} _ {u \in \mathbb {U}}\right), \qquad \mathsf {M S K} = \left\{T _ {\boldsymbol {A} _ {u}} \right\} _ {u \in \mathbb {U}}.
$$

????????????(??????, ?? ): The key generation algorithm takes as input the master secret key MSK, and a set of attributes $U \subseteq \mathbb { U }$ . It samples a vector $\hat { \pmb { t } }  \chi _ { 1 }$ and sets the vector $\pmb { t } = ( 1 , \pmb { \hat { t } } ) \in \mathbb Z ^ { m }$ . 

For each $u \in U$ , it samples vectors $\hat { k } _ { u } \gets \chi _ { \mathrm { b i g } } ^ { m }$ and $\tilde { k } _ { u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } - \hat { k } _ { u } A _ { u } ^ { \top } )$ , and sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u }$ . Finally, it outputs 

$$
\mathsf {S K} = \left(\left\{\boldsymbol {k} _ {u} \right\} _ {u \in U}, \boldsymbol {t}\right).
$$

??????(????, ??????, $( M , \rho ) )$ : The encryption algorithm takes as input the public parameters PK, a message msg $\in \{ 0 , 1 \}$ to encrypt, and an LSSS access policy $( M , \rho )$ generated by the transformation from Section 4.2, where $M = ( M _ { i , j } ) _ { \ell \times s _ { \operatorname* { m a x } } } \in \{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \operatorname* { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times }$ ??max (Lemma 4.1) and $\rho \colon [ \ell ]  \mathbb { U }$ . The function $\rho$ associates rows of ?? to attributes in ??. We assume that $\rho$ is an injective function. The procedure samples vectors $s  \mathbb { Z } _ { q } ^ { n }$ and $\{ v _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { m }$ . It additionally samples vectors $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m }$ and $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m }$ . For each $i \in [ \ell ]$ , it computes vectors $\pmb { c } _ { i } , \hat { \pmb { c } } _ { i } \in \mathbb { Z } _ { q } ^ { m }$ as follows: 

$$
\boldsymbol {c} _ {i} = \boldsymbol {s} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i}
$$

$$
\hat {\boldsymbol {c}} _ {i} = M _ {i, 1} (\boldsymbol {s y} ^ {\top}, \overbrace {0 , \ldots , 0} ^ {m - 1}) + \left[ \sum_ {j \in \{2, \ldots , s _ {\max} \}} M _ {i, j} \boldsymbol {v} _ {j} \right] - \boldsymbol {s H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}
$$

and outputs 

$$
\mathsf {C T} = \left((M, \rho), \{\boldsymbol {c} _ {i} \} _ {i \in [ \ell ]}, \{\hat {\boldsymbol {c}} _ {i} \} _ {i \in [ \ell ]}, C = \mathsf {M S B} (\boldsymbol {s y} ^ {\top}) \oplus \mathsf {m s g}\right).
$$

??????(????, ????, ??????): Decryption takes as input the public parameters PK, a ciphertext CT encrypting some message under some LSSS access policy $( M , \rho )$ with the properties stipulated in Lemma 4.1, and the secret key SK corresponding to some subset of attributes $U \subseteq \mathbb { U }$ . If $( 1 , 0 , \ldots , 0 )$ is not in the span of the rows of ?? associated with $U ,$ then decryption fails. Otherwise, let ?? be a set of row indices of the matrix ?? such that $\forall i \in I \colon \rho ( i ) \in U$ and let $\{ w _ { i } \} _ { i \in I } \in \{ 0 , 1 \} \subset \mathbb { Z } _ { q }$ be scalars such that $\textstyle \sum _ { i \in I } w _ { i } M _ { i } = ( 1 , 0 , \dotsc , 0 )$ , where $M _ { i }$ is the $i ^ { \mathrm { t h } }$ row of ?? . Note that the existence of such scalars $\{ w _ { i } \} _ { i \in I }$ and their efficient determination for the LSSS generated by the algorithm from Section 4.2 are guaranteed by Lemma 4.1. The procedure computes 

$$
K ^ {\prime} = \sum_ {i \in I} w _ {i} \left(\boldsymbol {c} _ {i} \boldsymbol {k} _ {\rho (i)} ^ {\top} + \hat {\boldsymbol {c}} _ {i} \boldsymbol {t} ^ {\top}\right)
$$

and outputs 

$$
\operatorname{msg} ^ {\prime} = C \oplus \operatorname{MSB} \left(K ^ {\prime}\right).
$$

# 5.1 Correctness

We show that the scheme is correct. Consider a set of attributes $U \subseteq \mathbb { U }$ and any LSSS access policy $( M , \rho )$ for which ?? constitute an authorized set. By construction, 

$$
K ^ {\prime} = \sum_ {i \in I} w _ {i} \left(\boldsymbol {c} _ {i} \boldsymbol {k} _ {\rho (i)} ^ {\top} + \hat {\boldsymbol {c}} _ {i} \boldsymbol {t} ^ {\top}\right).
$$

Expanding $\{ c _ { i } \} _ { i \in I }$ and $\{ \hat { c } _ { i } \} _ { i \in I } ,$ we get 

$$
\begin{array}{l} K ^ {\prime} = \sum_ {i \in I} w _ {i} \boldsymbol {s} \boldsymbol {A} _ {\rho (i)} \boldsymbol {k} _ {\rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} M _ {i, 1} (\boldsymbol {s y} ^ {\top}, 0, \dots , 0) \boldsymbol {t} ^ {\top} + \sum_ {i \in I, j \in \{2, \dots , s _ {\max} \}} w _ {i} M _ {i, j} \boldsymbol {v} _ {j} \boldsymbol {t} ^ {\top} \\ - \sum_ {i \in I} w _ {i} \boldsymbol {s} \boldsymbol {H} _ {\rho (i)} \boldsymbol {t} ^ {\top} + \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \boldsymbol {k} _ {\rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} ^ {\top}. \\ \end{array}
$$

Recall that for each $u \in U$ , we have $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u }$ and $\pmb { A } _ { u } \tilde { \pmb { k } } _ { u } ^ { \top } = \pmb { H } _ { u } \pmb { t } ^ { \top } - \pmb { A } _ { u } \hat { \pmb { k } } _ { u } ^ { \top }$ . Therefore, for each $i \in I$ , it holds that 

$$
\pmb {A} _ {\rho (i)} \pmb {k} _ {\rho (i)} ^ {\top} = \pmb {A} _ {\rho (i)} \hat {\pmb {k}} _ {\rho (i)} ^ {\top} + \pmb {A} _ {\rho (i)} \tilde {\pmb {k}} _ {\rho (i)} ^ {\top} = \pmb {H} _ {\rho (i)} \pmb {t} ^ {\top}.
$$

Hence, 

$$
\begin{array}{l} K ^ {\prime} = \sum_ {i \in I} w _ {i} \boldsymbol {s} \boldsymbol {H} _ {\rho (i)} \boldsymbol {t} ^ {\top} + \sum_ {i \in I} w _ {i} M _ {i, 1} (\boldsymbol {s y} ^ {\top}, 0, \dots , 0) \boldsymbol {t} ^ {\top} + \sum_ {i \in I, j \in \{2, \dots , s _ {\max} \}} w _ {i} M _ {i, j} \boldsymbol {v} _ {j} \boldsymbol {t} ^ {\top} \\ - \sum_ {i \in I} w _ {i} \boldsymbol {s} \boldsymbol {H} _ {\rho (i)} \boldsymbol {t} ^ {\top} + \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \boldsymbol {k} _ {\rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} ^ {\top} \\ = \sum_ {i \in I} w _ {i} M _ {i, 1} (\boldsymbol {s y} ^ {\top}, 0, \dots , 0) \boldsymbol {t} ^ {\top} + \sum_ {i \in I, j \in \{2, \dots , s _ {\max} \}} w _ {i} M _ {i, j} \boldsymbol {v} _ {j} \boldsymbol {t} ^ {\top} + \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \boldsymbol {k} _ {\rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} ^ {\top} \\ = \left(\sum_ {i \in I} w _ {i} M _ {i, 1}\right) (\boldsymbol {s y} ^ {\top}, 0, \dots , 0) \boldsymbol {t} ^ {\top} + \sum_ {j \in \{2, \dots , s _ {\max} \}} \left(\sum_ {i \in I} w _ {i} M _ {i, j}\right) \boldsymbol {v} _ {j} \boldsymbol {t} ^ {\top} \\ + \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \boldsymbol {k} _ {\rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} ^ {\top}. \\ \end{array}
$$

Recall that we have $\begin{array} { r } { \sum _ { i \in I } w _ { i } M _ { i , 1 } = 1 } \end{array}$ while for $1 < j \le s _ { \mathrm { m a x } }$ , it holds that $\textstyle \sum _ { i \in I } w _ { i } M _ { i , j } = 0$ Also, recall that ${ \pmb t } = ( 1 , \hat { { \pmb t } } )$ , and hence, $( \pmb { s } \pmb { y } ^ { \top } , 0 , \dots , 0 ) \pmb { t } ^ { \top } = \pmb { s } \pmb { y } ^ { \top }$ . Thus, 

$$
K ^ {\prime} = \boldsymbol {s y} ^ {\top} + \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \boldsymbol {k} _ {\rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} ^ {\top}.
$$

Correctness now follows since the last two terms are small and should not affect the MSB of $\boldsymbol { s y } ^ { \top }$ . To see this, we observe that the following inequalities hold except with negligible probability: 

$- \ \| e _ { i } \| \ \leq \ { \sqrt { m } } \sigma ;$ This follows directly from Lemma 3.3 since each of the ?? coordinates of $e _ { i }$ comes from the truncated discrete Gaussian distribution $\widetilde { \mathcal { D } } _ { \mathbb { Z } , \sigma }$ . 

$- \ \| \hat { e } _ { i } \| \ \leq \ \sqrt { m } \hat { B }$ : This holds since each of the ?? coordinates of $\hat { e } _ { i }$ comes from the uniform distribution over $\mathbb { Z } \cap [ - \hat { B } , \hat { B } ]$ . 

$- \ \| \pmb { k } _ { \rho ( i ) } \| \ \le m \sigma + \sqrt { m } \hat { B }$ : This holds since $\pmb { k } _ { \rho ( i ) } = \hat { \pmb { k } } _ { \rho ( i ) } + \tilde { \pmb { k } } _ { \rho ( i ) }$ , where (1) $\| \hat { \pmb { k } } _ { \rho ( i ) } \| \le \sqrt { m } \hat { B }$ since each of its ?? coordinates comes from the uniform distribution over $\mathbb { Z } \cap [ - \hat { B } , \hat { B } ]$ and (2) $\| \tilde { k } _ { \rho ( i ) } \| \le$ ???? since it comes from a distribution that is statistically close to the truncated discrete Gaussian distribution $\mathcal { \widetilde { D } } _ { \mathbb { Z } ^ { m } , \sigma } .$ . 

$- \ \left\| t \right\| <$ ????: This holds since $\pmb { t } = ( 1 , \hat { \pmb { t } } )$ , where $\hat { \pmb { t } }$ comes from a truncated discrete Gaussian distribution ??ℤ??−1,??. $\bar { \mathcal { D } } _ { \mathbb { Z } ^ { m - 1 } , \sigma }$ 

Given the above and using the fact that the $w _ { i } \mathrm { ^ s }$ are in {0, 1} (Lemma 4.1), we have that 

$$
\begin{array}{l} \| \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \boldsymbol {k} _ {\rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} ^ {\top} \| <   | \mathbb {U} | (m ^ {3 / 2} \sigma^ {2} + m \sigma \hat {B} + m ^ {3 / 2} \sigma \hat {B}) \\ <   | \mathbb {U} | \cdot 3 m ^ {3 / 2} \sigma \hat {B} \\ <   q / 4, \\ \end{array}
$$

where the last inequality is by the parameter setting as shown above. Thus, with all but negligible probability in $\lambda ,$ the MSB of $\boldsymbol { s y } ^ { \top }$ is not affected by the above noise which is bounded by $q / 4$ and therefore does not affect the most significant bit. Namely, ${ \mathsf { M S B } } ( K ^ { \prime } ) = { \mathsf { M S B } } ( s y ^ { \top } )$ . This completes the proof of correctness. 

# 5.2 Security Analysis

Theorem 5.1: If the LWE assumption holds, then the proposed CP-ABE scheme for all access structures represented by ${ \mathsf { N C } } ^ { 1 }$ circuits is selectively secure (as per Definition $\it 3 . 4 )$ . 

To prove this theorem we actually prove a slightly easier statement, namely, that our CP-ABE scheme is selectively secure under linear independence restriction and show that this actually suffices. 

Theorem 5.2: If the LWE assumption holds, then the proposed CP-ABE scheme is selectively secure under linear independence restriction (as per Definition 3.5). 

Proof (that Theorem 5.2 ⇒ Theorem 5.1): Observe that the only difference between the selective security under linear independence restriction and the usual selective security games for CP-ABE is that in the former game, we have the additional restriction that for each of the secret keys queried by the adversary ?? for some attribute set $U \subset \mathbb { U }$ , all the rows of the challenge access matrix ?? which correspond to the attributes in $U$ must be linearly independent. However, note that by the restriction of the selective security game, an attribute set $U \subset \mathbb { U }$ for which ?? queries a secret key must be unauthorized with respect to the challenge access policy $( M , \rho )$ . To enforce that rows corresponding to unauthorized sets are linearly independent, we use the transformation described in Section 4.2 for deriving the non-monotone LSSS representations of access policies captured by ${ \mathsf { N C } } ^ { 1 }$ circuits. Indeed, Lemma 4.1 guarantees that the unauthorized rows of any LSSS matrix used must be linearly independent when our scheme is implemented for the class of all ${ \mathsf { N C } } ^ { 1 }$ policies. Hence, the restriction of the selective security game directly implies that for each of the secret key queries of ?? for some attribute set $U \subset \mathbb { U }$ , the rows of the challenge access matrix $M$ corresponding to ?? must be linearly independent in case of our CP-ABE scheme realized for ${ \mathsf { N C } } ^ { 1 }$ access policies. Consequently, the selective security under linear independence restriction and the standard selective security games are actually equivalent in the context of the proposed CP-ABE scheme realized for ${ \mathsf { N C } } ^ { 1 }$ access policies. ⊓⊔ 

Proof (of Theorem 5.2): In order to prove Theorem 5.2, we consider a sequence of hybrid games which differ from one another in the formation of the public parameters, the challenge ciphertext, or the secret keys queried by the adversary ??. The first hybrid in the sequence corresponds to the real selective security under linear independence restriction game for the proposed CP-ABE scheme, while the final hybrid is one where the advantage of ?? is zero. We argue that ??’s advantage changes only by a negligible amount between each successive hybrid games, thereby establishing Theorem 5.2. 

# The Hybrids

In all hybrids, the game starts with the adversary ?? sending an access policy $( M , \rho )$ to the challenger, where $M = ( M _ { i , j } ) _ { \ell \times s _ { \mathrm { m a x } } } \in \{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \mathrm { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ and $\rho : [ \ell ] \to$ ?? is an injective row-labeling function, and the challenger sending back the public parameters to ??. Then, ?? adaptively requests to the challenger a polynomial number of secret keys corresponding to various attribute sets $U \subset \mathbb { U }$ of its choice subject to the restrictions that for each of such query it should hold that the rows of the access matrix ?? having indices in $\rho ^ { - 1 } ( U )$ are linearly independent and are unauthorized with respect to the access policy $( M , \rho )$ . The challenger keeps on providing the requested secret keys to ??. At some point, ?? requests the challenge ciphertext encrypting a random bit $b \gets \{ 0 , 1 \}$ selected by the challenger under the access policy $( M , \rho )$ , and the challenger provides that to ??. The game terminates with ?? outputting its guess for the bit ?? encrypted within the challenge ciphertext. We describe how the challenger generates the public parameters, secret keys, and challenge ciphertext in each of the hybrid games below. 

?????? : This hybrid corresponds to the real selective weak security game for the proposed ABE scheme. 

# Setup phase:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

2. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

$\left\{ H _ { u } \right\} _ { u \in \mathbb { U } } \gets \mathbb { Z } _ { q } ^ { n \times m } .$ 

4. $\begin{array} { r l r } { P K } & { { } = } & { \left( n , m , q , \chi _ { \mathsf { W e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } } , y , \{ A _ { u } \} _ { u \in \mathbb { U } } , \right. } \end{array}$ $\{ H _ { u } \} _ { u \in \mathbb { U } } ) .$ . 

# Key query phases (??):

$\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. $\hat { t } \gets \chi _ { 1 } .$ 

3. $\pmb { t } = ( 1 , \hat { \pmb { t } } ) .$ 

4. $\forall u \ \in \ U : \ \tilde { \pmb { k } } _ { u } \ \gets$ ??????????????????????(????, ???? , ??, ????⊤?? − ${ \hat { k } } _ { u } A _ { u } ^ { \top } ) .$ 

5. $\forall u \in U \colon k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u } .$ 

6. $\mathsf { S K } = \left( \left\{ k _ { u } \right\} _ { u \in U } , t \right) .$ 

# Challenge phase:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \pmb { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { m } .$ 

3. $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

4. $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

5. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { s } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

??−1 6. ∀?? ∈ [ℓ] : ??̂?? = ????,1(????⊤, ⏞ ⏟ 0, . . . , 0) + 

$$
\left[ \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} \boldsymbol {v} _ {j} \right] - \boldsymbol {s} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}.
$$

$7 . \mathsf { C T } = \Bigl ( \{ \pmb { c } _ { i } \} _ { i \in [ \ell ] } , \{ \hat { \pmb { c } } _ { i } \} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \Bigr ) .$ 

Fig. 5.1. Hyb0. 

$\mathsf { \mathbf { H y b } } _ { \mathrm { 1 } } \mathrm { : }$ This hybrid is analogous to $\mathsf { H y b } _ { 0 }$ except the generation of additional matrices $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ during the setup phase and the way the vectors $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] }$ are generated using those matrices while preparing the challenge ciphertext. Observe that the changes between $\mathsf { H y b } _ { 0 }$ and ${ \mathsf { H y b } } _ { 1 }$ are merely syntactic, and hence, the two hybrids are indistinguishable. 

# Setup phase:

1. $\begin{array} { r } { \pmb { y }  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

2. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

3. $\begin{array} { r } { \boxed { \{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n \times m } . } } \end{array}$ 

4. $\{ H _ { u } \} _ { u \in \mathbb { U } }  \mathbb { Z } _ { q } ^ { n \times m }$ 

5. $\begin{array} { r l r } { P K } & { { } = } & { \left( n , m , q , \chi _ { \mathsf { W e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } } , \pmb { y } , \{ A _ { u } \} _ { u \in \mathbb { U } } , \right. } \end{array}$ $\{ H _ { u } \} _ { u \in \mathbb { U } } ) .$ 

# Key query phases (??):

$\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. $\hat { t } \gets \chi _ { 1 } .$ 

3. $\pmb { t } = ( 1 , \hat { \pmb { t } } ) .$ 

4. $\forall u \ \in \ U : \ \tilde { k } _ { u } \ \gets \ \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } \ -$ $\hat { k } _ { u } A _ { u } ^ { \top } ) .$ . 

5. $\forall u \in U \colon k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u } .$ 

6. $\mathsf { S K } = \left( \left\{ k _ { u } \right\} _ { u \in U } , t \right) .$ 

# Challenge phase:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

2. $\boxed { \{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } . }$ 

3. $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

4. $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

5. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { s } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

6. $\forall i \in [ \ell ] :$ 

$$
\boxed { \begin{array}{c} \hat {\boldsymbol {c}} _ {i} \qquad = \qquad M _ {i, 1} (\boldsymbol {s y} ^ {\top}, \overbrace {0 , \ldots , 0} ^ {m - 1}) + \\ \left[ \sum_ {j \in \{2, \ldots , s _ {\max} \}} M _ {i, j} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} \right] - \boldsymbol {s H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}. \end{array} }
$$

7. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 5.2. Hyb1. 

$\mathbf { H y b _ { 2 } } \mathbf { . }$ : This hybrid is the same as ${ \mathsf { H y b } } _ { 1 }$ except the way the matrices $\{ H _ { u } \} _ { u \in \rho ( [ \ell ] ) }$ are generated during the setup phase. Observe that the changes between ${ \mathsf { H y b } } _ { 1 }$ and ${ \mathsf { H y b } } _ { 2 }$ are also merely syntactic, and hence, the two hybrids are indistinguishable. 

# Setup phase:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

2. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

3. $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n \times m } ,$ 

4. $\begin{array} { r } { \boxed { \{ H _ { u } ^ { \prime } \} _ { u \in \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } } \end{array}$ 

$$
\begin{array}{l} 5. \forall u \in \rho ([ \ell ]): \\ \boxed { \begin{array}{l} \boldsymbol {H} _ {u} = M _ {\rho^ {- 1} (u), 1} \left[ \boldsymbol {y} ^ {\top} | \overbrace {\boldsymbol {0} ^ {\top} | \cdots | \boldsymbol {0} ^ {\top}} ^ {m - 1} \right] + \\ \sum_ {j \in \{2, \ldots , s _ {\max} \}} M _ {\rho^ {- 1} (u), j} \boldsymbol {B} _ {j} + \boldsymbol {H} _ {u} ^ {\prime}. \end{array} } \end{array}
$$

6. $\begin{array} { r } { \{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } \end{array}$ 

7. ???? = (??, ??, ??, ??lwe, ??1, ??2, ??big, ??, {???? }??∈?? , $\{ H _ { u } \} _ { u \in \mathbb { U } } ) .$ . 

# Key query phases (??):

1. {︁??̂?? }︁??∈?? $\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. $\hat { t } \gets \chi _ { 1 } .$ 

3. $\pmb { t } = ( 1 , \hat { \pmb { t } } ) .$ . 

4. $\forall u \ \in \ U : \ \tilde { k } _ { u } \ \gets \ \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } \ - $ $\hat { k } _ { u } A _ { u } ^ { \top } ) .$ . 

5. $\forall u \in U \colon k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u }$ . 

6. $\mathsf { S K } = \left( \{ k _ { u } \} _ { u \in U } , t \right) .$ 

# Challenge phase:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

3. $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

4. $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { b i g } } ^ { m } .$ 

5. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { s } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

6. ∀?? $\begin{array} { r l r l r l } { \in } & { { } } & { [ \ell ] : \hat { \textbf { \textit { c } } } _ { i } } & { } & { = } & { { } } & { M _ { i , 1 } ( s y ^ { \top } , \overbrace { 0 , \ldots , 0 } ^ { m - 1 } ) } & { + } \end{array}$ $\left[ \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } \hat { v } _ { j } B _ { j } \right] - s H _ { \rho ( i ) } + \hat { e } _ { i } .$ 

7. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 5.3. Hyb2. 

??????3: This hybrid is identical to ${ \mathsf { H y b } } _ { 2 }$ except the generation of the matrices $\{ H _ { u } ^ { \prime } \} _ { u \in \rho ( [ \ell ] ) }$ during the setup phase. The indistinguishability between ${ \mathsf { H y b } } _ { 2 }$ and $\mathsf { H y b } _ { 3 }$ follows from the leftover hash lemma with trapdoors (Lemma 3.4). 

# Setup phase:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

2. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

$\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n \times m } .$ 

4. $\boxed { \{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m } . }$ 

5. $\forall u \in \rho ( [ \ell ] ) \colon \Big | H _ { u } ^ { \prime } = A _ { u } R _ { u } . \Big |$ 

??−1 6. ∀?? ∈ ??([ℓ]) : ???? = ????−1(??),1 ??⊤ | ⏞??⊤ ⏟| · · · |?? + $\begin{array} { r } { \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + \pmb { H } _ { u } ^ { \overline { { \prime } } } . } \end{array}$ . 

7. $\begin{array} { r } { \{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } \end{array}$ 

8. ???? (??, ??, ??, ??lwe, ??1, ??2, ??big, ??, {???? }??∈?? , $\{ H _ { u } \} _ { u \in \mathbb { U } } ) .$ . 

# Key query phases (??):

1. {︁??̂?? }︁??∈?? $\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m }$ ← ????big . 

2. $\hat { t } \gets \chi _ { 1 } .$ 

3. $\pmb { t } = ( 1 , \hat { \pmb { t } } ) .$ . 

4. $\forall u \ \in \ U : \ \tilde { k } _ { u } \ \gets \ \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } \ -$ $\hat { k } _ { u } A _ { u } ^ { \top } )$ . 

5. $\forall u \in U \colon k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u }$ . 

6. $\mathsf { S K } = \left( \left\{ k _ { u } \right\} _ { u \in U } , t \right) .$ 

# Challenge phase:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

3. $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

4. $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { b i g } } ^ { m } .$ . 

5. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { s } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

6. $\forall i \in \forall \ : \ : \ : \in \ : \ : \ : \ : \lbrack \ell \rbrack : \ : \ : \hat { c } _ { i } \ : \ : \ : \ : \ : \ : \ : = \ : \ : \ : \ : M _ { i , 1 } ( s y ^ { \top } , \overset { { { m - 1 } } } { \ : \ : \cap } , \ : \ : \ : \cdot , 0 )$ + $\left[ \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } \hat { v } _ { j } B _ { j } \right] - s H _ { \rho ( i ) } + \hat { e } _ { i } .$ 

7. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 5.4. Hyb3. 

$\mathbf { H y b } _ { 4 } \mathbf { : }$ This hybrid is the same as $\mathsf { H y b } _ { 3 }$ except the way the matrices $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ are generated during the setup phase. The indistinguishably between $\mathsf { H y b } _ { 3 }$ and $\mathsf { H y b } _ { 4 }$ follows from the well-sampledness of matrix property of the enhanced trapdoor lattice sampler EnLT = (EnTrapGen, EnSamplePre). 

# Setup phase:

1. $\begin{array} { r } { \boldsymbol { y }  \mathbb { Z } _ { \boldsymbol { q } } ^ { n } . } \end{array}$ 

2. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

$$
\boxed { \begin{array}{l} (B ^ {\prime} = [ B _ {2} ^ {\top} | \dots | B _ {s _ {\max}} ^ {\top} ] ^ {\top}, T _ {B ^ {\prime}}) \quad \leftarrow \\ \mathsf {E n T r a p G e n} (1 ^ {n (s _ {\max} - 1)}, 1 ^ {m - 1}, q): \{B _ {j} ^ {\prime} \} _ {j \in \{2, \ldots , s _ {\max} \}} \in \\ \mathbb {Z} _ {q} ^ {n \times (m - 1)}. \end{array} }
$$

$$
4. \boxed {\left\{\boldsymbol {b} _ {j} ^ {\prime} \right\} _ {j \in \{2, \dots , s _ {\max} \}} \leftarrow \mathbb {Z} _ {q} ^ {n}.}
$$

$$
5. \boxed {\forall j \in \{2, \dots , s _ {\max} \}: \boldsymbol {B} _ {j} = \left[ \boldsymbol {b} _ {j} ^ {\prime \top} | \boldsymbol {B} _ {j} ^ {\prime} \right].}
$$

$$
6. \left\{\boldsymbol {R} _ {u} \right\} _ {u \in \rho ([ \ell ])} \leftarrow \{- 1, 1 \} ^ {m \times m}.
$$

$$
7. \forall u \in \rho ([ \ell ]) \colon \boldsymbol {H} _ {u} ^ {\prime} = \boldsymbol {A} _ {u} \boldsymbol {R} _ {u}.
$$

$$
\begin{array}{l} 8. \forall u \in \rho ([ \ell ]) \colon \boldsymbol {H} _ {u} = M _ {\rho^ {- 1} (u), 1} \left[ \boldsymbol {y} ^ {\top} | \overbrace {\boldsymbol {0} ^ {\top} | \cdots | \boldsymbol {0} ^ {\top}} ^ {m - 1} \right] + \\ \sum_ {j \in \{2, \ldots , s _ {\max} \}} M _ {\rho^ {- 1} (u), j} \boldsymbol {B} _ {j} + \boldsymbol {H} _ {u} ^ {\prime}. \end{array}
$$

$$
9. \left\{\boldsymbol {H} _ {u} \right\} _ {u \in \mathbb {U} \backslash \rho ([ \ell ])} \leftarrow \mathbb {Z} _ {q} ^ {n \times m}.
$$

$$
\left| \begin{array}{l l} 1 0. & P K = (n, m, q, \chi_ {\text {lwe}}, \chi_ {1}, \chi_ {2}, \chi_ {\text {big}}, \boldsymbol {y}, \{\boldsymbol {A} _ {u} \} _ {u \in \mathbb {U}}, \\ & \{\boldsymbol {H} _ {u} \} _ {u \in \mathbb {U}}). \end{array} \right.
$$

# Key query phases (??):

$\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. $\hat { t } \gets \chi _ { 1 } .$ 

3. $\pmb { t } = ( 1 , \hat { \pmb { t } } ) .$ 

4. $\forall u \ \in \ U : \ \tilde { k } _ { u } \ \gets \ \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } \ -$ $\hat { k } _ { u } A _ { u } ^ { \top } )$ . 

5. $\forall u \in U \colon k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u }$ . 

6. $\mathsf { S K } = \left( \{ k _ { u } \} _ { u \in U } , t \right)$ 

# Challenge phase:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

3. $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

4. $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

5. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { s } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

$$
\begin{array}{l} 6. \forall i \quad \in \quad [ \ell ]: \hat {\boldsymbol {c}} _ {i} \quad = \quad M _ {i, 1} (\boldsymbol {s y} ^ {\top}, \overbrace {0 , \dots , 0} ^ {m - 1}) + \\ \left[ \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} \right] - \boldsymbol {s} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}. \\ \end{array}
$$

$$
7. \mathrm{CT} = \left(\left\{\boldsymbol {c} _ {i} \right\} _ {i \in [ \ell ]}, \left\{\hat {\boldsymbol {c}} _ {i} \right\} _ {i \in [ \ell ]}, \mathrm{MSB} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Fig. 5.5. Hyb4. 

??????5: This hybrid is analogous to $\mathsf { H y b } _ { 4 }$ except the generation of the vectors $\{ k _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }$ while answering the secret key queries of ??. The indistinguishably between $\mathsf { H y b } _ { 4 }$ and $\mathsf { H y b } _ { 5 }$ follows from the smudging lemma (Lemma 3.1). 

# Setup phase:

1. $\begin{array} { r } { \pmb { y }  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

2. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

3. $\begin{array} { r l r } { ( B ^ { \prime } } & { { } \quad } & { = \quad \quad [ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \mathrm { m a x } } } ^ { \prime \top } ] ^ { \top } , T _ { B ^ { \prime } } ) } \end{array} \quad \quad \quad $ ??????????????????(1??(??max−1), 1??−1, ??) : {︀??′?? }︀??∈{2,...,??max } ∈ $\mathsf { E n T r a p G e n ( 1 ^ { n ( s _ { \mathrm { m a x } } - 1 ) } , 1 ^ { m - 1 } , } q ) \colon \{ B _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in$ $\mathbb { Z } _ { q } ^ { n \times ( m - 1 ) } ,$ . 

$\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

5. $\forall j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} : B _ { j } = \left[ \pmb { b } _ { j } ^ { \prime \top } | \pmb { B } _ { j } ^ { \prime } \right]$ . 

6. $\{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ . 

7. $\forall u \in \rho ( [ \ell ] ) \colon H _ { u } ^ { \prime } = A _ { u } R _ { u } .$ 

8. $\forall u \ \in \ \rho ( [ \ell ] ) \colon H _ { u } \ = \ M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } ^ { m - 1 } \right] \ +$ $\begin{array} { r } { \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + \pmb { H } _ { u } ^ { \overline { { \prime } } } . } \end{array}$ 

9. $\begin{array} { r } { \{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } \end{array}$ 

10. $\begin{array} { l l } { { P K } } & { { = } } & { { ( n , m , q , \chi _ { \sf t w e } , \chi _ { 1 } , \chi _ { \sf 2 } , \chi _ { \sf b i g } , y , \{ A _ { u } \} _ { u \in \mathbb U } , } } \\ { { \{ H _ { u } \} _ { u \in \mathbb U } ) . } } & { { } } \end{array}$ 

# Key query phases (??):

$\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. ??̂ ← ??1. $\hat { t } \gets \chi _ { 1 } .$ 

3. $\pmb { t } = ( 1 , \hat { \pmb { t } } )$ . 

4. ∀?? ∈ ?? ∩ ??([ℓ]) : 

$$
\boxed {\begin{array}{c}\tilde {\boldsymbol {k}} _ {u} \qquad \leftarrow \qquad \text {EnSamplePre} \bigg (\boldsymbol {A} _ {u}, T _ {\boldsymbol {A} _ {u}}, \sigma ,\\\boldsymbol {t} \left(M _ {\rho^ {- 1} (u), 1} \left[ \boldsymbol {y} ^ {\top} | \overbrace {\boldsymbol {0} ^ {\top} | \cdots | \boldsymbol {0} ^ {\top}} ^ {m - 1} \right]\right) ^ {\top} +\\\sum_ {j \in \{2, \ldots , s _ {\max} \}} \boldsymbol {t} (M _ {\rho^ {- 1} (u), j} \boldsymbol {B} _ {j}) ^ {\top} - \hat {\boldsymbol {k}} _ {u} \boldsymbol {A} _ {u} ^ {\top}\left. \right).\end{array}}
$$

5. $\forall u \in U \cap \rho ( [ \ell ] ) \colon \boxed { k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u } + t R _ { u } ^ { \top } . }$ 

6. $\begin{array} { r } { \forall u \in { U } \setminus \rho ( \underline { { [ \ell ] } } ) : \tilde { k } _ { u } \quad \gets \quad \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } ) } \end{array}$ $\sigma , t H _ { u } ^ { \top } - \hat { k } _ { u } A _ { u } ^ { \top } \dot { ) }$ . 

7. $\forall u \in U \setminus \rho ( [ \ell ] ) \colon k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u }$ 

8. $\mathsf { S K } = \left( \{ k _ { u } \} _ { u \in U } , t \right) .$ 

# Challenge phase:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

4. $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

5. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { s } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

6. $\forall i \in \forall \{ \ell \} : \quad \lbrack \ell \rbrack : \hat { \pmb { c } } _ { i } \qquad = \qquad M _ { i , 1 } ( \pmb { s } \pmb { y } ^ { \top } , \overbrace { \mathbf { 0 } , \dots , 0 } ^ { m - 1 } ) \ +$ $\left[ \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } \hat { v } _ { j } B _ { j } \right] - s H _ { \rho ( i ) } + \hat { e } _ { i } .$ 

7. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 5.6. Hyb5. 

$\bf { H y b } _ { 6 } \mathrm { { : } }$ This hybrid is the same as $\mathsf { H y b } _ { 5 }$ except the generation of the vectors $\hat { \pmb { t } }$ while answering the secret key queries of ??. In the figure, let $\pmb { d } = ( d _ { 1 } , \dots , d _ { s _ { \operatorname* { m a x } } } ) \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } }$ be a vector such that $d _ { 1 } = 1$ and $\begin{array} { r } { \sum _ { j \in [ s _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } d _ { j } = 0 } \end{array}$ for all $u \in U$ . Note that by the game restriction, the set of rows of ?? with indices in $\rho ^ { - 1 } ( U )$ must be unauthorized with respect to the access policy $( M , \rho )$ , and hence the existence of such a vector ?? is guaranteed. The indistinguishably between $\mathsf { H y b } _ { 5 }$ and $\mathsf { H y b } _ { 6 }$ follows from the well-sampledness of preimage property of the enhanced trapdoor lattice sampler EnLT = (EnTrapGen, EnSamplePre). 


Setup phase:


1. $y \leftarrow Z_{q}^{n}.$ 2. $\{(\boldsymbol{A}_{u}, T_{\boldsymbol{A}_{u}})\}_{u \in \mathbb{U}} \leftarrow \text{EnTrapGen}(1^{n}, 1^{m}, q).$ 3. $(\boldsymbol{B}' = [\boldsymbol{B}_{2}^{\top} | \cdots | \boldsymbol{B}_{s_{\max}}^{\top}]^{\top}, T_{\boldsymbol{B}'}) \leftarrow \text{EnTrapGen}(1^{n(s_{\max}-1)}, 1^{m-1}, q): \{\boldsymbol{B}_{j}^{\prime}\}_{j \in \{2, \ldots, s_{\max}\}} \in \mathbb{Z}_{q}^{n \times (m-1)}.$ 4. $\{\boldsymbol{b}_{j}^{\prime}\}_{j \in \{2, \ldots, s_{\max}\}} \leftarrow Z_{q}^{n}.$ 5. $\forall j \in \{2, \ldots, s_{\max}\}: B_{j} = [\boldsymbol{b}_{j}^{\top} | \boldsymbol{B}_{j}^{\prime}]$ .
6. $\{\boldsymbol{R}_{u}\}_{u \in \rho([\ell])} \leftarrow \{-1, 1\}^{m \times m}.$ 7. $\forall u \in \rho([\ell]) : H_{u}^{\prime} = A_{u} R_{u}.$ 8. $\forall u \in \rho([\ell]) : H_{u} = M_{\rho^{-1}(u), 1} \left[ y^{\top} | \overbrace{\boldsymbol{0}^{\top} | \cdots | \boldsymbol{0}^{\top}}^{m-1} \right] + \sum_{j \in \{2, \ldots, s_{\max}\}} M_{\rho^{-1}(u), j} B_{j} + H_{u}^{\prime}.$ 9. $\{H_{u}\}_{u \in U \setminus \rho([\ell])} \leftarrow Z_{q}^{n \times m}.$ 10. $PK = (n, m, q, \chi_{lwe}, \chi_{1}, \chi_{2}, \chi_{big}, y, \{A_{u}\}_{u \in U}, \{H_{u}\}_{u \in U}).$ Key query phases (U):
1. $\left\{\hat{k}_{u}\right\}_{u \in U} \leftarrow \chi_{big}^{m}.$ 2. $\left\{\boldsymbol{f}_{j}\right\}_{j \in \{2, \ldots, s_{\max}\}} \leftarrow Z_{q}^{n}.$ 3. $\hat{t} \leftarrow EnSamplePre(B', T_{B'}, \sigma, (d_2 y + f_2 - b'_2, \ldots, d_{s_{\max}} y + f_{s_{\max}} - b'_s_{\max})) .$ 

4. $\boldsymbol{t} = (1, \hat{\boldsymbol{t}})$ .
5. $\forall u \in U \cap \rho([\ell]) : \tilde{\boldsymbol{k}}_{u} \leftarrow \text{EnSamplePre}\left(\boldsymbol{A}_{u}, T_{\boldsymbol{A}_{u}}, \sigma, \right.$ $t\left(M_{\rho^{-1}(u),1}\left[\boldsymbol{y}^{\top}|\overbrace{\boldsymbol{0}^{\top}|\cdots|\boldsymbol{0}^{\top}}^{m-1}\right]\right)^{\top} + \sum_{j\in\{2,\ldots,s_{\max}\}}t(M_{\rho^{-1}(u),j}\boldsymbol{B}_{j})^{\top}-\hat{\boldsymbol{k}}_{u}\boldsymbol{A}_{u}^{\top}\right).$ 

6. $\forall u\in U\cap \rho ([\ell ])\colon \pmb {k}_u = \hat{\pmb{k}}_u + \tilde{\pmb{k}}_u + t\pmb {R}_u^\top .$ 7. $\forall u\in U\setminus \rho ([\ell ])\colon \tilde{\pmb{k}}_u\gets \operatorname {EnSamplePre}(\pmb {A}_u,T_{\pmb{A}_u},$ $\sigma ,t\pmb {H}_u^\top -\hat{\pmb{k}}_u\pmb {A}_u^\top )$ 8. $\forall u\in U\setminus \rho ([\ell ])\colon \pmb {k}_u = \hat{\pmb{k}}_u + \tilde{\pmb{k}}_u.$ 9. $\mathsf{SK} = (\{\pmb {k}_u\}_{u\in U},\pmb {t}).$ 


Challenge phase:


1. $s \leftarrow Z_{q}^{n}.$ 2. $\{\hat{v}_{j}\}_{j\in\{2,\ldots,s_{\max}\}} \leftarrow Z_{q}^{n}.$ 3. $\{e_{i}\}_{i\in[\ell]} \leftarrow \chi_{lwe}^{m}.$ 4. $\{\hat{e}_{i}\}_{i\in[\ell]} \leftarrow \chi_{big}^{m}.$ 5. $\forall i \in [\ell]: c_{i} = sA_{\rho(i)} + e_{i}.$ 6. $\forall i \in [\ell]: \hat{c}_{i} = M_{i,1}(s y^{\top}, \overbrace{0, \ldots, 0}) + \left[\sum_{j \in \{2, \ldots, s_{\max}\}} M_{i,j} \hat{v}_{j} B_{j}\right] - s H_{\rho(i)} + \hat{e}_{i}.$ 7. CT = ( $\{c_i\}_{i\in[\ell]}, \{\hat{c}_i\}_{i\in[\ell]}, MSB(s y^{\top}) \oplus b$ ). 


Fig. 5.7. Hyb6.


??????7: This hybrid is the same as $\mathsf { H y b } _ { 6 }$ except the generation of the components of the secret keys queried by ??. Note that by the game restriction, for each secret key query of ?? corresponding to some attribute set $U \subset \mathbb { U }$ , the rows of ?? having indices in $\rho ^ { - 1 } ( U )$ are linearly independent. This constraint is exploited by the challenger while sampling the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ in the key query phases starting with this hybrid as can be seen in the figures below. The changes between $\mathsf { H y b } _ { 6 }$ and Hyb7 are merely syntactic, and hence, they are indistinguishable. 


Setup phase:


1. $y \leftarrow Z_{q}^{n}.$ 2. $\{(A_{u}, T_{A_{u}})\}_{u \in U} \leftarrow \text{EnTrapGen}(1^{n}, 1^{m}, q).$ 3. $(B' = [B'_{2}^{\top} | \cdots | B'_{s_{\max}}^{\top}]^{\top}, T_{B'}) \leftarrow \text{EnTrapGen}(1^{n(s_{\max}-1)}, 1^{m-1}, q): \{B'_{j}\}_{j \in \{2, \ldots, s_{\max}\}} \in \mathbb{Z}_{q}^{n \times (m-1)}.$ 4. $\{b'_{j}\}_{j \in \{2, \ldots, s_{\max}\}} \leftarrow Z_{q}^{n}.$ 5. $\forall j \in \{2, \ldots, s_{\max}\}: B_{j} = [b'_{j}^{\top} | B'_{j}]$ .
6. $\{R_{u}\}_{u \in \rho([\ell])} \leftarrow \{-1, 1\}^{m \times m}.$ 7. $\forall u \in \rho([\ell]) : H_{u}' = A_{u} R_{u}.$ 8. $\forall u \in \rho([\ell]) : H_{u} = M_{\rho^{-1}(u), 1} \left[ y^{\top} | \overbrace{0^{\top} | \cdots | 0^{\top}}^{m-1} \right] + \sum_{j \in \{2, \ldots, s_{\max}\}} M_{\rho^{-1}(u), j} B_{j} + H_{u}'.$ 9. $\{H_{u}\}_{u \in U \setminus \rho([\ell])} \leftarrow Z_{q}^{n \times m}.$ 10. $PK = (n, m, q, \chi_{\text{lwe}}, \chi_{1}, \chi_{2}, \chi_{\text{big}}, y, \{A_{u}\}_{u \in U}, \{H_{u}\}_{u \in U}).$ Key query phases (U):
1. $\left\{\hat{k}_{u}\right\}_{u \in U} \leftarrow \chi_{\text{big}}^{m}.$ 2. $\{z_{u}\}_{u \in U \cap \rho([\ell])} \leftarrow Z_{q}^{n}.$ 3. $\{f_{j}\}_{j \in \{2, \ldots, s_{\max}\}} \leftarrow Z_{q}^{n}$ s.t. $\forall u \in U \cap \rho([\ell]) : \sum_{j \in \{2, \ldots, s_{\max}\}} M_{\rho^{-1}(u), j} f_{j} = z_{u} + \hat{k}_{u} A_{u}^{\top}.$ 

4. $\hat{\pmb{t}}\gets \mathrm{EnSamplePre}(\pmb {B}^{\prime},T_{\pmb{B}^{\prime}},\sigma ,(d_2\pmb {y} + \pmb {f}_2 -$ $\pmb{b}_2^\prime ,\dots ,d_{s_\max}\pmb {y} + \pmb {f}_{s_\max} - \pmb{b}_{s_\max}^\prime )$ .   
5. $\pmb {t} = (1,\hat{\pmb{t}})$ 6. $\forall u\in U\cap \rho ([\ell ])$ : $\boxed{\tilde{\pmb{k}}_u\gets \mathrm{EnSamplePre}(\pmb {A}_u,T_{\pmb{A}_u},\sigma ,\pmb {z}_u).}$ 7. $\forall u\in U\cap \rho ([\ell ])\colon \pmb {k}_u = \hat{\pmb{k}}_u + \tilde{\pmb{k}}_u + t\pmb {R}_u^\top .$ 8. $\forall u\in U\setminus \rho ([\ell ])\colon \tilde{\pmb{k}}_u\gets \mathrm{EnSamplePre}(\pmb {A}_u,T_{\pmb{A}_u},\sigma ,$ $tH_u^\top -\hat{k}_uA_u^\top)$ 9. $\forall u\in U\setminus \rho ([\ell ])\colon \pmb {k}_u = \hat{\pmb{k}}_u + \tilde{\pmb{k}}_u.$ 10. $\mathsf{SK} = (\{\pmb {k}_u\}_{u\in U},\pmb {t}).$ 


Challenge phase:


1. $s \leftarrow Z_{q}^{n}.$ 2. $\{\hat{v}_{j}\}_{j\in\{2,\ldots,s_{\max}\}} \leftarrow Z_{q}^{n}.$ 3. $\{e_{i}\}_{i\in[\ell]} \leftarrow \chi_{lwe}^{m}.$ 4. $\{\hat{e}_{i}\}_{i\in[\ell]} \leftarrow \chi_{big}^{m}.$ 5. $\forall i \in [\ell]: c_{i} = sA_{\rho(i)} + e_{i}.$ 6. $\forall i \in [\ell]: \hat{c}_{i} = M_{i,1}(s y^{\top}, \overbrace{0, \ldots, 0}) + \left[\sum_{j \in \{2, \ldots, s_{\max}\}} M_{i,j} \hat{v}_{j} B_{j}\right] - s H_{\rho(i)} + \hat{e}_{i}.$ 7. CT = ( $\{c_{i}\}_{i\in[\ell]}, \{\hat{c}_{i}\}_{i\in[\ell]}, MSB(s y^{\top}) \oplus b$ ). 


Fig. 5.8. Hyb7.


$\mathbf { H y b } _ { 8 } \colon$ This hybrid is analogous to ${ \mathsf { H y b } } _ { 7 }$ except the generation of the vectors $\{ k _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }$ （ while answering the secret key queries made by ??. The indistinguishably between ${ \mathsf { H y b } } _ { 7 }$ and $\mathsf { H y b } _ { 8 }$ follows from the well-sampledness of preimage property of the enhanced trapdoor lattice sampler EnLT = (EnTrapGen, EnSamplePre). 

# Setup phase:

1. $\ b { y }  \mathbb { Z } _ { \ b { q } } ^ { n }$ 

2. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

3. $\begin{array} { r l r } { ( B ^ { \prime } } & { { } \quad } & { = \quad } & { { } \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) } \end{array}$ ← ??????????????????(1??(??max−1), 1??−1, ??) : {︀??′?? }︀??∈{2,...,??max } ∈ $\mathsf { E n T r a p G e n } ( \mathbb { 1 } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , \mathbb { 1 } ^ { m - 1 } , q ) \colon \left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} }$ $\mathbb { Z } _ { q } ^ { n \times ( m - 1 ) }$ . 

4. $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

5. $\forall j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} : B _ { j } = \left[ \pmb { b } _ { j } ^ { \prime \top } | \pmb { B } _ { j } ^ { \prime } \right]$ . 

6. $\{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m } .$ 

7. $\forall u \in \rho ( [ \ell ] ) \colon H _ { u } ^ { \prime } = A _ { u } R _ { u } .$ 

8. ∀?? ∈ ??([ℓ]) : ???? = ????−1(??),1 $\forall u \ \in \ \rho ( [ \ell ] ) \colon H _ { u } \ = \ M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } ^ { m - 1 } \right] \ +$ $\begin{array} { r } { \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + H _ { u } ^ { \overline { { \prime } } } . } \end{array}$ . 

9. $\begin{array} { r } { \{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } \end{array}$ 

10. $\begin{array} { l l } { { P K } } & { { = } } & { { ( n , m , q , \chi _ { \mathrm { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathrm { b i g } } , y , \{ A _ { u } \} _ { u \in \mathbb { U } } , } } \\ { { \{ H _ { u } \} _ { u \in \mathbb { U } } ) . } } & { { } } \end{array}$ 

# Key query phases (??):

1. {︁??̂?? }︁??∈?? $\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big . 

2. $\sqrt { \{ \tilde { k } _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }  \chi _ { 2 } . }$ 

3. $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } \ \mathrm { s . t . }$ 

$$
\boxed { \begin{array}{l} \forall u \in U \cap \rho ([ \ell ]) \colon \sum_ {j \in \{2, \ldots , s _ {\max} \}} M _ {\rho^ {- 1} (u), j} \boldsymbol {f} _ {j} = \\ \tilde {\boldsymbol {k}} _ {u} \boldsymbol {A} _ {u} ^ {\top} + \hat {k} _ {u} \boldsymbol {A} _ {u} ^ {\top}. \end{array} }
$$

4. $\begin{array} { r l r } { \hat { t } } & { { }  } & { \mathsf { E n S a m p l e P r e } ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } y ~ + ~ f _ { 2 } ~ - } \end{array}$ $b _ { 2 } ^ { \prime } , \ldots , d _ { s _ { \operatorname* { m a x } } } { y } + { f _ { s _ { \operatorname* { m a x } } } - b _ { s _ { \operatorname* { m a x } } } ^ { \prime } } ) ) .$ 

5. $\pmb { t } = ( 1 , \hat { \pmb { t } } )$ . 

6. $\forall u \in U \cap \rho ( [ \ell ] ) : { \boldsymbol k } _ { u } = \hat { \boldsymbol k } _ { u } + \tilde { \boldsymbol k } _ { u } + t { \boldsymbol R } _ { u } ^ { \top } .$ 

7. $\begin{array} { r } { \forall u \ \in \ U \ \setminus \ \rho ( [ \ell ] ) \colon \tilde { k } _ { u } \ \gets \ \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , } \end{array}$ $\pmb { t } \pmb { H } _ { u } ^ { \top } - \hat { \pmb { k } } _ { u } \pmb { \dot { A } } _ { u } ^ { \top } ) .$ . 

8. $\forall u \in U \setminus \rho ( [ \ell ] ) \colon k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u }$ . 

9. $\mathsf { S K } = \left( \left\{ k _ { u } \right\} _ { u \in U } , t \right)$ 

# Challenge phase:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

4. $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { b i g } } ^ { m } .$ . 

5. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { s } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

6. ∀?? $\begin{array} { r l r l r l } { \in } & { { } } & { [ \ell ] : \hat { \textbf { \textit { c } } } _ { i } } & { } & { = } & { { } } & { M _ { i , 1 } ( s y ^ { \top } , \overbrace { 0 , \ldots , 0 } ^ { m - 1 } ) } & { + } \end{array}$ $\left[ \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } \hat { v } _ { j } B _ { j } \right] - s H _ { \rho ( i ) } + \hat { e } _ { i } .$ 

7. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 5.9. Hyb8. 

??????9: This hybrid is identical to $\mathsf { H y b } _ { 8 }$ except the generation of the matrices $\left\{ A _ { u } \right\} _ { u \in \rho ( \left[ \ell \right] ) }$ during the setup phase. The indistinguishably between $\mathsf { H y b } _ { 8 }$ and ${ \mathsf { H y b } } _ { 9 }$ follows from the well-sampledness of matrix property of the enhanced trapdoor lattice sampler EnLT = (EnTrapGen, EnSamplePre). 

# Setup phase:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

2. $\begin{array} { r } { \boxed { \{ A _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } } \end{array}$ 

3. $\begin{array} { r } { \big \{ \big ( A _ { u } , T _ { A _ { u } } \big ) \big \} _ { u \in \mathbb { U } \setminus \rho ( [ \ell ] ) }  \mathsf { E n T r a p G e n } \big ( \mathbb { 1 } ^ { n } , \mathbb { 1 } ^ { m } , q \big ) . } \end{array}$ 

4. $\begin{array} { r l r } { ( B ^ { \prime } } & { { } \quad } & { = \quad } & { { } \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) } \end{array}$ ← ??????????????????(1??(??max−1), 1??−1, ??) : {︀??′?? }︀??∈{2,...,??max } ∈ $\mathsf { E n T r a p G e n } ( \mathbb { 1 } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , \mathbb { 1 } ^ { m - 1 } , q ) \colon \left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} }$ $\mathbb { Z } _ { q } ^ { n \times ( m - 1 ) }$ . 

$\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

6. $\forall j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} : B _ { j } = \left[ \pmb { b } _ { j } ^ { \prime \top } | \pmb { B } _ { j } ^ { \prime } \right]$ . 

7. $\{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times \bar { m } }$ 

8. $\forall u \in \rho ( [ \ell ] ) \colon H _ { u } ^ { \prime } = A _ { u } R _ { u } .$ 

9. $\forall u \ \in \ \rho ( [ \ell ] ) \colon H _ { u } \ = \ M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } ^ { m - 1 } \right] \ +$ $\begin{array} { r } { \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + \pmb { H } _ { u } ^ { \overline { { \prime } } } . } \end{array}$ . 

$\begin{array} { r } { \{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } \end{array}$ 

11. $\begin{array} { l l } { { P K } } & { { = } } & { { ( n , m , q , \chi _ { \mathrm { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathrm { b i g } } , y , \{ A _ { u } \} _ { u \in \mathbb { U } } , } } \\ { { \{ H _ { u } \} _ { u \in \mathbb { U } } ) . } } & { { } } \end{array}$ 

# Key query phases (??):

$\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. {︁??̃?? }︁??∈??∩??([ℓ]) $\{ \tilde { k } _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }  \chi _ { 2 } .$ 

3. $\{ \mathbf { \Delta } f _ { j } \} _ { \substack { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } } \gets \mathbb { Z } _ { q } ^ { n } \mathrm { s . t . } \forall u \in U \cap \rho ( [ \ell ] ) \colon$ $\begin{array} { r } { \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \pmb { f } _ { j } = \tilde { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } + \hat { k } _ { u } \pmb { A } _ { u } ^ { \top } . } \end{array}$ . 

4. $\begin{array} { r l r } { \hat { t } } & { { }  } & { \mathsf { E n S a m p l e P r e } ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } y ~ + ~ f _ { 2 } ~ - } \end{array}$ $b _ { 2 } ^ { \prime } , \ldots , d _ { s _ { \operatorname* { m a x } } } { y } + { f _ { s _ { \operatorname* { m a x } } } - b _ { s _ { \operatorname* { m a x } } } ^ { \prime } } ) ) .$ 

5. $\pmb { t } = ( 1 , \hat { \pmb { t } } ) .$ 

6. $\forall u \in U \cap \rho ( [ \ell ] ) : { k _ { u } } = { \hat { k } _ { u } } + { \tilde { k } _ { u } } + t R _ { u } ^ { \top } .$ 

7. $\begin{array} { r } { \forall u \ \in \ U \ \setminus \ \rho ( [ \ell ] ) \colon \tilde { k } _ { u } \ \gets \ \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , } \end{array}$ $\pmb { t } \pmb { H } _ { u } ^ { \top } - \hat { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } ) .$ . 

8. $\forall u \in U \setminus \rho ( [ \ell ] ) \colon k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u }$ 

9. $\mathsf { S K } = \left( \left\{ k _ { u } \right\} _ { u \in U } , t \right) .$ 

# Challenge phase:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

4. $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

5. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { s } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

6. $\forall i \in \{ \begin{array} { r l r l r l r l } { \ell \} : } & { { } \in } & { } & { [ \ell ] : \hat { \textbf { \textit { \textbf { c } } } } } & { } & { { } = } & { } & { { } M _ { i , 1 } ( s \pmb { y } ^ { \top } , \overbrace { 0 , \dots , 0 } ^ { m - 1 } ) } & { + } \end{array} $ ??−1 

$$
\left[ \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} \right] - \boldsymbol {s} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}.
$$

7. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 5.10. Hyb9. 

$\bf { H y b } _ { 1 0 } .$ This hybrid is the same as ${ \mathsf { H y b } } _ { 9 }$ except the generation of the vectors $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] }$ while preparing the challenge ciphertext. The indistinguishably between ${ \mathsf { H y b } } _ { 9 }$ and $\mathsf { H y b } _ { 1 0 }$ follows from the smudging lemma (Lemma 3.1). 

# Setup phase:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

2. $\begin{array} { r } { \{ A _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } \end{array}$ 

3. $\begin{array} { r } { \big \{ \big ( A _ { u } , T _ { A _ { u } } \big ) \big \} _ { u \in \mathbb { U } \setminus \rho ( [ \ell ] ) }  \mathsf { E n T r a p G e n } \big ( \mathbb { 1 } ^ { n } , \mathbb { 1 } ^ { m } , q \big ) . } \end{array}$ 

4. $\begin{array} { r l r } { ( B ^ { \prime } } & { { } \quad } & { = \quad } & { { } \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) } \end{array}$ ← ??????????????????(1??(??max−1), 1??−1, ??) : {︀??′?? }︀??∈{2,...,??max } ∈ $\mathsf { E n T r a p G e n } ( \mathbb { 1 } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , \mathbb { 1 } ^ { m - 1 } , q ) \colon \left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} }$ $\mathbb { Z } _ { q } ^ { n \times ( m - 1 ) }$ . 

$\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

6. $\forall j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} : B _ { j } = \left[ \pmb { b } _ { j } ^ { \prime \top } | \pmb { B } _ { j } ^ { \prime } \right]$ . 

7. $\{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \}$ ??×??. 

8. $\forall u \in \rho ( [ \ell ] ) \colon H _ { u } ^ { \prime } = A _ { u } R _ { u } .$ 

9. ∀?? ∈ ??([ℓ]) : ???? = ????−1(??),1 $\forall u \ \in \ \rho ( [ \ell ] ) \colon H _ { u } \ = \ M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } ^ { m - 1 } \right] \ +$ $\begin{array} { r } { \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + H _ { u } ^ { \overline { { \prime } } } . } \end{array}$ . 

10. $\begin{array} { r } { \{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } \end{array}$ 

11. $\begin{array} { l l } { { P K } } & { { = } } & { { ( n , m , q , \chi _ { \mathrm { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathrm { b i g } } , y , \{ A _ { u } \} _ { u \in \mathbb { U } } , } } \\ { { \{ H _ { u } \} _ { u \in \mathbb { U } } ) . } } & { { } } \end{array}$ 

# Key query phases (??):

$\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. {︁??̃?? }︁??∈??∩??([ℓ]) $\{ \tilde { k } _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }  \chi _ { 2 } .$ 

$\{ \mathbf { \Delta } f _ { j } \} _ { \substack { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } } \gets \mathbb { Z } _ { q } ^ { n } \mathrm { s . t . } \forall u \in U \cap \rho ( [ \ell ] ) \colon$ 

$$
\sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {\rho^ {- 1} (u), j} \boldsymbol {f} _ {j} = \tilde {\boldsymbol {k}} _ {u} \boldsymbol {A} _ {u} ^ {\top} + \hat {k} _ {u} \boldsymbol {A} _ {u} ^ {\top}.
$$

4. $\hat { \textbf { \textit { t } } } \gets$ ?????????????????????? $( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } { \pmb y } \ + \ { \pmb f } _ { 2 } \ -$ $b _ { 2 } ^ { \prime } , \ldots , d _ { s _ { \operatorname* { m a x } } } { \pmb y } + { \pmb f } _ { s _ { \operatorname* { m a x } } } - { \pmb b } _ { s _ { \operatorname* { m a x } } } ^ { \prime } ) ) .$ . 

5. $\pmb { t } = ( 1 , \hat { \pmb { t } } ) .$ 

6. $\forall u \in U \cap \rho ( [ \ell ] ) : \pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u } + t \pmb { R } _ { u } ^ { \top } .$ 

7. $\forall u \ \in \ U . \ \backslash \ \rho ( [ \ell ] ) : \tilde { k } _ { u } \ \gets \ \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma ,$ $\pmb { t } \pmb { H } _ { u } ^ { \top } - \hat { \pmb { k } } _ { u } \overset { \cdot } { \pmb { A } _ { u } ^ { \top } } \big ) .$ . 

8. $\forall u \in U \setminus \rho ( [ \ell ] ) \colon k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u }$ 

9. $\mathsf { S K } = \left( \{ k _ { u } \} _ { u \in U } , t \right) .$ 

# Challenge phase:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

4. $\sqrt { \{ e _ { i } ^ { \prime } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { b i g } } ^ { m } } .$ {︀??′?? }︀??∈[ℓ] ← ????big . 

5. $\forall i \in [ \ell ] : \Big | \hat { e } _ { i } = - e _ { i } R _ { \rho ( i ) } + e _ { i \cdot } ^ { \prime } \Big |$ 

6. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { s } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

7. $\forall i \in \{ \begin{array} { r l r l r l r l } { \ell \} : } & { \in } & & { [ \ell ] : \hat { \pmb { c } } _ { i } } & & { = } & & { M _ { i , 1 } ( \pmb { s } \pmb { y } ^ { \top } , \overbrace { 0 , \dots , 0 } ^ { m - 1 } ) } & { + } \end{array} $ $\left[ \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } \hat { v } _ { j } B _ { j } \right] - s H _ { \rho ( i ) } + \hat { e } _ { i } .$ 

8. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 5.11. Hyb10. 

$\bf { H y b } _ { 1 1 }$ : This hybrid is the same as $\mathsf { H y b } _ { 1 0 }$ except the generation of the components of the challenge ciphertext. The indistinguishably between $\mathsf { H y b } _ { 1 0 }$ and $\mathsf { H y b } _ { 1 1 }$ follows from the LWE assumption. 

# Setup phase:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

$\{ A _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

3. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } \setminus \rho ( [ \ell ] ) }$ ← ??????????????????(1??, 1??, ??). 

4. $\begin{array} { r l r } { ( B ^ { \prime } } & { { } \quad } & { = \quad } & { { } \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) } \end{array}$ ← ??????????????????(1??(??max−1), 1??−1, ??) : {︀??′?? }︀??∈{2,...,??max } ∈ $\mathsf { E n T r a p G e n ( 1 ^ { n ( s _ { \mathrm { m a x } } - 1 ) } , 1 ^ { m - 1 } , } q ) \colon \left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in$ $\mathbb { Z } _ { q } ^ { n \times ( m - 1 ) } .$ . 

$\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

6. $\forall j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} : B _ { j } = \left[ \pmb { b } _ { j } ^ { \prime \top } | \pmb { B } _ { j } ^ { \prime } \right]$ . 

7. $\{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m } .$ 

8. $\forall u \in \rho ( [ \ell ] ) \colon H _ { u } ^ { \prime } = A _ { u } R _ { u } .$ . 

9. $\forall u \ \in \ \rho ( [ \ell ] ) \colon H _ { u } \ = \ M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } ^ { m - 1 } \right] \ +$ ?? ⊤ | $\begin{array} { r } { \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + H _ { u } ^ { \stackrel {  } { \prime } } . } \end{array}$ 

10. $\begin{array} { r } { \{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } \end{array}$ 

11. $\begin{array} { r l r } { P K } & { { } = } & { \left( n , m , q , \chi _ { \mathsf { W e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } } , \pmb { y } , \{ A _ { u } \} _ { u \in \mathbb { U } } , \right. } \end{array}$ $\{ H _ { u } \} _ { u \in \mathbb { U } } ) .$ . 

# Key query phases (??):

$\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. {︁??̃?? }︁??∈??∩??([ℓ]) $\{ \tilde { k } _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }  \chi _ { 2 } .$ 

3. $\{ \mathbf { \Delta } f _ { j } \} _ { \substack { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } } \gets \mathbb { Z } _ { q } ^ { n } \mathrm { s . t . } \forall u \in U \cap \rho ( [ \ell ] ) \colon$ $\begin{array} { r } { \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \pmb { f } _ { j } = \tilde { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } + \hat { k } _ { u } \pmb { A } _ { u } ^ { \top } . } \end{array}$ . 

4. $\begin{array} { r l r } { \hat { t } } & { { }  } & { \mathsf { E n S a m p l e P r e } ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } y ~ + ~ f _ { 2 } ~ - } \end{array}$ $b _ { 2 } ^ { \prime } , \ldots , d _ { s _ { \operatorname* { m a x } } } { y } + { f _ { s _ { \operatorname* { m a x } } } - b _ { s _ { \operatorname* { m a x } } } ^ { \prime } } ) ) .$ 

5. $\pmb { t } = ( 1 , \hat { \pmb { t } } ) .$ 

6. $\forall u \in U \cap \rho ( [ \ell ] ) : \pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u } + t \pmb { R } _ { u } ^ { \top } .$ 

7. ∀?? ∈ ?? ∖ ??([ℓ]): ??̃?? ← ??????????????????????(????, ??????, ??, $\pmb { t } \pmb { H } _ { u } ^ { \top } - \hat { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } ) .$ . 

8. $\forall u \in U \setminus \rho ( [ \ell ] ) \colon k _ { u } = \hat { k } _ { u } + \tilde { k } _ { u }$ 

9. $\mathsf { S K } = \left( \left\{ k _ { u } \right\} _ { u \in U } , t \right) .$ 

# Challenge phase:

1. $\begin{array} { r } { \boxed { \tau  \mathbb { Z } _ { q } } . } \end{array}$ 

2. $\begin{array} { r } { \boxed { \{ \hat { v } _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } . } } \end{array}$ 

3. {??′?? }??∈[ℓ] ← ????big. $\{ e _ { i } ^ { \prime } \} _ { i \in [ \ell ] }  \chi _ { \mathtt { b i g } } ^ { m } .$ 

4. $\boxed { \{ c _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { m } . }$ 

5. $\forall i \in [ \ell ] :$ 

$$
\boxed {\hat {\boldsymbol {c}} _ {i} = \left[ \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} \hat {\boldsymbol {v}} _ {j} ^ {\prime} \boldsymbol {B} _ {j} \right] - \boldsymbol {c} _ {i} \boldsymbol {R} _ {\rho (i)} + \boldsymbol {e} _ {i} ^ {\prime}.}
$$

6. $\mathsf { C T } = \left( \{ \pmb { c } _ { i } \} _ { i \in [ \ell ] } , \{ \hat { \pmb { c } } _ { i } \} _ { i \in [ \ell ] } , \boxed { \mathsf { M S B } ( \tau ) } \right) .$ 

Fig. 5.12. Hyb11. 

# Analysis

For any adversary ?? and any $x \in \{ 0 , \ldots , 1 1 \}$ , let $p _ { \mathcal { A } , x } : \mathbb { N }  [ 0 , 1 ]$ denote the function such that for all $\lambda \in \mathbb { N } , p _ { \mathcal { A } , x } ( \lambda )$ is the probability that ${ \mathcal { A } } ,$ on input $1 ^ { \lambda } ,$ guesses the challenge bit correctly in the hybrid game Hyb??. From the definition of $| p _ { A , 0 } ( \lambda ) ^ { \smile } - 1 / 2 | = \mathsf { A d v } _ { \mathcal { A } } ^ { \mathsf { C P - A B E , S E L - L i - C P A } } ( \lambda )$ . Also, for all $\lambda \in \mathbb { N } , p _ { A , 1 1 } = 1 / 2$ $\mathsf { H y b } _ { 0 }$ , it follows that for all since there is no $\lambda \in \mathbb { N } ,$ , information of the challenge bit $b ~ \gets ~ \{ 0 , 1 \}$ selected by the challenger within the challenge ciphertext in $\mathsf { H y b } _ { 1 1 }$ . Hence, for all $\lambda \in \mathbb { N }$ , we clearly have 

$$
\operatorname{Adv} _ {\mathcal {A}} ^ {\mathrm{CP-ABE,SEL-LI-CPA}} (\lambda) \leq \sum_ {x \in [ 1 1 ]} | p _ {\mathcal {A}, x - 1} (\lambda) - p _ {\mathcal {A}, x} (\lambda) | \tag {5.1}
$$

Lemmas 5.1–5.11 will show that each term on the RHS of $\mathrm { E q . ~ } \left( 5 . 1 \right)$ is nothing but negligible. Hence, Theorem 5.2 follows. ⊓⊔ 

Lemma 5.1: For any adversary $\mathcal { A } , p _ { \mathcal { A } , 0 } ( \lambda ) = p _ { \mathcal { A } , 1 } ( \lambda )$ . 

Proof: Observe that the only difference between $\mathsf { H y b } _ { 0 }$ and ${ \mathsf { H y b } } _ { 1 }$ is with respect to the generation of the challenge ciphertext. More precisely, in the former hybrid the challenger generates the ??−1 vectors $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] } \mathrm { ~ a s ~ } \hat { c } _ { i } = M _ { i , 1 } ( s y ^ { \top } , \widehat { 0 , \ldots , 0 } ) + \mathrm { ~ } \sum M _ { i , j } v _ { j } - s H _ { \rho ( i ) } + \hat { e } _ { i }$ for all $i \in [ \ell ]$ , ??∈{2,...,??max } 

where $\{ v _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { m }$ . In contrast, in the latter hybrid the challenger generates those ??−1 vectors as $\hat { c } _ { i } = M _ { i , 1 } ( s y ^ { \top } , \ \overbrace { 0 , \ldots , 0 } ) + \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { i , j } \hat { v } _ { j } B _ { j } - s H _ { \rho ( i ) } + \hat { e } _ { i }$ for all $i \in [ \ell ]$ , where $\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ and $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n \times m }$ . 

However, since the vectors $\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ are uniformly and independently distributed over $\mathbb { Z } _ { q } ^ { n }$ and the matrices $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ are uniformly and independently distributed over $\mathbb { Z } _ { q } ^ { n \times m }$ it follows that the vectors $\{ \hat { v } _ { j } B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ are uniformly and independently distributed over $\mathbb { Z } _ { q } ^ { m }$ max . Hence, the views of the adversary ?? in the two hybrids are identical. This completes the proof of Lemma 5.1. ⊓⊔ 

Lemma 5.2: For any adversary ??, $p _ { \mathcal { A } , 1 } ( \lambda ) = p _ { \mathcal { A } , 2 } ( \lambda )$ . 

Proof: Let us consider the difference between ${ \mathsf { H y b } } _ { 1 }$ and ${ \mathsf { H y b } } _ { 2 }$ . The challenge and key query phases are identical in both hybrids. The only difference is with respect to the generation of the public parameters in the setup phase. More precisely, the only difference between ${ \mathsf { H y b } } _ { 1 }$ and ${ \mathsf { H y b } } _ { 2 }$ is that while generating the public parameters, the challenger samples the matrices $\{ H _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ in the former, while in the latter hybrid, the challenger sets the matrices $\{ H _ { u } \} _ { u \in \rho ( [ \ell ] ) }$ as $\begin{array} { r } { \pmb { H } _ { u } = M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \overset { m - 1 } { \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } } \right] + \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \pmb { B } _ { j } + H _ { u } ^ { \prime } } \end{array}$ for all $u \in$ $\rho ( [ \ell ] )$ , where $\{ H _ { u } ^ { \prime } \} _ { u \in \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times \overline { { m } } }$ . 

However, as the matrices {︀????−1(??),1 $\begin{array} { r } { \{ M _ { \rho ^ { - 1 } ( u ) , 1 } [ { \pmb { y } ^ { \top } } | \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } ^ { m - 1 } ] + \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \mathbf { B } _ { j } \ + } \end{array}$ ?? ′??}︀??∈??([ℓ]) $\pmb { H } _ { u } ^ { \prime } \bigr \} _ { u \in \rho ( [ \ell ] ) }$ with $\{ H _ { u } ^ { \prime } \} _ { u \in \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ are clearly uniformly distributed over $\mathbb { Z } _ { q } ^ { n \times m }$ , it follows that the views of the adversary ?? in the two hybrids are identical. Hence, Lemma 5.2 follows. ⊓⊔ 

Lemma 5.3: Assuming EnLT = (TrapGen, EnSamplePre) satisfies the leftover hash lemma with trapdoor (Lemma $3 . 4 ) , f o r$ any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 3 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 2 } ( \lambda ) - p _ { A , 3 } ( \lambda ) | \leq \mathsf { n e g l } _ { 3 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 2 } ( \lambda ) - p _ { A , 3 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb { N }$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { B } ^ { \mathsf { E n L T \_ H L - T r a p } , q , \sigma } ( \lambda ) \geq \eta ( \lambda )$ vEnLTLHL−Trap,??,?? (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb { N }$ 

Setup Phase: The reduction algorithm ℬ receives $1 ^ { \lambda } , q , \sigma$ from its $\mathsf { E n L T \mathsf { \Pi } } _ { \mathsf { L H L - T r a p } , q , \sigma }$ challenger. ℬ then invokes ?? and receives a selective access policy $( M , \rho )$ , where $M \in \{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \mathrm { m a x } } } \subset$ $\mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ and $\rho : [ \ell ] \to \mathbb { U }$ is the injective row-labeling function. Upon receipt it proceeds as 

1. It chooses dimensions $n , m .$ , and distributions ??lwe, ??1, ??2, ??big as described in Section 5. 

2. Next, it samples $\ b { y }  \mathbb { Z } _ { \ b { q } } ^ { n }$ . 

3. Then, it sends $1 ^ { n } , 1 ^ { m } , 1 ^ { | \rho ( [ \ell ] ) | }$ to its $\mathsf { E n L T \mathsf { \Pi } } _ { \mathsf { L H L - T r a p } , q , \sigma }$ challenger and receives back matrices $\{ ( A _ { u } , S _ { u } ) \} _ { u \in \rho ( [ \ell ] ) } \subset ( \mathbb { Z } _ { q } ^ { n \times m } ) ^ { 2 }$ . 

??∈??([ℓ]) 4. It also generates $\{ ( A _ { u } , \bar { T } _ { A _ { u } } ) \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) } \  \ \mathsf { T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q )$ such that $\{ A _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) } \ \in$ $\mathbb { Z } _ { q } ^ { n \times m } .$ . 

??5. Then, it samples $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n \times m }$ 

6. Subsequently, it sets ???? = ????−1(??),1 $\begin{array} { r } { \pmb { H } _ { u } = M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \widetilde { \pmb { 0 } ^ { \top } } | \cdots | \pmb { 0 } ^ { \top } \right] + \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \pmb { B } _ { j } + S _ { u } } \end{array}$ for all $u \in \rho ( [ \ell ] )$ . 

7. It also samples $\{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

8. It provides ?? with the public parameters 

$$
\mathsf {P K} = (n, m, q, \chi_ {\mathrm{lwe}}, \chi_ {1}, \chi_ {2}, \chi_ {\mathrm{big}}, \boldsymbol {y}, \left\{\boldsymbol {A} _ {u} \right\} _ {u \in \mathbb {U}}, \left\{\boldsymbol {H} _ {u} \right\} _ {u \in \mathbb {U}}).
$$

Key Query Phases: In both the pre-ciphertext and post-ciphertext key query phases, to answer a secret key query of ?? corresponding to some attribute set $U \subset \mathbb { U }$ , ℬ runs the following steps: 

1. It first samples $\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m }$ 

2. It also samples $\hat { \pmb { t } }  \chi _ { 1 }$ and sets $\pmb { t } = ( 1 , \hat { \pmb { t } } )$ . 

3. Subsequently, for all $u \in U \cap \rho ( [ \ell ] )$ , it sends ?? and the vector $\pmb { w } _ { u } = t \pmb { H } _ { u } ^ { \top } - \hat { k } _ { u } \pmb { A } _ { u } ^ { \top }$ to its EnL $T _ { \mathsf { L H L - T r a p } , q , \sigma }$ challenger, receives back $\pmb { r } _ { u } \in \mathbb { Z } ^ { m }$ , and sets $\tilde { k } _ { u } = r _ { u }$ . 

4. Also, for all $u \in U \backslash \rho ( [ \ell ] )$ , it generates ??˜?? ← EnSamplePre $\mathbf { \bar { \Phi } } _ { A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } - \hat { k } _ { u } A _ { u } ^ { \top } ) }$ itself. 

5. Next, for all $u \in U$ , it sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \hat { \pmb { k } } _ { u }$ 

6. It provides ?? the secret key 

$$
\mathsf {S K} = \left(\left\{\boldsymbol {k} _ {u} \right\} _ {u \in U}, \boldsymbol {t}\right).
$$

Challenge Phase: This phase is executed in an identical manner to that in ${ \mathsf { H y b } } _ { 2 }$ (or in $\mathsf { H y b } _ { 3 } )$ . More precisely, in this phase ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $s  \mathbb { Z } _ { q } ^ { n }$ and $\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m }$ $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m }$ 

3. Next, for all $i \in [ \ell ]$ , it sets 

$$
\boldsymbol {c} _ {i} = \boldsymbol {s} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i},
$$

$$
\hat {\boldsymbol {c}} _ {i} = M _ {i, 1} (\boldsymbol {s y} ^ {\top}, \overbrace {0 , \ldots , 0} ^ {m - 1}) + \sum_ {j \in \{2, \ldots , s _ {\max} \}} M _ {i, j} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {s H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}.
$$

4. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\{\boldsymbol {c} _ {i} \} _ {i \in [ \ell ]}, \{\hat {\boldsymbol {c}} _ {i} \} _ {i \in [ \ell ]}, \mathsf {M S B} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Guess: ?? eventually outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $b ^ { \prime } = b ,$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with $\mathsf { H y b } _ { 2 } \ \left( \mathrm { F i g } . \ 5 . 3 \right)$ or $\mathsf { H y b } _ { 3 }$ (Fig. 5.4) according as the matrices $\{ S _ { u } \} _ { u \in \rho ( [ \ell ] ) }$ it receives from its EnLTLHL−Trap,??,?? challenger during the Setup Phase are generated as $\{ \ddot { S } _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ or $\boldsymbol { S _ { u } } = \boldsymbol { A _ { u } } \boldsymbol { R _ { u } }$ for all $u \in \rho ( [ \ell ] )$ with $\{ \pmb { R } _ { \pmb { u } } \} _ { \pmb { u } \in \pmb { \rho } ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ . Hence, it follows that the advantage of ℬ in the EnLTLHL−Trap,??,?? game is at least $| p _ { A , 2 } ( \lambda ) - p _ { A , 3 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 5.3. ⊓⊔ 

Lemma 5.4: Assuming EnLT = (TrapGen, EnSamplePre) satisfies the ??-well sampledness of matrix property, for any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 4 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 3 } ( \lambda ) - p _ { A , 4 } ( \lambda ) | \leq \mathsf { n e g l } _ { 4 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 3 } ( \lambda ) - p _ { A , 4 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb { N }$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { \mathcal B } ^ { \mathsf { E n L T } _ { \mathsf { m a t r i x } , q , \sigma } } ( \lambda ) \geq \eta ( \lambda )$ vEnLTmatrix,??,??ℬ (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb { N }$ 

Setup Phase: The reduction algorithm ℬ receives $1 ^ { \lambda } , q , \sigma$ from its $\mathsf { E n L T } _ { \mathsf { m a t r i x } , q , \sigma }$ challenger. ℬ invo eceives a selective access policy $( M , \rho )$ , where $M \in \{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \operatorname* { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times s }$ ??max $\rho : [ \ell ] \to \mathbb { U }$ 

1. It chooses dimensions $n , m$ , and distributions ??lwe, $\chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathrm { b i g } }$ as described in Section 5. 

2. Next, it samples $\ b { y }  \mathbb { Z } _ { \ b { q } } ^ { n }$ . 

3. Then, it generates $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } }  \mathsf { T r a p } \mathsf { G e n } ( 1 ^ { n } , 1 ^ { m } , q )$ such that $\left\{ A _ { u } \right\} _ { u \in \mathbb { U } } \in \mathbb { Z } _ { q } ^ { n \times m }$ 

4. Subsequently, it sends $1 ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , 1 ^ { m - 1 } , 1$ to its EnLTmatrix,??,?? challenger and receives back a matrix $\pmb { { B } } ^ { \prime } = \left[ \pmb { { B } } _ { 2 } ^ { \prime \top } | \cdots | \pmb { { B } } _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } \in \mathbb { Z } _ { q } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) \times ( m - 1 ) }$ . 

5. It additionally samples $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ . And sets $B _ { j } ~ = ~ \left[ b _ { j } ^ { \prime \top } | B _ { j } ^ { \prime } \right]$ for all $\forall j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ . 

6. Next, it samples $\{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ and sets $\pmb { H } _ { u } = M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } ^ { m - 1 } \right] +$ 1 $\sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + A _ { u } R _ { u }$ for all $u \in \rho ( [ \ell ] )$ . 

7. It also samples $\begin{array} { r } { \{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } . } \end{array}$ 

8. It provides ?? with the public parameters 

$$
\mathsf {P K} = (n, m, q, \chi_ {\mathrm{lwe}}, \chi_ {1}, \chi_ {2}, \chi_ {\mathrm{big}}, \boldsymbol {y}, \left\{\boldsymbol {A} _ {u} \right\} _ {u \in \mathbb {U}}, \left\{\boldsymbol {H} _ {u} \right\} _ {u \in \mathbb {U}}).
$$

Key Query Phases: In both the pre-ciphertext and post-ciphertext key query phases, to answer a secret key query of ?? corresponding to some attribute set $U \subset \mathbb { U }$ , ℬ runs the following steps: 

1. It first samples {︁??^?? }︁??∈?? $\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m }$ 

2. It also samples $\hat { \pmb { t } }  \chi _ { 1 }$ and sets $\pmb { t } = ( 1 , \hat { \pmb { t } } )$ . 

3. Next, it generates ??˜?? ← EnSample $\mathsf { P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } - \hat { k } _ { u } A _ { u } ^ { \top } )$ for all $u \in U$ 

4. Then, it sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \hat { \pmb { k } } _ { u }$ for all $u \in U$ . 

5. It provides ?? the secret key 

$$
\mathsf {S K} = \left(\{\boldsymbol {k} _ {u} \} _ {u \in U}, \boldsymbol {t}\right).
$$

Challenge Phase: This phase is executed in an identical manner to that in $\mathsf { H y b } _ { 3 }$ (or in $\mathsf { H y b } _ { 4 } )$ . More precisely, in this phase ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $s  \mathbb { Z } _ { q } ^ { n }$ and $\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

2. It also samples $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m }$ and $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m }$ 

3. Next, for all $i \in [ \ell ]$ , it sets 

$$
\begin{array}{l} \boldsymbol {c} _ {i} = \boldsymbol {s} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i}, \\ \hat {\boldsymbol {c}} _ {i} = M _ {i, 1} (\boldsymbol {s y} ^ {\top}, \overbrace {0 , \dots , 0} ^ {m - 1}) + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {s H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}. \\ \end{array}
$$

4. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\{\boldsymbol {c} _ {i} \} _ {i \in [ \ell ]}, \{\hat {\boldsymbol {c}} _ {i} \} _ {i \in [ \ell ]}, \mathsf {M S B} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Guess: ?? eventually outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $\ b ^ { \prime } = b$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with $\mathsf { H y b } _ { 3 }$ (Fig. 5.4) or $\mathsf { H y b } _ { 4 } ~ ( \mathrm { F i g . ~ 5 . 5 } )$ according as the matrix $\bar { \mathbf { \delta B ^ { \prime } } } \in \mathcal { Z } _ { q } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) \times ( m - 1 ) }$ it obtained from its $\mathsf { E n L T } _ { \mathsf { m a t r i x } , q , \sigma }$ challenger is generated as $\begin{array} { r } { \mathbf { { \delta } } B ^ { \prime } \mathbf { { \delta } }  \mathbb { Z } _ { q } ^ { n ( s _ { \operatorname* { m a x } } ^ { * } - 1 ) \times ( m - 1 ) } } \end{array}$ or $( B ^ { \prime } , T _ { B ^ { \prime } } ) \gets$ $\mathsf { T r a p G e n } ( 1 ^ { n ( s _ { \mathrm { m a x } } - 1 ) } , \hat { 1 } ^ { m - 1 } , q )$ . Hence, it follows that the advantage of ℬ in the EnLTmatrix $, q , \sigma$ game is at least $| p _ { A , 3 } ( \lambda ) - p _ { A , 4 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 5.4. ⊓⊔ 

Lemma 5.5: For any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 5 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 4 } ( \lambda ) - p _ { A , 5 } ( \lambda ) | \leq \mathsf { n e g l } _ { 5 } ( \lambda )$ . 

Proof: Let us consider the difference between $\mathsf { H y b } _ { 4 }$ and $\mathsf { H y b } _ { 5 }$ . The setup and challenge phases are identical in both games. The only difference in the two games is with respect to the secret key queries. In particular, for each secret key query of the adversary corresponding to some attribute set $U ~ \subset ~ \mathbb { U }$ , the key components $\{ k _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }$ are computed differently in the two games. In $\mathsf { H y b } _ { 4 }$ , for all $u \in { \cal U } \cap \rho ( [ \ell ] )$ , the challenger sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u }$ , where $\hat { k } _ { u } ~ \gets ~ \chi _ { \mathrm { b i g } } ^ { m }$ and $\tilde { \boldsymbol { k } } _ { u } ~ \gets ~ \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } - \hat { k } _ { u } A _ { u } ^ { \top } )$ with $\pmb { t } ~ = ~ ( 1 , \hat { t } )$ such that $\hat { \pmb { t } }  \chi _ { 1 }$ . In contrast, in $\mathsf { H y b } _ { 5 }$ , for all $u \ \in \ U \cap \rho ( [ \ell ] )$ , the challenger sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } +$ ??˜?? + ????⊤?? where ??^?? ← ????big, ??˜?? ← EnSamplePre(????, ??????, ??, ??(????−1(??),1 ??⊤| ⏞ ⏟ 0⊤| · · · |0⊤ $\tilde { k } _ { u } + t R _ { u } ^ { \top }$ $\hat { \pmb { k } } _ { u }  \chi _ { \sf b i g } ^ { m } , \ : \tilde { \pmb { k } } _ { u } $ $( A _ { u } , T _ { A _ { u } } , \sigma , { \pmb { t } } ( M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { \mathscr { y } } ^ { \top } | \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } ^ { m - 1 } \right] ) ^ { \top } +$ $\begin{array} { r } { \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \pmb { t } ( M _ { \rho ^ { - 1 } ( u ) , j } \pmb { B } _ { j } ) ^ { \top } - \hat { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } ) , \pmb { t } = ( 1 , \hat { \pmb { t } } ) } \end{array}$ with $\hat { \pmb { t } }  \chi _ { 1 }$ , and $\pmb { R } _ { u } \gets \{ - 1 , 1 \} ^ { m \times m } .$ . 

First, note that in both the hybrid games, for each of the secret key queries of the adversary corresponding to some attribute set ??, we have $\pmb { A } _ { u } \pmb { k } _ { u } ^ { \top } = \pmb { H } _ { u } \pmb { t } ^ { \top }$ for all $u \in U \cap \rho ( [ \ell ] )$ . This follows from the fact that ???? = ????−1(??),1 $\begin{array} { r } { \pmb { H } _ { u } = M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \overset { m - 1 } { \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } } \right] + \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \pmb { B } _ { j } + A _ { u } \pmb { R } _ { u } } \end{array}$ for all $u \in U \cap \rho ( [ \ell ] )$ and the setting of the vectors $\{ k _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) } ^ { - }$ in the two hybrids. Next, using the triangle inequality for statistical distance and the smudging lemma, since $\hat { B } > ( m ^ { 3 / 2 } \sigma + 1 ) 2 ^ { \lambda }$ holds, we can argue that there exists a negligible function $\mathsf { n e g l } _ { \mathsf { s m u d g e } } ( \cdot )$ such that for all $\lambda \in \mathbb { N } ,$ , $m \ \in \ \mathbb { N } , \ \mathsf { S D } ( \mathscr { D } _ { 1 } , \mathscr { D } _ { 3 } ) \ \leq \ \mathsf { S D } ( \mathscr { D } _ { 1 } , \mathscr { D } _ { 2 } ) + \mathsf { S D } ( \mathscr { D } _ { 2 } , \mathscr { D } _ { 3 } ) \ \leq m \cdot \mathsf { n e g l } _ { \mathsf { s m u d g e } } ( \lambda ) + m \cdot \mathsf { n e g l } _ { \mathsf { s m u d g e } } ( \lambda ) \ = \ \mathsf { f o r } ,$ $2 m \cdot \mathsf { n e g l } _ { \mathsf { s m u d g e } } ( \lambda )$ , where 

$$
\mathcal {D} _ {1} \equiv \left\{\hat {\boldsymbol {k}} _ {u} + \tilde {\boldsymbol {k}} _ {u} \mid \hat {\boldsymbol {k}} _ {u} \leftarrow \chi_ {\mathrm{big}} ^ {m}, \tilde {\boldsymbol {k}} _ {u} \in (\mathbb {Z} \cap [ - \sqrt {m} \sigma , \sqrt {m} \sigma ]) ^ {m} \right\},
$$

$$
\mathcal {D} _ {2} \equiv \left\{\hat {\boldsymbol {k}} _ {u} \mid \hat {\boldsymbol {k}} _ {u} \leftarrow \chi_ {\mathrm{big}} ^ {m} \right\},
$$

$$
\mathcal {D} _ {3} \equiv \left\{\hat {\boldsymbol {k}} _ {u} + \tilde {\boldsymbol {k}} _ {u} + (1, \hat {\boldsymbol {t}}) \boldsymbol {R} _ {u} ^ {\top} \mid \hat {\boldsymbol {k}} _ {u} \leftarrow \chi_ {\mathrm{big}} ^ {m}, \tilde {\boldsymbol {k}} _ {u} \in (\mathbb {Z} \cap [ - \sqrt {m} \sigma , \sqrt {m} \sigma ]) ^ {m}, \hat {\boldsymbol {t}} \leftarrow \chi_ {1}, \boldsymbol {R} _ {u} \in \{- 1, 1 \} ^ {m \times m} \right\}.
$$

As a result, if the total number of secret key queries made by the adversary be $q _ { \mathsf { k e y } } = q _ { \mathsf { k e y } } ( \lambda )$ , then for any $\lambda \in \mathbb { N }$ , 

$$
\left| p _ {\mathcal {A}, 4} (\lambda) - p _ {\mathcal {A}, 5} (\lambda) \right| \leq q _ {\text {key}} (\lambda) \cdot \left| U \cap \rho ([ \ell ]) \right| \cdot 2 m \cdot \operatorname{negl} _ {\text {smudge}} (\lambda).
$$

⊓⊔ 

Lemma 5.6: Assuming EnLT = (TrapGen, EnSamplePre) satisfies $( q , \sigma )$ -well sampledness of preimage, for any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 6 } ( \cdot )$ such that for all $\lambda \in \mathbb { N }$ , $| p _ { A , 5 } ( \lambda ) - p _ { A , 6 } ( \lambda ) | \leq \mathsf { n e g l } _ { 6 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 5 } ( \lambda ) - p _ { A , 6 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb { N }$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { B } ^ { \mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma } } ( \lambda ) \geq \eta ( \lambda )$ vEnLTpreimage,??,??ℬ (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb { N }$ 

Setup Phase: The reduction algorithm ℬ receives $1 ^ { \lambda } , q , \sigma$ from its $\mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ challenger. ℬ then invokes ?? and receives a selective access policy $( M , \rho )$ , where $M \in \{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \mathrm { m a x } } } \subset$ $\mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ and $\rho : [ \ell ] \to \mathbb { U }$ is the injective row-labeling function. Upon receipt it proceeds as 

1. It chooses dimensions $n , m$ , and distributions $\chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } }$ as described in Section 5. 

2. Next, it samples $\ b { y }  \mathbb { Z } _ { \ b { q } } ^ { n }$ . 

3. Then, it generates $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } } $ TrapGen $( 1 ^ { n } , 1 ^ { m } , q )$ such that $\left\{ A _ { u } \right\} _ { u \in \mathbb { U } } \in \mathbb { Z } _ { q } ^ { n \times m }$ 

4. Subsequently, it sends $1 ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , 1 ^ { m - 1 } , 1 ^ { 1 }$ to its EnLTpreimage,??,?? challenger and receives back a matrix $\pmb { { B } } ^ { \prime } = \left[ \pmb { { B } } _ { 2 } ^ { \prime \top } | \cdots | \pmb { { B } } _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } \in \mathbb { Z } _ { q } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) \times ( m - 1 ) }$ . 

5. It additionally samples {︁??′?? }︁??∈{2,...,??max } $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ . And sets $B _ { j } ~ = ~ \big [ b _ { j } ^ { \prime \top } | B _ { j } ^ { \prime } \big ]$ for all $\forall j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ . 

6. Next, it samples $\{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ and sets ${ \cal H } _ { u } = M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \underbrace { \langle \langle \langle \langle \langle \langle \overline { { \bf ~ \sigma } } | } _ { \bf { \sigma } | \sigma | \cdot | \cdot \cdot | 0 \rangle } \right] + \mathrm { \Gamma }$ $\begin{array} { r } { \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + A _ { u } R _ { u } } \end{array}$ for all $u \in \rho ( [ \ell ] )$ . 

7. It also samples $\{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

8. It provides ?? with the public parameters 

$$
\mathsf {P K} = (n, m, q, \chi_ {\mathrm{lwe}}, \chi_ {1}, \chi_ {2}, \chi_ {\mathrm{big}}, \boldsymbol {y}, \left\{\boldsymbol {A} _ {u} \right\} _ {u \in \mathbb {U}}, \left\{\boldsymbol {H} _ {u} \right\} _ {u \in \mathbb {U}}).
$$

Key Query Phases: In both the pre-ciphertext and post-ciphertext key query phases, to answer a secret key query of ?? corresponding to some attribute set $U \subset \mathbb { U }$ , ℬ runs the following steps: 

1. It first samples $\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m }$ ← ????big. 

2. Then, it makes a preimage query to its En $\mathsf { \Pi } _ { - } \mathsf { T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ challenger by sending the index 1, receives back a vector $\pmb { r } \in \mathbb { Z } ^ { m - 1 }$ , and sets $\hat { t } = r$ and ${ \bf \Psi } _ { t } = ( 1 , \hat { t } )$ . 

3. Subsequently, for all $u \in U \cap \rho ( [ \ell ] )$ , it generates the vector $\tilde { k } _ { u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { \mathbf { { A } } _ { u } } , \sigma _ { \mathbf { { \lambda } } }$ $\begin{array} { r } { \pmb { t } ( M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \widetilde { \pmb { \ 0 } ^ { \top } } | \cdots | \pmb { 0 } ^ { \top } \right] ) ^ { \top } + \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \pmb { t } ( M _ { \rho ^ { - 1 } ( u ) , j } \pmb { B } _ { j } ) ^ { \top } - \hat { k } _ { u } \pmb { A } _ { u } ^ { \top } ) } \end{array}$ ??(????−1(??),1 and sets $k _ { u } =$ $\hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u } + t \bar { \pmb { R } } _ { u } ^ { \top }$ . 

4. Also, for all $u \in U \setminus \rho ( [ \ell ] )$ , it generates $\tilde { k } _ { u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } - \hat { k } _ { u } A _ { u } ^ { \top } )$ and sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u }$ . 

5. It hands ?? the secret key 

$$
\mathsf {S K} = \left(\{\boldsymbol {k} _ {u} \} _ {u \in U}, \boldsymbol {t}\right).
$$

Challenge Phase: This phase is executed in an identical manner to that in $\mathsf { H y b } _ { 5 }$ (or in $\mathsf { H y b } _ { 6 } )$ . More precisely, in this phase ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $s  \mathbb { Z } _ { q } ^ { n }$ and $\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m }$ $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m }$ 

3. Next, for all $i \in [ \ell ]$ , it sets 

$$
\boldsymbol {c} _ {i} = \boldsymbol {s} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i},
$$

$$
\hat {\boldsymbol {c}} _ {i} = M _ {i, 1} (\boldsymbol {s y} ^ {\top}, \overbrace {0 , \ldots , 0} ^ {m - 1}) + \sum_ {j \in \{2, \ldots , s _ {\max} \}} M _ {i, j} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {s H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}.
$$

4. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\{\boldsymbol {c} _ {i} \} _ {i \in [ \ell ]}, \{\hat {\boldsymbol {c}} _ {i} \} _ {i \in [ \ell ]}, \mathsf {M S B} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Guess: ?? eventually outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $\ b ^ { \prime } = b$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with $\mathsf { H y b } _ { 5 } ~ ( \mathrm { F i g } . ~ 5 . 6 )$ if for each of the secret key queries of ?? corresponding to some attribute set $U \subset \mathbb { U }$ , the vector ?? that ℬ receives from its $\mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ challenger is generated as $\pmb { r } \gets \chi _ { 1 } ^ { m - 1 }$ . On the other hand, the game simulated by the reduction algorithm $\boldsymbol { B }$ coincides with ${ \mathsf { H y b } } _ { 6 }$ (Fig. 5.7) if for each of the secret key queries of ?? corresponding to some attribute set $U \subset \mathbb { U }$ , the vector ?? that $\boldsymbol { B }$ receives from its EnLTpreimage,??,?? challenger is generated as $r \gets \mathsf { E n S a m p l e P r e } ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , w )$ with some fresh $\pmb { w } \gets \mathbb { Z } _ { q } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) }$ . This is because the vector $( d _ { 2 } { \pmb y } + { \pmb f } _ { 2 } , \dots , d _ { s _ { \operatorname* { m a x } } } { \pmb y } + { \pmb f } _ { s _ { \operatorname* { m a x } } } )$ with $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ , as originally used while answering each secret key query of ?? in ${ \mathsf { H y b } } _ { 6 }$ $\mathrm { ( F i g . ~ 5 . 7 ) }$ , is uniformly and independently distributed over $\mathbb { Z } _ { q } ^ { n ( s _ { \mathrm { m a x } } - 1 ) }$ . Hence, it follows that the advantage of ℬ in the EnLTpreimage,??,?? game is at least $| p _ { A , 5 } ( \lambda ) - p _ { A , 6 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 5.6. ⊓⊔ 

Lemma 5.7: For any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 7 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 6 } ( \lambda ) - p _ { A , 7 } ( \lambda ) | \leq \mathsf { n e g l } _ { 7 } ( \lambda )$ . 

Proof: Let us consider the difference between ${ \mathsf { H y b } } _ { 6 }$ and ${ \mathsf { H y b } } _ { 7 }$ . The setup and challenge phases are identical in the two hybrids. The only difference is with respect to the generation of the secret keys queried by the adversary ?? in the two hybrids. More precisely, in ${ \mathsf { H y b } } _ { 6 }$ , while generating a secret key queried by the adversary ?? corresponding to some attribute set $U \subset \mathbb { U }$ , the challenger samples the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ and generates the vectors {︁??˜?? }︁??∈??∩??([ℓ]) $\left\{ \tilde { k } _ { u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) }$ as ??˜?? ← EnSamplePre $( A _ { u } , T _ { A _ { u } } , \sigma , \mathbf { t } ( M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \pmb { y } ^ { \top } | \overset { m - 1 } { \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } } \right] ) ^ { \top } +$ $\begin{array} { r } { \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } { \pmb { t } } ( M _ { \rho ^ { - 1 } ( u ) , j } { \pmb { B } } _ { j } ) ^ { \top } - \hat { \pmb { k } } _ { u } { \pmb { A } } _ { u } ^ { \top } ) } \end{array}$ . In contrast, in ${ \mathsf { H y b } } _ { 7 }$ , the challenger samples the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ with the restriction thd generates the vectors $\begin{array} { r } { \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \pmb { f } _ { j } = z _ { u } + \hat { k } _ { u } \pmb { A } _ { u } ^ { \top } } \end{array}$ $u \in U \cap \rho ( [ \ell ] )$ $\left\{ \tilde { k } _ { u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) }$ $\tilde { k } _ { u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma$ $z _ { u } )$ for all $u \in U \cap \rho ( [ \ell ] )$ , where $\{ z _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n }$ . 

First, note that by the restrictions of the weak selective security game, we have (a) the rows of the access matrix ?? having indices in $\rho ^ { - 1 } ( U )$ are linearly independent, i.e., no non-zero linear combination of those rows over $\mathbb { Z } _ { q }$ can span the vector $\mathbf { 0 } \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } }$ and (b) those rows are unauthorized with respect to the access policy $( M , \rho ) , \mathrm { i . e . }$ , no linear combination of those rows over $\mathbb { Z } _ { q }$ can span the vector $( 1 , 0 , \dots , 0 ) \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } }$ . Combining facts (a) and (b), it readily follows that no non-zero linear combination over $\mathbb { Z } _ { q }$ of the vectors obtained by removing the first entries of the rows of ?? having indices in $\rho ^ { - 1 } ( U )$ can span $\mathbf { 0 } \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } - 1 }$ , or in other words, those vectors are linearly independent. Hence, the sampling of the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \subset \mathbb { Z } _ { q } ^ { n }$ in $\mathsf { H y b } _ { 7 }$ is well-defined. Moreover, due to the fact that the vectors $\{ z _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }$ are sampled uniformly from $\mathbb { Z } _ { q } ^ { n }$ , it follows that the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \subset \mathbb { Z } _ { q } ^ { n }$ sampled in ${ \mathsf { H y b } } _ { 7 }$ are also uniformly and independently distributed over $\mathbb { Z } _ { q } ^ { n }$ max   . Hence, it follows that the distributions of the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \subset \mathbb { Z } _ { q } ^ { n }$ are in fact identical in the two hybrids. 

Now, we claim that the distributions of the vectors {︁??˜?? }︁??∈??∩??([ℓ]) i $\left\{ \tilde { k } _ { u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) }$ n the two hybrids are also identical. From the definitions of the vectors {︁??˜?? }︁??∈??∩??([ℓ]) i $\left\{ \tilde { k } _ { u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) }$ n the two hybrids, it follows that to prove the above claim it would be sufficient to show that $\mathbf { \delta } \mathbf { \Sigma } \mathbf { \Sigma } \mathbf { \Sigma } \mathbf { \Sigma } \mathbf { \Sigma } \mathbf { \Sigma } \mathbf { \Sigma } \left[ \mathbf { \Sigma } _ { \mathbf { \Sigma } ^ { \top } | \mathbf { \widehat { 0 ^ { \top } } | \cdot \cdot \cdot | 0 ^ { \top } } } \right] \neg \mathbf { \Sigma } \mathbf { \Sigma } + \mathbf { \Sigma }$ $\begin{array} { r } { \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \pmb { t } ( M _ { \rho ^ { - 1 } ( u ) , j } \pmb { B } _ { j } ) ^ { \top } - \hat { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } = \ b { z } _ { u } } \end{array}$ for all $u \in U \cap \rho ( [ \ell ] )$ in ${ \mathsf { H y b } } _ { 7 }$ . Observe that in ${ \mathsf { H y b } } _ { 7 }$ , $\pmb { t } \pmb { B } _ { j } ^ { \top } = d _ { j } \pmb { y } + \pmb { f } _ { j }$ for all $j \in \{ 2 , \dots , s _ { \mathrm { m a x } } \}$ and $t \left[ \underset { y ^ { \top } \mid \mathbf { 0 } ^ { \top } \mid \cdots \mid \mathbf { 0 } ^ { \top } } { \overbrace { \mathbf { 0 } ^ { \top } \mid \mathbf { \ldots } \mathbf { \cdot } \mid \mathbf { 0 } ^ { \top } } ^ { m - 1 } } \right] ^ { \top } = y$ since ?? is of the form 

$\pmb { t } = ( 1 , \hat { \pmb { t } } )$ . Hence, for all $u \in U \cap \rho ( [ \ell ] )$ , we have 

$$
\begin{array}{l} \boldsymbol {t} (M _ {\rho^ {- 1} (u), 1} \left[ \boldsymbol {y} ^ {\top} | \overbrace {\boldsymbol {0} ^ {\top} | \cdots | \boldsymbol {0} ^ {\top}} ^ {m - 1} \right]) ^ {\top} + \sum_ {j \in \{2, \dots , s _ {\max} \}} \boldsymbol {t} (M _ {\rho^ {- 1} (u), j} \boldsymbol {B} _ {j}) ^ {\top} - \hat {\boldsymbol {k}} _ {u} \boldsymbol {A} _ {u} ^ {\top} \\ = M _ {\rho^ {- 1} (u), 1} \boldsymbol {y} + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {\rho^ {- 1} (u), j} \left(d _ {j} \boldsymbol {y} + \boldsymbol {f} _ {j}\right) - \hat {\boldsymbol {k}} _ {u} \boldsymbol {A} _ {u} ^ {\top} \\ = \left(\sum_ {j \in [ s _ {\max} ]} M _ {\rho^ {- 1} (u), j} d _ {j}\right) \boldsymbol {y} + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {\rho^ {- 1} (u), j} \boldsymbol {f} _ {j} - \hat {\boldsymbol {k}} _ {u} \boldsymbol {A} _ {u} ^ {\top} \\ = \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {\rho^ {- 1} (u), j} \boldsymbol {f} _ {j} - \hat {\boldsymbol {k}} _ {u} \boldsymbol {A} _ {u} ^ {\top}, \text {   since   } d _ {1} = 1, \sum_ {j \in [ s _ {\max} ]} M _ {\rho^ {- 1} (u), j} d _ {j} = 0 \text {   by   the   choice   of   the   } \boldsymbol {d} \\ = (\pmb {z} _ {u} + \hat {\pmb {k}} _ {u} \pmb {A} _ {u} ^ {\top}) - \hat {\pmb {k}} _ {u} \pmb {A} _ {u} ^ {\top} = \pmb {z} _ {u}. \\ \end{array}
$$

In view of the above, it follows that the views of the adversary ?? in the two hybrids are identical. Hence, Lemma 5.7 follows. ⊓⊔ 

Lemma 5.8: Assuming EnLT = (TrapGen, EnSamplePre) satisfies $( q , \sigma )$ -well sampledness of preimage, for any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 8 } ( \cdot )$ such that for all $\lambda \in \mathbb { N }$ , $| p _ { A , 7 } ( \lambda ) - p _ { A , 8 } ( \lambda ) | \leq \mathsf { n e g l } _ { 8 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 7 } ( \lambda ) - p _ { A , 8 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb N$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that AdvEnℬ LTpreimage,??,?? (??) ≥ ??(??) for all ?? ∈ ℕ. $( \lambda ) \geq \eta ( \lambda )$ $\lambda \in \mathbb { N }$ 

Setup Phase: The reduction algorithm ℬ receives $1 ^ { \lambda } , q , \sigma$ from its EnLTpreimage,??,?? challenger. ℬ then invokes ?? and receives a selective access policy $\mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ and $\rho : [ \ell ] \to \mathbb { U }$ is the injective row-labeling function. Upon receipt it proceeds as $( M , \rho )$ , where $M \in \{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \mathrm { m a x } } } \subset$ 

1. It chooses dimensions ??, ??, and distributions $\chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } }$ as described in Section 5. 

2. Next, it samples $\ b { y }  \mathbb { Z } _ { \ b { q } } ^ { n }$ . 

3. Then, it sends $1 ^ { n } , 1 ^ { m } , 1 ^ { \bar { | } \rho ( [ \ell ] ) | }$ to its EnLTpreimage,??,?? challenger and receives back matrices $\{ A _ { u } \} _ { u \in \rho ( [ \ell ] ) } \in \mathbb { Z } _ { q } ^ { n \times m }$ . 

??∈??([ℓ]) 4. It also generates $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) } \  \ \mathsf { T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q )$ such that $\{ A _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) } \ \in$ $\mathbb { Z } _ { q } ^ { n \times m }$ . 

5. Then, it generates $( \boldsymbol { B } ^ { \prime } = [ \boldsymbol { B } _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | \boldsymbol { B } _ { s _ { \mathrm { m a x } } } ^ { \prime \top } ] ^ { \top } , T _ { B ^ { \prime } } ) \ $ TrapGen(1??(??max−1), 1??−1, ??) such that {︁??′?? }︁??∈{2,...,??max } $\left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in \mathbb { Z } _ { q } ^ { n \setminus ( m - 1 ) }$ ∈ ℤ??×(??−1)?? . 

6. It additionally samples $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ . And sets $B _ { j } ~ = ~ \big [ b _ { j } ^ { \prime \top } | B _ { j } ^ { \prime } \big ]$ for all $\forall j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ . 

7. Next, it samples $\{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ and sets $\pmb { H } _ { u } = M _ { \rho ^ { - 1 } } ( u ) , 1 \left[ \pmb { y } ^ { \top } | \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } ^ { m - 1 } \right] +$ $\sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + A _ { u } R _ { u }$ for all $u \in \rho ( [ \ell ] )$ . 

8. It also samples $\{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

9. It provides ?? with the public parameters 

$$
\mathsf {P K} = (n, m, q, \chi_ {\mathrm{lwe}}, \chi_ {1}, \chi_ {2}, \chi_ {\mathrm{big}}, \boldsymbol {y}, \left\{\boldsymbol {A} _ {u} \right\} _ {u \in \mathbb {U}}, \left\{\boldsymbol {H} _ {u} \right\} _ {u \in \mathbb {U}}).
$$

Key Query Phases: In both the pre-ciphertext and post-ciphertext key query phases, to answer a secret key query of ?? corresponding to some attribute set $U \subset \mathbb { U }$ , ℬ runs the following steps: 

1. It first samples $\{ \hat { k } _ { u } \} _ { u \in I J }  \chi _ { \mathsf { b i g } } ^ { m } .$ ??∈?? ← ????big. 

2. Then, for all $u \in U \cap \bar { \rho ( [ \ell ] ) }$ , it sends a preimage query to its $\mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ challenger by sending the index ??, receives back a vector $\boldsymbol { r } _ { u }$ from the challenger, and sets $\tilde { k } _ { u } = r _ { u }$ . 

3. After that, it determines a vector ?? $\in \mathbb { Z } _ { q } ^ { s _ { \mathrm { m a x } } }$ such that $d _ { 1 } = 1$ and $\begin{array} { r } { \sum _ { j \in [ s _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } d _ { j } = 0 } \end{array}$ for all $u \in U \cap \rho ( [ \ell ] )$ . 

4. Next, it samples {???? }??∈{2,...,?? } $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \qquad \qquad \mathbb { Z } _ { q } ^ { n }$ such that the equation $\begin{array} { r } { - \sum _ { j \in \{ 2 , . . . , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \pmb { f } _ { j } \ = \ \tilde { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } + \hat { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } } \end{array}$ holds for all $u \ \in \ U \ \cap \ \rho ( [ \ell ] )$ . If more than one solution exists for the above system of equations, the challenger picks the vectors $f _ { 2 } , \dots , f _ { s _ { \mathrm { m a x } } }$ by sampling uniformly over the set of solutions. 

max 5. Then, it generates $\hat { t } \gets \mathsf { E n S a m p l e P r e } ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } y + f _ { 2 } - b _ { 2 } ^ { \prime } , \dots , d _ { s _ { \operatorname* { m a x } } } y + f _ { s _ { \operatorname* { m a x } } } - b _ { s _ { \operatorname* { m a x } } } ^ { \prime } ) )$ and sets $\pmb { t } = ( 1 , \hat { \pmb { t } } )$ .. 

6. Next, for all $u \in U \cap \rho ( [ \ell ] )$ , it sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u } + t \pmb { R } _ { u } ^ { \top }$ 

7. Additionally, for all $u \in U \backslash \rho ( [ \ell ] )$ ), it generates $\tilde { \boldsymbol { k } } _ { u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } - \hat { k } _ { u } A _ { u } ^ { \top } )$ and sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u }$ . 

8. It hands ?? the secret key 

$$
\mathsf {S K} = \left(\left\{\boldsymbol {k} _ {u} \right\} _ {u \in U}, \boldsymbol {t}\right).
$$

Challenge Phase: This phase is executed in an identical manner to that in $\mathsf { H y b } _ { 7 }$ (or in $\mathsf { H y b } _ { 8 } )$ . More precisely, in this phase ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $s  \mathbb { Z } _ { q } ^ { n }$ and $\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

2. It also samples $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m }$ and $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

3. Next, for all $i \in [ \ell ]$ , it sets 

$$
\boldsymbol {c} _ {i} = \boldsymbol {s} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i},
$$

$$
\hat {\boldsymbol {c}} _ {i} = M _ {i, 1} (\boldsymbol {s y} ^ {\top}, \overbrace {0 , \dots , 0} ^ {m - 1}) + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {s H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}.
$$

4. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\left\{\boldsymbol {c} _ {i} \right\} _ {i \in [ \ell ]}, \left\{\hat {\boldsymbol {c}} _ {i} \right\} _ {i \in [ \ell ]}, \mathsf {M S B} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Guess: ?? eventually outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $\ b ^ { \prime } = b$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with ${ \sf H y b } _ { 7 } \left( \mathrm { F i g . ~ } 5 . 8 \right)$ or $\mathsf { H y b } _ { 8 } \left( \mathrm { F i g . \ 5 . 9 } \right)$ according as for each of the secret key queries of ?? corresponding to some attribute set $U \subset \mathbb { U }$ , each of the vectors $\{ r _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }$ that ℬ receives from its EnLTpreimage,??,?? challenger is generated as ???? ← EnSamplePre $( A _ { u } , T _ { A _ { u } } , \overleftrightarrow { \boldsymbol { \sigma } } , \boldsymbol { z _ { u } } )$ with some fresh $z _ { u } \gets \mathbb { Z } _ { q } ^ { n }$ or $r _ { u } \gets \chi _ { 2 }$ . Hence, it follows that the advantage of ℬ in the EnLTpreimage,??,?? game is at least $| p _ { A , \tilde { \tau } } ( \lambda ) - p _ { A , 8 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 5.8. ⊓⊔ 

Lemma 5.9: Assuming EnLT = (TrapGen, EnSamplePre) satisfies the ??-well sampledness of matrix property, for any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 9 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 8 } ( \lambda ) - p _ { A , 9 } ( \lambda ) | \leq \mathsf { n e g l } _ { 9 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ （ such that $| p _ { A , 8 } ( \lambda ) - p _ { A , 9 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb { N }$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { \mathcal B } ^ { \mathsf { E n L T } _ { \mathsf { m a t r i x } , q , \sigma } } ( \lambda ) \geq \eta ( \lambda )$ vEnLTmatrix,??,?? (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb { N }$ 

Setup Phase: The reduction algorithm ℬ receives $1 ^ { \lambda } , q , \sigma$ from its EnLTmatrix,??,?? challenger. ℬ then invokes ?? and receives a selective access policy $\mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ and $\rho : [ \ell ] \to \mathbb { U }$ is the injective row-labeling function. Upon receipt it proceeds as $( M , \rho )$ , where $M \in \{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \mathrm { m a x } } } \subset$ 

1. It chooses dimensions $n , m$ , and distributions $\chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } }$ as described in Section 5. 

2. Next, it samples $\ b { y }  \mathbb { Z } _ { \ b { q } } ^ { n }$ . 

3. Then, it sends $1 ^ { n } , 1 ^ { m } , 1 ^ { \left| \rho ( \left[ \ell \right] ) \right| }$ to its $\mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ challenger and receives back matrices $\{ A _ { u } \} _ { u \in \rho ( [ \ell ] ) } \in \mathbb { Z } _ { q } ^ { n \times m }$ . 

4. It also generates $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) } \  \ \mathsf { T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q )$ such that $\{ A _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) } \ \in$ $\mathbb { Z } _ { q } ^ { n \times m }$ . 

5. Then, it generates $( \pmb { { \cal B } } ^ { \prime } = \left[ \pmb { { \cal B } } _ { 2 } ^ { \prime \top } | \cdots | \pmb { { \cal B } } _ { s _ { \mathrm { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { { \pmb { { \cal B } } } ^ { \prime } } ) \gets \mathsf { T r a p G e n } ( 1 ^ { n ( s _ { \mathrm { m a x } } - 1 ) } , 1 ^ { m - 1 } , q )$ such that {︁??′?? }︁??∈{2,...,??max } $\left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in \mathbb { Z } _ { q } ^ { n \setminus ( m - 1 ) }$ ∈ ℤ??×(??−1)?? . 

6. It additionally samples $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ . And sets $B _ { j } ~ = ~ \left[ b _ { j } ^ { \prime \top } | B _ { j } ^ { \prime } \right]$ for all $\forall j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ . 

7. Next, it samples $\{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ and sets $\pmb { H } _ { u } = M _ { \rho ^ { - 1 } \left( u \right) , 1 } \left[ \pmb { y } ^ { \top } | \overbrace { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } ^ { m - 1 } \right] +$ $\sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + A _ { u } R _ { u }$ for all $u \in \rho ( [ \ell ] )$ . 

8. It also samples $\{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

9. It provides ?? with the public parameters 

$$
\mathsf {P K} = (n, m, q, \chi_ {\mathrm{lwe}}, \chi_ {1}, \chi_ {2}, \chi_ {\mathrm{big}}, \boldsymbol {y}, \left\{\boldsymbol {A} _ {u} \right\} _ {u \in \mathbb {U}}, \left\{\boldsymbol {H} _ {u} \right\} _ {u \in \mathbb {U}}).
$$

Key Query Phases: In both the pre-ciphertext and post-ciphertext key query phases, to answer a secret key query of ?? corresponding to some attribute set $U \subset \mathbb { U }$ , ℬ runs the following steps: 

1. It first samples $\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m }$ ← ????big. 

??∈??2. It also samples {︁??˜?? }︁??∈??∩??([ℓ]) $\{ \tilde { k } _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }  \chi _ { 2 }$ 

3. After that, it determines a vector $d \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } }$ such that $d _ { 1 } = 1$ and $\begin{array} { r } { \sum _ { j \in [ s _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } d _ { j } = 0 } \end{array}$ for all $u \in U \cap \rho ( [ \ell ] )$ . 

4. Next, it samples {???? }??∈{2,...,?? } $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \qquad \qquad \mathbb { Z } _ { q } ^ { n }$ such that the equation $\begin{array} { r } { - \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \pmb { f } _ { j } = \tilde { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } + \hat { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } } \end{array}$ holds for all $u \in U \cap \rho ( [ \ell ] )$ . 

5. Then, it generates ??^ ← EnSamplePre $( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } { y } + f _ { 2 } - b _ { 2 } ^ { \prime } , \ldots , d _ { s _ { \mathrm { m a x } } } y + f _ { s _ { \mathrm { m a x } } } - b _ { s _ { \mathrm { m a x } } } ^ { \prime } ) )$ and sets $\pmb { t } = ( 1 , \hat { \pmb { t } } )$ .. 

6. Next, for all $u \in U \cap \rho ( [ \ell ] )$ , it sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u } + t \pmb { R } _ { u } ^ { \top }$ 

7. Additionally, for all $u \in U \backslash \rho ( [ \ell ] )$ ), it generates $\tilde { \boldsymbol { k } } _ { u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } { - } \hat { k } _ { u } A _ { u } ^ { \top } )$ and sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u }$ . 

8. It hands ?? the secret key 

$$
\mathsf {S K} = \left(\{\boldsymbol {k} _ {u} \} _ {u \in U}, \boldsymbol {t}\right).
$$

Challenge Phase: This phase is executed in an identical manner to that in $\mathsf { H y b } _ { 8 }$ (or in $\mathsf { H y b } _ { 9 } )$ More precisely, in this phase ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $s  \mathbb { Z } _ { q } ^ { n }$ and $\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m }$ and $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

3. Next, for all $i \in [ \ell ]$ , it sets 

$$
\boldsymbol {c} _ {i} = \boldsymbol {s} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i}
$$

$$
\hat {\boldsymbol {c}} _ {i} = M _ {i, 1} (\boldsymbol {s y} ^ {\top}, \overbrace {0 , \ldots , 0} ^ {m - 1}) + \sum_ {j \in \{2, \ldots , s _ {\max} \}} M _ {i, j} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {s H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}
$$

4. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\left\{\boldsymbol {c} _ {i} \right\} _ {i \in [ \ell ]}, \left\{\hat {\boldsymbol {c}} _ {i} \right\} _ {i \in [ \ell ]}, \mathsf {M S B} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Guess: ?? eventually outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $\ b ^ { \prime } = b$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with $\mathsf { H y b } _ { 8 } \ ( \mathrm { F i g . \ 5 . 9 } )$ or $\mathsf { H y b } _ { 9 } \ ( \mathrm { F i g } . \ 5 . 1 0 )$ according as the matrices $\{ A _ { u } \} _ { u \in \rho ( [ \ell ] ) } \in \mathbb { Z } _ { q } ^ { n \times m }$ it obtained from its EnLTmatrix,??,?? challenger are generated as $( A _ { u } , t _ { A _ { u } } ) \gets \mathsf { T r a p G e n } ( \mathsf { 1 } ^ { n } , \mathsf { 1 } ^ { m } , q )$ for all $u \in \rho ( [ \ell ] )$ or $\{ A _ { u } \} _ { u \in \rho ( [ \ell ] ) } $ $\mathbb { Z } _ { q } ^ { n \times m }$ . Thus, the advantage of ℬ in the EnLTmatrix,??,?? game is at least $| p _ { A , 8 } ( \lambda ) - p _ { A , 9 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 5.9. ⊓⊔ 

Lemma 5.10: For any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 1 0 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 9 } ( \lambda ) - p _ { A , 1 0 } ( \lambda ) | \leq \mathsf { n e g l } _ { 1 0 } ( \lambda )$ . 

Proof: Let us consider the difference between ${ \mathsf { H y b } } _ { 9 }$ and $\mathsf { H y b } _ { 1 0 }$ . The setup and key query phases are identical in both hybrids. The only difference between the two games is with respect to the challenge ciphertext. In particular, while preparing the challenge ciphertext, the components $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] }$ are generated differently in the two games. In ${ \mathsf { H y b } } _ { 9 }$ , for all $i \in [ \ell ]$ , the challenger sets $\hat { c } _ { i } = M _ { i , 1 } ( s y ^ { \top } , \widetilde { \boldsymbol { 0 } } , \ldots , 0 ) + \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { i , j } \hat { \boldsymbol { v } } _ { j } \boldsymbol { B } _ { j } - s H _ { \rho ( i ) } + \hat { e } _ { i } .$ ??−1 , where $\hat { e } _ { i } \gets \chi _ { \mathrm { b i g } } ^ { m }$ . In contrast, in 

$\mathsf { H y b } _ { 1 0 }$ , for all $i \in [ \ell ]$ , it sets $\hat { \mathbf { c } } _ { i } = M _ { i , 1 } ( s y ^ { \top } , \overbrace { 0 , \ldots , 0 } ^ { m - 1 } ) + \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { i , j } \hat { v } _ { j } B _ { j } - s H _ { \rho ( i ) } - e _ { i } R _ { \rho ( i ) } + e _ { i } ^ { \prime } ,$ ??−1 where $\pmb { e } _ { i } \gets \chi _ { | \mathsf { w e } } ^ { m } , \pmb { R } _ { \rho ( i ) } \gets \{ - 1 , 1 \} ^ { m \times m }$ , and $e _ { i } ^ { \prime } \gets \chi _ { \mathsf { b i g } } ^ { m }$ 

Using the smudging lemma, since $\hat { B } > ( m ^ { 3 / 2 } \sigma + 1 ) 2 ^ { \lambda }$ holds, we can argue that there exists a negligible function $\mathsf { n e g l _ { s m u d g e } ( \cdot ) }$ such that for all $\lambda \in \mathbb { N } , m \in \mathbb { N } , \mathsf { S D } ( \mathcal { D } _ { 1 } , \mathcal { D } _ { 2 } ) \leq m \cdot \mathsf { n e g l } _ { \mathsf { s m u d g e } } ( \lambda )$ , where 

$$
\begin{array}{l} \mathcal {D} _ {1} \equiv \left\{\hat {\boldsymbol {e}} _ {i} \mid \hat {\boldsymbol {e}} _ {i} \leftarrow \chi_ {\mathrm{big}} ^ {m} \right\}, \\ \mathcal {D} _ {2} \equiv \left\{- \boldsymbol {e} _ {i} \boldsymbol {R} _ {\rho (i)} + \boldsymbol {e} _ {i} ^ {\prime} \mid \boldsymbol {e} _ {i} \leftarrow \chi_ {\mathrm{lwe}} ^ {m}, \boldsymbol {R} _ {\rho (i)} \leftarrow \{- 1, 1 \} ^ {m \times m}, \boldsymbol {e} _ {i} ^ {\prime} \leftarrow \chi_ {\mathrm{big}} ^ {m} \right\}. \\ \end{array}
$$

As a result, since the total number of $\hat { c } _ { i }$ components included in the challenge ciphertext is $\ell ,$ it follows that for any $\lambda \in \mathbb { N }$ , 

$$
\left| p _ {\mathcal {A}, 9} (\lambda) - p _ {\mathcal {A}, 1 0} (\lambda) \right| \leq \ell \cdot m \cdot \operatorname{negl} _ {\text { smudge }} (\lambda).
$$

This completes the proof of Lemma 5.10. 

Lemma 5.11: If the $\mathsf { L W E } _ { n , q , \sigma }$ assumption holds, then for all PPT adversary $\mathcal { A } _ { : }$ , there exists a negligible function $\mathsf { n e g l } _ { 1 1 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 1 0 } ( \lambda ) - p _ { A , 1 1 } ( \lambda ) | \leq \mathsf { n e g l } _ { 1 1 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 1 0 } ( \lambda ) - p _ { A , 1 1 } ( \lambda ) | \ge \eta ( \lambda )$ for all $\lambda \in \mathbb { N }$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { \mathcal B } ^ { \mathsf { L W E } _ { n , q , \sigma } } ( \lambda ) \geq \eta ( \lambda )$ vLWE??,??,??ℬ (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb N$ 

Setup Phase: The reduction algorithm ℬ receives $1 ^ { \lambda } , n , q , \sigma$ from its $\mathsf { L W E } _ { n , q , \sigma }$ challenger. ℬ then invokes ?? on input $1 ^ { \lambda }$ and receives back an LSSS access policy $( M , \rho )$ , where $M \in$ $\{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \operatorname* { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times s _ { \operatorname* { m a x } } }$ and $\rho : [ \ell ] \to \mathbb { U }$ is an injective row-labeling function. Upon receipt 

1. It chooses dimension ?? and distributions ??lwe, ??1, ??2, ??big as described in Section 5. 

2. Then, it uses its $\mathsf { L W E } _ { n , q , \sigma }$ challenger to define matrices $\mathbf { \bar { \{ A } }  _ { u } \} _ { u \in \rho ( [ \ell ] ) } \subset \mathbb { Z } _ { q } ^ { n \times m }$ and vector $\ b { y } \in \mathbb { Z } _ { \ b { q } } ^ { n }$ . Suppose $\rho ( [ \ell ] ) = \{ u _ { z } \} _ { z \in [ \ell ] } \subset \mathbb { U }$ . ℬ makes ??ℓ + 1 queries to its $\mathsf { L W E } _ { n , q , \sigma }$ challenger, and receives back $\{ ( \pmb { a } _ { \iota } , r _ { \iota } ) \} _ { \iota \in [ m \ell + 1 ] } \subset \mathbb { Z } _ { q } ^ { n } \times \mathbb { Z } _ { q }$ , where for all $\iota \in [ m \ell + 1 ] , a _ { \iota } \gets \mathbb { Z } _ { q } ^ { n }$ and either $\boldsymbol { r } _ { \iota } = \boldsymbol { s } \boldsymbol { a } _ { \iota } ^ { \intercal } + \boldsymbol { e } _ { \iota }$ mod ?? for some $\pmb { s }  \mathbb Z _ { q } ^ { n }$ and $e _ { \iota } \gets \mathcal { D } _ { \mathbb { Z } , \sigma } \mathrm { o r } r _ { \iota } \gets \mathbb { Z } _ { q }$ . ℬ sets the matrix $\pmb { A } _ { u _ { z } } = \left( \pmb { a } _ { m ( z - 1 ) + 1 } ^ { \top } | \cdot \cdot \cdot | \pmb { a } _ { m z } ^ { \top } \right) \in \mathbb { Z } _ { q } ^ { n \times m }$ for all $z \in [ \ell ]$ and the vector $\pmb { y } = \pmb { a } _ { m \ell + 1 } \in \mathbb { Z } _ { q } ^ { n }$ . 

3. It also generates $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q )$ such that $\{ A _ { u } \} _ { u \in \mathbb { U } \setminus \rho ( [ \ell ] ) } \in$ $\mathbb { Z } _ { q } ^ { n \times m }$ . 

4. Then, it generates $( B ^ { \prime } = \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) \gets \mathsf { E n T r a p G e n } ( 1 ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , 1 ^ { m - 1 } , q )$ such that $\left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in \mathbb { Z } _ { q } ^ { n \times ( m - 1 ) }$ ??∈{2,...,??max } ∈ ℤ??×(??−1)?? . 

5. It additionally samples $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ . And sets $B _ { j } ~ = ~ \big [ B _ { j } ^ { \prime \top } | B _ { j } ^ { \prime } \big ]$ for all $\forall j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ . 

6. Next, it samples $\{ R _ { u } \} _ { u \in \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ and sets ${ \cal H } _ { u } = M _ { \rho ^ { - 1 } ( u ) , 1 } \left[ \underbrace { \langle \langle \langle \langle \langle \langle \overline { { \bf ~ \sigma } } | } _ { \bf { \sigma } | \sigma | \cdot | \cdot \cdot | 0 \rangle } \right] + \mathrm { \Gamma }$ $\sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } B _ { j } + A _ { u } R _ { u }$ for all $u \in \rho ( [ \ell ] )$ . 

7. It also samples $\{ H _ { u } \} _ { u \in \mathbb { U } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

8. It provides ?? with the public parameters 

$$
\mathsf {P K} = (n, m, q, \chi_ {\mathrm{lwe}}, \chi_ {1}, \chi_ {2}, \chi_ {\mathrm{big}}, \boldsymbol {y}, \left\{\boldsymbol {A} _ {u} \right\} _ {u \in \mathbb {U}}, \left\{\boldsymbol {H} _ {u} \right\} _ {u \in \mathbb {U}}).
$$

Key Query Phases: In both the pre-ciphertext and post-ciphertext key query phases, to answer a secret key query of ?? corresponding to some attribute set $U \subset \mathbb { U }$ , ℬ runs the following steps: 

1. It first samples $\left\{ \hat { k } _ { u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m }$ 

??∈??2. It also samples {︁??˜?? }︁??∈??∩??([ℓ]) $\{ \tilde { k } _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }  \chi _ { 2 } .$ ← ??2. 

3. Next, it determines a vector $d \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } }$ such that $d _ { 1 } = 1$ and $\begin{array} { r } { \sum _ { j \in [ s _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } d _ { j } = 0 } \end{array}$ for all $u \in U \cap \rho ( [ \ell ] )$ . 

4. Subsequently, it samples $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ satisfying $\begin{array} { r l } { \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } \mathbf { f } _ { j } } & { { } = } \end{array}$ $\tilde { k } _ { u } A _ { u } ^ { \top } + \hat { k } _ { u } A _ { u } ^ { \top }$ holds for all $u \in U \cap \rho ( [ \ell ] )$ . 

5. Then, it generates $\hat { t } \gets \mathsf { E n S a m p l e P r e } ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } y + f _ { 2 } - b _ { 2 } ^ { \prime } , \dots , d _ { s _ { \operatorname* { m a x } } } y + f _ { s _ { \operatorname* { m a x } } } - b _ { s _ { \operatorname* { m a x } } } ^ { \prime } ) )$ and sets $\pmb { t } = ( 1 , \hat { \pmb { t } } )$ .. 

6. Next, for all $u \in U \cap \rho ( [ \ell ] )$ , it sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u } + t \pmb { R } _ { u } ^ { \top }$ 

7. Additionally, for all $u \in U \backslash \rho ( [ \ell ] )$ , it generates $\tilde { \boldsymbol { k } } _ { u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t H _ { u } ^ { \top } { - } \hat { k } _ { u } A _ { u } ^ { \top } )$ and sets $\pmb { k } _ { u } = \hat { \pmb { k } } _ { u } + \tilde { \pmb { k } } _ { u }$ . 

8. It hands ?? the secret key 

$$
\mathsf {S K} = \left(\left\{\boldsymbol {k} _ {u} \right\} _ {u \in U}, \boldsymbol {t}\right).
$$

Challenge Phase: Upon receiving the challenge query from ??, ℬ selects a random bit $b $ {0, 1} and proceeds as follows: 

1. It first samples {︁??^′?? }︁??∈{2,...,??max } $\{ \hat { v } _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

2. It additionally samples {??′?? }??∈[ℓ] ← ????big. $\{ e _ { i } ^ { \prime } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m }$ 

3. Then, for all $i \in [ \ell ]$ , it defines the vector $\mathbf { \nabla } _ { \mathbf { r } _ { i } }$ as $\pmb { r } _ { i } = ( r _ { m ( z - 1 ) + 1 } , \dots , r _ { m z } ) \in \mathbb { Z } _ { q } ^ { m } \mathrm { ~ i f ~ } \rho ( i ) =$ $u _ { z } \in \mathbb { U }$ , where it obtained $\{ r _ { \iota } \} _ { \iota \in [ m \ell ] }$ from its $\mathsf { L W E } _ { n , q , \sigma }$ challenger during the setup phase above, and sets the following: 

$$
\boldsymbol {c} _ {i} = \boldsymbol {r} _ {i},
$$

$$
\hat {\boldsymbol {c}} _ {i} = \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} \hat {\boldsymbol {v}} _ {j} ^ {\prime} \boldsymbol {B} _ {j} - \boldsymbol {c} _ {i} \boldsymbol {R} _ {\rho (i)} + \boldsymbol {e} _ {i} ^ {\prime}.
$$

4. Finally, it outputs the challenge ciphertext as 

$$
\mathsf {C T} = \left(\left\{\boldsymbol {c} _ {i} \right\} _ {i \in [ \ell ]}, \left\{\hat {\boldsymbol {c}} _ {i} \right\} _ {i \in [ \ell ]}, \mathsf {M S B} (r _ {m \ell + 1}) \oplus b\right),
$$

where it obtained $r _ { m \rho ( [ \ell ] ) + 1 } \in \mathbb { Z } _ { q }$ from its $\mathsf { L W E } _ { n , q , \sigma }$ challenger during the setup phase above. 

Guess: ?? eventually outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $\ b ^ { \prime } = b$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with $\mathsf { H y b } _ { 1 0 } \ ( \mathrm { F i g . \ 5 . 1 1 } )$ if the responses $\{ ( \pmb { a } _ { \iota } , r _ { \iota } ) \} _ { \iota \in [ m \ell + 1 ] } \in ( \mathbb { Z } _ { q } ^ { n } \times \mathbb { Z } _ { q } ) ^ { m \ell + 1 }$ it receives from its $\mathsf { L W E } _ { n , q , \sigma }$ challenger are a collection of perfectly distributed LWE samples, i.e. if for all $\iota \in [ m \ell + 1 ] , \ a _ { \iota } \ \gets \ \mathbb { Z } _ { q } ^ { n }$ and $\boldsymbol { r } _ { \iota } = \boldsymbol { s } \boldsymbol { a } _ { \iota } ^ { \intercal } + \boldsymbol { e } _ { \iota }$ mod ?? for some $s  \mathbb { Z } _ { q } ^ { n }$ and $e _ { \imath } \gets \mathcal { D } _ { \mathbb { Z } , \sigma }$ (which is statistically close to $\widetilde { D } _ { \mathbb { Z } , \sigma } )$ . This is accomplished by ℬ by implicitly setting $\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ used to generate the ciphertext components $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] }$ used in $\mathsf { H y b } _ { 1 0 }$ as $\hat { \pmb { v } } _ { j } = { \pmb { s } } + \hat { \pmb { v } } _ { j } ^ { \prime }$ for all $j \in \{ 2 , \dots , s _ { \mathrm { m a x } } \}$ during the simulation. On the other hand, the game simulated by ℬ above coincides with $\mathsf { H y b } _ { 1 1 } \ ( \mathrm { F i g . \ 5 . 1 2 } )$ if the responses $\{ ( \pmb { a } _ { \iota } , r _ { \iota } ) \} _ { \iota \in [ m \ell + 1 ] } \in ( \mathbb { Z } _ { q } ^ { n } \times \mathbb { Z } _ { q } ) ^ { m \ell + 1 }$ of its $\mathsf { L W E } _ { n , q , \sigma }$ challenger are uniformly random. Specifically, note that the ciphertext components $\{ c _ { i } \} _ { i \in [ \ell ] }$ are perfectly simulated as those in $\mathsf { H y b } _ { 1 1 }$ by ℬ in this case since $\rho$ is injective and the vectors $\{ \boldsymbol { r } _ { i } \} _ { i \in [ \ell ] } \in \mathbb { Z } _ { q } ^ { m }$ defined by ℬ in the simulation above are uniformly and independently distributed over $\mathbb { Z } _ { q } ^ { m }$ in this case. Moreover, the ciphertext components $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] }$ are generated by ℬ in an exactly identical fashion to that in $\mathsf { H y b } _ { 1 1 }$ in this case. Finally, observe that since $r _ { m \ell + 1 } \gets \mathbb { Z } _ { q }$ in this case, $\mathsf { M S B } ( r _ { m \ell + 1 } ) \oplus b$ is distributed identically to ${ \mathsf { M S B } } ( \tau )$ with $\tau  \mathbb { Z } _ { q }$ . Hence, it follows that the advantage of ℬ in solving the $\mathsf { L W E } _ { n , q , \sigma }$ problem is at least $| p _ { A , 1 0 } ( \lambda ) - p _ { A , 1 1 } ( \lambda ) | \ge \eta ( \lambda )$ . This completes the proof of Lemma 5.11. ⊓⊔ 

# 6 Our Multi-Authority ABE Scheme

In this section, we present our MA-ABE scheme for access structures represented by DNF formulas. The scheme is associated with a universe of global identifiers $\mathcal { G T D } \subset \{ 0 , 1 \} ^ { * }$ , a universe of authority identifiers ????, and we will use the Lewko-Waters [LW11a] transformation to represent the DNF access policies as monotone LSSS. More precisely, we only design an MA-ABE scheme for LSSS access policies $( M , \rho )$ with properties stipulated in Lemma 4.1, that is, we construct an MA-ABE scheme for LSSS access policies $( M , \rho )$ such that the entries of ?? come from $\{ - 1 , 0 , 1 \}$ as well as reconstruction only involves coefficients coming from {0, 1}, and prove the scheme to be statically secure under linear independence restriction as per Definition 3.7. Thanks to the observation made by $[ \mathrm { A B N ^ { + } 2 1 } ]$ as mentioned in Remark 4.1, our MA-ABE scheme actually achieves the standard notion of static security as per Definition 3.7 when implemented for the class of all access structures represented by DNF formulas. We will assume each authority controls only one attribute in our scheme. However, it can be readily generalized to a scheme where each authority controls an a priori bounded number of attributes using standard techniques [LW11a]. Further, we will assume that all access policies $( M , \rho )$ used in our scheme correspond to a matrix ?? with at most $s _ { \mathrm { m a x } }$ columns and an injective row-labeling function $\rho , \mathrm { i . e . }$ , an authority/attribute is associated with at most one row of ?? . Since the Lewko-Waters transformation [LW11a] introduces a new column for the resulting LSSS matrix for each AND gate in the underlying formula, the bound in the number of columns of the LSSS matrices naturally translates to the number of AND gates of the supported DNF formulas at implementation. Similar to our CP-ABE scheme, in our scheme description below, we assume for simplicity of presentation that both the encryption and the decryption algorithms receive an access policy directly in its LSSS representation. However, we note that in the actual implementation, the encryption and decryption algorithms should instead take in the DNF representation of the access policy and deterministically compute its LSSS representation using the Lewko-Waters transformation algorithm [LW11a]. 

First, we provide the parameter constraints required by our correctness and security proof. Fix any $0 < \epsilon < 1 / 2$ . For any $B \in  { \mathbb { N } }$ , let $\mathcal { U } _ { B }$ denote the uniform distribution on $\mathbb { Z } \cap [ - B , B ]$ , i.e., integers between $\pm B$ . The Setup algorithm chooses parameters ??, ??, ??, ?? and noise distributions ??lwe, ??1, ??2, ??big, satisfying the following constraints: 

$$
- n = \mathsf {p o l y} (\lambda), \sigma <   q, n \cdot q / \sigma <   2 ^ {n ^ {\epsilon}}, \chi_ {\mathrm{lwe}} = \widetilde {\mathcal {D}} _ {\mathbb {Z}, \sigma}
$$

(for LWE security) 

$$
- m > 2 s _ {\max} n \log q + \omega \log n + 2 \lambda
$$

$$
- \sigma > \sqrt {s _ {\max} n \log q \log m} + \lambda
$$

$$
- \chi_ {1} = \mathcal {D} _ {\mathbb {Z} ^ {m - 1}, \sigma}, \chi_ {2} = \mathcal {D} _ {\mathbb {Z} ^ {m}, \sigma}
$$

$$
- \chi_ {\text { big }} = \mathcal {U} _ {\hat {B}}, \text {   where   } \hat {B} > m ^ {3 / 2} \sigma 2 ^ {\lambda}
$$

$$
- | \mathcal {A U} | (m ^ {3 / 2} \sigma^ {2} + 2 m \hat {B} ^ {2}) <   q / 4
$$

(for enhanced trapdoor sampling and LHL) 

(for enhanced trapdoor sampling) 

(for enhanced trapdoor sampling) 

(for smudging/security) 

(for correctness) 

We will now describe our MA-ABE construction. 

?????????????????????? $( 1 ^ { \lambda } , s _ { \operatorname* { m a x } } )$ : The global setup algorithm takes in the security parameter ?? encoded in unary and the maximum width $s _ { \mathrm { m a x } } = s _ { \mathrm { m a x } } ( \lambda )$ of an LSSS matrix supported by the scheme. It first chooses an LWE modulus $q ,$ , dimensions $n , m$ , and also distributions $\chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } }$ as described above. Next, it samples a vector $\ b { y }  \mathbb { Z } _ { \ b { q } } ^ { n }$ and sets the matrix $B _ { 1 } \in \mathbb { Z } _ { q } ^ { n \times m }$ as $B _ { 1 } =$ $\left[ \underset { \left. \mathbf { \tau } ^ { \top } \right. ^ { \top } \left. \mathbf { \widehat { \mathbf { 0 } } } ^ { \top } \right. \cdot \cdot \cdot \left. \mathbf { 0 } ^ { \top } \right] } { m - 1 } \right]$ , where each $\mathbf { 0 } \in \mathbb { Z } _ { q } ^ { n }$ . Furthermore, we assume a hash function H : $\mathcal { G T D } $ (ℤ ∩ [−??, ^ ??^])??−1 $( \mathbb { Z } \cap [ - \hat { B } , \hat { B } ] ) ^ { m - 1 }$ mapping strings $\mathsf { G l D } \in \mathcal { G T D }$ to random (??−1)-dimensional vectors of integers in the interval $[ - \hat { B } , \hat { B } ]$ . H will be modeled as a random oracle in the security proof. Finally, it outputs the hash function H and the global parameters 

$$
\mathsf {G P} = \left(n, m, q, s _ {\max}, \chi_ {\text { lwe }}, \chi_ {1}, \chi_ {2}, \chi_ {\text { big }}, \boldsymbol {B} _ {1}\right).
$$

??????????????????(????, ??, ??): Given the global parameters GP, the hash function H, and an authority identifier $u \in \mathcal { A } \mathcal { U }$ , the algorithm generates a matrix-trapdoor pair $( A _ { u } , T _ { A _ { u } } ) $ EnTrapGen $( 1 ^ { n } , 1 ^ { m } , q )$ such that $A _ { u } \in \mathbb { Z } _ { q } ^ { n \times m }$ , samples another matrix $\pmb { H _ { u } } \gets \mathbb { Z } _ { q } ^ { n \times m } .$ , and outputs the pair of public key and secret key for the authority ?? 

$$
\mathrm{PK} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right), \quad \mathrm{MSK} _ {u} = T _ {\boldsymbol {A} _ {u}}.
$$

$\mathsf { K e y G e n } ( \mathsf { G P } , \mathsf { H } , \mathsf { G I D } , \mathsf { M S K } _ { u } )$ : The key generation algorithm takes as input the global parameters GP, the hash function H, the user’s global identifier GID, and the authority’s secret key ${ \mathsf { M S K } } _ { u }$ . It first computes the vector $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( { \mathsf { G I D } } ) ) \in \mathbb { Z } ^ { m }$ . Next, it chooses a vector $\hat { k } _ { \mathsf { G I D } , u } \gets \chi _ { \mathsf { b i g } } ^ { m }$ , samples a vector $\tilde { k } _ { \mathsf { G I D } , u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t _ { \mathsf { G I D } } H _ { u } ^ { \top } - \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ , and outputs the secret key for the user GID as 

$$
\mathrm{SK} _ {\text { GID }, u} = \hat {\boldsymbol {k}} _ {\text { GID }, u} + \tilde {\boldsymbol {k}} _ {\text { GID }, u}.
$$

??????(????, ??, ??????, $( M , \rho ) , \{ { \sf P } { \sf K } _ { u } \} )$ : The encryption algorithm takes as input the global parameters GP, the hash function H, a message bit msg ∈ {0, 1} to encrypt, an LSSS access policy $( M , \rho )$ generated by the Lewko-Waters transformation [LW11a], where $M = ( M _ { i , j } ) _ { \ell \times s _ { \mathrm { m a x } } } ~ \in$ $\{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \mathrm { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ (Lemma 4.1) and $\rho \colon [ \ell ]  \mathcal { A } \mathcal { U }$ , and public keys of the relevant authorities $\{ \mathsf { P K } _ { u } \}$ . The function ?? associates rows of ?? to authorities (recall that we assume that each authority controls a single attribute). We assume that $\rho$ is an injective function. The procedure samples vectors $s \gets \mathbb { Z } _ { q } ^ { n } , \{ v _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { m }$ , and $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n }$ . It additionally samples vectors $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m }$ and $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m }$ . For each $i \in [ \ell ]$ , it computes vectors $\pmb { c } _ { i } , \pmb { \hat { c } } _ { i } \in \mathbb { Z } _ { q } ^ { m }$ as follows: 

$$
\begin{array}{l} \boldsymbol {c} _ {i} = \boldsymbol {x} _ {i} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i} \\ \hat {\boldsymbol {c}} _ {i} = M _ {i, 1} \boldsymbol {s} \boldsymbol {B} _ {1} + \left[ \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} \boldsymbol {v} _ {j} \right] - \boldsymbol {x} _ {i} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i} \\ \end{array}
$$

and outputs 

$$
\mathsf {C T} = \left((M, \rho), \{\boldsymbol {c} _ {i} \} _ {i \in [ \ell ]}, \{\hat {\boldsymbol {c}} _ {i} \} _ {i \in [ \ell ]}, C = \operatorname{MSB} (\boldsymbol {s y} ^ {\top}) \oplus \operatorname{msg}\right).
$$

??????(????, ??, ????, ??????, $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} )$ : Decryption takes as input the global parameters GP, the hash function H, a ciphertext CT generated with respect to an LSSS access policy $( M , \rho )$ generated by the Lewko-Waters transformation [LW11a], a user identity GID, and the secret keys $\left\{ \mathsf { S K } _ { \mathsf { G I D } , \rho ( i ) } \right\} _ { i \in I }$ corresponding to a subset ?? of row indices of the access matrix ?? possessed by that user. If $( 1 , 0 , \ldots , 0 )$ is not in the span of the rows of ?? having indices in the set ??, then decryption fails. Otherwise, let $\{ w _ { i } \} _ { i \in I } \in \{ 0 , 1 \} \subset \mathbb { Z } _ { q }$ be scalars such that $\textstyle \sum _ { i \in I } w _ { i } M _ { i } = ( 1 , 0 , \dotsc , 0 )$ , where $M _ { i }$ is the ??th row of ?? . The existence of such scalars $\{ w _ { i } \} _ { i \in I }$ and their efficient determination are guaranteed by [LW11a, $\mathrm { B G G ^ { + } 1 8 , A B N ^ { + } 2 1 } |$ ]. The algorithm computes the vector $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( { \mathsf { G I D } } ) ) \in \mathbb { Z } ^ { m }$ followed by 

$$
K ^ {\prime} = \sum_ {i \in I} w _ {i} \cdot \left(\boldsymbol {c} _ {i} \mathsf {S K} _ {\mathrm{GID}, \rho (i)} ^ {\top} + \hat {\boldsymbol {c}} _ {i} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top}\right),
$$

and outputs 

$$
\operatorname{msg} ^ {\prime} = C \oplus \operatorname{MSB} (K ^ {\prime}).
$$

# 6.1 Correctness

We show that the scheme is correct. Assume that the authorities in $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \}$ correspond to a qualified set according to the LSSS access policy $( M , \rho )$ associated with CT, i.e., the corresponding subset of row indices ?? corresponds to rows in ?? that have $( 1 , 0 , \ldots , 0 )$ in their linear span with coefficients $\{ w _ { i } \} _ { i \in I } \in \{ 0 , 1 \} \subset \mathbb { Z } _ { q }$ . By construction, 

$$
K ^ {\prime} = \sum_ {i \in I} w _ {i} \cdot \left(\boldsymbol {c} _ {i} \mathsf {S K} _ {\mathsf {G I D}, \rho (i)} ^ {\top} + \hat {\boldsymbol {c}} _ {i} \boldsymbol {t} _ {\mathsf {G I D}} ^ {\top}\right)
$$

Expanding $\{ c _ { i } \} _ { i \in I }$ and $\{ \hat { c } _ { i } \} _ { i \in I }$ , we get 

$$
\begin{array}{l} K ^ {\prime} = \sum_ {i \in I} w _ {i} \cdot \left(\left(\boldsymbol {x} _ {i} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i}\right) \cdot \mathsf {S K} _ {\mathrm{GID}, \rho (i)} ^ {\top} + \left(M _ {i, 1} \boldsymbol {s B} _ {1} + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} \boldsymbol {v} _ {j} - \boldsymbol {x} _ {i} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}\right) \boldsymbol {t} _ {\mathrm{GID}} ^ {\top}\right) \\ = \sum_ {i \in I} w _ {i} \boldsymbol {x} _ {i} \boldsymbol {A} _ {\rho (i)} \mathsf {S K} _ {\mathsf {G I D}, \rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} M _ {i, 1} \boldsymbol {s B} _ {1} \boldsymbol {t} _ {\mathsf {G I D}} ^ {\top} + \sum_ {i \in I, j \in \{2, \dots , s _ {\max} \}} w _ {i} M _ {i, j} \boldsymbol {v} _ {j} \boldsymbol {t} _ {\mathsf {G I D}} ^ {\top} \\ - \sum_ {i \in I} w _ {i} \boldsymbol {x} _ {i} \boldsymbol {H} _ {\rho (i)} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top} + \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \mathsf {S K} _ {\mathrm{GID}, \rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top}. \\ \end{array}
$$

Recall that for each $u \in \rho ( I )$ , we have $A _ { u } \tilde { k } _ { \mathsf { G I D } , u } ^ { \top } = H _ { u } t _ { \mathsf { G I D } } ^ { \top } - A _ { u } \hat { k } _ { \mathsf { G I D } , u } ^ { \top }$ and also $\mathsf { S K } _ { \mathsf { G I D } , u } =$ $\hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u }$ . Therefore, for each $i \in I$ , we have 

$$
\begin{array}{l} \boldsymbol {A} _ {\rho (i)} \mathsf {S K} _ {\mathrm{GID}, \rho (i)} ^ {\top} = \boldsymbol {A} _ {\rho (i)} \hat {\boldsymbol {k}} _ {\mathrm{GID}, \rho (i)} ^ {\top} + \boldsymbol {A} _ {\rho (i)} \tilde {\boldsymbol {k}} _ {\mathrm{GID}, \rho (i)} ^ {\top} \\ = \boldsymbol {H} _ {\rho (i)} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top}. \\ \end{array}
$$

Plugging this in, the first and fourth terms cancel and we are left with 

$$
\begin{array}{l} K ^ {\prime} = \sum_ {i \in I} w _ {i} M _ {i, 1} \boldsymbol {s} \boldsymbol {B} _ {1} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top} + \sum_ {i \in I, j \in \{2, \dots , s _ {\max} \}} w _ {i} M _ {i, j} \boldsymbol {v} _ {j} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top} \\ + \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \mathsf {S K} _ {\mathsf {G I D}, \rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} _ {\mathsf {G I D}} ^ {\top} \\ = \left(\sum_ {i \in I} w _ {i} M _ {i, 1}\right) \boldsymbol {s} \boldsymbol {B} _ {1} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top} + \sum_ {j \in \{2, \dots , s _ {\max} \}} \left(\sum_ {i \in I} w _ {i} M _ {i, j}\right) \boldsymbol {v} _ {j} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top} \\ + \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \mathsf {S K} _ {\mathsf {G I D}, \rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} _ {\mathsf {G I D}} ^ {\top} \\ = \boldsymbol {s} \boldsymbol {B} _ {1} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top} + \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \mathsf {S K} _ {\mathrm{GID}, \rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top}, \\ \end{array}
$$

where the last equality holds since for $j = 1$ we have that $\begin{array} { r } { \sum _ { i \in I } w _ { i } M _ { i , j } = 1 } \end{array}$ while for $j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ we have that $\textstyle \sum _ { i \in I } w _ { i } M _ { i , j } \ = \ 0$ . Now, recall that $\mathbf { \ddot { B } } _ { 1 } = \left[ \pmb { y } ^ { \top } \lVert \mathbf { 0 } ^ { \top } \rVert \cdots \lVert \mathbf { 0 } ^ { \top } \right]$ and $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( { \mathsf { G I D } } ) )$ , so that $B _ { 1 } t _ { \mathsf { G } | \mathsf { D } } ^ { \top } = \pmb { y } ^ { \top }$ . Hence, 

$$
K ^ {\prime} = \boldsymbol {s} \boldsymbol {y} ^ {\top} + \sum_ {i \in I} w _ {i} \boldsymbol {e} _ {i} \mathsf {S K} _ {\mathrm{GID}, \rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\boldsymbol {e}} _ {i} \boldsymbol {t} _ {\mathrm{GID}} ^ {\top}.
$$

Correctness now follows since the last two terms are small and should not affect the MSB of $\boldsymbol { s } \boldsymbol { y } ^ { \intercal }$ . To see this, we observe that the following bounds hold with all but negligible probability: 

$- \ \| e _ { i } \| \ \le \ \sqrt { m } \sigma$ : This follows directly from Lemma 3.3 since each of the ?? coordinates of $e _ { i }$ comes from the truncated discrete Gaussian distribution $\widetilde { \mathcal { D } } _ { \mathbb { Z } , \sigma }$ . 

– $\| \hat { \boldsymbol { e } } _ { i } \| \le \sqrt { m } \hat { \boldsymbol { B } }$ : This holds since each of the ?? coordinates of $\hat { e } _ { i }$ comes from the uniform distribution over $\mathbb { Z } \cap [ - \hat { B } , \hat { B } ]$ . 

– $\| \mathsf { S K } _ { \mathsf { G I D } , \rho ( i ) } \| \ \leq$ ???? $+ { \sqrt { m } } { \hat { B } } \colon$ This holds since $\mathsf { S K } _ { \mathsf { G I D } , \rho ( i ) } = \hat { k } _ { \mathsf { G I D } , \rho ( i ) } + \tilde { k } _ { \mathsf { G I D } , \rho ( i ) }$ , where (1) $\| \hat { \pmb { k } } _ { \rho ( i ) } \| \le \sqrt { m } \hat { B }$ since each of its ?? coordinates comes from the uniform distribution over $\mathbb { Z } \cap [ - \hat { B } , \hat { B } ]$ and (2) $\| \tilde { \pmb { k } } _ { \rho ( i ) } \| \le m \sigma$ since it comes from a distribution that is statistically close to the truncated discrete Gaussian distribution $\widetilde { \mathcal { D } } _ { \mathbb { Z } ^ { m } , { \sigma } }$ . 

$- \| t _ { \mathsf { G I D } } \| < \sqrt { m } \hat { B }$ : This holds since $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( { \mathsf { G I D } } ) )$ , where H(GID) is a member of $( \mathbb { Z } \cap$ $[ - \hat { B } , \hat { B } ] ) ^ { m }$ . 

Given the above and using the fact that the $w _ { i } \mathrm { ^ s }$ are in {0, 1} [LW11a, BGG+18, ABN+21], we have that 

$$
\begin{array}{l} \| \sum_ {i \in I} w _ {i} \pmb {e} _ {i} \mathsf {S K} _ {\mathsf {G I D}, \rho (i)} ^ {\top} + \sum_ {i \in I} w _ {i} \hat {\pmb {e}} _ {i} \pmb {t} _ {\mathsf {G I D}} ^ {\top} \| <   | \mathcal {A U} | (m ^ {3 / 2} \sigma^ {2} + m \sigma \hat {B} + m \hat {B} ^ {2}) \\ <   | \mathcal {A U} | (m ^ {3 / 2} \sigma^ {2} + 2 m \hat {B} ^ {2}) \\ <   q / 4, \\ \end{array}
$$

where the last inequality is by the parameter setting as shown above. Thus, with all but negligible probability in ??, the MSB of $\boldsymbol { s y } ^ { \top }$ is not affected by the above noise which is bounded by $q / 4$ and therefore does not affect the most significant bit. Namely, ${ \mathsf { M S B } } ( K ^ { \prime } ) = { \mathsf { M S B } } ( s y ^ { \top } )$ . This completes the proof of correctness. 

# 6.2 Security Analysis

Theorem 6.1: If the LWE assumption holds, then the proposed MA-ABE scheme for DNF formulas is statically secure in the random oracle model (as per Definition 3.6). 

To prove this theorem we prove a slightly easier statement, namely, that our MA-ABE scheme is statically secure under linear independence restriction and show that it actually suffices. 

Theorem 6.2: If the LWE assumption holds, then the proposed MA-ABE scheme is statically secure under lineaer independence restriction in the random oracle model (as per Definition 3.7). 

Proof (that Theorem 6.2 ⇒ Theorem 6.1): Observe that the only difference between the static security under linear independence restriction and the static security games for MA-ABE is that in the former game, we have the additional restriction that for each of the secret keys queried by the adversary ?? for some user ID-attribute set pair (GID, ?? ), all the rows of the challenge LSSS matrix ?? which correspond to the attributes in $U$ combined with all the rows which correspond to the authorities corrupted by ?? must be linearly independent. However, note that by the restriction of the static security game, for each of the secret keys queried by the adversary $\mathcal { A }$ for some user ID-attribute set pair (GID, ?? ), all the rows of the challenge LSSS matrix ?? which correspond to the attributes in ?? combined with all the rows which correspond to the authorities corrupted by ?? must be unauthorized. Thanks to the observations made by [ABN+21] as mentioned in Remark 4.1, the property that rows corresponding to unauthorized sets are linearly independent can be ensured by applying the Lewko-Waters transformation [LW11a] for deriving the monotone LSSS representations of access policies captured by DNF formulas. Hence, the restriction of the static security game directly implies that for each of the secret keys queried by the adversary $\mathcal { A }$ for some user ID-attribute set pair (GID, ?? ), all the rows of the challenge LSSS matrix ?? which correspond to the attributes in $U$ combined with all the rows which correspond to the authorities corrupted by ?? must be linearly independent in case of our MA-ABE scheme realized for DNF access policies via the Lewko-Waters transformation [LW11a]. Consequently, the static security under linear independence restriction and the standard static security games are actually equivalent in the context of the proposed MA-ABE scheme realized for DNF access policies. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8db3bedc-1883-4826-900d-32126edc5c93/3b3c1fac92fb20c5254ecbb01adb6b2372badf6e0d8c577d6b3760cf72f2594f.jpg)


Remark 6.1 (Incompatibility of the transformation from Section 4.2 with our ????-??????): Both our CP-ABE and MA-ABE constructions are built for {0, 1}-LSSS access policies with security under the restriction that the sets of unauthorized rows of the challenge LSSS access policy the adversary gets hold of in the security experiment are linearly independent. We designed in Section 4.2, a transformation that given any ${ \mathsf { N C } } ^ { 1 }$ access policy converts it into a nonmonotone {0, 1}-LSSS with the property that the unauthorized rows of the resulting LSSS that do not include both the positive and negative instances of a particular attribute simultaneously are linearly independent. While this is not an issue for CP-ABE, this becomes problematic for MA-ABE. 

In the CP-ABE scheme, any unauthorized set of rows of the challenge LSSS policy an adversary can get hold of during the security experiment never includes both the positive and negative instance of a particular attribute and hence our transformation from Section 4.2 can guarantee that the unauthorized rows of the challenge LSSS matrix the adversary gets hold of are linearly independent. This holds because there is a single authority that distributes secret keys to users and the authority is trusted. That is, the user gets a key component for an attribute if the authority deems that the user really possesses that attribute and gets a key for the negated attribute otherwise. 

In an MA-ABE scheme, however, there are multiple authorities responsible for controlling different attributes and some of those authorities can potentially be corrupted by the adversary during the security experiment. Such a corruption naturally allows the adversary to get both a key for an attribute controlled by that corrupt authority and a key for its negation. Consequently, it is possible for an adversary to get hold of sets of unauthorized rows which correspond to both the positive and negative instances of some attributes. Therefore, we cannot use our non-monotone 

LSSS scheme from Section 4.2. On the other hand, we can use the construction of Lewko and Waters [LW11a] applied only on DNF formulas, which as we mentioned in Remark 4.1, results with a monotone LSSS with the required linear independence property. 

Proof (of Theorem 6.2): In order to prove Theorem 6.2, we consider a sequence of hybrid games which differ from one another in the formation of the global public parameters, the public keys for non-corrupt authorities, the challenge ciphertext, the output of the random oracle H, or the secret keys queried by the adversary ??. The first hybrid in the sequence corresponds to the real static security under linear independence restriction game for the proposed MA-ABE scheme, while the final hybrid is one where the advantage of ?? is zero. We argue that ??’s advantage changes only by a negligible amount between each successive hybrid game, thereby establishing Theorem 6.2. In this proof, we will model H as a random oracle programmed by the challenger. 

# The Hybrids

In all hybrids, the game starts with the challenger providing the global public parameters to the adversary ??, followed by ?? sending the following items to the challenger. 

(a) A set $\mathcal { C } \subset A u$ of corrupt authorities and their respective public keys 

$$
\left\{\mathsf {P K} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {C}},
$$

where $\pmb { A } _ { u } , \pmb { H } _ { u } \in \mathbb { Z } _ { q } ^ { n \times m }$ for all $u \in { \mathcal { C } }$ 

(b) A set $\mathcal { N } \subset \mathcal { A } \mathcal { U }$ of non-corrupt authorities, i.e., ${ \mathcal { C } } \cap { \mathcal { N } } = \emptyset$ , for which ?? requests the public keys. 

(c) A set ${ \mathcal { H } } = \{ { \mathsf { G } } | { \mathsf { D } } \}$ of H oracle queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct. 

(d) A set $\mathcal { Q } = \{ ( \mathsf { G } | \mathsf { D } , U ) \}$ of secret key queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct and each $U \subset { \mathcal { N } }$ . 

(e) A challenge LSSS access policy $( M , \rho )$ with ?? labeling the rows of ?? with authorities/attributes in $( { \mathcal { C } } \cup { \mathcal { N } } )$ subject to the restriction that for all pairs $( \mathsf { G } | \mathsf { D } , U ) \in \mathrm { ~ \mathcal { Q } ~ }$ , the rows of ?? labeled by authorities/attributes in $( \mathcal { C } \cup U )$ are unauthorized with respect to $( M , \rho )$ , and moreover, the rows of ?? labeled by the authorities/attributes in $( { \mathcal { C } } \cup U )$ , i.e., the rows of ?? having indices in $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ are linearly independent. 

The challenger then provides the requested authority public keys, H oracle outputs, and secret keys to ??. The challenger additionally sends to ?? a challenge ciphertext encrypting a random bit $b \gets \{ 0 , 1 \}$ of the challenger’s choice under the challenge access policy $( M , \rho )$ committed to by ??. The game terminates with ?? outputting its guess for the bit ?? encrypted within the challenge ciphertext. We describe how the challenger generates the global public parameters GP, authority public keys $\{ \mathsf { P K } _ { u } \} _ { u \in \mathcal { N } } .$ , H oracle output H(GID) for each $\mathsf { G I D } \in \mathcal { H }$ , secret keys $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for each $( \mathsf { G } | \mathsf { D } , U ) \in \mathcal { Q }$ , and the challenge ciphertext CT in each of the hybrid games below. 

??????0: This hybrid corresponds to the real static security game for the proposed MA-ABE scheme. 

# Generating ????:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

$\pmb { B } _ { 1 } = \left[ \pmb { y } ^ { \top } | \overset { m - 1 } { \pmb { 0 } ^ { \top } | \cdots | \pmb { 0 } ^ { \top } } \right] .$ 

$$
\text { GlobalParams } = (n, m, q, s _ {\max}, \chi_ {\mathrm{lwe}}, \chi_ {1}, \chi_ {2}, \chi_ {\mathrm{big}}, \boldsymbol {B} _ {1}).
$$

# Generating $\underline { { \{ \mathsf { P K } _ { u } \} _ { u \in \mathcal { N } } } } .$

1. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

$\left\{ H _ { u } \right\} _ { u \in \mathcal { N } } \gets \mathbb { Z } _ { q } ^ { n \times m } .$ 

3. $\left\{ \mathsf { P K } _ { u } = \left( A _ { u } , H _ { u } \right) \right\} _ { u \in \mathcal { N } } .$ 

# Generating ??(??????) for $\mathsf { G I D } \in \mathcal { H } , ( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$

$\hat { t } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { \pmb { t } } _ { \mathsf { G } | \mathsf { D } }$ 

# Generating $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for $( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$

1. {︁??̂GID,?? }︁??∈?? $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big . 

2. $ { t _ { \mathtt { G I D } } } = ( 1 ,  { \mathsf { H } } ( \mathsf { G I D } ) )$ 

3. $\forall u \in \hat { U } : \tilde { k } _ { \mathtt { G I D } , u }$ ← $\mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma ,$ $\pmb { t } _ { \mathtt { G D } } \pmb { H } _ { u } ^ { \top } - \hat { k } _ { u } \pmb { A } _ { u } ^ { \top } \big ) .$ . 

4. $\forall u \in { U } : { \mathsf { S K } } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u } .$ . 

# Generating ????:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\begin{array} { r } { \{ \pmb { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { m } . } \end{array}$ 

3. $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n } .$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

$\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

6. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { x } _ { i } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

7. $\begin{array} { r } { \forall i \in [ \ell ] \colon \hat { \pmb { c } } _ { i } = M _ { i , 1 } \thinspace s B _ { 1 } + \left[ \sum _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} } M _ { i , j } \pmb { v } _ { j } \right] - } \end{array}$ $\pmb { x } _ { i } \pmb { H } _ { \rho ( i ) } + \hat { e } _ { i } .$ 

$\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 6.1. Hyb0. 

??????1: This hybrid is analogous to $\mathsf { H y b } _ { 0 }$ except the generation of the additional matrices $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ during the global setup phase and the way the vectors $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] }$ are generated using those matrices while preparing the challenge ciphertext. In the following $( M ^ { \prime } , \rho )$ is the LSSS access policy obtained by applying Lemma 4.2 on $( M , \rho )$ . The indistinguishably between $\mathsf { H y b } _ { 0 }$ and ${ \mathsf { H y b } } _ { 1 }$ follows from the zero-out lemma (Lemma 4.2). 

# Generating ????:

1. $\begin{array} { r } { \pmb { y }  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\pmb { B } _ { 1 } = \left[ \underset { \pmb { y } ^ { \top } | \textbf { 0 } ^ { \top } | \cdots | \textbf { 0 } ^ { \top } } { \overbrace { \mathbf { 0 } ^ { \top } | \mathbf { \Omega } \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } } \right]$ 

3. $\begin{array} { r } { \boxed { \{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n \times m } . } } \end{array}$ 

4. $\mathsf { G P } = ( n , m , q , s _ { \mathrm { m a x } } , \chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } } , B _ { 1 } ) .$ 

# Generating $\{ \mathsf { P K } _ { u } \} _ { u \in \mathcal { N } } \mathrm { : }$

1. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

$\{ H _ { u } \} _ { u \in \mathcal { N } }  \mathbb { Z } _ { q } ^ { n \times m }$ 

3. $\left\{ \mathsf { P K } _ { u } = \left( A _ { u } , H _ { u } \right) \right\} _ { u \in \mathcal { N } } .$ 

# Generating ??(??????) for $\mathsf { G I D } \in \mathcal { H } , ( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$

$\hat { t } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { \pmb { t } } _ { \mathsf { G } | \mathsf { D } }$ 

# Generating $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for $( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$

1. {︁??̂GID,?? }︁??∈?? $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. $ { t _ { \mathtt { G I D } } } = ( 1 ,  { \mathsf { H } } ( \mathsf { G I D } ) )$ . 

3. $\forall u \in U : \tilde { k } _ { \mathtt { G I D } , u }$ ← ?? $\mathsf { \Omega } _ { 1 } \mathsf { S a m p l e P r e } ( A _ { u } , T _ { \pmb { A } _ { u } } , \sigma ,$ $\pmb { t } _ { \mathrm { G I D } } \pmb { H } _ { u } ^ { \top } - \hat { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } \big ) .$ 

$\forall u \in { U } : { \mathsf { S K } } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u } .$ 

# Generating ????:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

2. $\begin{array} { r } { \boxed { \{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } . } } \end{array}$ 

3. $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n } .$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

5. {??̂?? }??∈[ℓ] ← ????big. $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

6. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { x } _ { i } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

7. $\forall i \in [ \ell ] :$ 

$$
\begin{array}{l} \left| \hat {\boldsymbol {c}} _ {i} = M _ {i, 1} ^ {\prime} \boldsymbol {s} \boldsymbol {B} _ {1} + \left[ \sum_ {j \in \{2, \ldots , s _ {\max} \}} M _ {i, j} ^ {\prime} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} \right] - \right. \\ \left. \boldsymbol {x} _ {i} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}. \right. \end{array}
$$

$\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 6.2. Hyb1. 

$\mathbf { H y b _ { 2 } } \colon$ : This hybrid is the same as ${ \mathsf { H y b } } _ { 1 }$ except the way the matrices $\{ H _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) }$ are generated while generating the public keys for non-corrupt authorities. In the following, let $\hat { s } _ { \operatorname* { m a x } } = s _ { \operatorname* { m a x } } - c .$ , where $c = \vert \rho ^ { - 1 } ( \mathcal { C } ) \vert$ . Observe that the changes between ${ \mathsf { H y b } } _ { 1 }$ and ${ \mathsf { H y b } } _ { 2 }$ are also merely syntactic, and hence, the two hybrids are indistinguishable. 


Generating ????:


1. $y \leftarrow Z_{q}^{n}.$ 2. $B_{1} = \left[ y^{\top} | \overbrace{0^{\top} | \cdots |0^{\top}}^{m-1} \right].$ 3. $\{B_{j}\}_{j \in \{2, \ldots, s_{\max}\}} \leftarrow Z_{q}^{n \times m}.$ 4. GP = (n, m, q, $s_{\max}$ , $\chi_{lwe}$ , $\chi_{1}$ , $\chi_{2}$ , $\chi_{big}$ , $B_{1}$ ).
Generating $\{PK_{u}\}_{u \in N}$ :
1. $\{(A_{u}, T_{A_{u}})\}_{u \in N} \leftarrow \text{EnTrapGen}(1^{n}, 1^{m}, q).$ 2. $\{H_{u}'\}_{u \in N \cap \rho([\ell])} \leftarrow Z_{q}^{n \times m}.$ 3. $\forall u \in N \cap \rho([\ell])$ : $H_{u} = \sum_{j \in [\hat{s}_{\max}]} M_{\rho^{-1}(u), j}^{'} B_{j} + H_{u}'$ 4. $\{H_{u}\}_{u \in N \setminus \rho([\ell])} \leftarrow Z_{q}^{n \times m}.$ 5. $\{PK_{u} = (A_{u}, H_{u})\}_{u \in N}.$ Generating H(GID) for GID ∈ H, (GID, U) ∈ Q:
1. $\hat{t}_{GID} \leftarrow \chi_{big}^{m-1}.$ 2. $H(GID) = \hat{t}_{GID}.$ 


Generating $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for $( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$


1. $\left\{\hat{k}_{GID,u}\right\}_{u\in U}\leftarrow\chi_{big}^{m}.$ 2. $t_{GID} = (1, H(GID)).$ 3. $\forall u \in U: \tilde{k}_{GID,u} \leftarrow EnSamplePre(A_u, T_A_u, \sigma, t_{GID}H_u^\top - \hat{k}_u A_u^\top).$ 4. $\forall u \in U: SK_{GID,u} = \hat{k}_{GID,u} + \tilde{k}_{GID,u}.$ 


Generating ????:


1. $s \leftarrow Z_{q}^{n}.$ 2. $\{\hat{v}_{j}\}_{j\in\{2,\ldots,s_{\max}\}} \leftarrow Z_{q}^{n}.$ 3. $\{x_{i}\}_{i\in[\ell]} \leftarrow Z_{q}^{n}.$ 4. $\{e_{i}\}_{i\in[\ell]} \leftarrow \chi_{lwe}^{m}.$ 5. $\{\hat{e}_{i}\}_{i\in[\ell]} \leftarrow \chi_{big}^{m}.$ 6. $\forall i \in [\ell]: c_{i} = x_{i} A_{\rho(i)} + e_{i}.$ 7. $\forall i \in [\ell]: \hat{c}_{i} = M_{i,1}^{\prime} s B_{1} + \left[ \sum_{j \in \{2,\ldots,s_{\max}\}} M_{i,j}^{\prime} \hat{v}_{j} B_{j} \right] - x_{i} H_{\rho(i)} + \hat{e}_{i}.$ 8. CT = $\left( \{c_{i}\}_{i\in[\ell]}, \{\hat{c}_{i}\}_{i\in[\ell]}, MSB(sy^{\top}) \oplus b \right).$ 


Fig. 6.3. Hyb2.


??????3: This hybrid is identical to ${ \mathsf { H y b } } _ { 2 }$ except the generation of the matrices $\{ H _ { u } ^ { \prime } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) }$ while generating the public keys for non-corrupt authorities.The indistinguishability between Hyb2 and $\mathsf { H y b } _ { 3 }$ follows from the leftover hash lemma with trapdoors (Lemma 3.4). 

# Generating ????:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

$\pmb { B } _ { 1 } = \left[ \underset { \pmb { y } ^ { \top } | \hat { \mathbf { 0 } } ^ { \top } | \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } { \overbrace { \mathbf { 0 } ^ { \top } | \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } } \right]$ 

$\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n \times m }$ 

4. $\mathsf { G P } = ( n , m , q , s _ { \mathrm { m a x } } , \chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } } , B _ { 1 } )$ 

# Generating {?????? }??∈?? :

1. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

2. $\begin{array} { r } { \boxed { \{ R _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m } . } } \end{array}$ 

3. $\forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon \Big | H _ { u } ^ { \prime } = A _ { u } R _ { u } . \Big |$ 

4. $\begin{array} { r } { \forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } = \sum _ { j \in [ \hat { s } _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + H _ { u } ^ { \prime } . } \end{array}$ 

$\{ \pmb { H _ { u } } \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

6. $\left\{ \mathsf { P K } _ { u } = \left( A _ { u } , H _ { u } \right) \right\} _ { u \in \mathcal { N } } .$ 

# G $\mathrm { \boldsymbol { \mathsf { i } } } \mathrm { e n e r a t i n g ~ } { \mathsf { H } } ( { \mathsf { G } } { \mathsf { I } } { \mathsf { D } } ) \mathrm { \ f o r ~ } { \mathsf { G } } { \mathsf { I } } { \mathsf { D } } \in \mathcal { H } , ( { \mathsf { G } } { \mathsf { I } } { \mathsf { D } } , U ) \in \mathcal { Q } \mathrm { : \qquad }$

$\hat { t } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. $\mathsf { I } ( \mathsf { G I D } ) = \hat { t } _ { \mathsf { G I D } }$ 

# Generating $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for $( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$

$\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( { \mathsf { G I D } } ) )$ . 

3. $\forall u \in U : \tilde { k } _ { \mathtt { G I D } , u }$ ← ??????????????????????(????, ??????, ??, $\pmb { t } _ { \mathsf { G D } } \pmb { H } _ { u } ^ { \top } - \hat { \pmb { k } } _ { u } \pmb { A } _ { u } ^ { \top } \big ) .$ . 

4. $\forall u \in U \colon \mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u }$ 

# Generating ????:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

3. $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n } .$ 

4. $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

5. {??̂?? }??∈[ℓ] ← ????big. $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { b i g } } ^ { m } .$ 

6. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { x } _ { i } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

$\begin{array} { r } { \forall i \in [ \ell ] \colon \hat { \pmb { c } } _ { i } = M _ { i , 1 } ^ { \prime } s { \pmb { B } } _ { 1 } + \biggl [ \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } ^ { \prime } \hat { \pmb { v } } _ { j } { \pmb { B } } _ { j } \biggr ] } \end{array}$ $\pmb { x } _ { i } \pmb { H } _ { \rho ( i ) } + \hat { e } _ { i } .$ 

8. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 6.4. Hyb3. 

$\mathbf { H y b } _ { 4 } \mathbf { : }$ This hybrid is the same as $\mathsf { H y b } _ { 3 }$ except the way the matrices $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ are generated during the global setup phase. The indistinguishably between ${ \mathsf { H y b } } _ { 3 }$ and ${ \mathsf { H y b } } _ { 4 } ^ { \prime }$ follows from the well-sampledness of matrix property of the enhanced trapdoor lattice sampler EnLT = (EnTrapGen, EnSamplePre). 


Generating ????:


1. $y \leftarrow Z_{q}^{n}.$ 2. $B_{1} = \begin{bmatrix} y^{\top} & \overbrace{|0^{\top}| \cdots |0^{\top}}^{m-1} \end{bmatrix}.$ 3. $(\boldsymbol{B}' = [\boldsymbol{B}_{2}^{\top} | \cdots | \boldsymbol{B}_{s_{\max}}^{\top}]^{\top}, T_{\boldsymbol{B}'}) \leftarrow \text{EnTrapGen}(1^{n(s_{\max}-1)}, 1^{m-1}, q):$ $\{B_{j}^{\prime}\}_{j \in \{2, \ldots, s_{\max}\}} \in Z_{q}^{n \times (m-1)}.$ 4. $\{b_{j}^{\prime}\}_{j \in \{2, \ldots, s_{\max}\}} \leftarrow Z_{q}^{n}.$ 5. $\forall j \in \{2, \ldots, s_{\max}\} : B_{j} = [b_{j}^{\prime\top} | B_{j}^{\prime}] .$ 6. GP = (n, m, q, $s_{\max}$ , $\chi_{lwe}$ , $\chi_{1}$ , $\chi_{2}$ , $\chi_{big}$ , $B_{1}$ ). 


Generating {?????? }??∈?? :


1. $\{(\boldsymbol{A}_{u},T_{\boldsymbol{A}_{u}})\}_{u\in\mathcal{N}}\leftarrow\text{EnTrapGen}(1^{n},1^{m},q).$ 2. $\{\boldsymbol{R}_{u}\}_{u\in\mathcal{N}\cap\rho([\ell])}\leftarrow\{-1,1\}^{m\times m}.$ 3. $\forall u \in \mathcal{N} \cap \rho([\ell]) : H_{u}' = A_{u} R_{u}.$ 4. $\forall u \in \mathcal{N} \cap \rho([\ell]) : H_{u} = \sum_{j \in [\hat{s}_{\max}]} M_{\rho^{-1}(u),j}^{\prime} B_{j} + H_{u}^{\prime}.$ 5. $\{H_{u}\}_{u\in\mathcal{N}\setminus\rho([\ell])} \leftarrow Z_{q}^{n\times m}.$ 6. $\{\mathsf{PK}_{u} = (\mathbf{A}_{u}, \mathbf{H}_{u})\}_{u\in\mathcal{N}}.$ 


Generating ??(??????) for ?????? ∈ ℋ, (??????, ??) ∈ ??:


1. $\hat{\pmb{t}}_{\mathrm{GID}} \leftarrow \chi_{\mathrm{big}}^{m - 1}$ .  
2. $\mathsf{H}(\mathsf{GID}) = \hat{\pmb{t}}_{\mathrm{GID}}$ . 


Generating $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for $( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$


1. $\left\{\hat{k}_{GID,u}\right\}_{u\in U}\leftarrow\chi_{big}^{m}.$ 2. $t_{GID} = (1, H(GID)).$ 3. $\forall u \in U: \tilde{k}_{GID,u} \leftarrow EnSamplePre(A_u, T_A_u, \sigma, t_{GID}H_u^\top - \hat{k}_u A_u^\top).$ 4. $\forall u \in U: SK_{GID,u} = \hat{k}_{GID,u} + \tilde{k}_{GID,u}.$ 


Generating ????:


1. $s \leftarrow Z_{q}^{n}.$ 2. $\{\hat{v}_{j}\}_{j\in\{2,\ldots,s_{\max}\}} \leftarrow Z_{q}^{n}.$ 3. $\{x_{i}\}_{i\in[\ell]} \leftarrow Z_{q}^{n}.$ 4. $\{e_{i}\}_{i\in[\ell]} \leftarrow \chi_{lwe}^{m}.$ 5. $\{\hat{e}_{i}\}_{i\in[\ell]} \leftarrow \chi_{big}^{m}.$ 6. $\forall i \in [\ell]: c_{i} = x_{i} A_{\rho(i)} + e_{i}.$ 7. $\forall i \in [\ell]: \hat{c}_{i} = M_{i,1}^{\prime} s B_{1} + \left[ \sum_{j \in \{2,\ldots,s_{\max}\}} M_{i,j}^{\prime} \hat{v}_{j} B_{j} \right] - x_{i} H_{\rho(i)} + \hat{e}_{i}.$ 8. CT = $\left( \{c_{i}\}_{i\in[\ell]}, \{\hat{c}_{i}\}_{i\in[\ell]}, MSB(sy^{\top}) \oplus b \right).$ 


Fig. 6.5. Hyb4.


?????? : This hybrid is identical to $\mathsf { H y b } _ { 4 }$ except the way the outputs of the oracle H are generated. The indistinguishably between $\mathsf { H y b } _ { 4 }$ and $\mathsf { H y b } _ { 5 }$ follows from the smudging lemma (Lemma 3.1). 

<table><tr><td>Generating GP:</td><td>Generating H(GID) for GID ∈ H, (GID,U) ∈ Q:</td></tr><tr><td>1. y← Zqn.</td><td>- If (GID,U) ∈ Q and U∩ρ([l]) ≠ ∅ then:</td></tr><tr><td>2. B1 = [yT | m-10 | m-10 | m-10]</td><td>1. tGID← χm-1big.</td></tr><tr><td rowspan="2">3. (B&#x27; = [B&#x27;2 | m-1 | B&#x27;5max]T, TB&#x27;) ← EnTrapGen(1n(smax-1), 1m-1, q): {B&#x27;j}j∈{2,...,smax} ∈ Zn×(m-1).</td><td>2. tGID← χ1.</td></tr><tr><td>3. H(GID) = tGID + tGID.</td></tr><tr><td>4. {bj}j∈{2,...,smax} ← Znq.</td><td>- else:</td></tr><tr><td>5. ∀j∈{2,...,cols}: Bj = [bj&#x27; | Bj&#x27;] .</td><td>1. tGID← χm-1big.</td></tr><tr><td>6. GP = (n,m,q,smax, χlwe, χ1, χ2, χbig, Bj).</td><td>2. H(GID) = tGID.</td></tr><tr><td>Generating {PKu}u∈N:</td><td>Generating {SKGID,u}u∈U for (GID,U) ∈ Q:</td></tr><tr><td>1. {(Au,TAu)}u∈N ← EnTrapGen(1n, 1m, q).</td><td>1. {kGID,u}u∈U ← χmbig.</td></tr><tr><td>2. {Ru}u∈N∩ρ([l]) ← {-1,1}m×m.</td><td>2. tGID = (1,H(GID)).</td></tr><tr><td>3. ∀u ∈ N∩ρ([l]): Hu = AuRu.</td><td>3. ∀u ∈ U: kGID,u ← EnSamplePre(Au,TAu,σ, tGIDHu-T - kGID,uAuT).</td></tr><tr><td>4. ∀u ∈ N∩ρ([l]): Hu = ∑j∈[hatmax] M&#x27;ρ-1(u),JBj+Hu&#x27;.</td><td>4. ∀u ∈ U: SKGID,u = kGID,u + kGID,u.</td></tr><tr><td>5. {Hu}u∈N\ρ([l]) ← Zn×m.</td><td>Generating CT:</td></tr><tr><td>6. {PKu = (Au, Hu)}u∈N.</td><td>1. s← Znq.</td></tr><tr><td></td><td>2. {vj}j∈{2,...,smax} ← Znq.</td></tr><tr><td></td><td>3. {xi}i∈[l] ← Znq.</td></tr><tr><td></td><td>4. {ei}i∈[l] ← χmIwe.</td></tr><tr><td></td><td>5. {êi}i∈[l] ← χmbig.</td></tr><tr><td></td><td>6. ∀i ∈ [l]: ci = xiAρ(i) + ei.</td></tr><tr><td></td><td>7. ∀i ∈ [l]: ĉi = M&#x27;i,1sB1 + [∑j∈{2,...,smax} M&#x27;i,j v̂jBj] - xiHρ(i) + êi.</td></tr><tr><td></td><td>8. CT = ([ci)i∈[l], {ĉi}i∈[l], MSB(syT) ⊕ b).</td></tr></table>


Fig. 6.6. Hyb5.


??????6: This hybrid is analogous to $\mathsf { H y b } _ { 5 }$ except the generation of $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U \cap \rho ( [ \ell ] ) }$ while answering the secret key queries of ??. The indistinguishably between $\mathsf { H y b } _ { 5 }$ and $\mathsf { H y b } _ { 6 } ^ { \bullet }$ follows from the smudging lemma (Lemma 3.1). 

# Generating ????:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

$\pmb { B } _ { 1 } = \left[ \underset { \pmb { y } ^ { \top } | \hat { \mathbf { 0 } } ^ { \top } | \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } { \overbrace { \mathbf { 0 } ^ { \top } | \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } } \right]$ 

3. max ??????????????????(1??(??max−1), 1??−1, ??) : {︀??′?? }︀??∈{2,...,??max } ∈ $\mathsf { E n T r a p G e n } ( \mathbb { 1 } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , \mathbb { 1 } ^ { m - 1 } , q ) : \left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} }$ $\begin{array} { r l r } { ( B ^ { \prime } } & { { } \quad } & { = \quad } & { { } \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) } \end{array}$ = ← ℤ??×(??−1)?? . $\mathbb { Z } _ { q } ^ { n \times ( m - 1 ) } ,$ 

$\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

5. ∀?? ∈ {2, . . . , ??max } : ???? = [︀??′⊤?? |??′?? ]︀ . 

6. $\mathsf { G P } = ( n , m , q , s _ { \mathrm { m a x } } , \chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } } , B _ { 1 } ) .$ . 

# Generating {?????? }??∈?? :

1. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

2. $\{ \pmb { R _ { u } } \} _ { u \in \mathcal { N } \cap \mathcal { \varrho } ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ . 

3. $\forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } ^ { \prime } = A _ { u } R _ { u } .$ 

4. $\begin{array} { r } { \forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } = \sum _ { j \in [ \hat { s } _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + H _ { u } ^ { \prime } . } \end{array}$ 

5. $\{ H _ { u } \} _ { u \in \mathcal { N } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } .$ 

6. $\left\{ \mathsf { P K } _ { u } = \left( A _ { u } , H _ { u } \right) \right\} _ { u \in \mathcal { N } } .$ 

# Generating ??(??????) for ?????? ∈ ℋ, (??????, ??) ∈ ??:

– If $( \mathsf { G I D } , U ) \in \mathcal { Q } \mathrm { ~ a n d ~ } U \cap \rho ( [ \ell ] ) \neq \emptyset :$ 

1. ??̂GID ← ????−big $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. $\tilde { t } _ { \mathsf { G I D } } \gets \chi _ { 1 } .$ 

3. $\mathsf { H } ( \mathsf { G } \mathsf { I } \mathsf { D } ) = \hat { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } + \tilde { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } .$ 

– else: 

1. ??̂GID ← ????−big $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. $\mathsf { H } ( \mathsf { G } \mathsf { I } \mathsf { D } ) = \hat { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } .$ 

# Generating $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for $( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$

1. {︁??̂GID,?? }︁??∈?? $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big . 

2. $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( { \mathsf { G I D } } ) )$ . 

3. $\forall u \in U \cap \rho ( [ \ell ] ) :$ 

$$
\begin{array}{c} \hline \tilde {\boldsymbol {k}} _ {\mathrm{GID}, u} \qquad \leftarrow \qquad \text {EnSamplePre} (\boldsymbol {A} _ {u}, T _ {\boldsymbol {A} _ {u}}, \sigma , \\ \sum_ {j \in [ \hat {s} _ {\max} ]} \boldsymbol {t} _ {\mathrm{GID}} (M _ {\rho^ {- 1} (u), j} ^ {\prime} \boldsymbol {B} _ {j}) ^ {\top} + (1, \hat {\boldsymbol {t}} _ {\mathrm{GID}}) \boldsymbol {R} _ {u} ^ {\top} \boldsymbol {A} _ {u} ^ {\top} - \\ \hat {\boldsymbol {k}} _ {\mathrm{GID}, u} \boldsymbol {A} _ {u} ^ {\top}). \end{array}
$$

4. $\forall u \in U \cap \rho ( [ \ell ] ) ;$ : 

$$
\left| \mathsf {S K} _ {\mathrm{GID}, u} = \hat {\boldsymbol {k}} _ {\mathrm{GID}, u} + \tilde {\boldsymbol {k}} _ {\mathrm{GID}, u} + (0, \tilde {\boldsymbol {t}} _ {\mathrm{GID}}) \boldsymbol {R} _ {u} ^ {\top}. \right.
$$

5. $\forall u \in U \setminus \rho ( [ \ell ] ) : \tilde { k } _ { \scriptscriptstyle { \Theta , u } , u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma ,$ $t _ { \mathsf { G I D } } H _ { u } ^ { \top } - \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ . 

6. $\forall u \in \boldsymbol { U } \setminus \rho ( [ \ell ] ) : \mathsf { S K } _ { \mathtt { G I D } , u } = \hat { k } _ { \mathtt { G I D } , u } + \tilde { k } _ { \mathtt { G I D } , u } .$ 

# Generating ????:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

3. $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n } .$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

$\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

6. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { x } _ { i } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

7. ∀?? ∈ [ℓ] : ??̂?? = ?? ′??,1????1+[︁∑︀??∈{2,...,??max } ?? ′??,?? ??̂?? ???? ]︁− $\forall i \in [ \ell ] \colon \hat { \pmb { c } } _ { i } = M _ { i , 1 } ^ { \prime } s { \pmb { B } } _ { 1 } + \left[ \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } ^ { \prime } \hat { \pmb { v } } _ { j } { \pmb { B } } _ { j } \right] -$ $\pmb { x } _ { i } \pmb { H } _ { \rho ( i ) } + \hat { e } _ { i } .$ 

8. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 6.7. Hyb6. 

??????7: This hybrid is the same as ${ \mathsf { H y b } } _ { 6 }$ except the way the vectors $\tilde { \mathbf { \Gamma } }$ are generated while preparing the outputs of the oracle H. In the figure, let ${ \pmb d } = ( d _ { 1 } , \dots , d _ { \hat { s } _ { \operatorname* { m a x } } } , d _ { \hat { s } _ { \operatorname* { m a x } } + 1 } , \dots , d _ { s _ { \operatorname* { m a x } } } ) \in \mathbb { Z } _ { q } ^ { s _ { 1 } }$ max be a vector such that ??1 = 1 and ∑︀??∈[??max] $d _ { 1 } = 1$ $\begin{array} { r } { \sum _ { j \in [ s _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } d _ { j } = 0 } \end{array}$ ′??−1(??),?????? = 0 for all ?? ∈ (?? ∪ ?? ) ∩ ??([ℓ]), where $u \in ( \mathcal { C } \cup U ) \cap \rho ( [ \ell ] )$ $( \mathsf { G } | \mathsf { D } , U ) \in \mathcal { Q }$ and $U \cap \rho ( [ \ell ] ) \neq \emptyset$ . Note that by the game restriction, the set of rows of ?? with indices in $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ , where $( \mathsf { G I D } , U ) \in \mathcal { Q }$ and $U \cap \rho ( [ \ell ] ) \neq \emptyset$ , must be unauthorized with respect to the access policy $( M , \rho )$ , and hence those rows of the matrix $M ^ { \prime }$ must be unauthorized with respect to the access policy $( M ^ { \prime } , \rho )$ . Therefore, the existence of such a vector ?? is guaranteed. The indistinguishability between $\mathsf { H y b } _ { 6 }$ and ${ \mathsf { H y b } } _ { 7 }$ follows from the well-sampledness of preimage property of the enhanced trapdoor lattice sampler $\mathsf { E n L T } = ( \mathsf { E n T r a p G e n } , \mathsf { E n S a m p l e P r e } )$ . 


Generating ????:


1. $y \leftarrow Z_{q}^{n}.$ 2. $B_{1} = \left[ y^{\top} | \overbrace{0^{\top} | \cdots |0^{\top}}^{m-1} \right].$ 3. $(B' = [B_{2}^{\top} | \cdots | B_{s_{\max}}^{\top}]^{\top}, T_{B'}) \leftarrow \text{EnTrapGen}(1^{n(s_{\max}-1)}, 1^{m-1}, q): \{B_j'\}_{j \in \{2, \ldots, s_{\max}\}} \in \mathbb{Z}_q^{n \times (m-1)}.$ 4. $\{b_j'\}_{j \in \{2, \ldots, t_{cols}\}} \leftarrow Z_q^n.$ 5. $\forall j \in \{2, \ldots, s_{\max}\}: B_j = [b_j'^{\top} | B_j']$ .

6. GP = $(n, m, q, s_{\max}, \chi_{lwe}, \chi_1, \chi_2, \chi_{big}, B_1)$ . 


Generating {?????? }??∈?? :


1. $\{(\boldsymbol{A}_{u},T_{\boldsymbol{A}_{u}})\}_{u\in\mathcal{N}}\leftarrow\text{EnTrapGen}(1^{n},1^{m},q).$ 2. $\{\boldsymbol{R}_{u}\}_{u\in\mathcal{N}\cap\rho([\ell])}\leftarrow\{-1,1\}^{m\times m}.$ 3. $\forall u \in \mathcal{N} \cap \rho([\ell]) : H_{u}^{\prime} = A_{u} R_{u}.$ 4. $\forall u \in \mathcal{N} \cap \rho([\ell]) : H_{u} = \sum_{j \in [\hat{s}_{\max}]} M_{\rho^{-1}(u),j}^{\prime} B_{j} + H_{u}^{\prime}.$ 5. $\{H_{u}\}_{u\in\mathcal{N}\setminus\rho([\ell])} \leftarrow Z_{q}^{n\times m}.$ 6. $\{\mathsf{PK}_{u} = (\boldsymbol{A}_{u}, \boldsymbol{H}_{u})\}_{u\in\mathcal{N}}.$ 


Generating ??(??????) for ?????? ∈ ℋ, (??????, ??) ∈ ??:


- If $(\mathsf{GID}, U) \in \mathcal{Q}$ and $U \cap \rho([\ell]) \neq \emptyset$ :
1. $\hat{\boldsymbol{t}}_{\mathrm{GID}} \leftarrow \chi_{\mathrm{big}}^{m-1}$ .
2. $\{\boldsymbol{f}_j\}_{j \in \{2, \dots, \hat{s}_{\max}\}} \leftarrow \mathbb{Z}_q^n$ .
3. $\{\boldsymbol{y}_j\}_{j \in \{\hat{s}_{\max} + 1, \dots, s_{\max}\}} \leftarrow \mathbb{Z}_q^n$ .
4. $\tilde{\boldsymbol{t}}_{\mathrm{GID}} \leftarrow \text{EnSamplePre}\left(B', T_{B'}, \sigma, (d_2 y + f_2, \dots, d_{\hat{s}_{\max}} y + f_{\hat{s}_{\max}}, y_{\hat{s}_{\max} + 1}, \dots, y_{s_{\max}}) - (1, \hat{t}_{\mathrm{GID}}) [B_2^\top | \dots | B_{s_{\max}}^\top]\right)$ . 


Generating ????:


5. $H(\mathrm{GID}) = \hat{\boldsymbol{t}}_{\mathrm{GID}} + \tilde{\boldsymbol{t}}_{\mathrm{GID}}.$ - else:
1. $\hat{t}_{GID} \leftarrow \chi_{big}^{m-1}.$ 2. $H(GID) = \hat{t}_{GID}.$ 

1. $\left\{\hat{k}_{\mathrm{GID},u}\right\}_{u\in U}\leftarrow\chi_{\mathrm{big}}^{m}.$ 2. $t_{\mathrm{GID}}=(1,\mathrm{H}(\mathrm{GID}))$ .
3. $\forall u\in U\cap\rho([\ell]):\tilde{k}_{\mathrm{GID},u}\leftarrow\mathrm{EnSamplePre}(\boldsymbol{A}_{u},T_{\boldsymbol{A}_{u}},\sigma,\sum_{j\in[\hat{s}_{\max}]}\boldsymbol{t}_{\mathrm{GID}}(M_{\rho^{-1}(u),j}^{\prime}\boldsymbol{B}_{j})^{\top}+(1,\hat{t}_{\mathrm{GID}})\boldsymbol{R}_{u}^{\top}\boldsymbol{A}_{u}^{\top}-\hat{\boldsymbol{k}}_{\mathrm{GID},u}\boldsymbol{A}_{u}^{\top}).$ 4. $\forall u\in U\cap\rho([\ell]):SK_{GID,u}=\hat{k}_{GID,u}+\tilde{k}_{GID,u}+(0,\tilde{t}_{GID})\boldsymbol{R}_{u}^{\top}.$ 5. $\forall u\in U\setminus\rho([\ell]):\tilde{k}_{\mathrm{GID},u}\leftarrow\mathrm{EnSamplePre}(\boldsymbol{A}_{u},T_{\boldsymbol{A}_{u}},\sigma,\boldsymbol{t}_{\mathrm{GID}}\boldsymbol{H}_{u}^{\top}-\hat{\boldsymbol{k}}_{\mathrm{GID},u}\boldsymbol{A}_{u}^{\top}).$ 6. $\forall u\in U\setminus\rho([\ell]):SK_{GID,u}=\hat{k}_{GID,u}+\tilde{k}_{GID,u}.$ 

1. $s \leftarrow Z_{q}^{n}.$ 2. $\{\hat{v}_{j}\}_{j\in\{2,\ldots,s_{\max}\}} \leftarrow Z_{q}^{n}.$ 3. $\{x_{i}\}_{i\in[\ell]} \leftarrow Z_{q}^{n}.$ 4. $\{e_{i}\}_{i\in[\ell]} \leftarrow \chi_{lwe}^{m}.$ 5. $\{\hat{e}_{i}\}_{i\in[\ell]} \leftarrow \chi_{big}^{m}.$ 6. $\forall i \in [\ell]: c_{i} = x_{i} A_{\rho(i)} + e_{i}.$ 7. $\forall i \in [\ell]: \hat{c}_{i} = M_{i,1}^{\prime} s B_{1} + \left[ \sum_{j \in \{2,\ldots,s_{\max}\}} M_{i,j}^{\prime} \hat{v}_{j} B_{j} \right] - x_{i} H_{\rho(i)} + \hat{e}_{i}.$ 8. $CT = \left( \{c_{i}\}_{i \in [\ell]}, \{\hat{c}_{i}\}_{i \in [\ell]}, MSB(sy^{\top}) \oplus b \right).$ 


Fig. 6.8. Hyb7.


??????8: This hybrid is the same as ${ \mathsf { H y b } } _ { 7 }$ except the generation of the vectors $\tilde { \mathbf { \Gamma } }$ while generating the output of the oracle H and the vectors $\left\{ \tilde { k } _ { \mathtt { G I D } , u } \right\} _ { u \in U }$ while generating the secret keys queried by ??. Note that by the game restriction, for each secret key query of ?? corresponding to some pair of user ID and attribute set (GID, ?? ), the rows of ?? having indices in $\rho ^ { - 1 } ( \mathcal { C } \cup U )$ are linearly independent and unauthorized with respect to $( M , \rho )$ , and hence by Lemma 4.2, the rows of $M ^ { \prime }$ having indices in $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ are also linearly independent and unauthorized with respect to $( M ^ { \prime } , \rho )$ . This constraint is exploited by the challenger while sampling the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ in the key query phases starting with this hybrid as can be seen in the figures below. The changes between $\mathsf { H y b } _ { 7 }$ and $\mathsf { H y b } _ { 8 }$ are merely syntactic, and hence, they are indistinguishable. 

# Generating ????:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

2. $\pmb { B } _ { 1 } = \left[ \pmb { y } ^ { \top } | \overset { m - 1 } { \pmb { 0 } ^ { \top } | \cdots | \pmb { 0 } ^ { \top } } \right] .$ 

3. $\begin{array} { r l r } { ( B ^ { \prime } } & { { } \quad } & { = \quad } & { { } \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) } \end{array}$ ← max ??????????????????(1??(??max−1), 1??−1, ??) : {︀??′?? }︀??∈{2,...,??max } ∈ $\mathsf { E n T r a p G e n ( 1 ^ { n ( s _ { \mathrm { m a x } } - 1 ) } , 1 ^ { m - 1 } , } q ) : \left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in$ ℤ??×(??−1)?? . $\mathbb { Z } _ { q } ^ { n \times ( m - 1 ) } .$ 

$\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

5. $\forall j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} : B _ { j } = \left[ \pmb { b } _ { j } ^ { \prime \top } | \pmb { B } _ { j } ^ { \prime } \right]$ . 

6. $\mathsf { G P } = ( n , m , q , s _ { \mathrm { m a x } } , \chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } } , B _ { 1 } ) .$ . 

# Generating $\{ \mathsf { P K } _ { u } \} _ { u \in \mathcal { N } } \colon$

1. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

2. $\{ \pmb { R _ { u } } \} _ { u \in \mathcal { N } \cap \mathcal { \varrho } ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ . 

3. $\forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } ^ { \prime } = A _ { u } R _ { u } .$ 

4. $\begin{array} { r } { \forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } = \sum _ { j \in [ \hat { s } _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + H _ { u } ^ { \prime } . } \end{array}$ 

5. $\{ H _ { u } \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } .$ 

6. $\left\{ \mathsf { P K } _ { u } = \left( A _ { u } , H _ { u } \right) \right\} _ { u \in \mathcal { N } } .$ 

# Generating ??(??????) for $\mathsf { G I D } \in \mathcal { H } , ( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$

– If $( \mathsf { G I D } , U ) \in \mathcal { Q } \mathrm { ~ a n d ~ } U \cap \rho ( [ \ell ] ) \neq \emptyset :$ 

$\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 } .$ 

2. {︁??̂GID,?? }︁??∈??∩??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big . 

3. $\begin{array} { r } { \boxed { \{ z _ { \mathsf { G I D } , u } \} _ { u \in U \cap \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n } . } } \end{array}$ 

$\{ f _ { j } \} _ { { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } }  \mathbb { Z } _ { q } ^ { n } \ \mathrm { s . t . }$ 

$$
\boxed { \begin{array}{c} \forall u \qquad \in \qquad U \cap \rho ([ \ell ]): \\ \sum_ {j \in \{2, \ldots , \hat {s} _ {\max} \}} M _ {\rho^ {- 1} (u), j} ^ {\prime} \boldsymbol {f} _ {j} = \\ \boldsymbol {z} _ {\mathrm{GID}, u} - (1, \hat {\boldsymbol {t}} _ {\mathrm{GID}}) \boldsymbol {R} _ {u} ^ {\top} \boldsymbol {A} _ {u} ^ {\top} + \hat {\boldsymbol {k}} _ {\mathrm{GID}, u} \boldsymbol {A} _ {u} ^ {\top}. \end{array} }
$$

$\{ \pmb { y } _ { j } \} _ { j \in \{ \hat { s } _ { \operatorname* { m a x } } + 1 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

6. $\begin{array} { r l r } { \tilde { t } _ { \mathrm { G I D } } } & { { } \quad  } & { \mathsf { E n S a m p l e P r e } \Big ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } y } & { { } + } \end{array}$ $\begin{array}{c} \begin{array} { r c l } { { { f } _ { 2 , \mathrm { ~ , ~ . ~ . ~ , ~ } } { { d } } _ { \hat { s } _ { \operatorname* { m a x } } } { y } } } & { { + } } & { { { f } _ { \hat { s } _ { \operatorname* { m a x } } } , { y } _ { \hat { s } _ { \operatorname* { m a x } } + 1 , \mathrm { ~ , ~ . ~ . ~ , ~ } { y } _ { { s } _ { \operatorname* { m a x } } } } \mathrm { ~ } } } \end{array} -  \end{array}$ $( 1 , \hat { t } _ { \mathsf { G I D } } ) \left[ B _ { 2 } ^ { \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \top } \right] \Bigg )$ . 

7. $\mathsf { H } ( \mathsf { G } \mathsf { I } \mathsf { D } ) = \hat { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } + \tilde { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } }$ 

– else: 

$\hat { t } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. $\mathsf { H } ( \mathsf { G } \mathsf { I } \mathsf { D } ) = \hat { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } .$ 

# Generating $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for $( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$

1. {︁??̂GID,?? }︁??∈??∖??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \setminus \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. $\begin{array} { r } { \pmb { t } _ { \mathtt { G I D } } = ( 1 , \mathsf { H } ( \mathsf { G I D } ) ) . } \end{array}$ 

3. $\forall u \in U \cap \rho ( [ \ell ] ) :$ 

$$
\boxed {\tilde {\boldsymbol {k}} _ {\mathrm{GID}, u} \leftarrow \operatorname{EnSamplePre} \left(\boldsymbol {A} _ {u}, T _ {\boldsymbol {A} _ {u}}, \sigma , \boldsymbol {z} _ {\mathrm{GID}, u}\right).}
$$

4. ∀?? ∈ ?? ∩ ??([ℓ]): ????GID,?? = ??̂GID,?? + ??̃GID,?? + $( 0 , \tilde { t } _ { \mathtt { G I D } } ) R _ { u } ^ { \top }$ . 

5. $\forall u \in U \setminus \rho ( [ \ell ] ) : \tilde { k } _ { \scriptscriptstyle { \mathbb { G D } } , u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma ,$ $t _ { \mathsf { G I D } } H _ { u } ^ { \top } - \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ . 

6. $\forall u \in U \setminus \rho ( [ \ell ] ) : \mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u }$ 

# Generating ????:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

3. $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n } .$ 

4. $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { i w e } } ^ { m } .$ 

$\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

6. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { x } _ { i } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

$\begin{array} { r } { \forall i \in [ \ell ] \colon \hat { \pmb { c } } _ { i } = M _ { i , 1 } ^ { \prime } s { \pmb { B } } _ { 1 } + \left[ \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } ^ { \prime } \hat { \pmb { v } } _ { j } { \pmb { B } } _ { j } \right] - } \end{array}$ $\pmb { x } _ { i } \pmb { H } _ { \rho ( i ) } + \hat { e } _ { i } .$ 

8. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 6.9. Hyb8. 

??????9: This hybrid is analogous to $\mathsf { H y b } _ { 8 }$ except the generation of the vectors $\left\{ \tilde { k } _ { u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) }$ （20 while answering the secret key queries made by ??. The indistinguishably between $\mathsf { H y b } _ { 8 }$ and ${ \mathsf { H y b } } _ { 9 }$ follows from the well-sampledness of preimage property of the enhanced trapdoor lattice sampler EnLT = (EnTrapGen, EnSamplePre). 

# Generating ????:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

$\pmb { B } _ { 1 } = \left[ \underset { \pmb { y } ^ { \top } | \textbf { 0 } ^ { \top } | \cdots | \textbf { 0 } ^ { \top } } { \overbrace { \mathbf { 0 } ^ { \top } | \mathbf { \Omega } \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } } \right]$ 

3. $\begin{array} { r l r } { ( B ^ { \prime } } & { { } \quad } & { = \quad } & { { } \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) } \end{array}$ ← max ??????????????????(1??(??max−1), 1??−1, ??) : {︀??′?? }︀??∈{2,...,??max } $\mathsf { E n T r a p G e n } ( \mathbb { 1 } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , \mathbb { 1 } ^ { m - 1 } , q ) : \left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} }$ $\mathbb { Z } _ { q } ^ { n \times ( m - 1 ) }$ . 

4. $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

5. $\forall j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} : B _ { j } = \left[ \pmb { b } _ { j } ^ { \prime \top } | \pmb { B } _ { j } ^ { \prime } \right]$ . 

6. $\mathsf { G P } = ( n , m , q , s _ { \mathrm { m a x } } , \chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } } , B _ { 1 } ) .$ 

# Generating {?????? }??∈?? :

1. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

2. $\{ \pmb { R _ { u } } \} _ { u \in \mathcal { N } \cap \mathcal { \varrho } ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ 

3. $\forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } ^ { \prime } = A _ { u } R _ { u } .$ 

4. $\begin{array} { r } { \forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } = \sum _ { j \in [ \hat { s } _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + H _ { u } ^ { \prime } . } \end{array}$ 

5. $\{ \pmb { H _ { u } } \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

6. $\left\{ \mathsf { P K } _ { u } = \left( A _ { u } , H _ { u } \right) \right\} _ { u \in \mathcal { N } } .$ 

# Generating ??(??????) for ?????? ∈ ℋ, (??????, ??) ∈ ??:

– If $( \mathsf { G I D } , U ) \in \mathcal { Q } \mathrm { ~ a n d ~ } U \cap \rho ( [ \ell ] ) \neq \emptyset \colon$ 1. ??̂GID ← ????− $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \dot { \chi } _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. {︁??̂GID,?? }︁??∈??∩??([ℓ]) $\underline { { \{ \hat { k } _ { \mathsf { G I D } , u } \} } } _ { u \in U \cap \rho ( [ \ell ] ) }  \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big . 

3 . {︁??̃GID,?? }︁??∈??∩??([ℓ]) $\left. \tilde { k } _ { \mathsf { G I D } , u } \right. _ { u \in U \cap \rho ( [ \ell ] ) } \gets \chi _ { 2 } .$ 

$\{ f _ { j } \} _ { { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } }  \mathbb { Z } _ { q } ^ { n } \ \mathrm { s . t . }$ 

$$
\boxed {\forall u \in U \cap \rho ([ \ell ]) \colon \sum_ {j \in \{2, \ldots , \hat {s} _ {\max} \}} M _ {\rho^ {- 1} (u), j} ^ {\prime} \boldsymbol {f} _ {j} =} \\ \tilde {\boldsymbol {k}} _ {\mathrm{GID}, u} \boldsymbol {A} _ {u} ^ {\top} - (1, \hat {\boldsymbol {t}} _ {\mathrm{GID}}) \boldsymbol {R} _ {u} ^ {\top} \boldsymbol {A} _ {u} ^ {\top} + \hat {\boldsymbol {k}} _ {\mathrm{GID}, u} \boldsymbol {A} _ {u} ^ {\top}. \nonumber
$$

$\{ \pmb { y } _ { j } \} _ { j \in \{ \hat { s } _ { \operatorname* { m a x } } + 1 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

6. ??̃GID ← ??????????????????????(︁??′, ????′ , ??, (??2?? + $\begin{array} { r c l } { { { f } _ { 2 , \mathrm { ~ , ~ . ~ . ~ , ~ } } { { d } } _ { \hat { s } _ { \operatorname* { m a x } } } { y } } } & { { + } } & { { { f } _ { \hat { s } _ { \operatorname* { m a x } } } , { y } _ { \hat { s } _ { \operatorname* { m a x } } + 1 , \mathrm { ~ , ~ . ~ . ~ , ~ } { y } _ { { s } _ { \operatorname* { m a x } } } } \mathrm { ~ , ~ - ~ } } } \end{array}$ $( 1 , \hat { t } _ { \mathsf { G I D } } ) \left[ B _ { 2 } ^ { \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \top } \right] \Bigg )$ . 

7. $\mathsf { H } ( \mathsf { G } \mathsf { I } \mathsf { D } ) = \hat { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } + \tilde { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } }$ 

else: 

$\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 } .$ 

2. $\mathsf { H } ( \mathsf { G } \mathsf { I } \mathsf { D } ) = \hat { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } .$ 

# Generating $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for (??????, ?? ) ∈ ??:

1. {︁??̂GID,?? }︁??∈??∖??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \setminus \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big. 

2. $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( { \mathsf { G I D } } ) )$ 

3. ∀?? ∈ ?? ∩ ??([ℓ]): ????GID,?? = ??̂GID,?? + ??̃GID,?? + $( 0 , \tilde { t } _ { \mathtt { G I D } } ) R _ { u } ^ { \top } .$ . 

4. $\forall u \in U \setminus \rho ( [ \ell ] ) : \tilde { k } _ { \scriptscriptstyle { \mathbb { G D } } , u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma ,$ $t _ { \mathsf { G I D } } H _ { u } ^ { \top } - \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ . 

5. $\forall u \in \boldsymbol { U } \setminus \rho ( [ \ell ] ) : \mathsf { S K } _ { \mathtt { G I D } , u } = \hat { k } _ { \mathtt { G I D } , u } + \tilde { k } _ { \mathtt { G I D } , u } .$ 

# Generating ????:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

3. $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n } .$ 

4. $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

$\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

6. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { x } _ { i } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

7. ∀?? ∈ [ℓ] : ??̂?? = ?? ′??,1????1+[︁∑︀??∈{2,...,??max } ?? ′??,?? ??̂?? ???? ]︁− $\begin{array} { r } { \forall i \in [ \ell ] \colon \hat { \pmb { c } } _ { i } = M _ { i , 1 } ^ { \prime } s { \pmb { B } } _ { 1 } + \left[ \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } ^ { \prime } \hat { \pmb { v } } _ { j } { \pmb { B } } _ { j } \right] - } \end{array}$ $\pmb { x } _ { i } \pmb { H } _ { \rho ( i ) } + \hat { e } _ { i } .$ 

8. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 6.10. Hyb9. 

$\bf { H y b } _ { 1 0 } .$ This hybrid is identical to ${ \mathsf { H y b } } _ { 9 }$ except the generation of the matrices $\{ A _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) }$ while generating the public keys for non-corrupt authorities. The indistinguishably between Hyb9 and $\mathsf { H y b } _ { 1 0 }$ follows from the well-sampledness of matrix property of the enhanced trapdoor lattice sampler EnLT = (EnTrapGen, EnSamplePre). 


Generating ????:


1. $y \leftarrow Z_{q}^{n}.$ 2. $B_{1} = \left[ \overbrace{\boldsymbol{y}^{\top} | \boldsymbol{0}^{\top} | \cdots | \boldsymbol{0}^{\top}}^{m-1} \right].$ 3. $(B' = [B_{2}^{\top} | \cdots | B_{s_{\max}}^{\top}]^{\top}, T_{B'}) \leftarrow$ 4. EnTrapGen( $1^{n(s_{\max}-1)}, 1^{m-1}, q): \{B_j'\}_{j \in \{2, \ldots, s_{\max}\}} \in -$ else:

5. $\{b_j'\}_{j \in \{2, \ldots, s_{\max}\}} \leftarrow Z_{q}^{n}.$ 6. $\mathbf{G P} = (n, m, q, s_{\max}, \chi_{\mathrm{lwe}}, \chi_{1}, \chi_{2}, \chi_{\mathrm{big}}, B_{1}).$ 7. EnSamplePre( $B', T_{B'}, \sigma, (d_{2}y + f_{2}, \ldots, d_{\hat{s}_{\max}}y + f_{\hat{s}_{\max}}, y_{\hat{s}_{\max}+1}, \ldots, y_{s_{\max}}) - (1, \hat{t}_{\mathrm{GID}})[B_{2}^{\top} | \cdots | B_{s_{\max}}^{\top}])$ . 


Generating {?????? }??∈?? :


1. $\left\{\boldsymbol{A}_{u}\right\}_{u\in\mathcal{N}\cap\rho([\ell])}\leftarrow\mathbb{Z}_{q}^{n\times m}.$ 2. $\left\{\left(\boldsymbol{A}_{u},T_{\boldsymbol{A}_{u}}\right)\right\}_{u\in\mathcal{N}\setminus\rho([\ell])}\leftarrow\text{EnTrapGen}(1^{n},1^{m},q).$ 3. $\left\{\boldsymbol{R}_{u}\right\}_{u\in\mathcal{N}\cap\rho([\ell])}\leftarrow\left\{-1,1\right\}^{m\times m}.$ 4. $\forall u\in\mathcal{N}\cap\rho([\ell]):\boldsymbol{H}_{u}^{\prime}=\boldsymbol{A}_{u}\boldsymbol{R}_{u}.$ 5. $\forall u\in\mathcal{N}\cap\rho([\ell]):\boldsymbol{H}_{u}=\sum_{j\in[\hat{s}_{\max}]}\boldsymbol{M}_{\rho^{-1}(u),j}^{\prime}\boldsymbol{B}_{j}+\boldsymbol{H}_{u}^{\prime}.$ 6. $\left\{\boldsymbol{H}_{u}\right\}_{u\in\mathcal{N}\setminus\rho([\ell])}\leftarrow\mathbb{Z}_{q}^{n\times m}.$ 7. $\left\{\mathrm{PK}_{u}=\left(\boldsymbol{A}_{u},\boldsymbol{H}_{u}\right)\right\}_{u\in\mathcal{N}}.$ 


Generating ??(??????) for ?????? ∈ ℋ, (??????, ??) ∈ ??:


- If $(\mathsf{GID}, U) \in \mathcal{Q}$ and $U \cap \rho([\ell]) \neq \emptyset$ :
1. $\hat{\boldsymbol{t}}_{\mathsf{GID}} \leftarrow \chi_{\mathsf{big}}^{m-1}$ .
2. $\left\{\hat{\boldsymbol{k}}_{\mathsf{GID}, u}\right\}_{u \in U \cap \rho([\ell])} \leftarrow \chi_{\mathsf{big}}^m$ .
3. $\left\{\tilde{\boldsymbol{k}}_{\mathsf{GID}, u}\right\}_{u \in U \cap \rho([\ell])} \leftarrow \chi_2$ .
4. $\{\boldsymbol{f}_j\}_{j \in \{2, \dots, \hat{s}_{\max}\}} \leftarrow \mathbb{Z}_q^n$ s.t. $\forall u \in U \cap \rho([\ell])$ : $\sum_{j \in \{2, \dots, \hat{s}_{\max}\}} M_{\rho^{-1}(u), j}' \boldsymbol{f}_j = \tilde{\boldsymbol{k}}_{\mathsf{GID}, u} \boldsymbol{A}_u^\top - (1, \hat{\boldsymbol{t}}_{\mathsf{GID}}) \boldsymbol{R}_u^\top \boldsymbol{A}_u^\top + \hat{\boldsymbol{k}}_{\mathsf{GID}, u} \boldsymbol{A}_u^\top$ . 


Generating {????GID,?? }??∈?? for (??????, ??) ∈ ??:


1. $\left\{\hat{k}_{GID,u}\right\}_{u\in U\setminus\rho([\ell])}\leftarrow\chi_{big}^{m}.$ 2. $t_{GID} = (1, H(GID)).$ 3. $\forall u \in U \cap \rho([\ell]) : SK_{GID,u} = \hat{k}_{GID,u} + \tilde{k}_{GID,u} + (0, \tilde{t}_{GID}) R_{u}^{\top}.$ 4. $\forall u \in U \setminus \rho([\ell]) : \tilde{k}_{GID,u} \leftarrow EnSamplePre(A_u, T_A_u, \sigma, t_{GID}H_u^\top - \hat{k}_{GID,u}A_u^\top).$ 5. $\forall u \in U \setminus \rho([\ell]) : SK_{GID,u} = \hat{k}_{GID,u} + \tilde{k}_{GID,u}.$ 


Generating ????:


1. $s \leftarrow Z_{q}^{n}.$ 2. $\{\hat{v}_{j}\}_{j\in\{2,\ldots,s_{\max}\}} \leftarrow Z_{q}^{n}.$ 3. $\{x_{i}\}_{i\in[\ell]} \leftarrow Z_{q}^{n}.$ 4. $\{e_{i}\}_{i\in[\ell]} \leftarrow \chi_{lwe}^{m}.$ 5. $\{\hat{e}_{i}\}_{i\in[\ell]} \leftarrow \chi_{big}^{m}.$ 6. $\forall i \in [\ell]: c_{i} = x_{i} A_{\rho(i)} + e_{i}.$ 7. $\forall i \in [\ell]: \hat{c}_{i} = M_{i,1}' s B_{1} + \left[ \sum_{j \in \{2,\ldots,s_{\max}\}} M_{i,j}' \hat{v}_{j} B_{j} \right] - x_{i} H_{\rho(i)} + \hat{e}_{i}.$ 8. $CT = \left( \{c_i\}_{i \in [\ell]}, \{ \hat{c}_i\}_{i \in [\ell]}, MSB(sy^\top) \oplus b \right).$ 


Fig. 6.11. Hyb10.


$\bf { H y b } _ { 1 1 }$ : This hybrid is the same as $\mathsf { H y b } _ { 1 0 }$ except the generation of the vectors $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] }$ while preparing the challenge ciphertext. The indistinguishably between $\mathsf { H y b } _ { 1 0 }$ and $\mathsf { H y b } _ { 1 1 }$ follows from the smudging lemma (Lemma 3.1). 

# Generating ????:

1. $\begin{array} { r } { \boldsymbol { y }  \mathbb { Z } _ { \boldsymbol { q } } ^ { n } . } \end{array}$ 

$\pmb { B } _ { 1 } = \left[ \pmb { y } ^ { \top } | \overset { m - 1 } { \pmb { 0 } ^ { \top } | \cdots | \pmb { 0 } ^ { \top } } \right] .$ 

3. $\begin{array} { r l r } { ( B ^ { \prime } } & { { } \quad } & { = \quad } & { { } \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) } \end{array}$ $\begin{array} { r } { { \mathsf { E n T r a p G e n } } ( \mathbb { 1 } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , \mathbb { 1 } ^ { m - 1 } , q ) : \left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in \mathsf { E } _ { n } ^ { } \times \mathsf { E } _ { n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḋ } n _ { Ḍ } } }   ^ { \prime }  )  \end{array}$ ℤ??×(??−1)?? . $\mathbb { Z } _ { q } ^ { n \times ( m - 1 ) }$ 

$\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

5. $\forall j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} : B _ { j } = \left[ \pmb { b } _ { j } ^ { \prime \top } | \pmb { B } _ { j } ^ { \prime } \right]$ . 

6. $\mathsf { G P } = ( n , m , q , s _ { \mathrm { m a x } } , \chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } } , B _ { 1 } ) .$ . 

# Generating {?????? }??∈?? :

1. $\{ A _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

2. $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q ) .$ 

3. $\{ \pmb { R _ { u } } \} _ { u \in \mathcal { N } \cap \mathcal { \varrho } ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ . 

4. $\forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } ^ { \prime } = A _ { u } R _ { u } .$ 

5. $\begin{array} { r } { \forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } = \sum _ { j \in [ \hat { s } _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + H _ { u } ^ { \prime } . } \end{array}$ . 

$\{ H _ { u } \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } .$ 

7. $\left\{ \mathsf { P K } _ { u } = \left( A _ { u } , H _ { u } \right) \right\} _ { u \in \mathcal { N } } .$ 

# Generating ??(??????) for ?????? ∈ ℋ, (??????, ??) ∈ ??:

– If $( \mathsf { G I D } , U ) \in \mathcal { Q } \mathrm { ~ a n d ~ } U \cap \rho ( [ \ell ] ) \neq \emptyset \colon$ 

1. ??̂GID ← ????−big $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \dot { \chi } _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. {︁??̂GID,?? }︁??∈??∩??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big . 

3. {︁??̃GID,?? }︁??∈??∩??([ℓ]) $\left\{ \tilde { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) } \gets \chi _ { 2 } .$ 

4. $\{ f _ { j } \} _ { j \in \{ 2 , \dots , { \hat { s } } _ { \operatorname* { m a x } } \} } \quad  \quad \mathbb { Z } _ { q } ^ { n } \quad \mathrm { s . t . } \quad \forall u \quad \in \quad U \ \cap $ $\begin{array} { r } { \rho ( [ \ell ] ) \colon \sum _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } \pmb { f } _ { j } = \tilde { k } _ { \sf G I D , u } \pmb { A } _ { u } ^ { \top } - } \end{array}$ $( 1 , \hat { t } ) _ { \mathsf { G I D } } { \cal R } _ { u } ^ { \top } A _ { u } ^ { \top } + \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } .$ . 

$\{ \pmb { y } _ { j } \} _ { j \in \{ \hat { s } _ { \operatorname* { m a x } } + 1 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

6. $\begin{array} { r l r } { \tilde { t } _ { \mathtt { G I D } } } & { { } \quad  } & { \mathsf { E n S a m p l e P r e } \Big ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } y } & { { } + } \end{array}$ 

$$
\begin{array}{l} \boldsymbol {f} _ {2}, \ldots , d _ {\hat {s} _ {\max}} \boldsymbol {y} + \left. \boldsymbol {f} _ {\hat {s} _ {\max}}, \boldsymbol {y} _ {\hat {s} _ {\max} + 1}, \ldots , \boldsymbol {y} _ {s _ {\max}}\right) - \\ (1, \hat {\boldsymbol {t}} _ {\mathrm{GID}}) \left[ \boldsymbol {B} _ {2} ^ {\top} | \dots | \boldsymbol {B} _ {s _ {\max}} ^ {\top} \right] \Big). \end{array}
$$

7. $\mathsf { H } ( \mathsf { G } \mathsf { I } \mathsf { D } ) = \hat { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } + \tilde { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } }$ 

– else: 

1. ??̂GID ← ??big $\hat { t } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ ??−1 

2. $\mathsf { H } ( \mathsf { G } \mathsf { I } \mathsf { D } ) = \hat { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } .$ 

# Generating $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for $( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$

1. {︁??̂GID,?? }︁??∈??∖??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \setminus \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big . 

2. $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( { \mathsf { G I D } } ) )$ . 

3. $\forall u _ { \mathrm { ~ \scriptsize ~ \in ~ } } \ U \ \cap \ \rho ( [ \ell ] ) : \ \mathsf { S K } _ { \mathsf { G I D } , u } \ = \ \hat { k } _ { \mathsf { G I D } , u } \ + \ \tilde { k } _ { \mathsf { G I D } , u } \ +$ $( 0 , \tilde { t } _ { \mathtt { G I D } } ) R _ { u } ^ { \top }$ . 

4. $\forall u \in U \setminus \rho ( [ \ell ] ) : \tilde { k } _ { \scriptscriptstyle { \Theta , u } , u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma ,$ $t _ { \mathsf { G I D } } H _ { u } ^ { \top } - \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ . 

5. $\forall u \in U \setminus \rho ( [ \ell ] ) : \mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u }$ 

# Generating ????:

1. $\begin{array} { r } { s  \mathbb Z _ { q } ^ { n } . } \end{array}$ 

$\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

3. $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n } .$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m } .$ 

5. $\boxed { \{ \pmb { e } _ { i } ^ { \prime } \} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) }  \chi _ { \mathsf { b i g } } ^ { m } . }$ 

6. $\forall i \in \rho ^ { - 1 } ( \mathcal { N } ) \colon \Big | \hat { e } _ { i } = - e _ { i } R _ { \rho ( i ) } + e _ { i } ^ { \prime } .$ 

7. $\{ \hat { e } _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathcal { C } ) }  \chi _ { 2 } ^ { m } .$ 

8. $\forall i \in [ \ell ] \colon \pmb { c } _ { i } = \pmb { x } _ { i } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

$\begin{array} { r } { \forall i \in [ \ell ] \colon \hat { \pmb { c } } _ { i } = M _ { i , 1 } ^ { \prime } s { \pmb { B } } _ { 1 } + \biggl [ \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } ^ { \prime } \hat { \pmb { v } } _ { j } { \pmb { B } } _ { j } \biggr ] . } \end{array}$ $\pmb { x } _ { i } \pmb { H } _ { \rho ( i ) } + \hat { e } _ { i } .$ 

10. $\mathsf { C T } = \left( \left\{ \pmb { c } _ { i } \right\} _ { i \in [ \ell ] } , \left\{ \hat { \pmb { c } } _ { i } \right\} _ { i \in [ \ell ] } , \mathsf { M S B } ( \pmb { s } \pmb { y } ^ { \top } ) \oplus b \right)$ 

Fig. 6.12. Hyb11. 

$\mathsf { \mathbf { H y b } _ { 1 2 } } \mathrm { : }$ This hybrid is the same as $\mathsf { H y b } _ { 1 1 }$ except the generation of the components of the challenge ciphertext. In the figure, let ?? be the dimension of the subspace spanned by the rows of ?? (and hence the rows of the ?? ′ by Lemma 4.2) having indices in $\rho ^ { - 1 } ( \mathcal { C } )$ . The indistinguishably between $\mathsf { H y b } _ { 1 1 }$ and $\mathsf { H y b } _ { 1 2 }$ follows from the LWE assumption. 

# Generating ????:

1. $y  \mathbb { Z } _ { q } ^ { n } .$ 

$\pmb { B } _ { 1 } = \left[ \underset { \pmb { y } ^ { \top } | \textbf { 0 } ^ { \top } | \cdots | \textbf { 0 } ^ { \top } } { \overbrace { \mathbf { 0 } ^ { \top } | \mathbf { \Omega } \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } } \right]$ 

3. $\begin{array} { r l r } { ( B ^ { \prime } } & { { } \quad } & { = \quad } & { { } \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) } \end{array}$ ← $\mathsf { E n T r a p G e n ( 1 } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , 1 ^ { m - 1 } , q ) :$ a {︀??′?? }︀??∈{2,...,??max $\left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in \mathbb { Z } _ { q } ^ { n \times ( m - 1 ) } .$ } ∈ ℤ??×(??−1)?? . 

$\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

5. $\forall j \in \{ 2 , \ldots , s _ { \operatorname* { m a x } } \} : B _ { j } = \left[ \pmb { b } _ { j } ^ { \prime \top } | \pmb { B } _ { j } ^ { \prime } \right]$ . 

6. $\mathsf { G P } = ( n , m , q , s _ { \mathrm { m a x } } , \chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } } , B _ { 1 } ) .$ 

# Generating {?????? }??∈?? :

1. $\{ A _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

2. $\begin{array} { r } { \big \{ \big ( \boldsymbol A _ { \boldsymbol u } , T \boldsymbol A _ { \boldsymbol u } \big ) \big \} _ { \boldsymbol u \in \mathcal { N } \setminus \rho ( [ \ell ] ) } \gets \mathsf { E n T r a p G e n } \big ( \boldsymbol 1 ^ { n } , \boldsymbol 1 ^ { m } , \boldsymbol q \big ) . } \end{array}$ 

3. $\{ R _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) }  \{ - 1 , 1 \} ^ { m \times m }$ . 

4. $\forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } ^ { \prime } = A _ { u } R _ { u } .$ 

5. $\begin{array} { r } { \forall u \in \mathcal { N } \cap \rho ( [ \ell ] ) \colon H _ { u } = \sum _ { j \in [ \hat { s } _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + H _ { u } ^ { \prime } . } \end{array}$ 

6. $\{ H _ { u } \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } .$ 

7. $\left\{ \mathsf { P K } _ { u } = \left( A _ { u } , H _ { u } \right) \right\} _ { u \in \mathcal { N } } .$ 

# Generating ??(??????) for ?????? ∈ ℋ, (??????, ??) ∈ ??:

– If $( \mathsf { G I D } , U ) \in \mathcal { Q } \mathrm { ~ a n d ~ } U \cap \rho ( [ \ell ] ) \neq \emptyset :$ 

$\hat { t } _ { \mathsf { G I D } } \gets \dot { \chi } _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. {︁??̂GID,?? }︁??∈??∩??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big . 

3. {︁??̃GID,?? }︁??∈??∩??([ℓ]) $\left\{ \tilde { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) } \gets \chi _ { 2 } .$ 

4. $\{ f _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } \quad  \quad \mathbb { Z } _ { q } ^ { n } \mathrm { s . t . } \forall u \in U \cap \Omega$ $\begin{array} { r } { \rho ( [ \ell ] ) \colon \sum _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } \pmb { f } _ { j } = \tilde { k } _ { \mathsf { G I D } , u } \pmb { A } _ { u } ^ { \top } - } \end{array}$ $( 1 , \hat { t } _ { \mathsf { G I D } } ) \pmb { R } _ { u } ^ { \top } \pmb { A } _ { u } ^ { \top } + \hat { k } _ { \mathsf { G I D } , u } \pmb { A } _ { u } ^ { \top } .$ . 

$\{ \pmb { y } _ { j } \} _ { j \in \{ \hat { s } _ { \operatorname* { m a x } } + 1 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

6. $\begin{array} { r l r } { \tilde { t } _ { \mathrm { G I D } } } & { { } \quad  } & { \mathsf { E n S a m p l e P r e } \Big ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } y } & { { } + } \end{array}$ $\begin{array} { r c l } { { { f } _ { 2 , \mathrm { ~ , ~ . ~ . ~ , ~ } } { { d } } _ { \hat { s } _ { \operatorname* { m a x } } } { y } } } & { { + } } & { { { f } _ { \hat { s } _ { \operatorname* { m a x } } } , { y } _ { \hat { s } _ { \operatorname* { m a x } } + 1 , \mathrm { ~ , ~ . ~ . ~ , ~ } { y } _ { { s } _ { \operatorname* { m a x } } } } \mathrm { ~ , ~ - ~ } } } \end{array}$ $( 1 , \hat { t } _ { \mathsf { G I D } } ) \left[ B _ { 2 } ^ { \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \top } \right] \Bigg )$ . 

7. $\mathsf { H } ( \mathsf { G } \mathsf { I } \mathsf { D } ) = \hat { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } + \tilde { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } .$ 

– else: 

$\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 } .$ 

2. $\mathsf { H } ( \mathsf { G } \mathsf { I } \mathsf { D } ) = \hat { t } _ { \mathsf { G } \mathsf { I } \mathsf { D } } .$ 

# Generating $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ for $( \mathsf { G I D } , U ) \in \mathcal { Q } \colon$

1. {︁??̂GID,?? }︁??∈??∖??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \setminus \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. $\begin{array} { r } { \pmb { t } _ { \mathtt { G I D } } = ( 1 , \mathsf { H } ( \mathsf { G I D } ) ) . } \end{array}$ 

3. $\begin{array} { r c l } { \overline { { \forall u } } } & { \in } & { \dot { U } \cap \rho ( [ \vec { \ell } ] ) : \mathsf { S K } _ { \mathsf { G I D } , u } } & { = } & { \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u } + } \end{array}$ $( 0 , \tilde { t } _ { \mathtt { G I D } } ) R _ { u } ^ { \top }$ . 

4. $\begin{array} { r } { \forall u \in \dot { U } \setminus \rho ( [ \ell ] ) : \tilde { k } _ { \scriptscriptstyle { \mathbb { G P } , u } } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , } \end{array}$ $t _ { \mathsf { G I D } } H _ { u } ^ { \top } - \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } \big ) .$ . 

5. $\forall u \in \boldsymbol { U } \setminus \rho ( [ \ell ] ) : \mathsf { S K } _ { \mathtt { G I D } , u } = \hat { k } _ { \mathtt { G I D } , u } + \tilde { k } _ { \mathtt { G I D } , u } .$ 

# Generating ????:

1. $\begin{array} { r } { \boxed { \tau  \mathbb { Z } _ { q } } . } \end{array}$ 

2. $\begin{array} { r } { | \{ \hat { v } _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } . | } \end{array}$ 

$\overline { { \{ \hat { v } _ { j } \} _ { j \in \{ \hat { s } _ { \operatorname* { m a x } } + 1 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } } } .$ 

4. $\begin{array} { r } { \boxed { \{ \pmb { x } _ { i } ^ { \prime } \} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) }  \mathbb { Z } _ { q } ^ { n } . } } \end{array}$ 

5. $\overline { { \{ x _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathscr C ) }  \mathbb Z _ { q } ^ { n } } } .$ 

6. $\{ e _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathcal { C } ) }  \chi _ { \mathsf { I w e } } ^ { m } .$ 

$\{ e _ { i } ^ { \prime } \} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) }  \chi _ { \mathsf { b i g } } ^ { m } .$ 

8. $\{ \hat { e } _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathcal { C } ) }  \chi _ { \mathsf { b i g } } ^ { m } .$ 

9. $\begin{array} { r } { \boxed { \{ c _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) }  \mathbb { Z } _ { q } ^ { m } . } } \end{array}$ 

10. $\forall i \in \rho ^ { - 1 } ( \mathcal { C } ) \colon \pmb { c } _ { i } = \pmb { x } _ { i } \pmb { A } _ { \rho ( i ) } + \pmb { e } _ { i } .$ 

11. $\forall i \in \rho ^ { - 1 } ( \mathcal { N } ) \colon$ 

$$
\boxed { \begin{array}{l} \hat {\boldsymbol {c}} _ {i} = \left[ \sum_ {j \in \{2, \ldots , \hat {s} _ {\max} \}} M _ {i, j} ^ {\prime} (\hat {\boldsymbol {v}} _ {j} ^ {\prime} - \boldsymbol {x} _ {i} ^ {\prime}) \boldsymbol {B} _ {j} \right] + \\ \left[ \sum_ {j \in \{\hat {s} _ {\max} + 1, \ldots , s _ {\max} \}} M _ {i, j} ^ {\prime} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} \right] - \boldsymbol {c} _ {i} \boldsymbol {R} _ {\rho (i)} + \boldsymbol {e} _ {i} ^ {\prime}. \end{array} }
$$

12. $\forall i \in \rho ^ { - 1 } ( \mathcal { C } )$ : 

$$
\boxed { \begin{array}{l} \hat {\boldsymbol {c}} _ {i} = \left[ \sum_ {j \in \{\hat {s} _ {\max} + 1, \ldots , s _ {\max} \}} M _ {i, j} ^ {\prime} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} \right] - \boldsymbol {x} _ {i} \boldsymbol {H} _ {\rho (i)} + \\ \hat {\boldsymbol {e}} _ {i}. \end{array} }
$$

13. $\mathsf { C T } = \left( \{ \pmb { c } _ { i } \} _ { i \in [ \ell ] } , \{ \hat { \pmb { c } } _ { i } \} _ { i \in [ \ell ] } , \boxed { \mathsf { M S B } ( \tau ) } \right) .$ 

Fig. 6.13. Hyb12. 

# Analysis

For any adversary ?? and any $x \in \{ 0 , \ldots , 1 2 \}$ , let $p _ { \mathcal { A } , x } : \mathbb { N }  [ 0 , 1 ]$ denote the function such that for all $\lambda \in \mathbb { N } , p _ { \mathcal { A } , x } ( \lambda )$ is the probability that ??, on input 1??, guesses the challenge bit the definition. Also, for all $\mathsf { H y b } _ { 0 }$ hat for all  since the $\lambda \in \mathbb { N } ,$ $| p _ { A , 0 } ( \lambda ) ^ { \smile } - 1 / 2 | = \mathsf { A d v } _ { \mathcal { A } } ^ { \mathsf { M A } - \mathsf { A B E } , \mathsf { S T } - \lfloor \ P - \mathsf { C P A } } ( \lambda )$ $\lambda \in \mathbb { N } , p _ { A , 1 2 } = 1 / 2$ 

information of the challenge bit $b ~ \gets ~ \{ 0 , 1 \}$ selected by the challenger within the challenge ciphertext in $\mathsf { H y b } _ { 1 2 }$ . Hence, for all $\lambda \in \mathbb { N }$ , we clearly have 

$$
\operatorname{Adv} _ {\mathcal {A}} ^ {\mathrm{MA-ABE}, \mathrm{ST} - \mathrm{LI} - \mathrm{CPA}} (\lambda) \leq \sum_ {x \in [ 1 2 ]} | p _ {\mathcal {A}, x - 1} (\lambda) - p _ {\mathcal {A}, x} (\lambda) | \tag {6.1}
$$

Lemmas 6.1–6.12 will show that each term on the RHS of $\mathrm { E q . ~ } \left( 6 . 1 \right)$ is nothing but negligible. Hence, Theorem 6.2 follows. ⊓⊔ 

Lemma 6.1: For any adversary ??, $p _ { \mathcal { A } , 0 } ( \lambda ) = p _ { \mathcal { A } , 1 } ( \lambda )$ . 

Proof: Observe that the only difference between $\mathsf { H y b } _ { 0 }$ and ${ \mathsf { H y b } } _ { 1 }$ is with respect to the generation of the challenge ciphertext. More precisely, in the former hybrid the challenger generates the vectors $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] }$ as $\begin{array} { r } { \hat { c } _ { i } = M _ { i , 1 } s \left[ \pmb { y } ^ { \top } | \overset { m - 1 } { \overbrace { \mathbf { 0 ^ { \top } } | \cdot \cdot \cdot | \mathbf { 0 ^ { \top } } } } \right] + \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } { v } _ { j } - { x } _ { i } { H } _ { \rho ( i ) } + \hat { e } _ { i } } \end{array}$ for all $i \in [ \ell ]$ where to by $M = ( M _ { i , j } ) _ { \ell \times s _ { \mathrm { m a x } } } \in \{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \mathrm { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ is the challenge access matrix committedontrast, in the latter hybrid the challenger $\{ v _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { \bar { m } }$ generates those vectors as $\begin{array} { r } { \hat { c } _ { i } = M _ { i , 1 } ^ { \prime } s \left[ y ^ { \top } | \overset { \underset { \mathrm { \tiny ~ m \ " ~ 1 } } { \overbrace { \mathbf { 0 } ^ { \top } | \overset { m - 1 } { \cdot } \cdot \cdot | \mathbf { 0 } ^ { \top } } } } { \overbrace { \mathbf { 0 } ^ { \top } | \overset { \cdot } { \cdot } \cdot \cdot | \mathbf { 0 } ^ { \top } } } \right] + \sum _ { j \in \{ 2 , \dots , s _ { \mathrm { m a x } } \} } M _ { i , j } ^ { \prime } \hat { v } _ { j } B _ { j } - x _ { i } H _ { \rho ( i ) } + \hat { e } _ { i } } \end{array}$ for all $i \in [ \ell ]$ , where $M ^ { \prime } = ( M _ { i , j } ^ { \prime } ) _ { \ell \times s _ { \mathrm { m a x } } } \in \mathbb { Z } _ { q } ^ { \ell \times }$ ??max is the access matrix obtained by applying Lemma 4.2 on the challenge access matrix ?? committed to by $\mathcal { A } , \{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ , and $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n \times m }$ . 

max  However, observe that since $\begin{array} { r l r } { \{ \hat { \pmb { v } } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } } & { { }  } & { \mathbb { Z } _ { q } ^ { n } } \end{array}$ and $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \quad $ $\mathbb { Z } _ { q } ^ { n \times m }$ , the vectors {??^?????? }??∈{2,...,??max } $\{ \hat { v } _ { j } B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }$ are distributed uniformly and independently over $\mathbb { Z } _ { q } ^ { m } .$ . Therefore, by Lemma 4.2, we can conclude that the distributions $\left\{ M _ { i , 1 } s \left[ \underset { \pmb { y } ^ { \top } | \pmb { 0 } ^ { \top } | \cdots | \pmb { 0 } ^ { \top } } { \overbrace { \mathbf { 0 } ^ { \top } | \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } ^ { m - 1 } } \right] + \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } \pmb { v } _ { j } \right\} _ { i \in [ \ell ] }$ and ??∈[ℓ] 

$\begin{array} { r } { \left\{ M _ { i , 1 } ^ { \prime } s \left[ y ^ { \top } | \widehat { \mathbf { 0 } ^ { \top } | \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } \right] + \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } ^ { \prime } \widehat { v } _ { j } B _ { j } \right\} _ { i \in [ \ell ] } } \end{array}$ of LSSS shares of the vector $\pmb { s } \left[ \pmb { \zeta } ^ { \top } | \overbrace { \pmb { 0 } ^ { \top } | \cdot \cdot \cdot | \pmb { 0 } ^ { \top } } ^ { m - 1 } \right] \ \in \ \mathbb { Z } _ { q } ^ { m }$ in $\mathsf { H y b } _ { 0 }$ and ${ \mathsf { H y b } } _ { 1 }$ respectively are identical. This in turn implies that the distribution of $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] }$ in the two hybrids are identical. Hence, it follows that the views of the adversary $\mathcal { A }$ in the two hybrids are identical. This completes the proof of Lemma 6.1. ⊓⊔ 

Lemma 6.2: For any adversary ??, $p _ { \mathcal { A } , 1 } ( \lambda ) = p _ { \mathcal { A } , 2 } ( \lambda )$ . 

Proof: Observe that the only difference between ${ \mathsf { H y b } } _ { 1 }$ and ${ \mathsf { H y b } } _ { 2 }$ is with respect to the generation of the public keys for non-corrupt authorities. More precisely, the only difference between ${ \mathsf { H y b } } _ { 1 }$ and ${ \mathsf { H y b } } _ { 2 }$ is that while generating the public keys for the non-corrupt authorities the challenger samples the matrices $\{ H _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) } \  \ \mathbb { Z } _ { q } ^ { n \times }$ ×?? in the former, while in the latter hybrid, the challenger sets the matrices $\{ H _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) }$ as $\begin{array} { r } { \pmb { H _ { u } } = \sum _ { j \in [ \hat { s } _ { \mathrm { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } \pmb { B } _ { j } + \pmb { H } _ { u } ^ { \prime } } \end{array}$ for all $u \in$ $\mathcal { N } \cap \rho ( [ \ell ] )$ , where $\{ \pmb { H } _ { u } ^ { \prime } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } .$ . 

However, as the matrices $\begin{array} { r } { \big \{ \sum _ { j \in [ \hat { s } _ { \mathrm { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + H _ { u } ^ { \prime } \big \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) } } \end{array}$ with $\{ H _ { u } ^ { \prime } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) } $ $\mathbb { Z } _ { q } ^ { n \times m }$ are clearly uniformly distributed over $\mathbb { Z } _ { q } ^ { n \times m }$ , it follows that the views of the adversary ?? in the two hybrids are identical. Hence, Lemma 6.2 follows. ⊓⊔ 

Lemma 6.3: Assuming EnLT = (EnTrapGen, EnSamplePre) satisfies the leftover hash lemma with trapdoor (Lemma 3.4), for any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 3 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 2 } ( \lambda ) - p _ { A , 3 } ( \lambda ) | \leq \mathsf { n e g l } _ { 3 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 2 } ( \lambda ) - p _ { A , 3 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb { N }$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { \mathcal B } ^ { \mathsf { E n L T \_ H L - T r a p } , q , \sigma } ( \lambda ) \geq \eta ( \lambda )$ vEnLTLHL−Trap,??,??ℬ (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb { N }$ 

Generating the Global Public Parameters: The reduction algorithm ℬ receives $1 ^ { \lambda } , q , \sigma$ from its $\mathsf { E n L T \mathsf { \Pi } } _ { \mathsf { L H L - T r a p } , q , \sigma }$ challenger and proceeds as follows: 

1. It chooses dimensions ??, ??, and distributions ??lwe, $\chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathrm { b i g } }$ as described in Section 6. 

2. Next, it samples $\ b { y }  \mathbb { Z } _ { q } ^ { n }$ and sets $\pmb { B } _ { 1 } = \left\lceil \underset { \pmb { y } ^ { \top } | \widehat { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } } { \overset { m - 1 } { \left. \mathbf { 0 } ^ { \top } \right| } } \right\rceil$ . 

3. It also samples $\{ B _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n \times m }$ 

4. It invokes ?? on input $1 ^ { \lambda }$ and the global public parameters 

$$
\mathsf {G P} = \left(n, m, q, s _ {\max}, \chi_ {\text { lwe }}, \chi_ {1}, \chi_ {2}, \chi_ {\text { big }}, B _ {1}\right).
$$

Attacker’s Commitments and Queries: Upon receiving GP, ?? sends the following to ℬ: 

(a) A set $\mathcal { C } \subset A \mathcal { U }$ of corrupt authorities and their respective public keys 

$$
\left\{\mathrm{PK} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {C}},
$$

where $\pmb { A } _ { u } , \pmb { H } _ { u } \in \mathbb { Z } _ { q } ^ { n \times m }$ for all $u \in { \mathcal { C } }$ . 

(b) A set $\mathcal { N } \subset \mathcal { A } \mathcal { U }$ of non-corrupt authorities, ${ \mathrm { i . e . , } } { \mathcal { C } } \cap { \mathcal { N } } = \emptyset$ , for which ?? requests the public keys. 

(c) A set ${ \mathcal { H } } = \{ { \mathsf { G } } | { \mathsf { D } } \}$ of H oracle queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct. 

(d) A set ${ \mathcal { Q } } = \{ ( { \mathsf { G } } { \mathsf { I } } { \mathsf { D } } , U ) \}$ of secret key queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct and each $U \subset { \mathcal { N } }$ . 

(e) A challenge LSSS access policy $( M , \rho )$ with ${ \cal M } = ( M _ { i , j } ) _ { \ell \times s _ { \mathrm { m a x } } } = \left[ M _ { 1 } ^ { \top } \vert \cdot \cdot \cdot \vert M _ { \ell } ^ { \top } \right] ^ { \top } \in$ $\{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \mathrm { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ and ?? $\rho \colon [ \ell ]  \mathcal { C } \cup \mathcal { N }$ sn e restriction that for each pairmust be linearly independent $( \mathsf { G l D } , U ) \in \mathcal { Q } .$ $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ and unauthorized with respect to $( M , \rho )$ . 

Generating Public Keys for Non-corrupt Authorities: In order to generate the public keys for the authorities $u \in \mathcal N$ , ℬ proceeds as follows: 

1. It applies Lemma 4.2 on the matrix ?? to determine the matrix $M ^ { \prime } = ( M _ { i , j } ^ { \prime } ) _ { \ell \times s _ { \mathrm { m a x } } } \in$ $\mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ with the properties guaranteed by the lemma. 

2. Next, it sends $1 ^ { n } , 1 ^ { m } , 1 ^ { | \mathcal { N } \cap \rho ( [ \ell ] ) | }$ to its EnLTLHL−Trap,??,?? challenger and receives back matrices $\{ ( A _ { u } , S _ { u } ) \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) } \subset ( \mathbb { Z } _ { q } ^ { n \times m } ) ^ { 2 }$ . 

??∈?? ∩3. It also generates $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } \backslash \rho ( [ \ell ] ) }$ ← EnTrapGen $( 1 ^ { n } , 1 ^ { m } , q )$ such that $\{ A _ { u } \} _ { u \in \mathcal { N } \backslash \rho ( [ \ell ] ) } \in$ $\mathbb { Z } _ { q } ^ { n \times m }$ . 

4. Subsequently, it sets ???? = ?? ′??−1(??),1 $\begin{array} { r } { \pmb { H } _ { u } = M _ { \rho ^ { - 1 } ( u ) , 1 } ^ { \prime } \left[ \pmb { y } ^ { \top } | \widetilde { \pmb { 0 } ^ { \top } } | \cdots | \pmb { 0 } ^ { \top } \right] + \sum _ { j \in \{ 2 , \ldots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } \pmb { B } _ { j } + S _ { u } } \end{array}$ for all $u \in \mathcal { N } \cap \rho ( \left[ \ell \right] )$ , where $\hat { s } _ { \operatorname* { m a x } } = { s } _ { \operatorname* { m a x } } - \left. { \rho } ^ { - 1 } ( \mathcal { C } ) \right.$ . 

5. It also samples $\{ \pmb { H _ { u } } \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

6. It provides ?? with the authority public keys 

$$
\left\{\mathsf {P K} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {N}}.
$$

Generating the Outputs of the Oracle ??: For each $\mathsf { G l D } \in \mathcal { H }$ and each $( \mathsf { G l D } , U ) \in { \mathcal { Q } } .$ , ℬ generates H(GID) the same way as in $\mathsf { H y b } _ { 2 } \ ( \mathrm { o r \ } \mathsf { H y b } _ { 3 } )$ . More precisely, ℬ generates H(GID) as follows: 

1. It samples ??^GID ← ????−big $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. It sets $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } }$ . 

Generating Secret Keys: To answer a secret key query of ?? corresponding to a pair $( \mathsf { G I D } , U ) \in \mathcal { Q } , \mathcal { B }$ runs the following steps: 

1. It first samples {︁??^GID,?? }︁??∈?? $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in I J } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big. 

2. Next, it sets $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( \bar { \mathsf { G } } \mathsf { I D } ) )$ . 

3. Subsequently, for all $u \in U \cap \rho ( [ \ell ] )$ , it sends ?? and the vector $\begin{array} { r } { \pmb { w } _ { u } = \pmb { t } _ { \mathsf { G I D } } \pmb { H } _ { u } ^ { \top } - \hat { \pmb { k } } _ { \mathsf { G I D } , u } \pmb { A } _ { u } ^ { \top } } \end{array}$ to its $\mathsf { E n L T } _ { \mathsf { L H L } }$ −Trap,??,?? challenger, receives back $\pmb { r } _ { u } \in \mathbb { Z } ^ { m }$ , and sets $\boldsymbol { k } _ { \mathsf { G I D } , u } = \boldsymbol { r } _ { u }$ . 

4. Also, for all $u \in \ U \setminus \rho ( [ \ell ] )$ , it generates $\bar { k } _ { \mathsf { G I D } , u } \gets$ EnSamplePre $( A _ { u } , T _ { A _ { u } } , \sigma , t _ { \mathsf { G I D } } H _ { u } ^ { \top } \ -$ $\hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ itself. 

5. Next, for all $u \in U$ , it sets $\mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u } .$ 

6. It provides $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ to ??. 

Generating the Challenge Ciphertext: This challenge ciphertext is generated in an identical manner to that in ${ \mathsf { H y b } } _ { 2 }$ (or in $\mathsf { H y b } _ { 3 } )$ . More precisely, in order to generate the challenge ciphertext, ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $s \gets \mathbb { Z } _ { q } ^ { n } , \{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ , and $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n }$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { \bar { m } }$ $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

3. Next, for all ?? ∈ [ℓ], it sets 

$$
\boldsymbol {c} _ {i} = \boldsymbol {x} _ {i} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i}
$$

$$
\hat {\pmb {c}} _ {i} = M _ {i, 1} ^ {\prime} \pmb {s} \pmb {B} _ {1} + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} ^ {\prime} \hat {\pmb {v}} _ {j} \pmb {B} _ {j} - \pmb {x} _ {i} \pmb {H} _ {\rho (i)} + \hat {\pmb {e}} _ {i}
$$

4. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\{\boldsymbol {c} _ {i} \} _ {i \in [ \ell ]}, \{\hat {\boldsymbol {c}} _ {i} \} _ {i \in [ \ell ]}, \mathsf {M S B} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Guess: ?? finally outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $\boldsymbol { b } ^ { \prime } = \boldsymbol { b }$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with $\mathsf { H y b } _ { 2 } \ ( \mathrm { F i g } . \ 6 . 3 )$ or $\mathsf { H y b _ { 3 } } \ ( \mathrm { F i g . \ 6 . 4 } )$ according as the matrices $\{ S _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) }$ it receives from its EnL $. T _ { \mathsf { L H L } }$ −Trap,??,?? challenger while generating the public keys for non-corrupt authorities queried by ?? are generated as $\{ S _ { u } \} _ { u \in N \cap \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ or $\pmb { S } _ { u } = \pmb { A } _ { u } \pmb { R } _ { u }$ for all $u \in \mathcal { N } \cap \rho ( [ \ell ] )$ with $\{ R _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) } $ $\{ - 1 , 1 \} ^ { m \times m }$ . Hence, it follows that the advantage of ℬ in the EnLTLHL−Trap,??,?? game is at least $| p _ { A , 2 } ( \lambda ) - p _ { A , 3 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 6.3. ⊓⊔ 

Lemma 6.4: Assuming EnLT = (EnTrapGen, EnSamplePre) satisfies the ??-well sampledness of matrix property, for any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 4 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 3 } ( \lambda ) - p _ { A , 4 } ( \lambda ) | \leq \mathsf { n e g l } _ { 4 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 3 } ( \lambda ) - p _ { A , 4 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb { N }$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { \mathcal B } ^ { \mathsf { E n L T } _ { \mathsf { m a t r i x } , q , \sigma } } ( \lambda ) \geq \eta ( \lambda )$ vEnLTmatrix,??,??ℬ (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb { N }$ 

Generating the Global Public Parameters: The reduction algorithm ℬ receives $1 ^ { \lambda } , q , \sigma$ from its $\mathsf { E n L T } _ { \mathsf { m a t r i x } , q , \sigma }$ challenger and proceeds as follows: 

1. It chooses dimensions ??, ??, and distributions ??lwe, $\chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathrm { b i g } }$ as described in Section 6. 

2. Next, it samples $\ b { y }  \mathbb { Z } _ { q } ^ { n }$ and sets $\boldsymbol { B } _ { 1 } = \left[ \underset { \boldsymbol { y } ^ { \top } | \textbf { 0 } ^ { \top } | \cdot \cdot \cdot | \textbf { 0 } ^ { \top } } { \overbrace { \boldsymbol { \theta } ^ { \top } | \cdot \cdot \cdot | \textbf { 0 } ^ { \top } } } \right]$ 

3. Subsequently, it sends $1 ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , 1 ^ { m - 1 } , 1 ^ { \bar { 1 } }$ to its EnLTmatrix,??,?? challenger and receives back a matrix $\pmb { { B } } ^ { \prime } = \left[ \pmb { { B } } _ { 2 } ^ { \prime \top } | \cdots | \pmb { { B } } _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } \in \mathbb { Z } _ { q } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) \times ( m - 1 ) }$ T ⊤ ∈ ℤ??(??max−1)×(??−1)?? . 

24. It additionally samples $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ and sets $B _ { j } ~ = ~ \left[ b _ { j } ^ { \prime \top } | B _ { j } ^ { \prime } \right]$ for all $\forall j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ . 

5. It invokes ?? on input $1 ^ { \lambda }$ and the global public parameters 

$$
\mathsf {G P} = \left(n, m, q, s _ {\max}, \chi_ {\text { lwe }}, \chi_ {1}, \chi_ {2}, \chi_ {\text { big }}, \boldsymbol {B} _ {1}\right).
$$

Attacker’s Commitments and Queries: Upon receiving GP, ?? sends the following to ℬ: 

(a) A set $\mathcal { C } \subset A \mathcal { U }$ of corrupt authorities and their respective public keys 

$$
\left\{\mathsf {P K} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {C}},
$$

where $\pmb { A } _ { u } , \pmb { H } _ { u } \in \mathbb { Z } _ { q } ^ { n \times m }$ for all $u \in { \mathcal { C } }$ 

(b) A set $\mathcal { N } \subset \mathcal { A } \mathcal { U }$ of non-corrupt authorities, ${ \mathrm { i . e . , } } { \mathcal { C } } \cap { \mathcal { N } } = \emptyset$ , for which ?? requests the public keys. 

(c) A set ${ \mathcal { H } } = \{ { \mathsf { G } } | { \mathsf { D } } \}$ of H oracle queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct. 

(d) A set ${ \mathcal { Q } } = \{ ( { \mathsf { G } } { \mathsf { I } } { \mathsf { D } } , U ) \}$ of secret key queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct and each $U \subset { \mathcal { N } }$ . 

(e) A challenge LSSS access policy $( M , \rho )$ with ${ \cal M } = ( M _ { i , j } ) _ { \ell \times s _ { \mathrm { m a x } } } = \left[ { \cal M } _ { 1 } ^ { \top } \vert \cdot \cdot \cdot \vert { \cal M } _ { \ell } ^ { \top } \right] ^ { \top } \in$ $\{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \mathrm { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times }$ ??max and $\rho \colon [ \ell ]  \mathcal { C } \cup \mathcal { N }$ subject to the restriction that for each pair $( \mathsf { G l D } , U ) \in \mathcal { Q } .$ , the rows of ?? having indices in $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ must be linearly independent and unauthorized with respect to $( M , \rho )$ . 

Generating Public Keys for Non-corrupt Authorities: In order to generate the public keys for the authorities $u \in \mathcal N$ , ℬ proceeds as follows: 

1. It applies Lemma 4.2 on the matrix ?? to determine the matrix $M ^ { \prime } = ( M _ { i , j } ^ { \prime } ) _ { \ell \times s _ { \mathrm { m a x } } } \in$ $\mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ with the properties guaranteed by the lemma. 

2. Then, it generates $\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } } \gets \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q )$ such that $\left\{ A _ { u } \right\} _ { u \in \mathcal { N } } \in \mathbb { Z } _ { q } ^ { n \times m }$ 

3. Subsequently, it samples $\{ \pmb { R } _ { \pmb { u } } \} _ { \pmb { u } \in \mathcal { N } \cap \varrho ( [ \ell ] ) } \  \ \{ - 1 , 1 \} ^ { m \times m }$ and sets ${ \cal H } _ { u } = M _ { \rho ^ { - 1 } ( u ) , 1 } ^ { \prime } B _ { 1 } +$ $\textstyle \sum _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + A _ { u } R _ { u }$ for all $u \in \mathcal { N } \cap \rho ( \left[ \ell \right] )$ , where $\hat { s } _ { \operatorname* { m a x } } = s _ { \operatorname* { m a x } } - \left| \rho ^ { - 1 } ( \mathcal { C } ) \right|$ . 

4. It also samples $\{ \pmb { H _ { u } } \} _ { u \in \mathcal { N } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

5. It provides ?? with the authority public keys 

$$
\left\{\mathsf {P K} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {N}}.
$$

Generating the Outputs of the Oracle ??: For each $\mathsf { G l D } \in \mathcal { H }$ and each $( \mathsf { G I D } , U ) \in \mathcal { Q }$ , ℬ generates H(GID) the same way as in $\mathsf { H y b } _ { 2 } \ ( \mathrm { o r \ } \mathsf { H y b } _ { 3 } )$ . More precisely, ℬ generates H(GID) as follows: 

1. It samples ??^GID ← ????−1big $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. It sets $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } }$ 

Generating Secret Keys: To answer a secret key query of ?? corresponding to a pair $( \mathsf { G I D } , U ) \in \mathcal { Q }$ , ℬ runs the following steps: 

1. It first samples {︁??^GID,?? }︁??∈?? $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in I J } \gets \chi _ { \mathsf { b i g } } ^ { m }$ ← ????big. 

2. Next, it sets $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( \bar { \mathsf { G } } \mathsf { I D } ) )$ . 

3. Then, for all $u \in U$ , it generates $\tilde { k } _ { \mathrm { G I D } , u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , t _ { \mathrm { G I D } } H _ { u } ^ { \top } - \hat { k } _ { \mathrm { G I D } , u } A _ { u } ^ { \top } )$ 

4. Next, for all $u \in U$ , it sets $\mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u }$ 

5. It provides $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ to ??. 

Generating the Challenge Ciphertext: This challenge ciphertext is generated in an identical manner to that in ${ \mathsf { H y b } } _ { 2 }$ (or in $\mathsf { H y b } _ { 3 } )$ . More precisely, in order to generate the challenge ciphertext, ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $s \gets \mathbb { Z } _ { q } ^ { n } , \{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ , and $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n }$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m }$ $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

3. Next, for all $i \in [ \ell ]$ , it sets 

$$
\boldsymbol {c} _ {i} = \boldsymbol {x} _ {i} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i}
$$

$$
\hat {\boldsymbol {c}} _ {i} = M _ {i, 1} ^ {\prime} \boldsymbol {s} \boldsymbol {B} _ {1} + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} ^ {\prime} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {x} _ {i} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}
$$

4. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\left\{\boldsymbol {c} _ {i} \right\} _ {i \in [ \ell ]}, \left\{\hat {\boldsymbol {c}} _ {i} \right\} _ {i \in [ \ell ]}, \mathsf {M S B} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Guess: ?? finally outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $b ^ { \prime } = b .$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

$\mathsf { H y b } _ { 4 } \ ( \mathrm { F i g . ~ 6 . 5 } )$ he game simulated by th according as the matrix $\pmb { { B } } ^ { \prime } \in \mathbb { Z } _ { q } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) \times ( m - 1 ) }$ ℬ coincides with  it obtained fro $\mathsf { H y b } _ { 3 } \ ( \mathrm { F i g } . \ 6 . 4 )$ or,??,?? challenger while setting up the global public parameters is generated as $\pmb { { B } } ^ { \prime } \gets \mathbb { Z } _ { q } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) \times ( m - 1 ) }$ or $( B ^ { \prime } , T _ { B ^ { \prime } } ) \gets \mathsf { E n T r a p G e n } ( 1 ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , 1 ^ { m - 1 } , q )$ . Hence, it follows that the advantage of ℬ in the EnLTmatrix,??,?? game is at least $| p _ { A , 3 } ( \lambda ) - p _ { A , 4 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 6.4. ⊓⊔ 

Lemma 6.5: For any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 5 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 4 } ( \lambda ) - p _ { A , 5 } ( \lambda ) | \leq \mathsf { n e g l } _ { 5 } ( \lambda )$ . 

Proof: Let us consider the difference between $\mathsf { H y b } _ { 4 }$ and $\mathsf { H y b } _ { 5 }$ . The only difference between the two games is with respect to the outputs of the oracle H. In particular, in $\mathsf { H y b } _ { 4 } ,$ if $( \mathsf { G I D } , U ) \in \mathcal { Q }$ and $U \cap \rho ( [ \ell ] ) \neq \emptyset$ , then the challenger sets $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } }$ , where $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ . In contrast, in ${ \mathsf { H y b } } _ { 5 }$ , if $( \mathsf { G } | \mathsf { D } , U ) \in \mathcal { Q }$ and $U \cap \rho ( [ \ell ] ) \neq \emptyset$ , then the challenger sets $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } } + \tilde { t } _ { \mathsf { G } | \mathsf { D } }$ , where $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ and $\tilde { t } _ { \mathsf { G I D } } \gets \chi _ { 1 }$ . 

Using the smudging lemma, since $\hat { B } > m ^ { 3 / 2 } \sigma 2 ^ { \lambda }$ holds, we can argue that there exists a negligible function $\mathsf { n e g l _ { s m u d g e } ( \cdot ) }$ such that for all $\lambda \in \mathbb { N } , m \in \mathbb { N } , \mathsf { S D } ( \mathcal { D } _ { 1 } , \mathcal { D } _ { 2 } ) \leq ( m - 1 ) \cdot \mathsf { n e g l } _ { \mathsf { s m u d g e } } ( \lambda )$ , where 

$$
\begin{array}{l} \mathcal {D} _ {1} \equiv \left\{\hat {\boldsymbol {t}} _ {\mathrm{GID}} \mid \hat {\boldsymbol {t}} _ {\mathrm{GID}} \leftarrow \chi_ {\mathrm{big}} ^ {m - 1} \right\}, \\ \mathcal {D} _ {2} \equiv \left\{\hat {\boldsymbol {t}} _ {\mathrm{GID}} + \tilde {\boldsymbol {t}} _ {\mathrm{GID}} \mid \hat {\boldsymbol {t}} _ {\mathrm{GID}} \leftarrow \chi_ {\text {big}} ^ {m - 1}, \tilde {\boldsymbol {t}} _ {\mathrm{GID}} \leftarrow \chi_ {1} \right\}. \\ \end{array}
$$

As a result, if the total number of user IDs GID such that $( \mathsf { G I D } , U ) \in \mathcal { Q }$ and $U \cap \rho ( [ \ell ] ) \neq \emptyset$ be $\hat { q } _ { \mathsf { k e y } }$ , then it follows that for any $\lambda \in \mathbb { N }$ , 

$$
\left| p _ {\mathcal {A}, 4} (\lambda) - p _ {\mathcal {A}, 5} (\lambda) \right| \leq \hat {q} _ {\text { key }} \cdot (m - 1) \cdot \operatorname{negl} _ {\text { smudge }} (\lambda).
$$

This completes the proof of Lemma 6.5. 

Lemma 6.6: For any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 5 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 5 } ( \lambda ) - p _ { A , 6 } ( \lambda ) | \leq \mathsf { n e g l } _ { 6 } ( \lambda )$ . 

Proof: Let us consider the difference between $\mathsf { H y b } _ { 5 }$ and $\mathsf { H y b } _ { 6 }$ . The only difference in the two games is with respect to the secret key queries. In particular, for each secret key query of the adversary corresponding to some user ID-attribute set pair $( \mathsf { G I D } , U )$ , the key components $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U \cap \rho ( [ \ell ] ) }$ are computed differently in the two games. In ${ \mathsf { H y b } } _ { 5 }$ , for all $u \ \in \ U \ \cap \ \rho ( [ \ell ] )$ , the challenger sets $\mathsf { S K } _ { \mathsf { G I D } , u } ~ = ~ \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u }$ , where $\hat { k } _ { \mathsf { G I D } , u } \gets$ $\chi _ { \mathsf { b i g } } ^ { m }$ $\tilde { \pmb { t } } _ { \mathsf { G I D } } )$ and such that $\tilde { k } _ { \mathsf { G I D } , u } \gets$ $\hat { \pmb { t } } _ { \mathsf { G I D } } \ \gets \ \chi _ { \mathsf { b i g } } ^ { m - 1 }$ EnSamplePre and $( A _ { u } , T _ { A _ { u } } , \sigma , t _ { \mathsf { G I D } } H _ { u } ^ { \top } \ - \ \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ $\tilde { t } _ { \mathsf { G I D } } \gets \chi _ { 1 }$ . In contrast, in with $\mathsf { H y b } _ { 6 }$ , for all $t _ { \mathsf { G I D } } ~ = ~ ( 1 , \hat { t } _ { \mathsf { G I D } } ~ +$ $u ~ \in ~ U \cap$ $\rho ( [ \ell ] )$ , the challenger sets $\mathsf { S K } _ { \mathsf { G I D } , u } \ = \ \hat { k } _ { \mathsf { G I D } , u } \ + \ \tilde { k } _ { \mathsf { G I D } , u } \ + \ ( 0 , \tilde { t } _ { \mathsf { G I D } } ) \mathbf { R } _ { u } ^ { \top }$ where $\hat { k } _ { \mathsf { G I D } , u } ~ \gets ~ \chi _ { \mathsf { b i g } } ^ { m } .$ , $\tilde { k } _ { \mathrm { G I D } , u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , \sum _ { j \in [ \delta _ { \operatorname* { m a x } } ] } t _ { \mathrm { G I D } } ( M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } ) ^ { \top } + ( 1 , \hat { t } _ { \mathrm { G I D } } ) R _ { u } ^ { \top } A _ { u } ^ { \top } - \hat { k } _ { \mathrm { G I D } , u } A _ { u } ^ { \top } )$ , with $t _ { \mathsf { G I D } } = ( 1 , \hat { t } _ { \mathsf { G I D } } + \tilde { t } _ { \mathsf { G I D } } )$ such that $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ , $\tilde { t } _ { \mathsf { G I D } } \gets \chi _ { 1 }$ , and $\pmb { R _ { u } } \gets \{ - 1 , 1 \} ^ { m \times m }$ . 

First, note that in both the hybrid games, for each of the secret key queries of the adversary corresponding to some user ID-attribute set pair (GID, ?? ) such that $U \cap \rho ( [ \ell ] ) \neq \emptyset$ , we have $A _ { u } \mathsf { S K } _ { \mathsf { G I D } , u } ^ { \top } = H _ { u } t _ { \mathsf { G I D } } ^ { \top }$ for all $u \in U \cap \rho ( [ \ell ] )$ . 

This follows from the fact that $\begin{array} { r } { \pmb { H _ { u } } = \sum _ { j \in [ \hat { s } _ { \mathrm { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } \pmb { B } _ { j } + A _ { u } \pmb { R _ { u } } } \end{array}$ for all $u \in U \cap \rho ( [ \ell ] )$ and the setting of $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U \cap \rho ( [ \ell ] ) }$ in the two hybrids. Next, using the triangle inequality for statistical distance and the smudging lemma, since $\hat { B } > m ^ { 3 / 2 } \sigma 2 ^ { \lambda }$ holds, we can argue that there exists a negligible function $\mathsf { n e g l } _ { \mathsf { s m u d g e } } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , m \in \mathbb { N } , \mathsf { S D } ( \mathscr { D } _ { 1 } , \mathscr { D } _ { 3 } ) \leq$ $\mathsf { S D } ( \mathcal D _ { 1 } , \mathcal D _ { 2 } ) + \mathsf { S D } ( \mathcal D _ { 2 } , \mathcal D _ { 3 } ) \leq m \cdot \mathsf { n e g l } _ { \mathsf { s m u d g e } } \overline { { ( \lambda ) } } + m \cdot \mathsf { n e g l } _ { \mathsf { s m u d g e } } ( \lambda ) = 2 m \cdot \mathsf { n e g l } _ { \mathsf { s m u d g e } } ( \lambda )$ , where 

$$
\mathcal {D} _ {1} \equiv \left\{\hat {\boldsymbol {k}} _ {\mathrm{GID}, u} + \tilde {\boldsymbol {k}} _ {\mathrm{GID}, u} \mid \hat {\boldsymbol {k}} _ {\mathrm{GID}, u} \leftarrow \chi_ {\mathrm{big}} ^ {m}, \tilde {\boldsymbol {k}} _ {\mathrm{GID}, u} \in (\mathbb {Z} \cap [ - \sqrt {m} \sigma , \sqrt {m} \sigma ]) ^ {m} \right\},
$$

$$
\mathcal {D} _ {2} \equiv \left\{\hat {\boldsymbol {k}} _ {\mathrm{GID}, u} \mid \hat {\boldsymbol {k}} _ {\mathrm{GID}, u} \leftarrow \chi_ {\text { big }} ^ {m} \right\},
$$

$$
\mathcal {D} _ {3} \equiv \left\{\hat {\boldsymbol {k}} _ {\mathrm{GID}, u} + \tilde {\boldsymbol {k}} _ {\mathrm{GID}, u} + (0, \tilde {\boldsymbol {t}} _ {\mathrm{GID}}) \boldsymbol {R} _ {u} ^ {\top} \mid \begin{array}{l} \hat {\boldsymbol {k}} _ {\mathrm{GID}, u} \leftarrow \chi_ {\mathrm{big}} ^ {m}, \tilde {\boldsymbol {k}} _ {\mathrm{GID}, u} \in (\mathbb {Z} \cap [ - \sqrt {m} \sigma , \sqrt {m} \sigma ]) ^ {m}, \\ \tilde {\boldsymbol {t}} _ {\mathrm{GID}} \leftarrow \chi_ {1}, \boldsymbol {R} _ {u} \in \{- 1, 1 \} ^ {m \times m} \end{array} \right\}.
$$

As a result, if the total number of secret key queries made by the adversary for user ID-attribute set pairs $( \mathsf { G l D } , U )$ such that $U \cap \rho ( [ \ell ] ) \neq \emptyset$ be $\hat { q } _ { \mathsf { k e y } } = \hat { q } _ { \mathsf { k e y } } ( \lambda )$ , then for any $\lambda \in \mathbb { N }$ , 

$$
\left| p _ {\mathcal {A}, 5} (\lambda) - p _ {\mathcal {A}, 6} (\lambda) \right| \leq \hat {q} _ {\text {key}} (\lambda) \cdot \left| U \cap \rho ([ \ell ]) \right| \cdot 2 m \cdot \operatorname{negl} _ {\text {smudge}} (\lambda).
$$

⊓⊔ 

Lemma 6.7: Assuming EnLT = (EnTrapGen, EnSamplePre) satisfies $( q , \sigma )$ -well sampledness of preimage, for any adversary ??, there exists a negligible function negl7(·) such that for all $\lambda \in \mathbb { N }$ , $| p _ { A , 6 } ( \lambda ) - p _ { A , 7 } ( \lambda ) | \le \mathsf { n e g l } _ { 7 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 6 } ( \lambda ) - p _ { A , 7 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb { N }$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { \mathcal B } ^ { \mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma } } ( \lambda ) \geq \eta ( \lambda )$ vEnLTpreimage,??,?? (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb { N }$ 

Generating the Global Public Parameters: The reduction algorithm ℬ receives $1 ^ { \lambda } , q , \sigma$ from its $\mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ challenger and proceeds as follows: 

1. It chooses dimensions $n , m$ , and distributions $\chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } }$ as described in Section 6. 

2. Next, it samples $\ b { y }  \mathbb { Z } _ { q } ^ { n }$ and sets $\pmb { B } _ { 1 } = \left\lceil \pmb { \eta } ^ { \top } | \frac { m - 1 } { \pmb { 0 } ^ { \top } | \cdots | \pmb { 0 } ^ { \top } } \right\rceil$ 

3. Subsequently, it sends $1 ^ { n ( s _ { \mathrm { m a x } } - 1 ) } , 1 ^ { m - 1 } , \bar { 1 } ^ { 1 }$ to its EnLTpreimage,??,?? challenger and receives back a matrix $\pmb { { B } } ^ { \prime } = \left[ \pmb { { B } } _ { 2 } ^ { \prime \top } | \cdots | \pmb { { B } } _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } \in \mathbb { Z } _ { q } ^ { n }$ ??max−1)×(??−1). 

4. y samples $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ . And sets $B _ { j } ~ = ~ \big [ B _ { j } ^ { \prime \top } | B _ { j } ^ { \prime } \big ]$ for all $\forall j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ 

5. It invokes ?? on input $1 ^ { \lambda }$ and the global public parameters 

$$
\mathsf {G P} = \left(n, m, q, s _ {\max}, \chi_ {\text { lwe }}, \chi_ {1}, \chi_ {2}, \chi_ {\text { big }}, \boldsymbol {B} _ {1}\right).
$$

Attacker’s Commitments and Queries: Upon receiving GP, ?? sends the following to ℬ: 

(a) A set $\mathcal { C } \subset A \mathcal { U }$ of corrupt authorities and their respective public keys 

$$
\left\{\mathrm{PK} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {C}},
$$

where $\pmb { A } _ { u } , \pmb { H } _ { u } \in \mathbb { Z } _ { q } ^ { n \times m }$ for all $u \in { \mathcal { C } }$ 

(b) A set $\mathcal { N } \subset \mathcal { A } \mathcal { U }$ of non-corrupt authorities, $\operatorname { i . e . , } \mathcal { C } \cap \mathcal { N } = \emptyset$ , for which ?? requests the public keys. 

(c) A set ${ \mathcal { H } } = \left\{ { \mathsf { G } } | { \mathsf { D } } \right\}$ of H oracle queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct. 

(d) A set ${ \mathcal { Q } } = \{ ( { \mathsf { G } } { \mathsf { I } } { \mathsf { D } } , U ) \}$ of secret key queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct and each $U \subset { \mathcal { N } } .$ . 

(e) A challenge LSSS access policy $( M , \rho )$ with ${ \cal M } = ( M _ { i , j } ) _ { \ell \times s _ { \mathrm { m a x } } } = \left[ { \cal M } _ { 1 } ^ { \top } \vert \cdot \cdot \cdot \vert { \cal M } _ { \ell } ^ { \top } \right] ^ { \top } \in$ $\{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \operatorname* { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times s _ { \operatorname* { m a x } } }$ and $\rho \colon [ \ell ]  \mathcal { C } \cup \mathcal { N }$ subject to the restriction that for each pair $( \mathsf { G } | \mathsf { D } , U ) \in \mathcal { Q } .$ , the rows of ?? having indices in $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ must be linearly independent and unauthorized with respect to $( M , \rho )$ . 

Generating Public Keys for Non-corrupt Authorities: In order to generate the public keys for the authorities $u \in \mathcal N .$ , ℬ proceeds as follows: 

1. It applies Lemma 4.2 on the matrix ?? to determine the matrix $M ^ { \prime } = ( M _ { i , j } ^ { \prime } ) _ { \ell \times s _ { \mathrm { m a x } } } \in$ $\mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ with the properties guaranteed by the lemma. 

$\{ ( A _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } } $ $( 1 ^ { n } , 1 ^ { m } , q )$ $\left\{ A _ { u } \right\} _ { u \in \mathcal { N } } \in \mathbb { Z } _ { q } ^ { n \times m }$ 

??3. Subsequently, it samples $\{ \pmb { R } _ { \pmb { u } } \} _ { \pmb { u } \in \mathcal { N } \cap \varrho ( [ \ell ] ) } \  \ \{ - 1 , 1 \} ^ { m \times m }$ and sets ${ \cal H } _ { u } = M _ { \rho ^ { - 1 } ( u ) , 1 } ^ { \prime } B _ { 1 } +$ $\textstyle \sum _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + A _ { u } R _ { u }$ for all $u \in \mathcal { N } \cap \rho ( \left[ \ell \right] )$ , where $\hat { s } _ { \operatorname* { m a x } } = s _ { \operatorname* { m a x } } - \left| \rho ^ { - 1 } ( \mathcal { C } ) \right|$ . 

4. It also samples $\{ \pmb { H _ { u } } \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

5. It provides ?? with the authority public keys 

$$
\left\{\mathsf {P K} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {N}}.
$$

Generating the Outputs of the Oracle ??: For each $\mathsf { G l D } \in \mathcal { H }$ and each $( \mathsf { G l D } , U ) \in { \mathcal { Q } } .$ , ℬ generates H(GID) as follows: 

– Case (I) $( \mathsf { G I D } , U ) \in \mathcal { Q }$ and $U \cap \rho ( [ \ell ] ) \neq \emptyset \colon$ 

1. It first samples ??^GID ← ????−big $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. Next, it sends a preimage query to is $\mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ challenger by sending the index 1, receives back a vector $\pmb { r } \in \mathbb { Z } ^ { m - 1 }$ , and sets $\tilde { \pmb { t } } _ { \mathsf { G I D } } = \pmb { r }$ . 

3. It provides $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } } + \tilde { t } _ { \mathsf { G } | \mathsf { D } }$ to ??. 

– Case (II) Otherwise: 

1. It samples ??^GID ← ????−1big . $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. It provides $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } }$ to ??. 

Generating Secret Keys: The secret keys are generated in the same manner as in $\mathsf { H y b } _ { 6 }$ (or in Hyb7). More precisely, to answer a secret key query of ?? corresponding to a pair $( \mathsf { G l D } , U ) \in \mathcal { Q } .$ , ℬ runs the following steps: 

1. It first samples {︁??^GID,?? }︁??∈?? $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { { \boldsymbol u } \in I { \boldsymbol I } } \gets \chi _ { \mathsf { b i g } } ^ { m }$ 

2. Next, it sets $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( \bar { \mathsf { G } } \bar { \mathsf { I } } \mathsf { D } ) )$ . 

3. Subsequently, for all $u \in U \cap \rho ( [ \ell ] )$ , it samples the vector $\tilde { k } _ { \mathtt { G I D } , u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma _ { \mathtt { i } }$ $\begin{array} { r l } { \sum _ { j \in [ \hat { s } _ { \mathrm { m a x } } ] } t _ { \mathsf { G I D } } ( M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } ) ^ { \top } + ( 1 , \hat { t } _ { \mathsf { G I D } } ) \pmb { R } _ { u } ^ { \top } \pmb { A } _ { u } ^ { \top } - \hat { k } _ { \mathsf { G I D } , u } \pmb { A } _ { u } ^ { \top } ) } & { { } } \end{array}$ and sets $\mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } +$ $\tilde { k } _ { \mathsf { G I D } , u } + ( 0 , \tilde { t } _ { \mathsf { G I D } } ) R _ { u } ^ { \top }$ . Note that we have $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } } + \tilde { t } _ { \mathsf { G } | \mathsf { D } }$ in this case by the generation strategy for H(GID) described above. 

4. Also, for all $u ~ \in ~ U ~ \backslash ~ \rho ( [ \ell ] )$ , it samples $\tilde { k } _ { \mathsf { G I D } , u } \gets$ EnSamplePre $( A _ { u } , T _ { A _ { u } } , \sigma , t _ { \mathsf { G I D } } H _ { u } ^ { \top } \ -$ $\hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ and sets $\mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u }$ 

5. It provides $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in I J }$ to ??. 

Generating the Challenge Ciphertext: This challenge ciphertext is generated in an identical manner to that in $\mathsf { H y b } _ { 6 }$ (or in $\mathsf { H y b } _ { 7 } )$ . More precisely, in order to generate the challenge ciphertext, ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $s \gets \mathbb { Z } _ { q } ^ { n } , \{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ , and $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n }$ 

$\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { \bar { m } } \mathrm { ~ a n d ~ } \{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { b i g } } ^ { m } .$ 

3. Next, for all $i \in [ \ell ]$ , it sets 

$$
\pmb {c} _ {i} = \pmb {x} _ {i} \pmb {A} _ {\rho (i)} + \pmb {e} _ {i}
$$

$$
\hat {\boldsymbol {c}} _ {i} = M _ {i, 1} ^ {\prime} \boldsymbol {s} \boldsymbol {B} _ {1} + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} ^ {\prime} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {x} _ {i} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}
$$

4. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\{\boldsymbol {c} _ {i} \} _ {i \in [ \ell ]}, \{\hat {\boldsymbol {c}} _ {i} \} _ {i \in [ \ell ]}, \mathsf {M S B} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Guess: ?? finally outputs a guess $b ^ { \prime } \in \{ 0 , 1 \} . \ \mathrm { I f } \ b ^ { \prime } = b .$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with ${ \mathsf { H y b } } _ { 6 }$ (Fig. 6.7) if while answering the H oracle queries of ?? corresponding to the user IDs $\mathsf { G l D } \in \mathcal { G T D }$ , the vectors ?? it receives from its $\mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ challenger are generated as $r  \chi _ { 1 }$ . On the other hand, the game simulated by the reduction algorithm ℬ coincides with ${ \sf H y b } _ { 7 } \left( \mathrm { F i g } . \ 6 . 8 \right)$ if while answering the H oracle queries of $\mathcal { A }$ corresponding to the user IDs $\mathsf { G l D } \in \mathcal { G T D }$ , the vectors ?? it receives from its $\mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ challenger are generated as $r \gets \mathsf { E n S a m p l e P r e } ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , w )$ with some fresh $\pmb { w } \gets \mathbb { Z } _ { q } ^ { n ( s _ { \operatorname* { m a x } } - 1 ) }$ becau with $\left( d _ { 2 } \pmb { y } + \pmb { f } _ { 2 } , \dots , d _ { \hat { s } _ { \operatorname* { m a x } } } \pmb { y } + \pmb { f } _ { \hat { s } _ { \operatorname* { m a x } } } , \pmb { y } _ { \hat { s } _ { \operatorname* { m a x } } + 1 } , \dots , \pmb { y } _ { \hat { s } _ { \operatorname* { m a x } } } \right) -$ $( 1 , \hat { t } _ { \mathsf { G I D } } ) ^ { \top } [ B _ { 2 } ^ { \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \top } ]$ $\{ f _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ $\{ \pmb { y } _ { j } \} _ { j \in \{ \hat { s } _ { \operatorname* { m a x } } + 1 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ nally used while answering the H oracle queries of ?? corresponding to the user IDs GID ∈ ??ℐ?? in ${ \sf H y b } _ { 7 } \left( \mathrm { F i g . 6 . 8 } \right)$ , are uniformly and independently distributed over $\mathbb { Z } _ { q } ^ { n ( s _ { \mathrm { m a x } } - 1 ) }$ . Hence, it follows that the advantage of ℬ in the EnLTpreimage,??,?? game is at least $| p _ { A , 6 } ( \lambda ) - p _ { A , 7 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 6.7. ⊓⊔ 

Lemma 6.8: For any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 8 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 7 } ( \lambda ) - p _ { A , 8 } ( \lambda ) | \leq \mathsf { n e g l } _ { 8 } ( \lambda )$ . 

Proof: Let us consider the difference between ${ \mathsf { H y b } } _ { 7 }$ and $\mathsf { H y b } _ { 8 }$ . The only difference is with respect to the outputs of the oracle H and the secret keys queried by the adversary ?? in the two hybrids. More precisely, in $\mathsf { H y b } _ { 7 } .$ , while generating H(GID) corresponding to some user ID-attribute set $( \mathsf { G } | \mathsf { D } , U )$ with $U \cap \rho ( [ \ell ] ) \neq \emptyset$ submitted by ?? requesting a secret key, the challenger samples the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ and while preparing the requested secret keys, $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ generates the vectors {︁??˜GID,?? }︁??∈??∩??([ℓ]) $\left\{ \tilde { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) }$ as $\tilde { k } _ { \mathtt { G I D } , u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma ,$ 

$\begin{array} { r } { \sum _ { j \in [ \hat { s } _ { \mathrm { m a x } } ] } t _ { \mathsf { G I D } } ( M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } ) ^ { \top } \ + \ ( 1 , \hat { t } _ { \mathsf { G I D } } ) { R } _ { u } ^ { \top } A _ { u } ^ { \top } \ - \ \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } ) } \end{array}$ for all $u \in \ U \cap \ \rho ( [ \ell ] )$ . In contrast, in $\mathsf { H y b } _ { 8 }$ , the challenger samples the vectors $\smash { \{ f _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \mathrm { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } }$ satisfying $\begin{array} { r } { \sum _ { j \in \{ 2 , . . . , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } f _ { j } \ = \ z _ { \mathsf { G I D } , u } - ( 1 , \hat { t } _ { \mathsf { G I D } } ) { \pmb R } _ { u } ^ { \top } { \pmb A } _ { u } ^ { \top } + \hat { k } _ { \mathsf { G I D } , u } { \pmb A } _ { u } ^ { \top } } \end{array}$ holds for all $u \in U \cap \rho ( [ \ell ] )$ and forms the vectors {︁??˜GID,?? }︁??∈??∩??([ℓ]) $\left\{ \tilde { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) }$ as $\tilde { k } _ { \mathsf { G I D } , u } \gets \mathsf { E n S a m p l e P r e } ( A _ { u } , T _ { A _ { u } } , \sigma , z _ { \mathsf { G I D } , u } )$ for all $u \in U \cap \rho ( [ \ell ] )$ , where $\left\{ z _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( \left[ \ell \right] ) } \cdot \mathrm { ~ \mathbb { Z } } _ { q } ^ { n }$ . 

First, note that by the restrictions of the static security under linear independence restriction game, we have (a) the rows of the access matrix ?? , and hence those of the access matrix $M ^ { \prime }$ (by Lemma 4.2), having indices in $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ are linearly independent, i.e., no non-zero linear combination of those rows over $\mathbb { Z } _ { q }$ can span the vector $\mathbf { 0 } \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } }$ and (b) those rows are unauthorized with respect to the access policy $( M , \rho )$ , and hence $( \dot { M ^ { \prime } } , \rho )$ (by Lemma 4.2), i.e., no linear combination of those rows over $\mathbb { Z } _ { q }$ can span the vector $( 1 , 0 , \dots , 0 ) \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } }$ . Combining facts (a) and (b), we can readily conclude that (c) no non-zero linear combination over $\mathbb { Z } _ { q }$ of the vectors obtained by removing the first entry of the rows of $M ^ { \prime }$ having indices in $\rho ^ { - 1 } ( \mathcal { C } \cup U )$ can span $\mathbf { 0 } \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } - \mathrm { \bar { 1 } } }$ , or in other words, those vectors are linearly independent. Moreover, since the rows of $M ^ { \prime }$ having indices in $\rho ^ { - 1 } ( \mathcal { C } )$ are linearly independent (follows from fact (a)) and has zeros in the first $\hat { s } _ { \mathrm { m a x } } = s _ { \mathrm { m a x } } - c$ positions (follows from Lemma 4.2), it follows that (d) the rows of $M ^ { \prime }$ having indices in $\rho ^ { - 1 } ( \mathcal { C } )$ can span all the vectors $\left\{ ( \overbrace { 0 , \ldots , 0 } ^ { \widehat { s } _ { \mathrm { m a x } } } , \overbrace { 0 , \ldots , 0 } ^ { j - 1 } , 1 , \overbrace { 0 , \ldots , 0 } ^ { s _ { \mathrm { m a x } } - j } ) \right\}$ ⎭??∈{??^max+1,...,??max } 

Facts (c) and (d) together imply that the set of vectors {︁(?? ′??−1(??),2, . . . , ?? ′??−1(??),??^max)}︁??∈??∩??([ℓ]) $\left\{ \left( M _ { \rho ^ { - 1 } ( u ) , 2 } ^ { \prime } , \ldots , M _ { \rho ^ { - 1 } ( u ) , \hat { s } _ { \operatorname* { m a x } } } ^ { \prime } \right) \right\} _ { u \in U \cap \rho ( [ \ell ] ) }$ obtained by removing the first entry and the last ?? entries of the rows of ?? ′ having indices in $\rho ^ { - 1 } ( U )$ are linearly independent. 

Hence, the sampling of the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } \subset \mathbb { Z } _ { q } ^ { n }$ in $\mathsf { H y b } _ { 8 }$ is well-defined. Moreover, due to the fact that the vectors $\{ z _ { \mathsf { G I D } , u } \} _ { u \in U \cap \rho ( [ \ell ] ) }$ are sampled uniformly from $\mathbb { Z } _ { q } ^ { n }$ , it follows that the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } \operatorname* { m a x } \} } \subset \mathbb { Z } _ { q } ^ { n }$ sampled in $\mathsf { H y b } _ { 8 }$ are also uniformly and independently distributed over $\mathbb { Z } _ { q } ^ { n }$ . Hence, it follows that the distributions of the vectors $\{ f _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } \subset \mathbb { Z } _ { q } ^ { n }$ are in fact identical in the two hybrids. 

Now, we claim that the distributions of the vectors $\left\{ \tilde { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) }$ in the two hybrids are also identical. From the definitions of the vectors {︁??˜GID,?? }︁??∈??∩??([ℓ]) i $\left\{ \tilde { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) }$ n the two hybrids, it follows that to prove the above claim it would be sufficient to show that $\begin{array} { r } { \sum _ { j \in [ \hat { s } _ { \mathrm { m a x } } ] } \pmb { t } _ { \mathsf { G I D } } ( M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } ) ^ { \top } + } \end{array}$ $( 1 , \hat { t } _ { \mathsf { G I D } } ) R _ { u } ^ { \top } A _ { u } ^ { \top } - \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } = z _ { \mathsf { G I D } , u }$ for all $u \in U \cap \rho ( [ \ell ] )$ in $\mathsf { H y b } _ { 8 }$ . Observe that in $\mathsf { H y b } _ { 8 }$ , for all user ID-attribute set pairs (GID, ?? ) with $U \cap \rho ( [ \ell ] ) \neq \emptyset$ submitted by ?? requesting a secret key, we have: 

$$
\begin{array}{l} \boldsymbol {t} _ {\text { GID }} \boldsymbol {B} _ {j} ^ {\top} = (1, \hat {\boldsymbol {t}} _ {\text { GID }} + \tilde {\boldsymbol {t}} _ {\text { GID }}) \boldsymbol {B} _ {j} ^ {\top} = (1, \hat {\boldsymbol {t}} _ {\text { GID }}) \boldsymbol {B} _ {j} ^ {\top} + \tilde {\boldsymbol {t}} _ {\text { GID }} \boldsymbol {B} _ {j} ^ {\prime \top} \\ = (1, \hat {\boldsymbol {t}} _ {\mathrm{GID}}) \boldsymbol {B} _ {j} ^ {\top} + (d _ {j} \boldsymbol {y} + \boldsymbol {f} _ {j}) - (1, \hat {\boldsymbol {t}} _ {\mathrm{GID}}) \boldsymbol {B} _ {j} ^ {\top} \\ = d _ {j} \boldsymbol {y} + \boldsymbol {f} _ {j} \quad \forall j \in \{2, \dots , \hat {s} _ {\max} \} \\ \end{array}
$$

$$
\text { and } \quad \boldsymbol {t} _ {\mathrm{GID}} \boldsymbol {B} _ {1} ^ {\top} = (1, \hat {\boldsymbol {t}} _ {\mathrm{GID}} + \tilde {\boldsymbol {t}} _ {\mathrm{GID}}) \left[ \boldsymbol {y} ^ {\top} | \overbrace {\boldsymbol {0} ^ {\top} | \cdots | \boldsymbol {0} ^ {\top}} ^ {m - 1} \right] ^ {\top} = \boldsymbol {y}.
$$

Also, by the choice of the vector $\begin{array} { r } { d \ \in \ \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } } } \end{array}$ , we have (e) $d _ { 1 } \ = \ 1 _ { \cdot }$ , and (f) the vector ?? is orthogonal to the rows of the matrix ?? ′ having indices in $\rho ^ { - 1 } ( \mathcal { C } \cup U )$ . Combining fact (d) with (f), it follows that the vector ?? is orthogonal to all the vectors $\left\{ \begin{array} { l l } { \overbrace { ( 0 , \ldots , 0 , 0 , \ldots , 0 , 1 , 0 , \ldots , 0 ) } ^ { \widehat { s _ { \operatorname* { m a x } } } - { j } } \underbrace { \qquad } _ { , \ j \in \{ \widehat { s } _ { \operatorname* { m a x } } + 1 , \ldots , s _ { \operatorname* { m a x } } \} } } \end{array} \right\} _ { \substack { j \in \{ \widehat { s } _ { \operatorname* { m a x } } + 1 , \ldots , s _ { \operatorname* { m a x } } \} } }$ . This in turn implies that $( \mathrm { g } ) \ d _ { j } = 0$ for all ⎭??∈{??^max+1,...,??max } 

$j \in \{ \hat { s } _ { \operatorname* { m a x } } + 1 , \dots , s _ { \operatorname* { m a x } } \}$ Now, ffor all ) together imply that . Hence, for all (GID, $\begin{array} { r } { \sum _ { j \in [ \widehat { s } _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } d _ { j } = } \end{array}$ $\begin{array} { r } { \sum _ { j \in [ s _ { \operatorname* { m a x } } ] } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } d _ { j } = 0 } \end{array}$ $u \in U \cap \rho ( [ \ell ] )$ $U \cap \rho ( [ \ell ] ) \neq \emptyset$ submitted by ?? requesting a secret key, we have for all $u \in U \cap \rho ( [ \ell ] )$ , 

$$
\begin{array}{l} \sum_ {j \in [ \hat {s} _ {\max} ]} \boldsymbol {t} _ {\mathrm{GID}} (M _ {\rho^ {- 1} (u), j} ^ {\prime} \boldsymbol {B} _ {j}) ^ {\top} + (1, \hat {\boldsymbol {t}} _ {\mathrm{GID}}) \boldsymbol {R} _ {u} ^ {\top} \boldsymbol {A} _ {u} ^ {\top} - \hat {\boldsymbol {k}} _ {\mathrm{GID}, u} \boldsymbol {A} _ {u} ^ {\top} \\ = (\sum_ {j \in [ \hat {s} _ {\max} ]} M _ {\rho^ {- 1} (u), j} ^ {\prime} d _ {j}) \boldsymbol {y} + \sum_ {j \in \{2, \dots , \hat {s} _ {\max} \}} M _ {\rho^ {- 1} (u), j} ^ {\prime} \boldsymbol {f} _ {j} + (1, \hat {\boldsymbol {t}} _ {\mathrm{GID}}) \boldsymbol {R} _ {u} ^ {\top} \boldsymbol {A} _ {u} ^ {\top} - \hat {\boldsymbol {k}} _ {\mathrm{GID}, u} \boldsymbol {A} _ {u} ^ {\top} (\text {using (e)}) \\ = \sum_ {j \in \{2, \dots , \hat {s} _ {\max} \}} M _ {\rho^ {- 1} (u), j} ^ {\prime} \boldsymbol {f} _ {j} + (1, \hat {\boldsymbol {t}} _ {\mathrm{GID}}) \boldsymbol {R} _ {u} ^ {\top} \boldsymbol {A} _ {u} ^ {\top} - \hat {\boldsymbol {k}} _ {\mathrm{GID}, u} \boldsymbol {A} _ {u} ^ {\top} \\ = (z _ {\mathrm{GID}, u} - (1, \hat {t} _ {\mathrm{GID}}) R _ {u} ^ {\top} A _ {u} ^ {\top} + \hat {k} _ {\mathrm{GID}, u} A _ {u} ^ {\top}) + (1, \hat {t} _ {\mathrm{GID}}) R _ {u} ^ {\top} A _ {u} ^ {\top} - \hat {k} _ {\mathrm{GID}, u} A _ {u} ^ {\top} = z _ {\mathrm{GID}, u}. \\ \end{array}
$$

In view of the above, it follows that the views of the adversary ?? in the two hybrids are identical. Hence, Lemma 6.8 follows. ⊓⊔ 

Lemma 6.9: Assuming EnLT = (EnTrapGen, EnSamplePre) satisfies $( q , \sigma )$ -well sampledness of preimage, for any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 9 } ( \cdot )$ such that for all $\lambda \in \mathbb { N }$ , $| p _ { A , 8 } ( \lambda ) - p _ { A , 9 } ( \lambda ) | \leq \mathsf { n e g l } _ { 9 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 8 } ( \lambda ) - p _ { A , 9 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb { N }$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { \mathcal B } ^ { \mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma } } ( \lambda ) \geq \eta ( \lambda )$ vEnLTpreimage,??,??ℬ (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb { N }$ 

Generating the Global Public Parameters: The reduction algorithm ℬ receives $1 ^ { \lambda } , q , \sigma$ from its EnLTpreimage,??,?? challenger and proceeds as follows: 

1. It chooses dimensions $n , m$ , and distributions ??lwe, $\chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathrm { b i g } }$ as described in Section 6. 

2. Next, it samples $\pmb { y }  \mathbb { Z } _ { q } ^ { n }$ and sets $B _ { 1 } = \left[ \underset { \pmb { y } ^ { \top } | \mathbf { 0 } ^ { \top } | \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } { \overbrace { \mathbf { 0 } ^ { \top } | \cdot \cdot \cdot | \mathbf { 0 } ^ { \top } } } \right]$ 

3. Subsequently, it samples $( B ^ { \prime } = \left[ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \right] ^ { \top } , T _ { B ^ { \prime } } ) \gets \mathsf { E n T r a p G e n } ( 1 ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , 1 ^ { m - 1 } , q )$ such that $\left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in \mathbb { Z } _ { q } ^ { n \times ( m - 1 ) }$ ∈ ℤ??×(??−1)?? . 

4. y samples . $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ and sets $B _ { j } ~ = ~ \left[ b _ { j } ^ { \prime \top } | B _ { j } ^ { \prime } \right]$ ]︀ for all $\forall j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ 

5. It invokes ?? on input $1 ^ { \lambda }$ and the global public parameters 

$$
\mathsf {G P} = \left(n, m, q, s _ {\max}, \chi_ {\text { lwe }}, \chi_ {1}, \chi_ {2}, \chi_ {\text { big }}, \boldsymbol {B} _ {1}\right).
$$

Attacker’s Commitments and Queries: Upon receiving GP, ?? sends the following to ℬ: 

(a) A set $\mathcal { C } \subset A \mathcal { U }$ of corrupt authorities and their respective public keys 

$$
\left\{\mathsf {P K} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {C}},
$$

where $\pmb { A } _ { u } , \pmb { H } _ { u } \in \mathbb { Z } _ { q } ^ { n \times m }$ for all $u \in { \mathcal { C } }$ . 

(b) A set $\mathcal { N } \subset \mathcal { A } \mathcal { U }$ of non-corrupt authorities, $\operatorname { i . e . , } \mathcal { C } \cap \mathcal { N } = \emptyset$ , for which ?? requests the public keys. 

(c) A set ${ \mathcal { H } } = \left\{ { \mathsf { G } } | { \mathsf { D } } \right\}$ of H oracle queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct. 

(d) A set ${ \mathcal { Q } } = \{ ( { \mathsf { G } } { \mathsf { I } } { \mathsf { D } } , U ) \}$ of secret key queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct and each $U \subset { \mathcal { N } } .$ . 

(e) A challenge LSSS access policy $( M , \rho )$ with ${ \cal M } = ( M _ { i , j } ) _ { \ell \times s _ { \mathrm { m a x } } } = \left[ { \cal M } _ { 1 } ^ { \top } \vert \cdot \cdot \cdot \vert { \cal M } _ { \ell } ^ { \top } \right] ^ { \top } \in$ $\{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \operatorname* { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times s _ { \operatorname* { m a x } } }$ and $\rho \colon [ \ell ]  \mathcal { C } \cup \mathcal { N }$ subject to the restriction that for each pair $( \mathsf { G l D } , U ) \in \mathcal { Q } .$ , the rows of ?? having indices in $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ must be linearly independent and unauthorized with respect to $( M , \rho )$ . 

Generating Public Keys for Non-corrupt Authorities: In order to generate the public keys for the authorities $u \in \mathcal N .$ , ℬ proceeds as follows: 

1. It applies Lemma 4.2 on the matrix ?? to determine the matrix $M ^ { \prime } = ( M _ { i , j } ^ { \prime } ) _ { \ell \times s _ { \mathrm { m a x } } } \in$ $\mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ with the properties guaranteed by the lemma. 

2. Subsequently, it sends $1 ^ { n } , 1 ^ { m } , 1 ^ { | \mathcal { N } \cap \rho ( [ \ell ] ) | }$ to its EnLTpreimage,??,?? challenger and receives back $\{ A _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) } \subset \mathbb { Z } _ { q } ^ { n \times m }$ . 

3. It also generates $\{ ( \dot { A } _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } \backslash \rho ( [ \ell ] ) }  \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q )$ such that $\{ A _ { u } \} _ { u \in \mathcal { N } \backslash \rho ( [ \ell ] ) } \in$ $\mathbb { Z } _ { q } ^ { n \times m }$ . 

4. After that, it samples $\{ \pmb { R } _ { \pmb { u } } \} _ { \pmb { u } \in \mathcal { N } \cap \varrho ( [ \ell ] ) } \  \ \{ - 1 , 1 \} ^ { m \times m }$ and sets ${ \cal H } _ { u } \ = \ { \cal M } _ { \rho ^ { - 1 } ( u ) , 1 } ^ { \prime } B _ { 1 } \ +$ $\textstyle \sum _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + A _ { u } R _ { u }$ for all $u \in \mathcal { N } \cap \rho ( \left[ \ell \right] )$ , where $\hat { s } _ { \operatorname* { m a x } } = { s } _ { \operatorname* { m a x } } - \left| \rho ^ { - 1 } ( \mathcal { C } ) \right|$ . 

5. It also samples $\{ \pmb { H _ { u } } \} _ { u \in \mathcal { N } \backslash \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

6. It provides ?? with the authority public keys 

$$
\left\{\mathrm{PK} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {N}}.
$$

Generating the Outputs of the Oracle ??: For each $\mathsf { G l D } \in \mathcal { H }$ and each $( \mathsf { G I D } , U ) \in \mathcal { Q }$ , ℬ generates H(GID) as follows: 

– Case (I) $( \mathsf { G I D } , U ) \in \mathcal { Q }$ and $U \cap \rho ( [ \ell ] ) \neq \emptyset \colon$ 

1. It first samples ??^GID ← ????−big $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 1 and sets {︁??^GID,?? }︁??∈??∩??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ 

2. Subsequently, for all $u \in U \cap \rho ( [ \ell ] )$ , it makes a preimage query to its EnLTpreimage,??,?? challenger by sending the index ??, receives back a vector $\pmb { r } _ { u } \in \mathbb { Z } ^ { m }$ , and sets $\boldsymbol { k } _ { \mathsf { G I D } , u } = \boldsymbol { r } _ { u }$ 

3. Next, it determines a vector ?? $\in \mathbb { Z } _ { q } ^ { s _ { \mathrm { m a x } } }$ such that $d _ { 1 } = 1$ and $\sum _ { j \in [ s _ { \operatorname* { m a x } } ] } M _ { i , j } ^ { \prime } d _ { j } = 0$ for all $i \in \rho ^ { - 1 } ( \mathcal { C } \cup U )$ . 

4. It additionally samples $\{ f _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ satisfying $\begin{array} { r l } { \sum _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } \mathbf { f } _ { j } = } \end{array}$ $\tilde { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } - ( 1 , \hat { t } _ { \mathsf { G I D } } ) R _ { u } ^ { \top } A _ { u } ^ { \top } + \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top }$ for all $u \in U \cap \rho ( [ \ell ] )$ . The well-definedness of this sampling procedure is justified in Lemma 6.8. 

5. It further samples $\{ \pmb { y } _ { j } \} _ { j \in \{ \hat { s } _ { \operatorname* { m a x } } + 1 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

6. After that, it generates $\begin{array} { r l r } { \tilde { t } _ { \mathrm { G I D } } } & {  } & { \mathsf { E n S a m p l e P r e } \Big ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } y + f _ { 2 } , \ldots , d _ { \hat { s } _ { \mathrm { m a x } } } y + } \end{array}$ $\begin{array} { r } { f _ { \hat { s } _ { \mathrm { m a x } } } , \pmb { y } _ { \hat { s } _ { \mathrm { m a x } } + 1 } , \dotsc , \pmb { y } _ { s _ { \mathrm { m a x } } } ) - ( 1 , \hat { t } _ { \mathsf { G I D } } ) \left[ \pmb { B } _ { 2 } ^ { \top } | \cdot \cdot \cdot | \pmb { B } _ { s _ { \mathrm { m a x } } } ^ { \top } \right] \Big ) , } \end{array}$ . 

7. It provides $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } } + \tilde { t } _ { \mathsf { G } | \mathsf { D } }$ to ??. 

– Case (II) Otherwise: 

1. It samples ??^GID ← ????−1big . $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. It provides $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } }$ to ??. 

Generating Secret Keys: To answer a secret key query of ?? corresponding to a pair $( \mathsf { G I D } , U ) \in \mathcal { Q }$ , ℬ runs the following steps: 

1. It first samples {︁??^GID,?? }︁??∈??∖??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \setminus \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m }$ ← ????big. 

2. Next, it sets $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( { \mathsf { G I D } } ) )$ . 

3. Then, for all $u \in U \cap \rho ( [ \ell ] )$ , it sets $\mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u } + ( 0 , \tilde { t } _ { \mathsf { G I D } } ) \pmb { R } _ { u } ^ { \top }$ . Note that by the generation strategy for H(GID) described above, we have $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } } + \tilde { t } _ { \mathsf { G } | \mathsf { D } }$ in this case. 

4. Also, for all $u ~ \in ~ U ~ \backslash ~ \rho ( [ \ell ] )$ , it samples $\tilde { k } _ { \mathsf { G I D } , u } ~ \gets$ EnSamplePre $( A _ { u } , T _ { A _ { u } } , \sigma , t _ { \mathsf { G I D } } H _ { u } ^ { \top } \ -$ $\hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ ) and sets $\mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u }$ 

5. It provides $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U }$ to ??. 

Generating the Challenge Ciphertext: This challenge ciphertext is generated in an identical manner to that in $\mathsf { H y b } _ { 8 }$ (or in $\mathsf { H y b } _ { 9 } )$ . More precisely, in order to generate the challenge ciphertext, ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $s \gets \mathbb { Z } _ { q } ^ { n } , \{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ , and $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n }$ 

2. It also samples $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { \bar { m } }$ 2,...,and $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

3. Next, for all ?? ∈ [ℓ], it sets 

$$
\begin{array}{l} \boldsymbol {c} _ {i} = \boldsymbol {x} _ {i} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i} \\ \hat {\boldsymbol {c}} _ {i} = M _ {i, 1} ^ {\prime} \boldsymbol {s} \boldsymbol {B} _ {1} + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} ^ {\prime} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {x} _ {i} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i} \\ \end{array}
$$

4. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\left\{\boldsymbol {c} _ {i} \right\} _ {i \in [ \ell ]}, \left\{\hat {\boldsymbol {c}} _ {i} \right\} _ {i \in [ \ell ]}, \mathsf {M S B} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Guess: ?? finally outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $\boldsymbol { b } ^ { \prime } = \boldsymbol { b }$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with $\mathsf { H y b } _ { 8 } \ ( \mathrm { F i g . ~ 6 . 9 } )$ or $\mathsf { H y b } _ { 9 } \ ( \mathrm { F i g . \ 6 . 1 0 } )$ according as for each of the secret key queries of ?? corresponding to some user ID-attribute set pair $( \mathsf { G I D } , U )$ such that $U \cap \rho ( [ \ell ] ) \neq \emptyset$ , each of the vectors $\{ r _ { u } \} _ { u \in U \cap \rho ( [ \ell ] ) }$ that ℬ receives from its $\mathsf { E n L T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ challenger while preparing H(GID) is generated as $r _ { u } \gets$ EnSamplePre $( A _ { u } , T _ { A _ { u } } , \sigma , z _ { \mathsf { G I D } , u } )$ with some fresh $z _ { \mathsf { G I D } , u } \gets \mathbb { Z } _ { q } ^ { n }$ or $r _ { u } \gets \chi _ { 2 }$ . Hence, it follows that the advantage of ℬ in the En $\mathsf { T } _ { \mathsf { p r e i m a g e } , q , \sigma }$ game is at least $| p _ { A , 8 } ( \lambda ) - p _ { A , 9 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 6.9. ⊓⊔ 

Lemma 6.10: Assuming EnLT = (EnTrapGen, EnSamplePre) satisfies the ??-well sampledness of matrix property, for any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 1 0 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 9 } ( \lambda ) - p _ { A , 1 0 } ( \lambda ) | \leq \mathsf { n e g l } 1 0 ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 9 } ( \lambda ) - p _ { A , 1 0 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb { N }$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { \mathcal B } ^ { \mathsf { E n L T } _ { \mathsf { m a t r i x } , q , \sigma } } ( \lambda ) \geq \eta ( \lambda )$ vEnLTmatrix,??,??ℬ (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb { N }$ 

Generating the Global Public Parameters: The reduction algorithm ℬ receives $1 ^ { \lambda } , q , \sigma$ from its En $\boldsymbol { \mathsf { T } } _ { \mathsf { m a t r i x } , q , \sigma }$ challenger and proceeds as follows: 

1. It chooses dimensions ??, ??, and distributions ??lwe, $\chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathrm { b i g } }$ as described in Section 6. 

2. Next, it samples $\ b { y }  \mathbb { Z } _ { \ b { q } } ^ { n }$ and sets $\pmb { B } _ { 1 } = \left\lceil \pmb { \eta } ^ { \top } | \frac { m - 1 } { \pmb { 0 } ^ { \top } | \cdots | \pmb { 0 } ^ { \top } } \right\rceil$ 

3. Subsequently, it samples $( B ^ { \prime } = [ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } ] ^ { \top } , T _ { B ^ { \prime } } ) \gets \mathsf { E n T r a p G e n } ( 1 ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , 1 ^ { m - 1 } , q )$ such that {︁??′?? }︁??∈{2,...,??max } ∈ $\left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in \mathbb { Z } _ { q } ^ { n \times ( m - 1 ) }$ ℤ??×(??−1)?? . 

4. It additionally samples $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ . And sets $B _ { j } ~ = ~ \left[ b _ { j } ^ { \prime \top } | B _ { j } ^ { \prime } \right]$ for all $\forall j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ . 

5. It invokes ?? on input $1 ^ { \lambda }$ and the global public parameters 

$$
\mathsf {G P} = \left(n, m, q, s _ {\max}, \chi_ {\text { lwe }}, \chi_ {1}, \chi_ {2}, \chi_ {\text { big }}, \boldsymbol {B} _ {1}\right).
$$

Attacker’s Commitments and Queries: Upon receiving GP, ?? sends the following to ℬ: 

(a) A set $\mathcal { C } \subset A \mathcal { U }$ of corrupt authorities and their respective public keys 

$$
\left\{\mathrm{PK} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {C}},
$$

where $\pmb { A } _ { u } , \pmb { H } _ { u } \in \mathbb { Z } _ { q } ^ { n \times m }$ for all $u \in { \mathcal { C } }$ . 

(b) A set $\mathcal { N } \subset \mathcal { A } \mathcal { U }$ of non-corrupt authorities, ${ \mathrm { i . e . , } } { \mathcal { C } } \cap { \mathcal { N } } = \emptyset$ , for which ?? requests the public keys. 

(c) A set ${ \mathcal { H } } = \left\{ { \mathsf { G } } | { \mathsf { D } } \right\}$ of H oracle queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct. 

(d) A set ${ \mathcal { Q } } = \{ ( { \mathsf { G } } { \mathsf { I } } { \mathsf { D } } , U ) \}$ of secret key queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct and each $U \subset { \mathcal { N } }$ . 

(e) A challenge LSSS access policy $( M , \rho )$ with ${ \cal M } = ( M _ { i , j } ) _ { \ell \times s _ { \mathrm { m a x } } } = \left[ { \cal M } _ { 1 } ^ { \top } \vert \cdot \cdot \cdot \vert { \cal M } _ { \ell } ^ { \top } \right] ^ { \top } \in$ $\{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \mathrm { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ and $\rho \colon [ \ell ]  \mathcal { C } \cup \mathcal { N }$ subject to the restriction that for each pair $( \mathsf { G } | \mathsf { D } , U ) \in \mathcal { Q } .$ , the rows of ?? having indices in $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ must be linearly independent and unauthorized with respect to $( M , \rho )$ . 

Generating Public Keys for Non-corrupt Authorities: In order to generate the public keys for the authorities $u \in \mathcal N .$ , ℬ proceeds as follows: 

1. It applies Lemma 4.2 on the matrix ?? to determine the matrix $M ^ { \prime } = ( M _ { i , j } ^ { \prime } ) _ { \ell \times s _ { \mathrm { m a x } } } \in$ $\mathbb { Z } _ { q } ^ { \ell \times }$ ??max with the properties guaranteed by the lemma. 

2. Subsequently, it sends $1 ^ { n } , 1 ^ { m } , 1 ^ { | \mathcal { N } \cap \rho ( [ \ell ] ) | }$ to its $\mathsf { E n L T } _ { \mathsf { m a t r i x } , q , \sigma }$ challenger and receives back $\{ A _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) } \subset \mathbb { Z } _ { q } ^ { n \times m }$ . 

??∈?? ∩??([ℓ]) 3. It also generates $\{ ( \hat { A } _ { u } , T _ { A _ { u } } ) \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) }$ ← EnTrapGen $( 1 ^ { n } , 1 ^ { m } , q )$ such that $\{ A _ { u } \} _ { u \in \mathcal { N } \backslash \rho ( [ \ell ] ) } \in$ $\mathbb { Z } _ { q } ^ { n \times m }$ . 

4. After that, it samples $\{ \pmb { R } _ { \pmb { u } } \} _ { \pmb { u } \in \mathcal { N } \cap \varrho ( [ \ell ] ) } \  \ \{ - 1 , 1 \} ^ { m \times m }$ and sets ${ \cal H } _ { u } \ = \ { \cal M } _ { \rho ^ { - 1 } ( u ) , 1 } ^ { \prime } B _ { 1 } \ +$ $\textstyle \sum _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + A _ { u } R _ { u }$ for all $u \in \mathcal { N } \cap \rho ( \left[ \ell \right] )$ , where $\hat { s } _ { \operatorname* { m a x } } = s _ { \operatorname* { m a x } } - \left| \rho ^ { - 1 } ( \mathcal { C } ) \right|$ . 

5. It also samples $\{ \pmb { H _ { u } } \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m }$ 

6. It provides ?? with the authority public keys 

$$
\left\{\mathsf {P K} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {N}}.
$$

Generating the Outputs of the Oracle ??: The outputs of the oracle H are generated in an identical manner to that in $\mathsf { H y b } _ { 1 1 }$ (or in $\mathsf { H y b } _ { 1 2 } )$ . More precisely, for each $\mathsf { G l D } \in \mathcal { H }$ and each $( \mathsf { G I D } , U ) \in \mathcal { Q }$ , ℬ generates $\mathsf { H } ( \mathsf { G } | \mathsf { D } )$ as follows: 

– Case (I) $( \mathsf { G I D } , U ) \in \mathcal { Q }$ and $U \cap \rho ( [ \ell ] ) \neq \emptyset :$ 

1. It first samples ??^GID ← ????−big $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. Next, it samples {︁??^GID,?? }︁??∈??∩??([ℓ]) $\{ \hat { k } _ { \mathrm { G I D } , u } \} _ { u \in U \cap \rho ( [ \ell ] ) }  \chi _ { \mathrm { b i g } } ^ { m } \mathrm { ~ a n d ~ } \{ \tilde { k } _ { \mathrm { G I D } , u } \} _ { u \in U \cap \rho ( [ \ell ] ) }  \chi _ { 2 } .$ ← ????bi g and {︁??˜GID,?? }︁??∈??∩??([ℓ]) 

3. Next, it determines a vector $d \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } }$ such that $d _ { 1 } = 1$ and $\sum _ { j \in [ s _ { \operatorname* { m a x } } ] } M _ { i , j } ^ { \prime } d _ { j } = 0$ for all $i \in \rho ^ { - 1 } ( \mathcal { C } \cup U )$ . 

4. It additionally samples $\{ f _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ satisfying $\begin{array} { r l } { \sum _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } \mathbf { f } _ { j } = } \end{array}$ $\tilde { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } - ( 1 , \hat { t } _ { \mathsf { G I D } } ) R _ { u } ^ { \top } A _ { u } ^ { \top } + \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top }$ for all $u \in U \cap \rho ( [ \ell ] )$ . The well-definedness of this sampling procedure is justified in Lemma 6.8. 

5. It further samples $\{ \pmb { y } _ { j } \} _ { j \in \{ \hat { s } _ { \operatorname* { m a x } } + 1 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ 

6. After that, it generates $\tilde { \pmb { t } } _ { \mathsf { G I D } } \quad $ EnSamplePre $\Big ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } { \pmb y } + { \pmb f } _ { 2 } , \dots , d _ { \hat { s } _ { \mathrm { m a x } } } { \pmb y } +$ $\begin{array} { r } { \pmb { f } _ { \hat { s } _ { \mathrm { m a x } } } , \pmb { y } _ { \hat { s } _ { \mathrm { m a x } } + 1 } , \dotsc , \pmb { y } _ { s _ { \mathrm { m a x } } } ) - ( 1 , \hat { t } _ { \mathsf { G I D } } ) [ \pmb { B } _ { 2 } ^ { \top } | \cdot \cdot \cdot | \pmb { B } _ { s _ { \mathrm { m a x } } } ^ { \top } ]  } \end{array}$ 

7. It provides $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } } + \tilde { t } _ { \mathsf { G } | \mathsf { D } }$ to ??. 

– Case (II) Otherwise: 

1. It samples ??^GID ← ????−big $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ m-1 

2. It provides $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } }$ to ??. 

Generating Secret Keys: The secret key queries of ?? are answered in an identical manner to that in ${ \mathsf { H y b } } _ { 9 }$ (or in $\mathsf { H y b } _ { 1 0 } )$ . More precisely, to answer a secret key query of ?? corresponding to a pair $( \mathsf { G } | \mathsf { D } , U ) \in \mathcal { Q } , \mathcal { B }$ runs the following steps: 

1. It first samples {︁??^GID,?? }︁??∈??∖??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \setminus \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m }$ ← ????big. 

2. Next, it sets $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( \mathsf { G I D } ) )$ . 

3. Then, for all $u \in U \cap \rho ( [ \ell ] )$ , it sets $\mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u } + ( 0 , \tilde { t } _ { \mathsf { G I D } } ) \pmb { R } _ { u } ^ { \top }$ . Note that by the generation strategy for H(GID) described above, we have $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } } + \tilde { t } _ { \mathsf { G } | \mathsf { D } }$ in this case. 

4. Also, for all $u ~ \in ~ U ~ \backslash ~ \rho ( [ \ell ] )$ , it samples $\tilde { k } _ { \mathsf { G I D } , u } \gets$ EnSamplePre $( A _ { u } , T _ { A _ { u } } , \sigma , t _ { \mathsf { G I D } } H _ { u } ^ { \top } \ -$ $\hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ ) and sets $\mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u }$ 

5. It provides $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in U } \mathrm { ~ t o ~ } \mathcal { A } .$ 

Generating the Challenge Ciphertext: This challenge ciphertext is generated in an identical manner to that in ${ \mathsf { H y b } } _ { 9 }$ (or in $\mathsf { H y b } _ { 1 0 } )$ . More precisely, in order to generate the challenge ciphertext, ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $s \gets \mathbb { Z } _ { q } ^ { n } , \{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ , and $\{ \pmb { x } _ { i } \} _ { i \in [ \ell ] }  \mathbb { Z } _ { q } ^ { n }$ 

2. It also samples $\{ e _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathsf { l w e } } ^ { m }$ and $\{ \hat { e } _ { i } \} _ { i \in [ \ell ] }  \chi _ { \mathrm { b i g } } ^ { m } .$ 

3. Next, for all $i \in [ \ell ]$ , it sets 

$$
\boldsymbol {c} _ {i} = \boldsymbol {x} _ {i} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i}
$$

$$
\hat {\boldsymbol {c}} _ {i} = M _ {i, 1} ^ {\prime} \boldsymbol {s} \boldsymbol {B} _ {1} + \sum_ {j \in \{2, \dots , s _ {\max} \}} M _ {i, j} ^ {\prime} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {x} _ {i} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}
$$

4. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\left\{\boldsymbol {c} _ {i} \right\} _ {i \in [ \ell ]}, \left\{\hat {\boldsymbol {c}} _ {i} \right\} _ {i \in [ \ell ]}, \operatorname{MSB} (\boldsymbol {s y} ^ {\top}) \oplus b\right).
$$

Guess: ?? finally outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $b ^ { \prime } = b ,$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with ${ \mathsf { H y b } } _ { 9 }$ (Fig. 6.10) or En $\mathsf { H y b } _ { 1 0 } \ ( \mathrm { F i g . \ 6 . 1 1 } )$ according as the matrices ger while generating the publ $\{ A _ { u } \} _ { u \in N \cap \rho ( [ \ell ] ) } \ \in \ \mathbb { Z } _ { q } ^ { n \times m }$ it obtains from itsuthorities queried by ?? are generated as $( A _ { u } , T _ { A _ { u } } ) \gets \mathsf { E n T r a p G e n } ( 1 ^ { n } , 1 ^ { m } , q )$ for all $u \in \mathcal { N } \cap \rho ( [ \ell ] )$ or $\{ A _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) } $ $\mathbb { Z } _ { q } ^ { n \times m }$ . Hence, it follows that the advantage of ℬ in the EnLTmatrix,??,?? game is at least $| \dot { p _ { A , 9 } } ( \lambda ) - p _ { A , 1 0 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 6.10. ⊓⊔ 

Lemma 6.11: For any adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 1 1 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 1 0 } ( \lambda ) - p _ { A , 1 1 } ( \lambda ) | \leq \mathsf { n e g l } _ { 1 1 } ( \lambda )$ . 

Proof: Let us consider the difference between $\mathsf { H y b } _ { 1 0 }$ and $\mathsf { H y b } _ { 1 1 }$ . The only difference between the two games is with respect to the challenge ciphertext. In particular, while preparing the challenge ciphertext, the components $\{ \hat { c } _ { i } \} _ { i \in [ \ell ] }$ are generated differently in the two games. In $\mathsf { H y b } _ { 1 0 }$ , for all $i \in [ \ell ]$ , the challenger sets $\begin{array} { r } { \hat { c } _ { i } = M _ { i , 1 } ^ { \prime \prime } s B _ { 1 } + \sum _ { j \in \{ 2 , . . . , s _ { \operatorname* { m a x } } \} } M _ { i , j } ^ { \prime } \hat { v } _ { j } B _ { j } - x _ { i } { \cal H } _ { \rho ( i ) } + \hat { e } _ { i } } \end{array}$ , where $\hat { e } _ { i } \gets \chi _ { \mathrm { b i g } } ^ { m } ,$ . In contrast, in $\mathsf { H y b } _ { 1 1 }$ , for all $i \in [ \ell ]$ , it sets $\begin{array} { r } { \hat { c } _ { i } = M _ { i , 1 } ^ { \prime } s \pmb { B } _ { 1 } + \sum _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } M _ { i , j } ^ { \prime } \hat { v } _ { j } \pmb { B } _ { j } - \pmb { x } _ { i } \pmb { H } _ { \rho ( i ) } - } \end{array}$ $e _ { i } { \cal R } _ { \rho ( i ) } + e _ { i } ^ { \prime }$ , where $\pmb { e } _ { i } \gets \chi _ { | \mathsf { w e } } ^ { m } , \pmb { R } _ { \rho ( i ) } \gets \{ - 1 , 1 \} ^ { m \times m }$ , and $e _ { i } ^ { \prime } \gets \chi _ { \mathrm { b i g } } ^ { m }$ . 

Using the smudging lemma, since ${ \hat { B } } \geq m ^ { 3 / 2 } \sigma 2 ^ { \lambda }$ holds, we can argue that there exists a negligible function $\mathsf { n e g l _ { s m u d g e } ( \cdot ) }$ such that for all $\lambda \in \mathbb { N }$ , $m \in \mathbb { N } , \mathsf { S D } ( \mathcal { D } _ { 1 } , \mathcal { D } _ { 2 } ) \leq m \cdot \mathsf { n e g l } _ { \mathsf { s m u d g e } } ( \lambda )$ , where 

$$
\mathcal {D} _ {1} \equiv \left\{\hat {\boldsymbol {e}} _ {i} \mid \hat {\boldsymbol {e}} _ {i} \leftarrow \chi_ {\mathrm{big}} ^ {m} \right\},
$$

$$
\mathcal {D} _ {2} \equiv \left\{- \boldsymbol {e} _ {i} \boldsymbol {R} _ {\rho (i)} + \boldsymbol {e} _ {i} ^ {\prime} \mid \boldsymbol {e} _ {i} \leftarrow \chi_ {\mathrm{lwe}} ^ {m}, \boldsymbol {R} _ {\rho (i)} \leftarrow \{- 1, 1 \} ^ {m \times m}, \boldsymbol {e} _ {i} ^ {\prime} \leftarrow \chi_ {\mathrm{big}} ^ {m} \right\}.
$$

As a result, since the total number of $\hat { c } _ { i }$ components included in the challenge ciphertext is $\ell ,$ it follows that for any $\lambda \in \mathbb { N }$ , 

$$
| p _ {\mathcal {A}, 1 0} (\lambda) - p _ {\mathcal {A}, 1 1} (\lambda) | \leq \ell \cdot m \cdot \mathsf {n e g l} _ {\mathsf {s m u d g e}} (\lambda).
$$

This completes the proof of Lemma 6.11. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-28/8db3bedc-1883-4826-900d-32126edc5c93/b0d2ac2b51e0b14d76da6ffde5284ebc7626e2def336bc2768e8e5fd31f67c9d.jpg)


Lemma 6.12: If the $\mathsf { L W E } _ { n , q , \sigma }$ assumption holds, then for all PPT adversary ??, there exists a negligible function $\mathsf { n e g l } _ { 1 2 } ( \cdot )$ such that for all $\lambda \in \mathbb { N } , | p _ { A , 1 1 } ( \lambda ) - p _ { A , 1 2 } ( \lambda ) | \le \mathsf { n e g l } _ { 1 2 } ( \lambda )$ . 

Proof: Suppose on the contrary, there exists an adversary ?? and a non-negligible function $\eta ( \cdot )$ such that $| p _ { A , 1 1 } ( \lambda ) - p _ { A , 1 2 } ( \lambda ) | \geq \eta ( \lambda )$ for all $\lambda \in \mathbb N$ . Using ?? as a sub-routine, we will construct a reduction algorithm ℬ below such that $\mathsf { A d v } _ { B } ^ { \mathsf { L W E } _ { n , q , \sigma } } ( \lambda ) \geq \eta ( \lambda )$ vLWE??,??,??ℬ (??) ≥ ??(??) for all ?? ∈ ℕ. $\lambda \in \mathbb { N }$ 

Generating the Global Public Parameters: The reduction algorithm ℬ receives $1 ^ { \lambda } , n , q , \sigma$ from its $\mathsf { L W E } _ { n , q , \sigma }$ challenger and proceeds as follows: 

1. It chooses dimension ??, and distributions $\chi _ { \mathsf { l w e } } , \chi _ { 1 } , \chi _ { 2 } , \chi _ { \mathsf { b i g } }$ as described in Section 6. 

2. ℬ uses its $\mathsf { L W E } _ { n , q , \sigma }$ challenger to define the vector $\pmb { y } \in \mathbb { Z } _ { q } ^ { n }$ . ℬ makes a query to its $\mathsf { L W E } _ { n , q , \sigma }$ challenger, and receives back $( \pmb { a } , r )$ , where $\mathbf { \Delta } a \gets \mathbb { Z } _ { q } ^ { n }$ and either $\boldsymbol { r } = \boldsymbol { s } \boldsymbol { a } ^ { \intercal } + \boldsymbol { e }$ mod ?? for some $s  \mathbb { Z } _ { q } ^ { n }$ and $e \gets \mathcal { D } _ { \mathbb { Z } , \sigma } \mathrm { ~ o r ~ } r \gets \mathbb { Z } _ { q }$ . It sets $\mathbf { \mu } _ { y } = \mathbf { \mu } _ { a }$ and $\pmb { B } _ { 1 } = \left\lceil \underset { \pmb { y } ^ { \top } | \widehat { \mathbf { 0 } ^ { \top } | \cdots | \mathbf { 0 } ^ { \top } } } { \overset { m - 1 } { \left. \Vert \mathbf { 0 } ^ { \top } \right. } } \right\rceil$ 

3. Subsequently, it samples $( B ^ { \prime } = \big [ B _ { 2 } ^ { \prime \top } | \cdot \cdot \cdot | B _ { s _ { \operatorname* { m a x } } } ^ { \prime \top } \big ] ^ { \top } , T _ { B ^ { \prime } } ) \gets \mathsf { E n T r a p G e n } ( 1 ^ { n ( s _ { \operatorname* { m a x } } - 1 ) } , 1 ^ { m - 1 } , q )$ such that $\left\{ B _ { j } ^ { \prime } \right\} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} } \in \mathbb { Z } _ { q } ^ { \bar { n } \times ( m - 1 ) }$ ∈ ℤ??×(??−1)?? . 

4. It additionally samples $\{ b _ { j } ^ { \prime } \} _ { j \in \{ 2 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ . And sets $B _ { j } ~ = ~ \big [ B _ { j } ^ { \prime \top } | B _ { j } ^ { \prime } \big ]$ for all $\forall j \in$ $\{ 2 , \dots , s _ { \mathrm { m a x } } \}$ . 

5. It invokes ?? on input $1 ^ { \lambda }$ and the global public parameters 

$$
\mathsf {G P} = \left(n, m, q, s _ {\max}, \chi_ {\mathrm{lwe}}, \chi_ {1}, \chi_ {2}, \chi_ {\mathrm{big}}, \boldsymbol {B} _ {1}\right).
$$

Attacker’s Commitments and Queries: Upon receiving GP, ?? sends the following to $B { \mathrm { : } }$ 

(a) A set $\mathcal { C } \subset A \mathcal { U }$ of corrupt authorities and their respective public keys 

$$
\left\{\mathsf {P K} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {C}},
$$

where $\pmb { A } _ { u } , \pmb { H } _ { u } \in \mathbb { Z } _ { q } ^ { n \times m }$ for all $u \in { \mathcal { C } }$ . 

(b) A set $\mathcal { N } \subset \mathcal { A } \mathcal { U }$ of non-corrupt authorities, i.e., $\mathcal { C } \cap \mathcal { N } = \emptyset$ , for which ?? requests the public keys. 

(c) A set ${ \mathcal { H } } = \{ { \mathsf { G } } | { \mathsf { D } } \}$ of H oracle queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct. 

(d) A set ${ \mathcal { Q } } = \{ ( { \mathsf { G } } { \mathsf { I } } { \mathsf { D } } , U ) \}$ of secret key queries, where each $\mathsf { G l D } \in \mathcal { G T D }$ is distinct and each $U \subset { \mathcal { N } }$ . 

(e) A challenge LSSS access policy $( M , \rho )$ with ${ \cal M } = ( M _ { i , j } ) _ { \ell \times s _ { \mathrm { m a x } } } = \left[ M _ { 1 } ^ { \top } \vert \cdot \cdot \cdot \vert M _ { \ell } ^ { \top } \right] ^ { \top } \in$ $\{ - 1 , 0 , 1 \} ^ { \ell \times s _ { \operatorname* { m a x } } } \subset \mathbb { Z } _ { q } ^ { \ell \times s _ { \operatorname* { m a x } } }$ and $\rho \colon [ \ell ]  \mathcal { C } \cup \mathcal { N }$ subject to the restriction that for each pair $( \mathsf { G } | \mathsf { D } , U ) \in \mathcal { Q } .$ , the rows of ?? having indices in $\rho ^ { - 1 } ( { \mathcal { C } } \cup U )$ must be linearly independent and unauthorized with respect to $( M , \rho )$ . 

Generating Public Keys for Non-corrupt Authorities: In order to generate the public keys for the authorities $u \in \mathcal N .$ , ℬ proceeds as follows: 

1. It applies Lemma 4.2 on the matrix ?? to determine the matrix $M ^ { \prime } = ( M _ { i , j } ^ { \prime } ) _ { \ell \times s _ { \mathrm { m a x } } } \in$ $\mathbb { Z } _ { q } ^ { \ell \times s _ { \mathrm { m a x } } }$ . By Lemma 4.2 we must have $M _ { i , j } ^ { \prime } = 0$ for all $( i , j ) \in \mathcal { C } \times [ \hat { s } _ { \operatorname* { m a x } } ]$ . 

2. Then, it uses its $\mathsf { L W E } _ { n , q , \sigma }$ challenger to define matrices $\{ A _ { u } \} _ { u \in \mathcal { N } \cap \rho ( [ \ell ] ) } \subset \mathbb { Z } _ { q } ^ { n \times m }$ . Let $\mathcal { N } \cap$ $\rho ( [ \ell ] ) = \left\{ u _ { z } \right\} _ { z \in [ | \mathcal { N } \cap \rho ( | \ell | ) | ] } . \ B$ makes $m \left| \mathcal { N } \cap \rho ( [ \ell ] ) \right|$ more queries to its $\mathsf { L W E } _ { n , q , \sigma }$ challenger, and receives back $\left\{ \left( \dot { \mathbf { a } } _ { \iota } , r _ { \iota } \right) \right\}$ }??∈[??|?? ∩??([ℓ])|] $\subset \mathbb { Z } _ { q } ^ { n } \times \mathbb { Z } _ { q } .$ , where for all $\iota \in [ m | \mathcal { N } \cap \rho ( [ \ell ] ) | ]$ , $a _ { \iota } \gets \mathbb { Z } _ { q } ^ { n }$ and either $\boldsymbol { r } _ { \iota } = \boldsymbol { s } \boldsymbol { a } _ { \iota } ^ { \intercal } + \boldsymbol { e } _ { \iota }$ mod ?? for some $s  \mathbb { Z } _ { q } ^ { n }$ and $e _ { \iota } \gets \mathcal { D } _ { \mathbb { Z } , \sigma }$ or $r _ { \iota } \gets \mathbb { Z } _ { q }$ . ℬ sets the matrix $\pmb { A } _ { u _ { z } } = \left( \pmb { a } _ { m ( z - 1 ) + 1 } ^ { \top } | \cdot \cdot \cdot | \pmb { a } _ { m z } ^ { \top } \right) \in \mathbb { Z } _ { q } ^ { n \times m }$ for all $z \in [ | \mathcal { N } \cap \rho ( [ \ell ] ) | ]$ . 

3. It also generates $\{ ( A _ { u } , \dot { T } _ { A _ { u } } ) \} _ { u \in \mathcal { N } \setminus \rho ( [ \ell ] ) } \ ^ { } $ ← EnTra $\mathsf { G e n } ( 1 ^ { n } , 1 ^ { m } , q )$ such that $\{ A _ { u } \} _ { u \in \mathcal { N } \backslash \rho ( [ \ell ] ) } \in$ $\mathbb { Z } _ { q } ^ { n \times m }$ . 

4. Subsequently, it samples $\{ \pmb { R } _ { \pmb { u } } \} _ { \pmb { u } \in \mathcal { N } \cap \varrho ( [ \ell ] ) } \  \ \{ - 1 , 1 \} ^ { m \times m }$ and sets ${ \cal H } _ { u } = M _ { \rho ^ { - 1 } ( u ) , 1 } ^ { \prime } B _ { 1 } +$ $\textstyle \sum _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } B _ { j } + A _ { u } R _ { u }$ for all $u \in \mathcal { N } \cap \rho ( \left[ \ell \right] )$ , where $\hat { s } _ { \operatorname* { m a x } } = s _ { \operatorname* { m a x } } - \left| \rho ^ { - 1 } ( \mathcal { C } ) \right|$ . 

5. It also samples $\{ \pmb { H _ { u } } \} _ { u \in \mathcal { N } \rho ( [ \ell ] ) }  \mathbb { Z } _ { q } ^ { n \times m } .$ 

6. It provides ?? with the authority public keys 

$$
\left\{\mathrm{PK} _ {u} = \left(\boldsymbol {A} _ {u}, \boldsymbol {H} _ {u}\right) \right\} _ {u \in \mathcal {N}}.
$$

Generating the Outputs of the Oracle ??: The outputs of the oracle H are generated in an identical manner to that in $\mathsf { H y b } _ { 1 1 }$ (or in $\mathsf { H y b } _ { 1 2 } )$ . More precisely, for each $\mathsf { G l D } \in \mathcal { H }$ and each $( \mathsf { G I D } , U ) \in \mathcal { Q }$ , ℬ generates $\mathsf { H } ( \mathsf { G } | \mathsf { D } )$ as follows: 

– Case $( \mathrm { I } ) \ ( \mathsf { G } | \mathsf { D } , U ) \in { \mathcal { Q } }$ and $U \cap \rho ( [ \ell ] ) \neq \emptyset \colon$ 

1. It first samples ??^GID ← ????−big $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. Next, it samples {︁??^GID,?? }︁??∈??∩??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) } \gets \chi _ { \mathrm { b i g } } ^ { m } \mathrm { ~ a n d ~ } \left\{ \tilde { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \cap \rho ( [ \ell ] ) } \gets \chi _ { 2 } .$ ← ????bi g and {︁??˜GID,?? }︁??∈??∩??([ℓ]) 

3. Next, it determines a vector $d \in \mathbb { Z } _ { q } ^ { s _ { \operatorname* { m a x } } }$ such that $d _ { 1 } = 1$ and $\sum _ { j \in [ s _ { \operatorname* { m a x } } ] } M _ { i , j } ^ { \prime } d _ { j } = 0$ for all $i \in \rho ^ { - 1 } ( \mathcal { C } \cup U )$ . 

4. It additionally samples $\{ f _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n }$ satisfying $\begin{array} { r l } { \sum _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} } M _ { \rho ^ { - 1 } ( u ) , j } ^ { \prime } \mathbf { f } _ { j } = } \end{array}$ $\tilde { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } - ( 1 , \hat { t } _ { \mathsf { G I D } } ) R _ { u } ^ { \top } A _ { u } ^ { \top } + \hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top }$ for all $u \in U \cap \rho ( [ \ell ] )$ . The well-definedness of this sampling procedure is justified in Lemma 6.8. 

5. It further samples $\{ \pmb { y } _ { j } \} _ { j \in \{ \hat { s } _ { \operatorname* { m a x } } + 1 , \dots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } .$ 

6. Subsequently, it generates ??˜GID ← EnSamplePre $\Big ( B ^ { \prime } , T _ { B ^ { \prime } } , \sigma , ( d _ { 2 } { \pmb y } + { \pmb f } _ { 2 } , \dots , d _ { \hat { s } _ { \mathrm { m a x } } } { \pmb y } +$ $\begin{array} { r } { \pmb { f } _ { \hat { s } _ { \mathrm { m a x } } } , \pmb { y } _ { \hat { s } _ { \mathrm { m a x } } + 1 } , \dotsc , \pmb { y } _ { s _ { \mathrm { m a x } } } ) - ( 1 , \hat { t } _ { \mathbb { G } | \mathbb { D } } ) \left[ \pmb { B } _ { 2 } ^ { \top } | \cdot \cdot \cdot | \pmb { B } _ { s _ { \mathrm { m a x } } } ^ { \top } \right] \bigg ) . } \end{array}$ . 

7. It provides $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } } + \tilde { t } _ { \mathsf { G } | \mathsf { D } }$ to ??. 

– Case (II) Otherwise: 

1. It samples ??^GID ← ????−1big . $\hat { \pmb { t } } _ { \mathsf { G I D } } \gets \chi _ { \mathsf { b i g } } ^ { m - 1 }$ 

2. It provides $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } }$ to ??. 

Generating Secret $\mathbf { K e y s } { \mathrm { : } }$ The secret key queries of ?? are answered in an identical manner to that in $\mathsf { H y b } _ { 1 1 }$ (or in $\mathsf { H y b } _ { 1 2 } )$ . More precisely, to answer a secret key query of ?? corresponding to a pair $( \mathsf { G } | \mathsf { D } , U ) \in \mathcal { Q } .$ , ℬ runs the following steps: 

1. It first samples {︁??^GID,?? }︁??∈??∖??([ℓ]) $\left\{ \hat { k } _ { \mathsf { G I D } , u } \right\} _ { u \in U \setminus \rho ( [ \ell ] ) } \gets \chi _ { \mathsf { b i g } } ^ { m } .$ ← ????big. 

2. Next, it sets $t _ { \mathsf { G I D } } = ( 1 , \mathsf { H } ( \mathsf { G I D } ) )$ . 

3. Then, for all $u \in U \cap \rho ( [ \ell ] )$ , it sets $\mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u } + ( 0 , \tilde { t } _ { \mathsf { G I D } } ) \pmb { R } _ { u } ^ { \top }$ . Note that by the generation strategy for H(GID) described above, we have $\mathsf { H } ( \mathsf { G } | \mathsf { D } ) = \hat { t } _ { \mathsf { G } | \mathsf { D } } + \tilde { t } _ { \mathsf { G } | \mathsf { D } }$ in this case. 

4. Also, for all $u ~ \in ~ U ~ \backslash ~ \rho ( [ \ell ] )$ , it samples $\tilde { k } _ { \mathsf { G I D } , u } ~ \gets$ ← EnSamplePre $( A _ { u } , T _ { A _ { u } } , \sigma , t _ { \mathsf { G I D } } H _ { u } ^ { \top }$ − $\hat { k } _ { \mathsf { G I D } , u } A _ { u } ^ { \top } )$ and sets $\mathsf { S K } _ { \mathsf { G I D } , u } = \hat { k } _ { \mathsf { G I D } , u } + \tilde { k } _ { \mathsf { G I D } , u }$ 

5. It provides $\{ \mathsf { S K } _ { \mathsf { G I D } , u } \} _ { u \in I J }$ to ??. 

Generating the Challenge Ciphertext: In order to generate the challenge ciphertext, ℬ selects a random bit $b \gets \{ 0 , 1 \}$ and proceeds as follows: 

1. It first samples $\{ \widehat { v } _ { j } ^ { \prime } \} _ { j \in \{ 2 , \ldots , \widehat { s } _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } , \{ \widehat { v } _ { j } \} _ { j \in \{ \widehat { s } _ { \operatorname* { m a x } } + 1 , \ldots , s _ { \operatorname* { m a x } } \} }  \mathbb { Z } _ { q } ^ { n } , \{ x _ { i } ^ { \prime } \} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) }  \mathbb { Z } _ { q } ^ { n } .$ and $\{ { \pmb x } _ { i } \} _ { i \in \rho ^ { - 1 } ( { \mathcal C } ) }  \mathbb { Z } _ { q } ^ { \bar { n } } .$ 

2. It also samples $\{ \pmb { e } _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathcal { C } ) }  \chi _ { \mathsf { l w e } } ^ { m } , \{ \hat { \pmb { e } } _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathcal { C } ) }  \chi _ { \mathsf { b i g } } ^ { m } ,$ and $\{ e _ { i } ^ { \prime } \} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) }  \chi _ { \mathrm { b i g } } ^ { m }$ 

3. Then, for all $i \in \rho ^ { - 1 } ( \mathcal { N } )$ , it defines the vector $\mathbf { \nabla } _ { \mathbf { r } _ { i } }$ as $\pmb { r } = ( r _ { m ( z - 1 ) + 1 } , \dots , r _ { m z } ) \in \mathbb { Z } _ { q } ^ { m }$ if $\rho ( i ) = u _ { z } \in \mathcal { N } \cap \rho ( [ \ell ] )$ , where it obtained $\left\{ r _ { \iota } \right\} _ { \iota \in [ m | \mathcal { N } \cap \rho ( [ \ell ] ) | ] }$ from its $\mathsf { L W E } _ { n , q , \sigma }$ challenger while generating the public keys for non-corrupt authorities above, and sets the following: 

$$
\boldsymbol {c} _ {i} = \boldsymbol {x} _ {i} ^ {\prime} \boldsymbol {A} _ {u _ {z}} + \boldsymbol {r} _ {i}
$$

$$
\hat {\boldsymbol {c}} _ {i} = \sum_ {j \in \{2, \dots , \hat {s} _ {\max} \}} M _ {i, j} ^ {\prime} (\hat {\boldsymbol {v}} _ {j} ^ {\prime} - \boldsymbol {x} _ {i} ^ {\prime}) \boldsymbol {B} _ {j} + \sum_ {j \in \{\hat {s} _ {\max} + 1, \dots , s _ {\max} \}} M _ {i, j} ^ {\prime} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {c} _ {i} \boldsymbol {R} _ {\rho (i)} + \boldsymbol {e} _ {i} ^ {\prime}
$$

4. Next, for all $i \in \rho ^ { - 1 } ( \mathcal { C } )$ , it sets 

$$
\boldsymbol {c} _ {i} = \boldsymbol {x} _ {i} \boldsymbol {A} _ {\rho (i)} + \boldsymbol {e} _ {i}
$$

$$
\hat {\boldsymbol {c}} _ {i} = \sum_ {j \in \{\hat {s} _ {\max} + 1, \dots , s _ {\max} \}} M _ {i, j} ^ {\prime} \hat {\boldsymbol {v}} _ {j} \boldsymbol {B} _ {j} - \boldsymbol {x} _ {i} \boldsymbol {H} _ {\rho (i)} + \hat {\boldsymbol {e}} _ {i}
$$

5. It gives ?? the challenge ciphertext 

$$
\mathsf {C T} = \left(\{\boldsymbol {c} _ {i} \} _ {i \in [ \ell ]}, \{\hat {\boldsymbol {c}} _ {i} \} _ {i \in [ \ell ]}, \mathsf {M S B} (r) \oplus b\right),
$$

where it obtained $r \in \mathbb { Z } _ { q }$ from its $\mathsf { L W E } _ { n , q , \sigma }$ challenger while setting up the global public parameters above. 

Guess: ?? finally outputs a guess $b ^ { \prime } \in \{ 0 , 1 \}$ . If $b ^ { \prime } = b$ , ℬ outputs 1. Otherwise, ℬ outputs 0. 

Note that the game simulated by the reduction algorithm ℬ coincides with $\mathsf { H y b } _ { 1 1 } \left( \mathrm { F i g . 6 . 1 2 } \right)$ if the responses $\begin{array} { r } { \Big ( ( \pmb { a } , r ) , \{ ( \pmb { a } _ { \iota } , r _ { \iota } ) \} _ { \iota \in [ m | \mathcal { N } \cap \rho ( [ \ell ] ) | ] } \Big ) \in ( \mathbb { Z } _ { q } ^ { n } \times \mathbb { Z } _ { q } ) ^ { m | \mathcal { N } \cap \rho ( [ \ell ] ) | + 1 } } \end{array}$ it receives from its $\mathsf { L W E } _ { n , q , \sigma }$ challenger are a collection of perfectly distributed LWE samples, i.e. if ?? $ \mathbb { Z } _ { q } ^ { n }$ and $r = s \pmb { a } ^ { \top } + e ,$ , and $a _ { \iota } \gets \mathbb { Z } _ { q } ^ { n }$ and $\boldsymbol { r } _ { \iota } = s \boldsymbol { a } _ { \iota } ^ { \intercal } + \boldsymbol { e } _ { \iota }$ mod ?? for all $\iota \in [ m | \mathcal { N } \cap \rho ( [ \ell ] ) | ]$ for some $s  \mathbb { Z } _ { q } ^ { n }$ and $( e , \{ e _ { \iota } \} _ { \iota \in [ m | N \cap \rho ( [ \ell ] ) | ] } ) \  \ \mathcal { D } _ { \mathbb { Z } , \sigma }$ (which is statistically close to $\widetilde { D } _ { \mathbb { Z } , \sigma } )$ . This is accomplished by ℬ by implicitly setting $\{ \hat { v } _ { j } \} _ { j \in \{ 2 , \dots , \hat { s } _ { \operatorname* { m a x } } \} }$ and $\{ \pmb { x } _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) }$ used in $\mathsf { H y b } _ { 1 1 }$ as $\hat { \pmb { v } } _ { j } = { \pmb { s } } + \hat { \pmb { v } } _ { j } ^ { \prime }$ for all $j ~ \in ~ \{ 2 , \dots , \hat { s } _ { \mathrm { m a x } } \}$ and $\pmb { x } _ { i } = \pmb { s } + \pmb { x } _ { i } ^ { \prime }$ for all $i \in \rho ^ { - 1 } ( \mathcal { N } )$ while simulating the ciphertext components $\left( \left\{ c _ { i } \right\} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) } , \left\{ \hat { c } _ { i } \right\} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) } \right)$ . Further, the ciphertext components $\{ \hat { c } _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathcal { C } ) }$ are perfectly simulated as those in $\mathsf { H y b } _ { 1 1 }$ by ℬ in this case since according to Lemma 4.2, $M _ { i , j } ^ { \prime } = 0$ for all $( i , j ) \in \rho ^ { - 1 } ( \mathcal { C } ) \times [ \hat { s } _ { \mathrm { m a x } } ]$ . On the other hand, the game simulated by ℬ above coincides with $\mathsf { H y b } _ { 1 2 }$ (Fig. 6.13) if the responses $\begin{array} { r } { \left( ( \boldsymbol { a } , \boldsymbol { r } ) , \{ ( \boldsymbol { a } _ { \iota } , \boldsymbol { r } _ { \iota } ) \} _ { \iota \in [ m | \mathcal { N } \cap \rho ( [ \ell ] ) | ] } \right) \in ( \mathbb { Z } _ { q } ^ { n } \times \mathbb { Z } _ { q } ) ^ { m | \mathcal { N } \cap \rho ( [ \ell ] ) | + 1 } } \end{array}$ of its $\mathsf { L W E } _ { n , q , \sigma }$ challenger are uniformly random. The ciphertext components $\{ c _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) }$ are perfectly simulated to those in $\mathsf { H y b } _ { 1 2 }$ by ℬ since $\rho$ is injective and $\{ r _ { i } \} _ { i \in \rho ^ { - 1 } ( \mathcal { N } ) }$ as defined by ℬ in the simulation above are uniformly and independently distributed over $\mathbb { Z } _ { q } ^ { \dot { m } }$ in this case. Also, observe that since $r \gets \mathbb { Z } _ { q }$ in this case, ${ \mathsf { M S B } } ( r ) \oplus b$ is distributed identically to ${ \mathsf { M S B } } ( \tau )$ with $\tau  \mathbb { Z } _ { q }$ . Finally, it is straightforward to observe that all the other ciphertext components are generated identically to those in $\mathsf { H y b } _ { 1 2 }$ by ℬ in this case. Hence, it follows that the advantage of ℬ in solving the $\mathsf { L W E } _ { n , q , \sigma }$ problem is at least $| p _ { A , 1 1 } ( \lambda ) - p _ { A , 1 2 } ( \lambda ) | \geq \eta ( \lambda )$ . This completes the proof of Lemma 6.12. ⊓⊔ 

# References



ABB10a. Shweta Agrawal, Dan Boneh, and Xavier Boyen. Efficient lattice (H)IBE in the standard model. In Advances in Cryptology - EUROCRYPT, pages 553–572, 2010. 





ABB10b. Shweta Agrawal, Dan Boneh, and Xavier Boyen. Lattice basis delegation in fixed dimension and shorter-ciphertext hierarchical IBE. In Advances in Cryptology - CRYPTO, pages 98–115, 2010. 





ABGW17. Miguel Ambrona, Gilles Barthe, Romain Gay, and Hoeteck Wee. Attribute-based encryption in the generic group model: Automated proofs and new constructions. In Conference on Computer and Communications Security - CCS, pages 647–664. ACM, 2017. 





ABN+21. Shweta Agrawal, Rajarshi Biswas, Ryo Nishimaki, Keita Xagawa, Xiang Xie, and Shota Yamada. Cryptanalysis of boyen’s attribute-based encryption scheme in TCC 2013. Cryptology ePrint Archive, Report 2021/505, 2021. 





AFV11. Shweta Agrawal, David Mandell Freeman, and Vinod Vaikuntanathan. Functional encryption for inner product predicates from learning with errors. In Advances in Cryptology - ASIACRYPT, pages 21–40, 2011. 





Ajt99. Miklós Ajtai. Generating hard instances of the short basis problem. In International Colloquium on Automata, Languages and Programming - ICALP, volume 1644 of Lecture Notes in Computer Science, pages 1–9. Springer, 1999. 





AJW11. Gilad Asharov, Abhishek Jain, and Daniel Wichs. Multiparty computation with low communication, computation and interaction via threshold FHE. IACR Cryptology ePrint Archive, 2011:613, 2011. 





AMY19. Shweta Agrawal, Monosij Maitra, and Shota Yamada. Attribute based encryption (and more) for nondeterministic finite automata from LWE. In Advances in Cryptology - CRYPTO, pages 765–797, 2019. 





Att14. Nuttapong Attrapadung. Dual system encryption via doubly selective security: Framework, fully secure functional encryption for regular languages, and more. In Advances in Cryptology - EURO-CRYPT, pages 557–577, 2014. 





Att16. Nuttapong Attrapadung. Dual system encryption framework in prime-order groups via computational pair encodings. In Advances in Cryptology - ASIACRYPT, pages 591–623, 2016. 





Att19. Nuttapong Attrapadung. Unbounded dynamic predicate compositions in attribute-based encryption. In Advances in Cryptology - EUROCRYPT, pages 34–67, 2019. 





AWY20. Shweta Agrawal, Daniel Wichs, and Shota Yamada. Optimal broadcast encryption from LWE and pairings in the standard model. In Theory of Cryptography - TCC, pages 149–178, 2020. 





AY20a. Shweta Agrawal and Shota Yamada. CP-ABE for circuits (and more) in the symmetric key setting. In Theory of Cryptography - TCC, pages 117–148, 2020. 





AY20b. Shweta Agrawal and Shota Yamada. Optimal broadcast encryption from pairings and LWE. In Advances in Cryptology - EUROCRYPT, pages 13–43, 2020. 





BGG+14. Dan Boneh, Craig Gentry, Sergey Gorbunov, Shai Halevi, Valeria Nikolaenko, Gil Segev, Vinod Vaikuntanathan, and Dhinakaran Vinayagamurthy. Fully key-homomorphic encryption, arithmetic circuit ABE and compact garbled circuits. In Advances in Cryptology - EUROCRYPT, pages 533– 556, 2014. 





BGG+18. Dan Boneh, Rosario Gennaro, Steven Goldfeder, Aayush Jain, Sam Kim, Peter M. R. Rasmussen, and Amit Sahai. Threshold cryptosystems from threshold fully homomorphic encryption. In Advances in Cryptology - CRYPTO 2018, pages 565–596. Springer, 2018. 





BL88. Josh Cohen Benaloh and Jerry Leichter. Generalized secret sharing and monotone functions. In Advances in Cryptology - CRYPTO, pages 27–35, 1988. 





BLP+13. Zvika Brakerski, Adeline Langlois, Chris Peikert, Oded Regev, and Damien Stehlé. Classical hardness of learning with errors. In Symposium on Theory of Computing - STOC, pages 575–584. ACM, 2013. 





Boy13. Xavier Boyen. Attribute-based functional encryption on lattices. In Theory of Cryptography Conference - TCC, pages 122–142, 2013. 





BSW07. John Bethencourt, Amit Sahai, and Brent Waters. Ciphertext-policy attribute-based encryption. In Symposium on Security and Privacy - S&P, pages 321–334, 2007. 





BV16. Zvika Brakerski and Vinod Vaikuntanathan. Circuit-ABE from LWE: unbounded attributes and semi-adaptive security. In Advances in Cryptology - CRYPTO, pages 363–384, 2016. 





BV20. Zvika Brakerski and Vinod Vaikuntanathan. Lattice-inspired broadcast encryption and succinct ciphertext-policy ABE. IACR Cryptology ePrint Archive, 2020:191, 2020. 





CC09. Melissa Chase and Sherman S. M. Chow. Improving privacy and security in multi-authority attributebased encryption. In Conference on Computer and Communications Security - CCS, pages 121–130. ACM, 2009. 





CGKW18. Jie Chen, Junqing Gong, Lucas Kowalczyk, and Hoeteck Wee. Unbounded ABE via bilinear entropy expansion, revisited. In Advances in Cryptology - EUROCRYPT, pages 503–534, 2018. 





CGW15. Jie Chen, Romain Gay, and Hoeteck Wee. Improved dual system ABE in prime-order groups via predicate encodings. In Advances in Cryptology - EUROCRYPT, pages 595–624, 2015. 





Cha07. Melissa Chase. Multi-authority attribute based encryption. In Theory of Cryptography Conference - TCC, pages 515–534, 2007. 





CHKP10. David Cash, Dennis Hofheinz, Eike Kiltz, and Chris Peikert. Bonsai trees, or how to delegate a lattice basis. In Advances in Cryptology - EUROCRYPT, pages 523–552, 2010. 





DH76. Whitfield Diffie and Martin E. Hellman. New directions in cryptography. IEEE Transactions of Information Theory, 22(6):644–654, 1976. 





Gam85. Taher El Gamal. A public key cryptosystem and a signature scheme based on discrete logarithms. IEEE Transactions of Information Theory, 31(4):469–472, 1985. 





GGH+13. Sanjam Garg, Craig Gentry, Shai Halevi, Amit Sahai, and Brent Waters. Attribute-based encryption for circuits from multilinear maps. In Advances in Cryptology - CRYPTO, pages 479–499, 2013. 





GGH15. Craig Gentry, Sergey Gorbunov, and Shai Halevi. Graph-induced multilinear maps from lattices. In Theory of Cryptography Conference - TCC, pages 498–527, 2015. 





GKW17. Rishab Goyal, Venkata Koppula, and Brent Waters. Lockable obfuscation. In Symposium on Foundations of Computer Science - FOCS, pages 612–621, 2017. 





GKW18. Rishab Goyal, Venkata Koppula, and Brent Waters. Collusion resistant traitor tracing from learning with errors. In Symposium on Theory of Computing - STOC, pages 660–670. ACM, 2018. 





GPSW06. Vipul Goyal, Omkant Pandey, Amit Sahai, and Brent Waters. Attribute-based encryption for finegrained access control of encrypted data. In Conference on Computer and Communications Security - CCS, pages 89–98. ACM, 2006. 





GPV08. Craig Gentry, Chris Peikert, and Vinod Vaikuntanathan. Trapdoors for hard lattices and new cryptographic constructions. In Symposium on Theory of Computing - STOC, pages 197–206. ACM, 2008. 





GSW13. Craig Gentry, Amit Sahai, and Brent Waters. Homomorphic encryption from learning with errors: Conceptually-simpler, asymptotically-faster, attribute-based. In Advances in Cryptology - CRYPTO, Lecture Notes in Computer Science, pages 75–92, 2013. 





GV15. Sergey Gorbunov and Dhinakaran Vinayagamurthy. Riding on asymmetry: Efficient ABE for branching programs. In Advances in Cryptology - ASIACRYPT, pages 550–574, 2015. 





GVW13. Sergey Gorbunov, Vinod Vaikuntanathan, and Hoeteck Wee. Attribute-based encryption for circuits. In Symposium on Theory of Computing - STOC, pages 545–554. ACM, 2013. 





GW20. Junqing Gong and Hoeteck Wee. Adaptively secure ABE for DFA from k-lin and more. In Advances in Cryptology - EUROCRYPT, pages 278–308, 2020. 





GWW19. Junqing Gong, Brent Waters, and Hoeteck Wee. ABE for DFA from k-lin. In Advances in Cryptology - CRYPTO, pages 732–764, 2019. 





Kim19. Sam Kim. Multi-authority attribute-based encryption from LWE in the OT model. IACR Cryptology ePrint Archive, 2019:280, 2019. 





KW93. Mauricio Karchmer and Avi Wigderson. On span programs. In Structure in Complexity Theory Conference 1993, pages 102–111, 1993. 





KW19. Lucas Kowalczyk and Hoeteck Wee. Compact adaptively secure ABE for ????1 from k-lin. In Advances in Cryptology - EUROCRYPT, pages 3–33, 2019. 





LCLS08. Huang Lin, Zhenfu Cao, Xiaohui Liang, and Jun Shao. Secure threshold multi authority attribute based encryption without a central authority. In Progress in Cryptology - INDOCRYPT, pages 426– 436, 2008. 





LL20. Huijia Lin and Ji Luo. Compact adaptively secure ABE from k-lin: Beyond ????1 and towards NL. In Advances in Cryptology - EUROCRYPT, pages 247–277, 2020. 





LOS+10. Allison B. Lewko, Tatsuaki Okamoto, Amit Sahai, Katsuyuki Takashima, and Brent Waters. Fully secure functional encryption: Attribute-based encryption and (hierarchical) inner product encryption. In Advances in Cryptology - EUROCRYPT, pages 62–91, 2010. 





LW10. Allison B. Lewko and Brent Waters. New techniques for dual system encryption and fully secure HIBE with short ciphertexts. In Theory of Cryptography Conference - TCC, pages 455–479, 2010. 





LW11a. Allison B. Lewko and Brent Waters. Decentralizing attribute-based encryption. In Advances in Cryptology - EUROCRYPT, pages 568–588, 2011. 





LW11b. Allison B. Lewko and Brent Waters. Unbounded HIBE and attribute-based encryption. In Advances in Cryptology - EUROCRYPT, pages 547–567, 2011. 





LW12. Allison B. Lewko and Brent Waters. New proof methods for attribute-based encryption: Achieving full security through selective techniques. In Advances in Cryptology - CRYPTO, pages 180–198, 2012. 





MKE08. Sascha Müller, Stefan Katzenbeisser, and Claudia Eckert. Distributed attribute-based encryption. In International Conference on Information Security and Cryptology - ICISC, pages 20–36, 2008. 





MKE09. Sascha Müller, Stefan Katzenbeisser, and Claudia Eckert. On multi-authority ciphertext-policy attribute-based encryption. Bulletin of the Korean Mathematical Society, 46:803–819, 07 2009. 





MP12. Daniele Micciancio and Chris Peikert. Trapdoors for lattices: Simpler, tighter, faster, smaller. In Advances in Cryptology - EUROCRYPT, pages 700–718, 2012. 





MP13. Daniele Micciancio and Chris Peikert. Hardness of SIS and LWE with small parameters. In Advances in Cryptology - CRYPTO, pages 21–39, 2013. 





MR04. Daniele Micciancio and Oded Regev. Worst-case to average-case reductions based on gaussian measures. In Symposium on Foundations of Computer Science - FOCS 2004, pages 372–381, 2004. 





MR07. Daniele Micciancio and Oded Regev. Worst-case to average-case reductions based on gaussian measures. SIAM Journal on Computing, 37(1):267–302, 2007. 





OSW07. Rafail Ostrovsky, Amit Sahai, and Brent Waters. Attribute-based encryption with non-monotonic access structures. In Conference on Computer and Communications Security - CCS, pages 195–203. ACM, 2007. 





OT10. Tatsuaki Okamoto and Katsuyuki Takashima. Fully secure functional encryption with general relations from the decisional linear assumption. In Advances in Cryptology - CRYPTO, pages 191–208, 2010. 





OT12. Tatsuaki Okamoto and Katsuyuki Takashima. Fully secure unbounded inner-product and attributebased encryption. In Advances in Cryptology - ASIACRYPT, pages 349–366, 2012. 





Pei09. Chris Peikert. Public-key cryptosystems from the worst-case shortest vector problem: extended abstract. In Symposium on Theory of Computing - STOC, pages 333–342. ACM, 2009. 





Reg05. Oded Regev. On lattices, learning with errors, random linear codes, and cryptography. In Symposium on Theory of Computing - STOC, pages 84–93. ACM, 2005. 





RSA78. Ronald L. Rivest, Adi Shamir, and Leonard M. Adleman. A method for obtaining digital signatures and public-key cryptosystems. Communications of the ACM, 21(2):120–126, 1978. 





RW15. Yannis Rouselakis and Brent Waters. Efficient statically-secure large-universe multi-authority attribute-based encryption. In Financial Cryptography and Data Security - FC, pages 315–332, 2015. 





Sho94. Peter W. Shor. Algorithms for quantum computation: Discrete logarithms and factoring. In Symposium on Foundations of Computer Science - FOCS 1994, pages 124–134, 1994. 





SW05. Amit Sahai and Brent Waters. Fuzzy identity-based encryption. In Advances in Cryptology - EURO-CRYPT, pages 457–473, 2005. 





Tsa19. Rotem Tsabary. Fully secure attribute-based encryption for t-CNF from LWE. In Advances in Cryptology - CRYPTO, pages 62–85, 2019. 





Wat09. Brent Waters. Dual system encryption: Realizing fully secure IBE and HIBE under simple assumptions. In Advances in Cryptology - CRYPTO, pages 619–636, 2009. 





Wat11. Brent Waters. Ciphertext-policy attribute-based encryption: An expressive, efficient, and provably secure realization. In Public Key Cryptography - PKC, pages 53–70, 2011. 





Wat12. Brent Waters. Functional encryption for regular languages. In Advances in Cryptology - CRYPTO, pages 218–235, 2012. 





Wee14. Hoeteck Wee. Dual system encryption via predicate encodings. In Theory of Cryptography Conference - TCC, pages 616–637, 2014. 





WFL19. Zhedong Wang, Xiong Fan, and Feng-Hao Liu. FE for inner products and its application to decentralized ABE. In Public-Key Cryptography - PKC, pages 97–127, 2019. 

