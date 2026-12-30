# The Exact Price of Three Batches for Median Selection

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/three-batch-median-selection.html) | [DOI](https://doi.org/10.5281/zenodo.25815383)

How many comparisons buy one fewer batch of feedback when finding the median? With exact comparisons we prove that three batches require and suffice with order n(log n)^(1/3) calls at constant success probability. This separates three batches from four even for randomized algorithms allowed constant error. If calls independently return the correct order with probability (1+γ)/2, three batches already attain the sequential optimum of order n log(n)/γ² for 0 < γ ≤ 1/2. Both algorithms recover the whole partition. With exact comparisons, order n(log n)^(7/6) calls are enough for three batches to fail with only polynomially small probability, where n(log n)^8 was known. For exact comparisons we also determine the cost at every rank, with linear cost for ranks within order √n of either extreme. The algorithms estimate the population ranks of a random panel before knowing its order, using differences of insertion decisions at successive resolutions. For the noiseless converse we bound how accurately a single parallel batch can localize any pivot selected from its answers. The proof constructs a multiscale motion of latent ranks tangent to all observed comparison constraints.

Keywords: median selection, parallel comparisons, noisy comparisons, round complexity, order statistics, top-k selection, batched algorithms, limited adaptivity

The [first release](main_old_2026-12-29.pdf) of December 29, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25760198)).
