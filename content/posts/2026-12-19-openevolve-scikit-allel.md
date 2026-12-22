---
title: Can OpenEvolve speed up scikit-allel?
shorttitle: Evolving faster code
slug: openevolve-scikit-allel
date: 12/19/2026
thumbnail: /thumbnails/dendro.png
tag: python
canonicalUrl: https://sanjaycnagi.com/blog/2026-12-19-openevolve-scikit-allel/
---

In May 2025, Google DeepMind introduced [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/), a coding agent that uses large language models to evolve algorithms. The models introduce variation by proposing changes to the code. Each new program is then run and scored, and that score influences which programs get picked to produce the next generation.

One place to look for wasted work is a sliding window. Take 100 variants along a chromosome, calculate a statistic, move along ten variants and repeat. **You’ve already seen 90 of the next 100 variants.** How much of the calculation do you need to do again?

I asked Codex to try [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve), an open-source implementation of the same idea, on three functions from [scikit-allel](https://github.com/cggh/scikit-allel) that I use in mosquito population genetics. The challenge was to speed up a single scan whilst returning exactly the same answer in every window.

On a panel of 454 mosquito haplotypes, the three scans took **53% to 83% less time**. The biggest time saving came from Garud’s H, where even windows with completely different haplotypes can share an answer.

## What makes a program fit?

Suppose you ask a language model to improve a function, time the result, then give it the fastest version so far and ask it to try again. What happens if a promising idea needs a couple of goes to get right? You might discard it on the first attempt.

OpenEvolve uses [MAP-Elites](https://arxiv.org/abs/1504.04909) to keep several alternatives around. Imagine a grid with a different characteristic of the program on each axis. Each new program goes into a cell according to those characteristics. If it beats the incumbent on fitness, it takes its place. A program can therefore be worth keeping even if it’s slower than the fastest one elsewhere in the grid.

In OpenEvolve’s default 10 × 10 grid, the two axes describe the code itself. One axis measures the length of the code. The other estimates how different it was from a reference set of programs, using differences in length, line count and the characters used. These are fairly crude measures of diversity. Two implementations of the same algorithm can look quite different by those criteria.

There’s also an [island model](https://github.com/algorithmicsuperintelligence/openevolve). You can split the population across several islands, let each evolve separately for a while, then periodically copy successful programs between them. That gives different approaches time to develop independently. Each function had its own search with **one island**. All three language models contributed to the same population within each search. There was no migration.

That still leaves the most consequential decision to whoever sets up the experiment. What counts as a fitter program?

## What counted as a good answer?

Codex gave OpenEvolve the source of each function from scikit-allel 1.3.13. Each search had ten rounds, with six slots for Luna, two for Sol and two for Astra. Codex passed the prompts and proposed Python functions through OpenEvolve’s manual queue. Two responses went to the wrong function and scored zero.

The evaluator tested each proposal on synthetic data. The output had to match scikit-allel byte for byte, including missing values, with the same array shapes and data types. For proposals that passed, the evaluator timed two scans in each of three fresh Python processes, starting after imports and input preparation. Halving the median time doubled the fitness score.

Astra proposed all three winners. Each could build on work from the other models, and ten rounds is a short search. What interested me was how differently the three functions made use of those overlapping windows.

## Back to the mosquitoes

The real data came from an analysis of the F1529C mutation in *Anopheles coluzzii* from the Ag3 dataset. The panel contained 454 phased haplotypes at 6,810 sites. It included carriers and selected controls, which makes it useful for timing code but a poor sample for drawing conclusions about these populations.

Imagine you’ve loaded the data into a Jupyter notebook. You have a scikit-allel `HaplotypeArray` called `h`, with one row per variant and one column per haplotype. You know which columns belong to each population. How long do you wait after pressing Shift + Enter?

For this benchmark, Codex started the clock with `h` in memory and **included any allele counting**. Each call covered all 672 complete windows of 100 variants, stepping ten variants at a time. The figures are median times for one scan over 20 runs on an Apple M4, alternating which version ran first after a warm-up.

```text
                 scikit-allel   Evolved   Speedup
Garud’s H            99.92 ms  16.53 ms     6.04×
Tajima’s D           17.83 ms   4.70 ms     3.80×
Hudson’s FST          4.40 ms   2.05 ms     2.15×
```

### Garud’s H — when do two windows give the same answer?

```python
h1, h12, h123, h2_h1 = allel.moving_garud_h(h, size=100, step=10)
```

When looking for evidence of recent selection, one question is whether a few haplotypes dominate a region of the genome. H12 pools the two most common haplotypes before calculating homozygosity. That makes it sensitive to cases where more than one haplotype has risen to high frequency.

Suppose we have ten chromosomes. In one window, six carry haplotype A, three carry B and one carries C. In the next window, the sequences are different, but the counts are six, three and one again. In both windows H12 is 0.9² + 0.1² = 0.82.

All four statistics depend only on those sorted counts. The winning program keeps a record of the answers for each set of counts it encounters during the scan. The next time it sees `(6, 3, 1)`, it can look up all four answers.

It still has to count the haplotypes. To do that efficiently, it transposes the array once so that consecutive variants on each chromosome sit next to one another in memory. It can then read each stretch of 100 variants as a single sequence of bytes. Together these changes saved **83 ms per scan**.

### Tajima’s D — how many times should you count a segregating site?

```python
ac = h.count_alleles(max_allele=1)
d = allel.moving_tajima_d(ac, size=100, step=10)
```

Tajima’s D compares two estimates of genetic diversity. One depends on the number of segregating sites and the other on the average number of differences between pairs of chromosomes.

In scikit-allel, each window gets a fresh call to `tajima_d`. A site in the middle of this panel appears in ten windows, so the same pairwise difference calculation happens ten times.

The evolved version calculates that contribution once per site. It also keeps a running total of segregating sites. If there are 42 up to the start of a window and 79 by the end, there are 37 in the window. Two lookups and a subtraction give the answer for any window.

This was the easiest result to oversell. With allele counts already available, the evolved function was **84× faster** in a separate repeated-call benchmark. Start one line earlier in the notebook, as above, and the speedup falls to **3.8×**. Most of the remaining time goes into counting alleles.

### Hudson’s FST — what if the library already does that?

```python
ac1 = h.count_alleles(max_allele=1, subpop=ghana)
ac2 = h.count_alleles(max_allele=1, subpop=burkina_faso)
fst = allel.moving_hudson_fst(ac1, ac2, size=100, step=10)
```

Here `ghana` and `burkina_faso` are the column indices for 113 and 111 haplotypes respectively. Hudson’s FST compares genetic differences within populations with those between populations.

Scikit-allel already calculates the numerator and denominator once per site. To get FST for a window, it sums the numerators, sums the denominators and divides one sum by the other. That leaves two separate passes over 672 windows, each calling NumPy to sum the values whilst ignoring missing contributions.

The evolved code handles missing contributions once, then uses NumPy’s `sliding_window_view` to treat each window as a row without copying all the overlapping values. NumPy can sum all the rows in one call per array. The code also takes a shorter route through the arithmetic for sites with two alleles.

That more than halved the time, saving **2.35 ms**. It’s the smallest saving of the three, and a good illustration of how little time there was left to recover.

## Would I use the evolved code?

Every measured scan returned byte-identical results. Each winner also passed 328 additional checks. There are still good reasons to keep the original implementations handy. For instance, scikit-allel groups haplotypes by their hashes, whilst the evolved Garud function compares the bytes themselves. A hash collision could give different answers. The transposed copy also costs memory, which matters much more on a whole chromosome arm.

That’s the next comparison I’d like to see, with several thousand haplotypes and peak memory recorded alongside runtime. On this panel, the most useful lesson came from moving the timer up one line in a notebook. Tajima’s D had the most impressive speedup on paper. Garud’s H saved more time than the other two scans combined.
