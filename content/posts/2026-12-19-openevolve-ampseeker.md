---
title: Can OpenEvolve speed up my mosquito genomics code?
shorttitle: Evolving faster mosquito genomics code
slug: openevolve-ampseeker
date: 12/19/2026
thumbnail: /thumbnails/dendro.png
tag: python
canonicalUrl: https://sanjaycnagi.com/blog/2026-12-19-openevolve-ampseeker/
---

In May 2025, Google DeepMind introduced [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/), a coding agent that uses Gemini models to evolve algorithms. As a population geneticist, I was particularly interested in what was evolving. In this case, the individuals in the population are computer programs.

The language models introduce variation by proposing changes to the code. Each new program is then run and scored, and that score influences which programs get picked to produce the next generation. The part I found most interesting was the bit you have to write yourself. How do you measure fitness?

[OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve) is an open-source implementation of the same idea. I wanted to try it on some code I use to analyse mosquito genomes. I thought I had a fairly straightforward definition of fitness. Could I get the same answer, down to the last bit, in less time?

## Comparing mosquitoes

A couple of years ago I [wrote about diplotype clustering](/blog/2024-08-15-diplotype-clustering/) and how we use it to study insecticide resistance in malaria mosquitoes. One of the first things we need to do is work out how genetically different each mosquito is from every other mosquito.

I also do this in [AmpSeeker](https://github.com/sanjaynagi/AmpSeeker), a Snakemake workflow for analysing amplicon sequencing data. For this experiment I had 784 mosquitoes from our Ag-vampIR dataset. That’s 306,936 pairs. If we sequence another 784 mosquitoes, we’ve got roughly four times as many comparisons to make.

The [function I picked](https://github.com/sanjaynagi/AmpSeeker/blob/6e162edd117cb77faeb981e3f3ea8888465307c0/workflow/lib/shared.py#L257-L370) is already compiled with Numba and runs across multiple cores. I was curious how much more there was to squeeze out of it, with one fairly important condition. I wanted exactly the same answer.

Take a SNP where one mosquito is AA and another is AG. Counting copies of A, C, G and T gives us the following.

```text
             A  C  G  T
Mosquito 1   2  0  0  0
Mosquito 2   1  0  1  0
Difference   1  0  1  0
```

Add up the absolute differences and we get 2. Two AA mosquitoes score 0, whilst AA and GG score 4. We average over the sites where both mosquitoes have a genotype. If they have no calls in common the answer is `NaN`. Each pair can therefore have a different denominator.

## Giving the models a go

I used the existing AmpSeeker function as a reference. If a proposed version changed even one distance, it scored zero. For the versions that passed, the less time they took, the higher they scored.

My first attempt was a little too prescriptive. I gave the models a choice of which loop to parallelise, what order to process the rows in and whether to initialise the output array with zeros. There were only twelve combinations. Luna picked the winner on its first go, and nine more attempts got us nowhere. I could quite easily have tried all twelve myself.

So I let them rewrite the whole function.

I ran 20 rounds through OpenEvolve’s manual queue, with 12 responses from GPT-6 Luna, four from GPT-6.2 Sol and four from GPT-6.3 Astra. Each model had its own conversation. I kept the real mosquito data and a separate hand-written optimisation out of the search. The models were scored on three synthetic panels of different sizes, including the time it took to rearrange the data.

The very first rewrite gave a distance of zero for a pair where AmpSeeker gave 2.54545. That’s a perfectly plausible number to find in a distance matrix, and I doubt I’d have spotted it looking at a tree. The evaluator compared the bytes of every distance against AmpSeeker, including their order and the missing values. Nine proposals passed, nine failed to run or gave incorrect results, and two repeated their parent unchanged.

## A different way to count alleles

The interesting change came in round four. Astra packed information about 64 SNPs into a single 64-bit integer. By round seven Sol had reduced the representation to six yes-or-no questions per site.

- Is A present? Is C present? Is G present? Is T present?
- Did we observe any allele?
- Did we observe two copies of the same allele?

Imagine writing the answers to the first question as a long string of ones and zeros for each mosquito. An exclusive OR between two strings tells us where the mosquitoes disagree about the presence of A. We can mask out sites where either mosquito is missing and count the remaining ones. One instruction in the generated code, `ctpop`, asks the compiler to count the set bits in a word.

There’s a lovely little catch here. For AA and GG, presence alone gives us two differences. We need four. The last question tells us both mosquitoes are homozygous, and because they’re homozygous for different alleles we add another two. For AA and AG, only G differs in presence, and the change in homozygosity adds one more. We’re back to the original distance of two.

The highest-scoring version came from Sol in round 13. It also compares one mosquito with two others at a time, reusing the first mosquito’s data. It still has to visit every pair.

## Back to the real data

I used the Ag-vampIR target calls with the QC-passed samples, leaving 82 sites after filtering. The population structure notebook normally uses the full amplicon VCF, so this is a smaller panel than I’d ordinarily use for that analysis.

Here are the median times in milliseconds for those 784 mosquitoes and 82 sites, with Numba already warmed up. Each additional site adds work to every pairwise comparison. The whole step includes calculating the distances and identifying outliers before building a neighbour-joining tree.

```text
                         Distances    Whole step
Original                     56.73        671.93
Loop tuning                  19.07        627.45
Hand-written version          9.50        619.38
OpenEvolve rewrite            0.58        608.90
```

That’s a **97.6× speedup** for the distance calculation, including packing the genotypes. I saved about 63 milliseconds or **9.4%** on the enclosing step. Most of the time was already being spent elsewhere. There’s some run-to-run variation too, which is why the two savings don’t line up exactly. I didn’t time the whole pipeline, from mapping reads to producing the tree.

I ran each version eight times after warming up Numba, rotating the order on an Apple M4 with four threads. All 306,936 distances matched byte for byte. The filtered distance matrix, retained sample metadata and list of outliers also matched. The winner passed another 303 synthetic checks, including panels with 63, 64 and 65 sites. When you pack sites into groups of 64, that last site is worth checking.

## Would I put it in AmpSeeker?

Numba compiles these functions the first time you call them. I started six fresh Python processes per version and used synthetic data with the same dimensions as the mosquito panel. The median first call took **435 ms for the original and 1,413 ms for the rewrite**. Subsequent calls took 51 ms and 0.47 ms respectively.

**One call computes all 306,936 pairwise distances** for the 784 mosquitoes. The rewrite costs about 978 ms extra on the first call and saves about 50.5 ms on each subsequent call. So I’d need about **21 complete distance matrices** in the same Python session to come out ahead, counting the first one. Imagine analysing 21 genomic windows of 82 sites each for the same 784 mosquitoes. Running the notebook once for a single window only gets me through the first call.

I’d also be wary of concluding that you need 20 rounds of evolution to get here. The first attempt failed, but we’d already found the important idea by round four. I haven’t tested how often a model given a single prompt would come up with the same trick.

The other thing I’d want to think about is who’s going to maintain it. The original code reads very much like the description of the distance above. The new one calls into LLVM from Numba and assumes four possible alleles and at most two observed copies per site. I’d be quite happy to explain the old function to somebody on a training course. I’d need a whiteboard for the new one.

For a one-off analysis I’d leave the original alone. For repeated comparisons across genomic windows in a long-running Python session, I’d give the packed version a proper trial. And if my aim were to make the AmpSeeker notebook finish sooner, I’d look next at what happens to those 306,936 distances once we’ve calculated them.
