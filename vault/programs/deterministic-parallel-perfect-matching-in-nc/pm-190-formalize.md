---
id: "pm-190-formalize"
type: step
program: "deterministic-parallel-perfect-matching-in-nc"
title: "Formalize Perfect-Matching Search in Deterministic NC (General Graphs) in Lean 4"
kind: "think"
status: "open"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/deterministic-parallel-perfect-matching-in-nc/#step-pm-190-formalize"
tags:
  - agihome/step
  - agihome/program/deterministic-parallel-perfect-matching-in-nc
  - agihome/status/open
---

# Formalize Perfect-Matching Search in Deterministic NC (General Graphs) in Lean 4

Program: [[programs/deterministic-parallel-perfect-matching-in-nc/index|Perfect-Matching Search in Deterministic NC (General Graphs)]] · Status: `open` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Perfect-Matching Search in Deterministic NC (General Graphs): Assert the existence of one logspace-uniform family (C_n) of deterministic Boolean AND/OR/NOT circuits which, for every n>=1 and every finite simple undirected graph G on labelled vertices 1,...,n given by its n-by-n adjacency matrix, outputs a perfect matching of G if one exists and outputs a distinguished NO flag if none exists. Matching output is an n-by-n edge-indicator matrix, required to encode disjoint edges covering every vertex and belonging to G; its bits are ignored when NO is output. Circuit size is bounded by C n^c and depth by C (log(n+2))^k for constants C,c,k independent of n and G, and AND/OR fan-in is at most two. A deterministic logspace transducer on unary 1^n outputs the complete circuit description, including all designated outputs. This fixes ordinary logspace-uniform NC for the multi-output search relation. It does not conflate a search algorithm with an unweighted decision algorithm or restrict the input to bipartite or planar graphs.

## Dependencies

### Unlocks

- [[programs/deterministic-parallel-perfect-matching-in-nc/pm-190-frontier|Map barriers, subcases & attack frontier for Perfect-Matching Search in Deterministic NC (General Graphs)]]

<!-- agihome:end -->

## Notes
