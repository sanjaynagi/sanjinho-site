---
title: Can OpenEvolve speed up my mosquito genomics code?
shorttitle: Evolving faster code
slug: openevolve-ampseeker
date: 12/19/2026
thumbnail: /thumbnails/dendro.png
tag: python
canonicalUrl: https://sanjaycnagi.com/blog/2026-12-19-openevolve-ampseeker/
---

In May 2025, Google DeepMind introduced [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/), a coding agent that uses large language models to evolve algorithms. The models introduce variation by proposing changes to the code. Each new program is then run and scored, and that score influences which programs get picked to produce the next generation.

I’ve been trying [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve), an open-source implementation of the same idea, on a range of tools I use. For this experiment I asked Codex to set up and run an OpenEvolve search on some of my own mosquito genomics code. The question was whether a single panel of mosquitoes could be analysed more quickly whilst giving exactly the same answer for every pair.

As a population geneticist, I was particularly interested in how OpenEvolve maintains diversity whilst selecting for faster code.

## What makes a program fit?

Suppose you ask a language model to improve a function, time the result, then give it the fastest version so far and ask it to try again. What happens if a promising idea needs a couple of goes to get right? You might discard it on the first attempt.

OpenEvolve uses [MAP-Elites](https://arxiv.org/abs/1504.04909) to keep several alternatives around. Imagine a grid with a different characteristic of the program on each axis. Each new program goes into a cell according to those characteristics. If it beats the incumbent on fitness, it takes its place. A program can therefore be worth keeping even if it’s slower than the fastest one elsewhere in the grid.

In OpenEvolve’s default 10 × 10 grid, the two axes describe the code itself. One axis measures the length of the code. The other estimates how different it was from a reference set of programs, using differences in length, line count and the characters used. These are fairly crude measures of diversity. Two implementations of the same algorithm can look quite different by those criteria.

There’s also an [island model](https://github.com/algorithmicsuperintelligence/openevolve). You can split the population across several islands, let each evolve separately for a while, then periodically copy successful programs between them. That gives different approaches time to develop independently. This experiment used **one island**. All three language models contributed to the same population, so there was no migration.

That still leaves the most consequential decision to whoever sets up the experiment. What counts as a fitter program?

## Comparing mosquitoes

A couple of years ago I [wrote about diplotype clustering](/blog/2024-08-15-diplotype-clustering/) and how we use it to study insecticide resistance in malaria mosquitoes. One of the first things we need to do is work out how genetically different each mosquito is from every other mosquito.

[AmpSeeker](https://github.com/sanjaynagi/AmpSeeker), a Snakemake workflow for analysing amplicon sequencing data, does this for every pair of samples. The 784 mosquitoes in our Ag-vampIR panel give us 306,936 pairs. Double the number of mosquitoes and there are roughly four times as many comparisons to make.

The [distance function](https://github.com/sanjaynagi/AmpSeeker/blob/6e162edd117cb77faeb981e3f3ea8888465307c0/workflow/lib/shared.py#L257-L370) is already compiled with Numba and runs across multiple cores. Any faster version had to give exactly the same answer for every pair.

Take a single nucleotide polymorphism (SNP) where one mosquito is AA and another is AG. Counting copies of A, C, G and T gives us the following.

```text
             A  C  G  T
Mosquito 1   2  0  0  0
Mosquito 2   1  0  1  0
Difference   1  0  1  0
```

Add up the absolute differences and we get 2. Two AA mosquitoes score 0, whilst AA and GG score 4. We average over the sites where both mosquitoes have a genotype. If they have no calls in common the answer is `NaN`. Each pair can therefore have a different denominator.

AmpSeeker uses those distances to identify outlying mosquitoes before building a neighbour-joining tree. That gives us a second way to get the wrong answer. Even if every distance is correct, changing the order of pairs with identical scores can change which mosquitoes we exclude.

## What counted as faster?

For a single panel, AmpSeeker needs one distance matrix. One call to the function handles all 306,936 pairs. If Python spends longer compiling the function than it saves calculating the distances, the person running the analysis ends up waiting longer.

The benchmark therefore started the clock when Python launched. OpenEvolve could rewrite two functions, one to calculate distances and one to identify outliers. The evaluator compared each candidate’s output with AmpSeeker’s on six synthetic panels. The distances had to match byte for byte, including their order and missing values. The evaluator also checked the filtered matrix, the sample metadata and the IDs of the excluded mosquitoes.

Codex coordinated 20 rounds through OpenEvolve’s manual queue. GPT-6 Luna contributed 12 proposals, GPT-6.2 Sol four and GPT-6.3 Astra four. Each model had its own conversation. Codex also wrote a separate NumPy implementation for comparison. The prompts omitted both the NumPy implementation and the real mosquito genotypes.

Two proposals repeated their parent unchanged, leaving 18 to time. For each of these, the benchmark launched three fresh Python processes with empty Numba caches, each analysing the same synthetic panel of 640 samples and 95 sites. Fitness was one divided by the median runtime in seconds. A program that finished in half the time scored twice as highly.

## What did OpenEvolve come up with?

In round four, Astra independently arrived at the same idea as the NumPy baseline. Think back to AA and AG. Between them the two mosquitoes have four allele copies, of which they share one A. Subtract twice the number of shared copies from four and you get two. For AA and AA they share both copies, so you get zero.

This is useful because we can count shared copies for all pairs with matrix multiplication. For each allele, we record whether each mosquito has at least one copy and whether it has two. Two AA mosquitoes match on both counts for A. An AA and an AG mosquito match on the first count only. Multiplying these arrays by their transposes adds up the matches across all the sites. A separate calculation keeps track of which sites were called in both mosquitoes.

The bigger saving came from what happened to the distances afterwards.

### How many pairs do we need to sort?

AmpSeeker ranks pairs by how far their distance is above the average for their two cohorts. It uses the most extreme 0.5% of pairs to identify outlying mosquitoes. Even if every pair in the panel has a distance, that leaves just 1,534 pairs of interest. Why sort all 306,936 to find them?

Astra’s proposal in round 12 used NumPy’s `argpartition` to pick out the top fraction without sorting all the pairs. There’s a catch. Suppose several pairs have exactly the score that puts them on the boundary. Which ones get through?

This turned out to matter in practice. In a synthetic test with 300 samples, an early version of the NumPy code changed the order of tied pairs and flagged a different set of outliers. The winning OpenEvolve program checks for a tie across the boundary and falls back to the original sorting order when it finds one.

Luna submitted the same code in round 18. It took 582 ms on the synthetic benchmark, compared with 594 ms in round 12. That gives you an idea of the variation between runs of identical code.

## Back to the mosquitoes

The real benchmark used the Ag-vampIR target calls for 784 mosquitoes that passed quality control, leaving **82 sites** after filtering. The population structure notebook normally reads the full amplicon VCF, which covers more sites.

The benchmark ran each version eight times on an Apple M4, rotating the order and launching a fresh Python process each time. The figures below are medians in seconds. The last column includes starting Python, loading the VCF and metadata, preparing the inputs for the tree, checking the outputs and exiting. Read mapping, variant calling and building the tree itself were outside the benchmark.

```text
                         Tree inputs    Full run
Original AmpSeeker             1.055       2.232
NumPy baseline                 0.339       1.495
OpenEvolve                     0.130       1.311
```

OpenEvolve cut the time for one run by **41.2%** compared with the original. All 306,936 distances matched byte for byte. The filtered matrix, retained sample metadata and excluded mosquitoes also matched across three ways of grouping samples — by location, taxon and dataset of origin. The winning code passed another 408 checks on synthetic data.

The NumPy baseline calculated the distances in 7 ms, whilst the OpenEvolve winner took 12 ms. Yet OpenEvolve finished the analysis sooner in all eight runs. It more than made up those five milliseconds when identifying outliers.

## Would I put it in AmpSeeker?

I’d like to try it on the full amplicon data first. I’d also keep the cases with tied distances in the test suite, particularly when updating pandas or NumPy. It’s very easy to imagine looking at a perfectly sensible tree and failing to notice that a different mosquito had been left out.

If you’re trying OpenEvolve on your own code, I’d start by asking what you’re usually waiting for. In this case, stopping the clock as soon as the distance matrix was ready would have picked the slower program for the job.
