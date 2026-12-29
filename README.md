# The Minimax Staircase for Missing Outcomes in Known Strata

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/minimax-missing-outcomes-known-strata.html) | [DOI](https://doi.org/10.5281/zenodo.25753728)

How much does knowing stratum sizes help estimate a population mean when outcomes are missing at random?

Consider n observations across n strata with population shares at most C/n for a fixed C greater than one and unknown response probabilities in a fixed nondegenerate interval bounded away from zero. With unknown shares, minimax root error has order (log log n / log n)². Providing the shares reduces it to a rate faster than every inverse power of log n, with a further improvement for equal shares. Repeated records reveal polynomial moments, which determine exact risk plateaus for sparse samples and a Poisson experiment at each transition.

Keywords: missing at random, minimax estimation, causal inference, off-policy evaluation, moment matching, discrete covariates
