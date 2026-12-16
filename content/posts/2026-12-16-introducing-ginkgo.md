---
title: Introducing Ginkgo
shorttitle: Introducing Ginkgo
slug: introducing-ginkgo
date: 12/16/2026
thumbnail: '/thumbnails/ginkgo.png'
tag: python
canonicalUrl: 'https://sanjaycnagi.com/blog/2026-12-16-introducing-ginkgo/'
---

{/* TODO: add Snakemake GIF here with caption "How many hours of my life?" */}

Over the past few years, I’ve often thought about the limitations of the popular workflow managers [Snakemake](https://snakemake.github.io/) and [Nextflow](https://www.nextflow.io/), and wondered whether we could do better. Both tools are clearly good at what they do: since their inception, they’ve rapidly become the standard workhorses of genomics, enabling repeatable, reproducible analysis across compute environments. So why bother?

Nextflow has become the de facto standard, particularly in industry, backed by a massive community and [Seqera](https://seqera.io/), the company that maintains it. I work with Nextflow much more now than I did in academia, and whilst that’s helped me understand why it’s popular, it hasn’t changed my objections to it. Exhibit A: Groovy. Bioinformaticians and data scientists shouldn’t have to learn a DSL built on a JVM language they otherwise never use. Exhibit B: channels. Every workflow manager builds a dataflow graph, but Nextflow makes you wire it together by hand with channel operators. That adds boilerplate and makes it harder to onboard new users.

Snakemake, on the other hand, is conceptually straightforward. It’s *mostly* Python, and it made building pipelines mostly fun — learning Snakemake at the start of my PhD was one of the best decisions I made. There are no channels to wire up, though wildcard matching can feel hacky and fragile. It has its peculiarities, but one limitation has always bothered me. Snakemake works backwards from the files you ask for, like `make`, so it needs the whole task graph (DAG) before anything runs. That’s a sensible design when you know your outputs in advance, but in science you often don’t: how many clusters, chunks, or candidate regions a step produces depends on the data. Snakemake’s answer is checkpoints, which pause the workflow and re-evaluate the graph partway through. They work, but they never quite feel right.

All of this made me dream of a world where scientific workflows are:

- Written in pure, standard Python.
- Dynamic — a task can spawn zero, one, or 1,000 new tasks at runtime, and the DAG grows with it.

And so in this post I’d like to introduce a new scientific workflow engine, [Ginkgo](https://github.com/sanjaynagi/ginkgo). I thought I would need a two-year sabbatical to build it, but then came LLMs…

<figure style={{ margin: '1.5rem 0' }}>
  <video
    controls
    playsInline
    preload="metadata"
    poster="https://sanjaynagi.github.io/ginkgo/_static/walkthrough-poster.jpg"
    style={{ width: '100%', borderRadius: '8px' }}
  >
    <source src="https://sanjaynagi.github.io/ginkgo/_static/walkthrough.mp4" type="video/mp4" />
  </video>
  <figcaption style={{ textAlign: 'center', marginTop: '0.5rem' }}>
    <em>A walkthrough of Ginkgo running a bacterial GWAS workflow.</em>
  </figcaption>
</figure>

Ginkgo was largely written with coding agents, which raises an obvious question that I’ll come back to at the end: if agents can write software this quickly, why would anyone need a workflow engine at all?

## Ginkgo in brief

A Ginkgo workflow is ordinary Python. You decorate functions with `@task()`, and a function decorated with `@flow` wires them together. Calling a task inside a flow doesn’t run it immediately — it returns a placeholder for the result, which you pass to other tasks as if it were a normal value. Ginkgo builds the graph from those calls, so the dataflow comes straight from plain function calls, with no channels or operators to learn.

Here’s a small population genetics workflow. It filters a VCF with `bcftools`, computes allele frequencies for each population with `scikit-allel`, and renders a summary [marimo](https://marimo.io/) notebook:

```python
from ginkgo import file, flow, shell, task
from ginkgo_notebook import notebook

POPULATIONS = ["YRI", "CEU", "CHB"]


@task("shell", env="genomics_tools")
def filter_snps(vcf_path: file, min_maf: float) -> file:
    output = "results/filtered.vcf.gz"
    return shell(
        cmd=f"bcftools view -m2 -M2 -v snps -i 'MAF>={min_maf}' {vcf_path} -Oz -o {output}",
        output=output,
    )


@task()
def allele_frequencies(vcf_path: file, population: str) -> file:
    ...  # read genotypes with scikit-allel, save frequencies to results/


@task("notebook")
def population_structure(af_files: list[file], populations: list[str]) -> file:
    return notebook("notebooks/population_structure.py")


@flow
def main():
    filtered = filter_snps(vcf_path="data/chr22.vcf.gz", min_maf=0.05)
    freqs = allele_frequencies(vcf_path=filtered).map(population=POPULATIONS)
    return population_structure(af_files=freqs, populations=POPULATIONS)
```

You run it with `ginkgo run`. Shell, Python, and notebook tasks mix freely, `.map()` fans a task out across inputs, and independent tasks run in parallel. If you want to check the wiring first, `ginkgo run --dry-run` shows the plan without executing anything.

## Dynamic workflows

This is the feature I wanted most. Because a task receives real values when it runs, it can inspect its inputs and return new tasks. Ginkgo splices them into the running graph, and the workflow carries on.

Say you cluster samples and want to analyse each cluster, without knowing how many clusters there will be until the clustering finishes:

```python
@task()
def find_clusters(vcf: file) -> list[str]:
    ...  # however many clusters the data supports


@task()
def analyse_cluster(vcf: file, cluster: str) -> file:
    ...


@task()
def analyse_all(vcf: file, clusters: list[str]) -> list[file]:
    return analyse_cluster(vcf=vcf).map(cluster=clusters)


@task()
def summarise(results: list[file]) -> file:
    ...


@flow
def main():
    clusters = find_clusters(vcf="data/chr22.vcf.gz")
    results = analyse_all(vcf="data/chr22.vcf.gz", clusters=clusters)
    return summarise(results=results)
```

`analyse_all` runs once the clusters are known and returns one new task per cluster. Whether that’s zero tasks or a thousand, `summarise` waits for all of them. In Snakemake, the same workflow needs a `checkpoint`, a directory output, and an input function that queries the checkpoint and globs its directory to figure out what to run next:

```python
checkpoint find_clusters:
    input: "data/chr22.vcf.gz"
    output: directory("clusters")
    shell: "python find_clusters.py {input} {output}"


rule analyse_cluster:
    input: "clusters/{c}.txt"
    output: "results/{c}.txt"
    shell: "python analyse.py {input} {output}"


def cluster_results(wildcards):
    out = checkpoints.find_clusters.get(**wildcards).output[0]
    clusters = glob_wildcards(os.path.join(out, "{c}.txt")).c
    return expand("results/{c}.txt", c=clusters)


rule summarise:
    input: cluster_results
    output: "summary.txt"
    shell: "python summarise.py {input} {output}"
```

## Caching you can trust

Ginkgo caches every task result. The cache key covers the task’s source code, the local modules it imports, its inputs, and its environment — and files are hashed by their contents, not their timestamps. Editing a function reruns it and anything downstream whose inputs actually change, while touching a file without modifying it reruns nothing. When something reruns and you don’t expect it to, `ginkgo cache explain` tells you why.

## Environments

Each task can run in its own [Pixi](/blog/2026-01-16-use-pixi) environment or container. `env="genomics_tools"` points at a named Pixi environment, and `env="docker://quay.io/biocontainers/samtools:1.20--h50ea8bc_0"` runs the task in a container. Different steps can use incompatible tools without forcing you to maintain one giant monolithic environment.

## Why a workflow engine, when agents can write anything?

Back to the question from the start. If a coding agent can write a bespoke pipeline in an afternoon, what is the point of a workflow engine? I think there are two answers.

First, the hard parts of a workflow engine aren’t the parts an agent writes quickly. Correct caching, resuming after failures, isolated environments, and a reliable record of what ran are exactly where a bespoke pipeline cuts corners — and those bugs tend to stay hidden until someone asks how a figure was made. It’s much better to solve them once, in a shared engine, than to reinvent them in every project.

Second, agents are far better at writing plain Python than a bespoke DSL. A Ginkgo workflow is code an agent can read, test, and type-check like any other. Ginkgo also gives agents a first-class interface: `ginkgo init` writes a skills directory describing the project’s conventions, `ginkgo run --agent-output` streams structured JSON progress in place of a terminal UI, and every run is recorded in a SQLite ledger that an agent — or you — can query directly:

```shell
ginkgo query "SELECT name, status, count(*) FROM tasks GROUP BY name, status"
```

## What about Prefect, Dagster, or Redun?

Ginkgo isn’t the only Python workflow engine. [Prefect](https://www.prefect.io/) and [Dagster](https://dagster.io/) are excellent, but they’re built for data engineering — scheduled jobs, databases, and dashboards — rather than file-heavy scientific analyses. The closest relative is [Redun](https://github.com/insitro/redun), from insitro, which I only discovered partway through building Ginkgo. Redun also builds its graph from lazy Python expressions and supports dynamic workflows, and if Ginkgo appeals to you, it’s well worth a look too. Where Ginkgo differs is its focus on per-task Pixi and container environments, notebook tasks, and tooling designed for coding agents.

## Try it

Ginkgo is alpha software. As a workflow engine with a single user so far, it has not been battle-tested in the wild. The core — tasks, flows, dynamic expansion, caching, and environments — is what I use day to day, but expect rough edges and breaking changes.

You can install it in one line (requires [uv](https://docs.astral.sh/uv/getting-started/installation/)):

```shell
curl -LsSf https://raw.githubusercontent.com/sanjaynagi/ginkgo/main/install.sh | sh
```

The documentation is at [sanjaynagi.github.io/ginkgo](https://sanjaynagi.github.io/ginkgo/). If you have a workflow that Snakemake or Nextflow makes awkward — especially one whose shape depends on the data — I’d love to hear about it. [Open an issue on GitHub](https://github.com/sanjaynagi/ginkgo/issues) or get in touch.
