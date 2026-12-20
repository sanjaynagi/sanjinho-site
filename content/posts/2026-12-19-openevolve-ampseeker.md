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

I’ve been trying [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve), an open-source implementation of the same idea, on a range of tools I use. I thought I’d share an experiment with some of my own mosquito genomics code. Could I get through an analysis of a single panel of mosquitoes more quickly, whilst getting exactly the same answer for every pair?

As a population geneticist, I was particularly interested in how OpenEvolve maintains diversity whilst selecting for faster code.

## What makes a program fit?

Suppose you ask a language model to improve a function, time the result, then give it the fastest version so far and ask it to try again. What happens if a promising idea needs a couple of goes to get right? You might discard it on the first attempt.

OpenEvolve uses [MAP-Elites](https://arxiv.org/abs/1504.04909) to keep several alternatives around. Imagine a grid with a different characteristic of the program on each axis. Each new program goes into a cell according to those characteristics. If it beats the incumbent on fitness, it takes its place. A program can therefore be worth keeping even if it’s slower than the fastest one elsewhere in the grid.

I used OpenEvolve’s default 10 × 10 grid. One axis measured the length of the code. The other estimated how different it was from a reference set of programs, using differences in length, line count and the characters used. These are fairly crude measures of diversity. Two implementations of the same algorithm can look quite different by those criteria.

There’s also an [island model](https://github.com/algorithmicsuperintelligence/openevolve). You can split the population across several islands, let each evolve separately for a while, then periodically copy successful programs between them. That gives different approaches time to develop independently. I used **one island** for these short runs, so there was no migration. All three language models contributed to the same population.

That still leaves the most consequential decision to whoever sets up the experiment. What counts as a fitter program?

## Comparing mosquitoes

A couple of years ago I [wrote about diplotype clustering](/blog/2024-08-15-diplotype-clustering/) and how we use it to study insecticide resistance in malaria mosquitoes. One of the first things we need to do is work out how genetically different each mosquito is from every other mosquito.

I also do this in [AmpSeeker](https://github.com/sanjaynagi/AmpSeeker), a Snakemake workflow for analysing amplicon sequencing data. For this experiment I had 784 mosquitoes from our Ag-vampIR dataset. That’s 306,936 pairs. If we sequence another 784 mosquitoes, we’ve got roughly four times as many comparisons to make.

The [distance function](https://github.com/sanjaynagi/AmpSeeker/blob/6e162edd117cb77faeb981e3f3ea8888465307c0/workflow/lib/shared.py#L257-L370) is already compiled with Numba and runs across multiple cores. Any faster version had to give me exactly the same answer for every pair.

Take a single nucleotide polymorphism (SNP) where one mosquito is AA and another is AG. Counting copies of A, C, G and T gives us the following.

```text
             A  C  G  T
Mosquito 1   2  0  0  0
Mosquito 2   1  0  1  0
Difference   1  0  1  0
```

Add up the absolute differences and we get 2. Two AA mosquitoes score 0, whilst AA and GG score 4. We average over the sites where both mosquitoes have a genotype. If they have no calls in common the answer is `NaN`. Each pair can therefore have a different denominator.

AmpSeeker uses those distances to identify outlying mosquitoes before building a neighbour-joining tree. That gives us a second way to get the wrong answer. Even if every distance is correct, changing the order of pairs with identical scores can change which mosquitoes we exclude.

## How I scored the programs

When I run AmpSeeker on a panel, I start Python, load the genotypes and calculate one distance matrix. A single call to the distance function handles all 306,936 pairs. I wanted the clock to start when Python started, so that any time spent importing libraries or compiling code counted towards the result.

I gave OpenEvolve two functions it could rewrite, one to calculate distances and one to identify outliers. I used the original AmpSeeker output as the reference. A candidate had to reproduce the distances byte for byte, including their order and missing values. I also checked the filtered matrix, the sample metadata and the IDs of the excluded mosquitoes.

I ran 20 rounds through OpenEvolve’s manual queue, with 12 responses from GPT-6 Luna, four from GPT-6.2 Sol and four from GPT-6.3 Astra. Each model had its own conversation. I kept the real mosquito data and a hand-written NumPy version out of the prompts.

The evaluator checked each new program on six synthetic panels. Two proposals repeated their parent unchanged, leaving 18 to time. For the timing, I used a panel of 640 samples and 95 sites. I started three fresh Python processes per candidate, each with an empty Numba cache. Fitness was one divided by the median runtime in seconds. A program that finished in half the time scored twice as highly.

## What did OpenEvolve come up with?

In round four, Astra came up with the same trick I’d used in my NumPy version. Think back to AA and AG. Between them the two mosquitoes have four allele copies, of which they share one A. Subtract twice the number of shared copies from four and you get two. For AA and AA they share both copies, so you get zero.

This is useful because we can count shared copies for all pairs with matrix multiplication. For each allele, we record whether each mosquito has at least one copy and whether it has two. Two AA mosquitoes match on both counts for A. An AA and an AG mosquito match on the first count only. Multiplying these arrays by their transposes adds up the matches across all the sites. A separate calculation keeps track of which sites were called in both mosquitoes.

The part I found more interesting was what happened to the distances afterwards.

### How many pairs do we need to sort?

AmpSeeker ranks pairs by how far their distance is above the average for their two cohorts. It uses the most extreme 0.5% of pairs to identify outlying mosquitoes. Even if every pair in my dataset has a distance, that leaves just 1,534 pairs of interest. Why sort all 306,936 to find them?

Astra’s proposal in round 12 used NumPy’s `argpartition` to pick out the top fraction without sorting all the pairs. There’s a catch. Suppose several pairs have exactly the score that puts them on the boundary. Which ones get through?

I ran into this with my hand-written version. Changing the order of tied pairs changed which mosquitoes I excluded. The winning code checks for a tie across the boundary and falls back to the original sorting order when it finds one.

Luna submitted the same code in round 18. It took 582 ms on the synthetic benchmark, compared with 594 ms in round 12. That gives you an idea of the variation between runs of identical code.

## Back to the mosquitoes

I used the Ag-vampIR target calls for the 784 mosquitoes that passed quality control, leaving **82 sites** after filtering. The population structure notebook normally uses the full amplicon VCF, so this is a smaller panel than I’d ordinarily use.

I ran each version eight times on an Apple M4, rotating the order and starting a fresh Python process each time. Here are the median times in seconds. The last column includes starting Python, loading the VCF and metadata, preparing the inputs for the tree, checking the outputs and exiting. I didn’t time read mapping, variant calling or building the tree itself.

```text
                         Tree inputs    Full run
Original AmpSeeker             1.055       2.232
Hand-written NumPy             0.339       1.495
OpenEvolve                     0.130       1.311
```

OpenEvolve cut the time for one run by **41.2%** compared with the original. All 306,936 distances matched byte for byte. The filtered matrix, retained sample metadata and excluded mosquitoes also matched when I grouped the samples by location, taxon and dataset of origin. The winning code passed another 408 checks on synthetic data.

The result I’d have struggled to predict was that my hand-written version calculated the distances in 7 ms, whilst OpenEvolve took 12 ms. Yet OpenEvolve finished the analysis ahead of mine in all eight runs.

## Would I put it in AmpSeeker?

I’d like to try it on the full amplicon data first. I’d also keep the cases with tied distances in the test suite, particularly when updating pandas or NumPy. It’s very easy to imagine looking at a perfectly sensible tree and failing to notice that a different mosquito had been left out.

If you’re trying OpenEvolve on your own code, I’d start by deciding what you’re usually waiting for. I went into this thinking about the cost of comparing every mosquito with every other mosquito. Had I stopped the clock as soon as I’d calculated those distances, I’d have picked my own, slower version.
