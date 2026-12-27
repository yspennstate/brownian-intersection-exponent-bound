# A sharper explicit bound for the Brownian intersection exponent in three dimensions

[Paper (PDF)](paper/main.pdf)

Zenodo: [doi:10.5281/zenodo.24247996](https://doi.org/10.5281/zenodo.24247996) (all versions).

Let ξ₃(1,1) be the intersection exponent of two independent Brownian motions in R³. R. Liu (arXiv:2609.18643) proved ξ₃(1,1) < 0.9999, the first explicit lower bound 1.0001 for the growth exponent of three-dimensional loop-erased random walk. The paper here proves

ξ₃(1,1) ≤ 1 − 9000/(2361557 log(17/5)) < 0.99689,

so the growth exponent of three-dimensional loop-erased random walk and the Hausdorff dimension of the cut points of a three-dimensional Brownian path are both at least 1.0031.

The proof follows Liu's comparison of the first and second moments of the non-intersection probability and replaces his count of the pieces of the path of large capacity by a bound on an exponential moment of the sum of the capacities of all the pieces.

## Contents

- `paper/main.tex`, `paper/main.pdf`: the paper.
- `check_constants.py`: checks every constant in the proof at sixty significant digits (needs `mpmath`). Run `python check_constants.py`; it ends with `ALL PASS`.

The proof uses the decimal values of the constants printed in Section 4 of the paper; the script recomputes them.

## Author

Yitzchak Shmalo, Einstein Institute of Mathematics, The Hebrew University of Jerusalem.
