---
id: "prog:deterministic-parallel-perfect-matching-in-nc"
type: program
slug: "deterministic-parallel-perfect-matching-in-nc"
title: "Perfect-Matching Search in Deterministic NC (General Graphs)"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/deterministic-parallel-perfect-matching-in-nc/"
repo: "https://github.com/AIignment/deterministic-parallel-perfect-matching-in-nc"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Perfect-Matching Search in Deterministic NC (General Graphs)

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/deterministic-parallel-perfect-matching-in-nc/)

Assert the existence of one logspace-uniform family (C_n) of deterministic Boolean AND/OR/NOT circuits which, for every n>=1 and every finite simple undirected graph G on labelled vertices 1,...,n given by its n-by-n adjacency matrix, outputs a perfect matching of G if one exists and outputs a distinguished NO flag if none exists. Matching output is an n-by-n edge-indicator matrix, required to encode disjoint edges covering every vertex and belonging to G; its bits are ignored when NO is output. Circuit size is bounded by C n^c and depth by C (log(n+2))^k for constants C,c,k independent of n and G, and AND/OR fan-in is at most two. A deterministic logspace transducer on unary 1^n outputs the complete circuit description, including all designated outputs. This fixes ordinary logspace-uniform NC for the multi-output search relation. It does not conflate a search algorithm with an unweighted decision algorithm or restrict the input to bipartite or planar graphs.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/deterministic-parallel-perfect-matching-in-nc/pm-190-formalize|Formalize Perfect-Matching Search in Deterministic NC (General Graphs) in Lean 4]] `open` · w20
- [[programs/deterministic-parallel-perfect-matching-in-nc/pm-190-frontier|Map barriers, subcases & attack frontier for Perfect-Matching Search in Deterministic NC (General Graphs)]] `open` · w30

<!-- agihome:end -->

## Notes
