# Aaron Alpar

Systems engineering — distributed systems, storage, language runtimes. Prior work at Apple and Kasten (acquired by Veeam); currently independent. Based in the Bay Area.

Interest in applying control theory to software problems.

[aalpar.github.io](https://aalpar.github.io) · aaron.alpar@gmail.com

---

## Currently

Active research applying algebraic methods to program analysis and distributed-systems primitives.

## Shipped

- **[deheap](https://github.com/aalpar/deheap)** — Generic min-max heap for Go. Used by [rclone](https://rclone.org).

## Active projects

**Algebraic reasoning for program analysis**
- **[wile](https://github.com/aalpar/wile)** — Pure-Go R7RS Scheme interpreter. Hygienic macros, first-class continuations, sandboxing, embeddable in Go. Includes a working algebra library: lattices, groups, rings, closure operators, symbolic rewriting, formal concept analysis.
- **[wile-goast](https://github.com/aalpar/wile-goast)** — Cross-layer Go static analysis scripted in Scheme. AST diffing, SSA data flow, CFG/call-graph queries, and a belief DSL for codebase invariants. Builds on wile's algebra library for lattice-based abstract domains and concept-lattice boundary detection.

**Kubernetes control-plane**
- **[janus](https://github.com/aalpar/janus)** — Transaction controller. Saga pattern with Lease-based advisory locking over CRDs; crash-resilient state machine with automatic rollback.
- **[ariadne](https://github.com/aalpar/ariadne)** — Library for queryable Kubernetes dependency graphs; resolvers for ArgoCD, Crossplane, Istio, Gateway API, cert-manager.

## Research & exploratory

- **[crdt](https://github.com/aalpar/crdt)** — Delta-state CRDTs in Go (AWSet, EWFlag, LWWRegister, PNCounter, ORMap) over causal dot stores. In-progress; planning to re-engage once the algebra library's semilattice and closure work provides a more rigorous foundation.
- **[shamir](https://github.com/aalpar/shamir)** — Threshold cryptography: Shamir's Secret Sharing, Feldman/Pedersen VSS, proactive share refresh. Hands-on vehicle for learning finite-field polynomial arithmetic; will compound with the algebra library.
- **[epoche](https://github.com/aalpar/epoche)** — DecisionGate CRD that suspends container execution and escalates to authorized human responders. A thought experiment in deliberate-judgment infrastructure for K8s; see [blog](https://aalpar.github.io) for motivation.

---

## Talks & writing

- **2026** — *[Your System Kills Itself Trying to Recover](https://aalpar.github.io/2026/03/18/your-system-kills-itself-trying-to-recover.html)*: control-theoretic and spectral analysis of why automated recovery can destabilize the very systems it's meant to protect.
- **KubeCon Europe 2022** — *[Seeing is Believing: Debugging with Ephemeral Containers](https://www.youtube.com/watch?v=obasTgzhVR0)*
- **KubeCon + CloudNativeCon NA 2020** — *[Clean Up Your Room! What Does It Mean to Delete Something in K8s](https://www.youtube.com/watch?v=F7-ZxWwf4sY)*
- **Kubernetes Blog 2021** — *[Using Finalizers to Control Deletion](https://kubernetes.io/blog/2021/05/14/using-finalizers-to-control-deletion/)*
- **CNCF On-Demand Webinar 2021** — *[Pods, Proxies & Ports, Oh My!](https://www.cncf.io/online-programs/cncf-on-demand-webinar-pods-proxies-ports-oh-my/)*

## Patents

- **[US Patent 12,182,440](https://patents.google.com/patent/US12182440)** — Cloud-native cross-environment restoration
- **Provisional 20080015113** — Method for storage of gene expression results

---

## Professional history

- **Kasten by Veeam** (2019–2025) — Member of Technical Staff. Cloud-native Kubernetes storage at multi-cloud scale; K10 Resource Transforms. Acquired by Veeam.
- **Apple PIE** (2016–2019) — Consulting engineering lead. Authentication/authorization and distributed storage.
- **Various senior IC and lead roles** (2001–2016) — including ClearStory Data, UpTake (Lucene-based geospatial search), Applied Biosystems (gene expression storage with Hidden Markov Models and Needleman-Wunsch alignment), Friendster, and others across analytics, search, ML, payments, and bioinformatics.
- **Symantec Internet Tools** (1997–2001) — Helped bring VisualCafe Java IDE to market (captured top market share among Java IDEs); contributed to Symantec's pivot toward enterprise sales.
- **Sun Microsystems Oak team** (1994–1996, contractor) — Part-time contributor to the pre-Java Oak project; engineering support for the Java / HotJava launch.
- **Protozoa (Colossal Pictures)** (1994–1996) — Scheme tooling and C++ graphics work for production pipelines at Colossal Pictures' digital animation arm. Scheme, linear algebra.
- **ParcPlace Systems** (1990–1993) — Built one of the earliest ORM systems for VisualWorks Smalltalk.
- **University of Chicago** — Research Associate, Number Theory.

---

Blog: [aalpar.github.io](https://aalpar.github.io) · Email: aaron.alpar@gmail.com
