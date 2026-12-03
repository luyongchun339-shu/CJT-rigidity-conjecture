# CJT-rigidity-conjecture

A proof of the Cruickshank-Jackson-Tanigawa conjecture on generic rigidity in dimension four
Authors: Ao Fan and Yongchun Lu
Main result
The Cruickshank–Jackson–Tanigawa conjecture states that every $(2d-1)$-connected $K_{d+2}$-covered graph is generically rigid in $\mathbb{R}^d$.

A graph is $K_s$-covered if each of its edges belongs to a copy of $K_s$.

Theorem. Every $7$-connected $K_6$-covered graph is generically rigid in $\mathbb{R}^4$.

This establishes the four-dimensional case of the conjecture. The connectivity bound is best possible.
Abstract
Generic rigidity is an important graph property in rigidity theory, and a classical problem is to determine the least vertex connectivity that guarantees it in a given dimension. A construction of Lovász and Yemini shows that not every $19$-connected graph is generically rigid in $\mathbb{R}^4$. Villányi proved that every $20$-connected graph is generically rigid in $\mathbb{R}^4$. Thus the bound of $20$ is best possible for general graphs in dimension four. Cruickshank, Jackson and Tanigawa conjectured that every $(2d-1)$-connected $K_{d+2}$-covered graph is generically rigid in $\mathbb{R}^d$. Jackson, Jordán and Villányi settled the three-dimensional case. In this paper, we establish the four-dimensional case. Our proof uses the intersections of maximal rigid clusters to redistribute the expected rank contributions of the vertices.
Manuscript
[Read the paper (PDF)](CJT-rigidity-paper.pdf)
Computational supplementary material
[Download the computational supplement (ZIP)](Rigidity_computational_supplement.zip)

The supplement contains Python and JavaScript programs, verification logs, and instructions for reproducing the computations used in the proof.

Requirements: Python 3.10 or later and Node.js 20 or later. After extracting the supplement, run the following commands in the directory containing run-certificates.py.
python run-certificates.py
python run-certificates.py --direct
See README.txt in the supplement for details of the individual checks and the traversal comparison for Lemma 4.8.
Feedback
Comments and suggestions are welcome.
