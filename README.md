# The threefold way for projective rotation groups

**Teo Banica 2.1 and GPT Astra 6.3** (December 2026)

This repository contains the 4-page preprint and its LaTeX source.

## Summary

For $N\geq 3$ we prove that the projective unitary group $PU_N$ is the only compact quantum group strictly between $PO_N$ and $PO_N^+$. Thus the chain

$$
PO_N\subset PU_N\subset (PO_N^+=PU_N^+)
$$

is complete. The three groups correspond to real, complex and free projective geometry.

The projective problem was raised in [On the maximality conjecture for quantum permutation groups](https://github.com/teobanica/001). The difficulty is that projective fixed vectors are stable under rotation by two points, while the orthogonal argument uses rotation by one point.

We keep track of the two possible starting parities of a cyclic interval. This allows us to apply the estimates of [The liberation problem for the orthogonal group](https://github.com/teobanica/060) and reduce the problem to 4 or 6 points. In both cases we obtain the antipodal pairing $(14)(25)(36)$. Two cup insertions then give the flip of the projective factors.

In particular, every intermediate quantum group lifts. The three lifts are $O_N$, $O_N^\ast$ and $O_N^+$.

## Contents

- [062.pdf](062.pdf) — preprint.
- [062.tex](062.tex) — LaTeX source, including the bibliography.

The exact calculation on 8 points used in Proposition 2.2 is reproduced by the program in [paper 060](https://github.com/teobanica/060).

