# The Exact Price of Three Batches for Median Selection

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/three-batch-median-selection.html) | [DOI](https://doi.org/10.5281/zenodo.25760198)

Can a randomized comparison algorithm find the exact median in three batches with linear work and constant success probability?

For n distinct items and noiseless comparisons, the optimal cost is of order n(log n)^(1/3), separating three batches from four. Near either extreme, ranks within order √n of the endpoint admit linear cost in three batches. When comparisons independently return the correct order with probability (1+γ)/2 for 0 < γ ≤ 1/2, three batches suffice to match the sequential median cost of order n log(n)/γ². Both median algorithms recover the entire partition. The noiseless lower bound limits how accurately a pivot chosen after one batch can be located.

Keywords: median selection, parallel comparisons, noisy comparisons, round complexity, order statistics
