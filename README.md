# Provable Integer Factorization via Multilevel Descent

This directory contains research results on integer factorization. In particular, the file `factoring.pdf` is the latest version of the research paper *Provable Integer Factorization via Multilevel Descent: Approaching Heuristic Bounds*.

The paper presents a new theoretical result on the complexity analysis of the number field sieve for integer factorization. It improves the unconditional expected running time for integer factorization from $L_N[1/2, 1]$ (established by Lenstra and Pomerance, 1992) to $L_N[1/3, 2.97]$. In comparison, the recent Google research, *Unconditional Integer Factorization in Time $L_N[1/3, O(1)]$*, achieved a complexity of $L_N[1/3, 105]$.

### Update
- (2026-12-02) The `factoring_multilevel_1.9431.pdf` establishes a new record with $L_N[1/3,1.9431365]$, improving the previous bound of Diana Sulmone's follow-up work ($L_N[1/3,1.9431417]$).
- (2026-11-30) We gratefully acknowledge Diana Sulmone's follow-up work, which builds on our multilevel descent approach, identifies several errata in our manuscript, and proposes a refined condition; see [link](https://github.com/sulmone/ai-research/blob/main/rigorous-factoring/paper-t3/paper.pdf).
- (2026-11-29) The `factoring_multilevel_1.9432.pdf` gives a new record of $L_N[1/3, 1.9432]$, which is heading to the $L_N[1/3, 1.923]$ heuristic bound.

### Credit
These research results were produced by **Team Keybreak** (researchers from Shanghai Jiao Tong University, East China Normal University, and China Telecom Quantum Information Technology Group Co., Ltd.).
