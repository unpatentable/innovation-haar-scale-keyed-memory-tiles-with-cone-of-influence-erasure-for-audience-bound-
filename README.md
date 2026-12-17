# Haar Scale-Keyed Memory Tiles with Cone-of-Influence Erasure for Audience-Bound AI Agents

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Privacy-Preserving Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=privacy-preserving-technologies)

---

### Why We Invented This Technology
The PiSAs benchmark (arXiv 2607.05318, July 2026) found that persistent memory in multi-user AI agent systems becomes a lasting leak route that instructions alone do not fully close. The 'Always-On Agents' survey (arXiv 2606.30306, June 2026) found that scoping and enforcement mechanisms lag far behind documented attacks, and the 'Mnemonic Sovereignty' survey (arXiv 2604.16548, April 2026) notes that people often do not notice what is retained about them. Those who suffer are people who confide health conditions, sexuality, immigration status, debts or abuse to memory-bearing assistants that are then used by, or act towards, someone else: a family member on a shared phone, an employer, a caseworker, or another agent. My estimate, not a searched figure, is that this touches hundreds of millions of assistant users, with the deepest harm (outing, violence, job loss, deportation risk) falling on a much smaller group in shared-device households and dependent relationships; none of the studies found examines these users specifically. The problem is newly addressable because 2026 work gives measurable contextual-integrity benchmarks (PiSAs; Loose Lips, arXiv 2610.14071, October 2026) and early architectural proposals such as audience boundaries enforced before context assembly (arXiv 2608.17148, August 2026), so memory privacy can now be engineered and tested rather than left to the model's discretion. If nothing changes, memory defaults will be fixed across consumer assistants before any enforceable audience guarantee exists.

### The Innovation
## Abstract
This layer stores an assistant's long-term memory as integer Haar wavelet coefficients of sparse "atom-activation" time series, one signal per attested disclosure audience, instead of as records or model-written summaries. Each time-scale tile is encrypted under a key that never leaves the participants' own hardware tokens. An agent session therefore receives memory only at the scales, and for the audiences, that the physically present tokens unlock. Because the transform is linear, any disclosure touches exactly J+1 tiles per atom. Erasing it is an exact subtraction along that cone of influence, publicly checkable through homomorphic commitments. A time-scale scalogram serves as the user's map, scope control and erase surface.

## Background & Prior Work
From recall, assistant memory products and frameworks (ChatGPT memory, Mem0, Letta/MemGPT, Zep) keep text records plus model-written summaries, filtered at retrieval by access lists or model judgement. Search found that the GateMem benchmark reports every tested baseline failing at least one of utility, access control or forgetting, and that it leaves physical erasure out of scope. The Always-On Agents survey flags deletion propagation into derived copies as unsolved. Two 2026 arXiv papers (2608.17148, 2609.36373) address audience boundaries for agent memory. I retrieved them by title only and did not review their methods.

Separately, Engel and Eibl encrypt wavelet subbands of smart-meter load profiles under per-resolution keys, and Privelet (recall) applies Haar transforms to differential privacy. I found no work that represents agent memory as time-scale coefficients. That representation is what enables exact derived-data erasure, scale-bound audiences and presence-conditioned unlocking here.

## Competitive Landscape & Strategic Edge
Platform vendors (OpenAI, Google, Amazon, Apple, Microsoft) and memory-layer startups compete on recall quality; privacy is delivered as account-level toggles and item deletion. Voice-profile gating on smart speakers relies on speaker recognition, a classifier judgement. The blind spot is the summary: once a model consolidates raw memories, the influence of one disclosure cannot be located, so neither scoping nor erasure can be proven. Academic work concentrates on policy engines in front of unchanged text stores. This design makes the stored object a linear, addressable, keyed coefficient lattice. Scope, fading and erasure become arithmetic and key operations that a user's own token enforces, independent of vendor, model or account administrator.

## Core Concept
Three assumptions are inverted:
- **Storage:** memory is numbers the model never sees until rendered, not text that a model filters.
- **Custody:** the audience carries the keys, and the agent is amnesiac without them.
- **Erasure:** forgetting is arithmetic subtraction, not record deletion.

**Representation.** A public, hash-versioned codebook holds K = 2^14 to 2^16 canonical "atoms" (short statements such as "follows a vegetarian diet"), each tagged with a domain g (health, work, household, finance). At write time an encoder maps a disclosure to at most m = 4 atoms. Time is binned at Δ = 1 h, and an epoch has N = 2^J bins (J = 13, about 341 days). For audience roster R and atom a, x[n] ∈ {0,1} marks whether a was disclosed in bin n. The layer stores only integer Haar coefficients:
- the root S = Σx[n];
- for j = 1…J, D(j,k) = (sum over the left half of I(j,k)) − (sum over the right half), where I(j,k) = [k·2^j, (k+1)·2^j).

Block sums refine exactly: S(j−1,2k) = (S(j,k)+D(j,k))/2 and S(j−1,2k+1) = (S(j,k)−D(j,k))/2. The verbatim utterance (up to 1 kB) is a separate encrypted "parcel" attached to the scale-0 leaf.

**Scale-keyed tiles.** For each (R, g, j, epoch), roster members' secure elements (phone or watch) hold an independent 256-bit level secret, distributed among members with HPKE (RFC 9180). A tile key is the output of a GGM puncturable PRF on (a, k, version) and encrypts the coefficient with AES-256-GCM. The store is a "dark hub": it holds ciphertexts under pseudonymous addresses HMAC(a‖j‖k), one Pedersen commitment per tile, and no keys. Levels are independent, so coarse levels reveal nothing finer. Reading at floor f (blocks of 2^f hours) requires the root and all levels j > f. Fading is built in: level j is punctured after TTL_j = T0·2^j (default T0 = 30 days), so verbatim detail expires first and memory decays toward gist.

**Last-mile synthesis.** A session roster P is formed by tokens within UWB (IEEE 802.15.4z) or BLE range, each signing a fresh nonce and listing the tokens it hears. Each token independently releases keys only if P ⊆ R, and only levels above the floor of the endpoint class:
- personal endpoint: f = 0, including parcels;
- shared speaker or display: f = 5 by default (32 h blocks);
- unattested endpoint: nothing.

The inverse transform stops at f inside a token-side synthesizer that emits deterministic template lines ("follows a vegetarian diet, active in 14 of the last 26 weeks"). Only these lines enter the model's context. Finer detail requested on a shared device is routed to the owner's phone or earbud, as a parcel-locker pickup replaces doorstep delivery. New memories are stamped with P. Since context contains only tiles with R ⊇ P, information flows only to equal or narrower audiences. Every key release appends a token-signed proof-of-delivery receipt (tile pseudonym, level, P, endpoint, time) to members' ledgers.

**Recurrence-gated forwarding.** Audiences outside R (an employer's agent, a clinic, another assistant) never receive keys. For an owner-defined rule (R, domain mask, floor f, epochs, recipient B), the owner's token acts as a cross-dock when each level-f block closes:
1. It computes S(f,k).
2. It adds discrete Laplace noise of scale m/ε, derived from a PRF so repeated reads cannot average it away.
3. It forwards the atom, HPKE-encrypted to B, only if the noisy count reaches τ and the active hours span at least w distinct days.

Worked example: f = 9 (about 21 days), m = 4, ε = 2, δ = 10^-4 gives τ on the order of 1 + (m/ε)·ln(1/2δ) ≈ 18 distinct hours. The exact constants need formal analysis. A one-off disclosure contributes one hour and cannot cross, except with probability on the order of δ, whatever any model infers about its sensitivity. Free text never crosses; only codebook atoms do.

**Cone-of-influence erasure.** A change δ_e at bin n alters exactly J+1 coefficients per atom: S by δ_e, and D(j, ⌊n/2^j⌋) by +δ_e if bit j−1 of n is 0, else −δ_e. At write time the owner receives a commitment c_e = g^δ_e·h^r. A public append-only Merkle log (in the style of RFC 9162) shows each cone tile's commitment multiplied by c_e^(±1). To erase, the token:
1. recomputes the bin and publishes the inverse updates;
2. re-encrypts the m(J+1) = 56 tiles under a new version;
3. punctures the old tile keys and the parcel key.

Anyone can check from the log that each tile commitment equals what it would be had the event never been written, without learning values. Any reader checks that decrypted values open the commitments. Forwarded blocks inside the cone (at most J−f+1 per rule) are recomputed, and the delivery ledger shows exactly which were already collected.

**Scalogram interface.** Time runs horizontally and scale (hour to year) vertically. Tiles are coloured by the audiences holding live keys and carry delivery badges. Tapping a tile lists its atoms and parcels and offers erase or re-scope.

## Physics & Logical Feasibility
The integer Haar transform is lossless and its inverse uses only additions and exact halvings. The J+1 cone size follows from dyadic nesting: each bin lies in exactly one interval per scale. Pedersen commitments are additively homomorphic, perfectly hiding, and binding under the discrete-logarithm assumption, so the subtraction proofs are sound. Erasure costs 56 elliptic-curve multiplications, which should take milliseconds on a phone (estimate). At 50 disclosures per day the upper bound is about 1.0×10^6 tile updates per year, roughly 0.1 GB at about 100 bytes per tile (estimate).

Critical assumptions:
- Secure elements resist key extraction.
- Tokenless bystanders cannot be detected, which is why shared endpoints default to a coarse floor.
- Rendered lines are plaintext during inference, so provider-side confidentiality needs on-device or attested-enclave inference.
- Recipients can copy what was already delivered; the ledger exposes this and cannot undo it.

## Implementation Readiness & Key Constraints
All components exist: AES-GCM, HPKE, GGM trees, Pedersen commitments on standard curves, Merkle transparency logs, platform secure elements, and UWB/BLE ranging.

Roadmap (estimate):
- **Months 0–6:** reference library (transform, key ladder, commitment log) and a codebook of about 16k atoms.
- **Months 6–12:** phone and watch token apps, roster protocol, and an adapter exposing the synthesizer as a memory tool to agent frameworks.
- **Months 12–24:** external cryptographic audit, usability studies of the scalogram with advocacy organisations, and shared-device pilots.

A team of about twelve for two years, plus audits, fits within roughly $6–8M (estimate).

The main dependencies are codebook coverage across languages, token loss and recovery without reintroducing a custodial key, and roster latency on low-power wearables.

## Utility & Purpose
A person who confides in an assistant on a family tablet, shared account or workplace deployment gets guarantees that do not depend on the model behaving. Another user without the owner's token meets an amnesiac agent, and an account administrator sees only ciphertext. An institution's agent learns only recurrent, domain-masked atoms the owner chose to forward. The owner can see what is held at each time scale and who collected it, and can erase any piece with a publicly checkable receipt. Immediate beneficiaries include survivors of domestic abuse, adolescents on family devices, patients, employees using employer-provisioned assistants, and carers sharing devices with those they support.

## Potential Applications & Impact
Applications include household speakers and displays, in-car assistants, shared clinical and classroom terminals, enterprise copilots whose memory spans personal and corporate contexts, and agent-to-agent delegation where a scheduling or benefits agent needs only stable preferences. Developers gain a drop-in memory layer whose privacy properties can be stated as parameters (floor, threshold, lifetime per scale) and tested mechanically.

More broadly, treating memory as a linear time-scale signal gives regulators a concrete definition of erasure for derived data, and benchmark designers a physical-erasure target that interface-level tests omit. It also suggests the same lattice for other longitudinal personal data, such as wearables, browsing and location, where audience and time scale are natural axes of consent.

## Market/Adoption Feasibility (If Applicable)
Marginal cost is low. Storage is small, cryptography is commodity, and users already carry the tokens. Adoption barriers are the loss of rich free-text recall across audiences, the need for a personal token, and vendor reluctance to give up server-side memory access. Enablers are regulatory pressure on erasure and children's data, enterprise demand for separating personal from corporate context, and open agent-tool interfaces that let a third-party memory layer plug into several assistants. Open publication lets advocacy groups and smaller vendors ship it without licensing, and lets auditors verify one shared reference implementation.

## Risk & Counterarguments
- **Coercion:** an abuser may force a token unlock. Existing duress-PIN and decoy-view techniques mitigate this but do not solve it.
- **Tokenless listeners:** they defeat roster checks; the coarse floors limit exposure without eliminating it.
- **Encoder errors:** mislabelled atoms cannot break the recurrence or erasure bounds but reduce usefulness.
- **Codebook limits:** a fixed codebook loses nuance.
- **Persistent topics:** a sensitive topic discussed repeatedly will pass a recurrence gate if the owner has forwarded its domain.
- **Metadata:** update timing is visible to the hub.
- **Shared rosters:** erasure depends on other members' tokens honouring punctures.
- **Token loss:** losing the token loses the memory.
- **Regulation:** acceptance of key destruction as erasure varies by jurisdiction.

## Open Questions & Future Research Directions
- A formal differential-privacy proof of the gate with thresholding and multi-atom events.
- Codebook construction, multilingual coverage and versioned migration.
- Whether overlapping wavelets give smoother renderings worth their larger cones; Haar has the smallest.
- Speaker attribution within multi-person rosters, and unilateral erasure in co-owned signals.
- Wavelet coherence between forwarded tiles and an agent's later outputs as an empirical leakage audit across lags.
- Threshold-shared recovery that keeps hubs keyless.
- Usability of scalograms for at-risk users, which has not been studied.
- Standardising receipt and log formats for cross-vendor verification.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is [Engel and Eibl's per-resolution wavelet keys for smart-meter data](https://www.en-trust.at/papers/Engel17a.pdf). Their published hierarchy lets a finer-resolution key derive coarser ones, and it targets load curves, not symbolic memory. Audience-bound authorization for agent memory is being published ([arXiv 2609.36373](https://arxiv.org/pdf/2609.36373), [arXiv 2608.17148](https://arxiv.org/pdf/2608.17148)), so audience binding itself is not claimed.

What is new:
- agent memory stored as integer Haar coefficients of atom-activation signals;
- erasure by cone-of-influence subtraction with commitment-log proofs;
- presence-roster-conditioned key release with endpoint-specific scale floors;
- recurrence-gated forwarding of coarse blocks;
- independent, puncturable level secrets with scale-proportional lifetimes.

## References & Prior Art Checks
Found by search:
- Engel, Eibl, "Wavelet-Based Multiresolution Smart Meter Privacy", IEEE Trans. Smart Grid, 2017: https://www.en-trust.at/papers/Engel17a.pdf
- "Multi-resolution privacy-enhancing technologies for smart metering", EURASIP JIS, 2017: https://link.springer.com/article/10.1186/s13635-017-0058-3
- GateMem: https://arxiv.org/pdf/2606.18829
- Always-On Agents survey: https://arxiv.org/html/2606.30306v1
- arXiv 2609.36373 and 2608.17148 (titles only): https://arxiv.org/pdf/2609.36373, https://arxiv.org/pdf/2608.17148

From recall: Xiao, Wang, Gehrke, "Privelet" (ICDE 2010); Pedersen (CRYPTO 1991); Goldreich, Goldwasser, Micali (1986); RFC 9180; RFC 9162; ISO/IEC 15444-8 (JPSEC).

**Prior art searched:**
1. "wavelet multiresolution encryption LLM agent memory privacy per-audience keys time-scale coefficients". Used: Engel and Eibl; the EURASIP follow-up; arXiv 2609.36373. No result combined wavelets with agent memory.
2. "Engel Eibl wavelet-based multiresolution smart meter privacy hierarchical keys different resolutions". Used: Engel and Eibl (per-level keys, hierarchical keying); mention of Peer, Engel, Wicker (2014) on hierarchical key management.
3. "LLM agent persistent memory multi-user shared device access control cryptographic erasure contextual integrity memory leakage". Used: GateMem; Always-On Agents survey; arXiv 2608.17148 and 2609.36373 by title. Nothing returned covered cryptographic erasure or shared physical devices for agent memory.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/haar-scale-keyed-memory-tiles-with-cone-of-influence-erasure-for-audience-bound-ai-agents)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-haar-scale-keyed-memory-tiles-with-cone-of-influence-erasure-for-audience-bound-ai-agents)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-haar-scale-keyed-memory-tiles-with-cone-of-influence-erasure-for-audience-bound-ai-agents)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Haar-Scale-Keyed-Memory-Tiles-with-Cone-of-Influence-Erasure-for-Audience-Bound-AI-Agents.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Haar-Scale-Keyed-Memory-Tiles-with-Cone-of-Influence-Erasure-for-Audie.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Haar-Scale-Keyed-Memory-Tiles-with-Cone-of-Influence-Erasure-for-Aud.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/bYbHuuVfvMTyRK_lEmvjTvh2VEEx0nu3m3aOAGM9nCo)
- [View Implementation Guide on Arweave](https://arweave.net/9WyTbY3V-3oR3ZSjd_lWVXikf6seMyBxVM51PssIhOU)

**Suggested Citation:**
> Unpatentable.org (2026). *Haar Scale-Keyed Memory Tiles with Cone-of-Influence Erasure for Audience-Bound AI Agents.* Defensive Publication Series.
> https://unpatentable.org/innovation/haar-scale-keyed-memory-tiles-with-cone-of-influence-erasure-for-audience-bound-ai-agents

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Privacy-Preserving Technologies",
  "published": "2026-12-17",
  "arweave_main_tx": "bYbHuuVfvMTyRK_lEmvjTvh2VEEx0nu3m3aOAGM9nCo",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "9WyTbY3V-3oR3ZSjd_lWVXikf6seMyBxVM51PssIhOU",
  "value_unlocked": "$68B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
