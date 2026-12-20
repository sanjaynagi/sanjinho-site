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

I’ve been trying [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve), an open-source implementation of the same idea, on a range of tools I use. One of the more surprising results came from revisiting some of my own mosquito genomics code. OpenEvolve made a calculation nearly 98 times faster once it was compiled. When I started a fresh Python session and ran the analysis once, I had to wait longer.

As a population geneticist, I should probably have given a bit more thought to how I’d defined fitness.

## What makes a program fit?

Suppose you ask a language model to improve a function, time the result, then give it the fastest version so far and ask it to try again. What happens if a promising idea needs a couple of goes to get right? You might discard it on the first attempt.

OpenEvolve uses [MAP-Elites](https://arxiv.org/abs/1504.04909) to keep several alternatives around. Imagine a grid with a different characteristic of the program on each axis. Each new program goes into a cell according to those characteristics. If it beats the incumbent on fitness, it takes its place. A program can therefore be worth keeping even if it’s slower than the fastest one elsewhere in the grid.

I used OpenEvolve’s default 10 × 10 grid. One axis measured the length of the code. The other estimated how different it was from a reference set of programs, using differences in length, line count and the characters used. These are fairly crude measures of diversity. Two implementations of the same algorithm can look quite different by those criteria.

There’s also an [island model](https://github.com/algorithmicsuperintelligence/openevolve). You can split the population across several islands, let each evolve separately for a while, then periodically copy successful programs between them. That gives different approaches time to develop independently. I used **one island** for these short runs, so there was no migration. All three language models contributed to the same population.

I still had to decide what would win a place in the grid. For my first experiment, I picked a function where I thought that would be easy.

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

## How fast can we calculate a distance matrix?

I started by giving the models a choice of which loop to parallelise, what order to process the rows in and whether to initialise the output array with zeros. There were only twelve combinations. Luna picked the winner on its first go, and nine more attempts got us nowhere. I could quite easily have tried all twelve myself.

So I let the models rewrite the whole function. I ran 20 rounds through OpenEvolve’s manual queue, with 12 responses from GPT-6 Luna, four from GPT-6.2 Sol and four from GPT-6.3 Astra. Each model had its own conversation. I kept the real mosquito genotypes and a separate hand-written optimisation out of the search.

My evaluator first compared the output byte for byte with AmpSeeker’s, including the order of the pairs and any missing values. The very first rewrite gave a distance of zero for a pair where AmpSeeker gave 2.54545. Zero is a perfectly plausible number to find in a distance matrix. I doubt I’d have spotted the mistake looking at a tree.

Nine proposals passed, nine failed to run or gave incorrect results, and two repeated their parent unchanged. I scored the successful versions on three synthetic panels of different sizes. I timed repeated calls **after Numba had compiled the code**, including any work needed to rearrange the genotypes.

### Packing 64 sites into a word

In round four, Astra proposed recording whether an allele was present at each of 64 sites in the bits of a single integer. By round seven, Sol was using six such integers per block of 64 sites. Four recorded the presence of A, C, G and T. The other two recorded whether we had a genotype at all and whether we’d observed two copies of the same allele.

Take the integer for A in each of two mosquitoes. An exclusive OR tells us all the sites where they disagree about the presence of A. We can mask out sites where either mosquito is missing and count the remaining set bits in one go.

There’s a lovely little catch here. For AA and GG, presence alone gives us two differences. We need four. Both mosquitoes are homozygous for different alleles, so we add another two. For AA and AG, only G differs in presence, and the change in homozygosity adds one more. We’re back to the original distance of two.

Sol’s winning version in round 13 also compared one mosquito with two others at a time, reusing the first mosquito’s data.

## How often do I actually call this function?

I tried the winner on the 784 mosquitoes that passed quality control in our Ag-vampIR dataset. I used the target calls, which left **82 sites** after filtering. The population structure notebook usually reads the full amplicon VCF, so this is a smaller panel than I’d ordinarily use. More sites mean more work for every pair of mosquitoes.

On an Apple M4 with four threads, I ran each version eight times after warming up Numba, rotating the order. The median time to calculate all 306,936 distances fell from **56.73 ms to 0.58 ms**. That’s a 97.6× speedup. Every distance matched byte for byte. The rewrite also passed 303 additional checks, including panels with 63, 64 and 65 sites. When you pack sites into groups of 64, that last site is worth checking.

There were two problems with declaring victory at this point.

First, AmpSeeker also uses those distances to identify outliers before building a neighbour-joining tree. The time to prepare the inputs for the tree fell from 672 ms to 609 ms. Even with the distance calculation practically free, I’d saved only 9.4% of the time spent on that step.

Second, I normally run this calculation **once per panel**. I started six fresh Python processes per version and used synthetic data with the same dimensions as the mosquito panel. The original took 435 ms on its first call and the rewrite took 1,413 ms. Subsequent calls took 51 ms and 0.47 ms respectively.

At those rates, I’d need about **21 complete distance matrices** in the same Python session to come out ahead, counting the first one. I can imagine doing that if I’m sliding a window along a chromosome. For a single panel, I’m done after the first call.

## What if we start the clock when Python starts?

I ran another 20 rounds with the same mix of models. This time I changed two things. I scored each proposal on the median time it took to run in three fresh Python processes, each with an empty Numba cache. I also let the models rewrite the code that identifies outliers. That means I can’t say how much of the improvement came from changing the scoring alone.

I’d already written a version for a single panel using NumPy. I kept it out of the prompts, along with the real data. In round four, Astra came up with the same way of calculating distances.

Think back to AA and AG. Between them the two mosquitoes have four allele copies, of which they share one A. Subtract twice the number of shared copies from four and you get two. For AA and AA they share both copies, so you get zero. You can count shared copies across all pairs using matrix multiplication, which NumPy can do without waiting for Numba to compile a new function.

The bigger saving came afterwards. AmpSeeker ranks pairs by how far their distance is above the average for their two cohorts. It uses the most extreme 0.5% of pairs to identify outlying mosquitoes. Even if every pair has a distance, that leaves just 1,534 pairs of interest. Why sort all 306,936 to find them?

Astra’s proposal in round 12 picks out that fraction directly. Luna submitted the same code in round 18 and got a slightly better time, which gives you some idea of the variation between runs. If several pairs tie at the cutoff, it falls back to sorting them in the original order. I’d already managed to change which mosquitoes were excluded whilst trying to speed this up myself. The order matters.

### One panel, one Python session

I went back to the same Ag-vampIR target panel and started Python eight times for each version. The figures below are medians in seconds. The first column covers the preparation of the tree inputs, including outlier detection. The last column includes starting Python, loading the VCF and metadata, preparing the inputs for the tree, checking the outputs and exiting. I didn’t time read mapping, variant calling or building the tree itself.

```text
                         Tree inputs    Full run
Original AmpSeeker              1.055       2.232
First OpenEvolve winner         2.063       3.241
Hand-written NumPy              0.339       1.495
Second OpenEvolve winner        0.130       1.311
```

The second winner cut the time for one run by **41.2%** compared with AmpSeeker. It finished ahead of my NumPy version in all eight runs, even though my version calculated the distances faster. If I’d carried on scoring just the distance function, I’d have picked the slower program for the job.

All 306,936 distances matched, as did the filtered matrix, the retained sample metadata and the outlier IDs. I also checked the results grouping mosquitoes by location, taxon and dataset of origin. The winner passed 408 additional checks on synthetic data.

## Which version would I use?

For repeated windows in a long-running Python session, I’d still give the packed version a go. For AmpSeeker, I’d take the second winner forward and try it on the full amplicon data. I’d pay particular attention to tied distances when updating pandas or NumPy, as the code relies on how they order the pairs.

The bit of this experiment I keep coming back to is that I knew exactly how to check the answer from the outset. It took me two attempts to decide when to start and stop the clock.
