---
title: Introducing Ginkgo
shorttitle: Introducing Ginkgo
slug: introducing-ginkgo
date: 12/16/2026
thumbnail: '/thumbnails/ginkgo.png'
tag: python
canonicalUrl: 'https://sanjaycnagi.com/blog/2026-12-16-introducing-ginkgo/'
---

Over the past few years, I’ve often thought about the limitations of the popular workflow managers [Snakemake](https://snakemake.github.io/) and [Nextflow](https://www.nextflow.io/), and wondered whether we could do better. Both tools are clearly good at what they do: since their inception, they’ve become the standard workhorses of genomics, enabling repeatable, reproducible analysis across compute environments. So why bother?

Nextflow has become the de facto standard, particularly in industry, backed by a massive community and [Seqera](https://seqera.io/), the company that maintains it. I work with Nextflow much more now than I did in academia, and whilst that’s helped me understand why it’s popular, it hasn’t changed my objections to it. Exhibit A: Groovy. Bioinformaticians and data scientists shouldn’t have to learn a DSL built on a JVM language they otherwise never use. Exhibit B: channels. Every workflow manager builds a dataflow graph, but Nextflow makes you wire it together by hand with channel operators. That adds boilerplate and makes it harder to onboard new users.

Snakemake, on the other hand, is conceptually straightforward. It’s *mostly* Python, and it made building pipelines mostly fun. Learning Snakemake at the start of my PhD was one of the best decisions I made. There are no channels to wire up, though wildcard matching can be hacky and fragile. It has its peculiarities, but one limitation has always bothered me. Snakemake works backwards from the files you ask for, like `make`, so it needs the whole task graph (DAG) before anything runs. That’s a sensible design when you know your outputs in advance, but in science you often don’t: how many clusters, chunks, or candidate regions a step produces depends on the data. Snakemake’s answer is checkpoints, which pause the workflow and re-evaluate the graph partway through. They work, but they don’t feel right.

All of this made me dream of a world where scientific workflows are:

- Written in pure, standard Python.
- Dynamic: a task can spawn zero, one, or 1,000 new tasks, and the DAG grows with it.

And so in this post I’d like to introduce a new scientific workflow engine, [Ginkgo](https://github.com/sanjaynagi/ginkgo). I thought I would need a two-year sabbatical to build it, but then came LLMs...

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

A Ginkgo workflow is ordinary Python. You decorate functions with `@task()`, and a function decorated with `@flow` wires them together. Calling a task inside a flow doesn’t run it immediately. Instead, it returns a placeholder for the result, which you pass to other tasks as if it were a normal value. Ginkgo builds the graph from those calls, so the dataflow comes from plain function calls, with no channels or operators to learn.

Here’s a small population genetics workflow. It filters a VCF with `bcftools`, clusters the samples into genetic populations, computes allele frequencies for each cluster with `scikit-allel`, and renders a summary [marimo](https://marimo.io/) notebook:

```python
from ginkgo import file, flow, shell, task
from ginkgo_notebook import notebook


@task("shell", env="genomics_tools")
def filter_snps(vcf_path: file, min_maf: float) -> file:
    output = "results/filtered.vcf.gz"
    return shell(
        cmd=f"bcftools view -m2 -M2 -v snps -i 'MAF>={min_maf}' {vcf_path} -Oz -o {output}",
        output=output,
    )


@task()
def find_clusters(vcf_path: file) -> list[str]:
    ...  # cluster samples; returns however many clusters the data supports


@task()
def allele_frequencies(vcf_path: file, cluster: str) -> file:
    ...  # read genotypes with scikit-allel, save frequencies to results/


@task()
def analyse_clusters(vcf_path: file, clusters: list[str]) -> list[file]:
    return allele_frequencies(vcf_path=vcf_path).map(cluster=clusters)


@task("notebook")
def population_structure(af_files: list[file], clusters: list[str]) -> file:
    return notebook("notebooks/population_structure.py")


@flow
def main():
    filtered = filter_snps(vcf_path="data/chr22.vcf.gz", min_maf=0.05)
    clusters = find_clusters(vcf_path=filtered)
    freqs = analyse_clusters(vcf_path=filtered, clusters=clusters)
    return population_structure(af_files=freqs, clusters=clusters)
```

You run it with `ginkgo run`. Shell, Python, and notebook tasks mix freely, `.map()` fans a task out across inputs, and independent tasks run in parallel. If you want to check the wiring first, `ginkgo run --dry-run` shows the plan without executing anything.

## Dynamic workflows

Look closely at `analyse_clusters` in the example above. We don’t know how many clusters `find_clusters` will find until it has actually run. Because a task receives real values when it executes, `analyse_clusters` can inspect the resolved list of clusters and return new `allele_frequencies` tasks. Ginkgo adds those tasks to the running graph, runs them in parallel, and `population_structure` waits for all of them, whether there are zero clusters or a thousand.

Doing the same thing in Snakemake requires a `checkpoint`, a directory output, and an input function that queries the checkpoint and globs its directory to work out what to run next. In Ginkgo, it’s just a function returning tasks.

## Caching

Ginkgo caches every task result. The cache key covers the task’s source code, the local modules it imports, its inputs, and its environment, and files are hashed by their contents rather than their timestamps. Editing a function reruns it and anything downstream whose inputs change, whilst touching a file without modifying it reruns nothing. When something reruns unexpectedly, `ginkgo cache explain` tells you why.

## Environments

Each task can run in its own [Pixi](/blog/2026-01-16-use-pixi) environment or container. `env="genomics_tools"` points at a named Pixi environment, and `env="docker://quay.io/biocontainers/samtools:1.20--h50ea8bc_0"` runs the task in a container. Different steps can use incompatible tools without you maintaining one giant environment.

## Built for AI agents

A big part of Ginkgo’s design is making workflows easy for AI coding agents to work with, not just to build, but to run and even participate in.

**Building workflows.** Agents are much better at writing plain Python than a workflow DSL. A Ginkgo workflow is normal Python that an agent can read, test, and type-check like any other codebase. `ginkgo init` also writes an `AGENTS.md` and a `skills/` folder of plain Markdown files describing the project layout, config, CLI commands, and workflow patterns, so an agent picks up the conventions immediately.

**Running and debugging workflows.** Terminal UIs are awkward for agents to parse, and long-running pipelines easily hit tool timeouts. `ginkgo run --agent-output` replaces the live display with a stream of JSONL events, and `--detach` paired with `ginkgo runs wait` lets an agent start a long run and poll it cleanly. Every run is also recorded in a SQLite ledger that an agent (or you) can query directly:

```shell
ginkgo query "SELECT name, status, count(*) FROM tasks GROUP BY name, status"
```

**Agents as steps in the DAG.** With the `ginkgo-agent` plugin, you can put a coding agent like Claude Code or Codex directly inside a workflow as a `@task("agent")` step. You give it a prompt file (`brief`), the paths it is allowed to read (`reads`), and an optional JSON Schema (`output_schema`) to validate its output. Each attempt runs in an isolated workspace, concurrency can be capped with a resource budget (`resources={"agents": 1}`), and transcripts and token usage are logged alongside the rest of the run. Because agent tasks go through the same content-addressed cache, an unchanged brief and inputs won’t trigger another model call.

## Why a workflow engine, when agents can write anything?

Back to the question from the start. If a coding agent can write a bespoke pipeline in an afternoon, what is the point of a workflow engine?

The hard parts of a workflow engine aren’t the parts an agent writes quickly. Correct caching, resuming after failures, isolated environments, and a reliable record of what ran are exactly where a one-off script cuts corners, and those bugs tend to stay hidden until someone asks how a figure was made. It’s better to solve them once, in a shared engine, than again in every project.

## What about Prefect, Dagster, or Redun?

Ginkgo isn’t the only Python workflow engine. [Prefect](https://www.prefect.io/) and [Dagster](https://dagster.io/) are excellent, but they’re built for data engineering (scheduled jobs, databases, and dashboards) rather than file-heavy scientific analyses. The closest relative is [Redun](https://github.com/insitro/redun), from insitro, which I only found partway through building Ginkgo. Redun also builds its graph from lazy Python expressions and supports dynamic workflows, and if Ginkgo appeals to you, it’s worth a look too. Where Ginkgo differs is its focus on per-task Pixi and container environments, notebook tasks, and tooling for coding agents.

## Try it

Ginkgo is alpha software. As a workflow engine with a single user so far, it has not been tested extensively. The core (tasks, flows, dynamic expansion, caching, and environments) is what I use day to day, but expect rough edges and breaking changes.

You can install it in one line (requires [uv](https://docs.astral.sh/uv/getting-started/installation/)):

```shell
curl -LsSf https://raw.githubusercontent.com/sanjaynagi/ginkgo/main/install.sh | sh
```

The documentation is at [sanjaynagi.github.io/ginkgo](https://sanjaynagi.github.io/ginkgo/). If you have a workflow that Snakemake or Nextflow makes awkward, especially one whose shape depends on the data, I’d love to hear about it. [Open an issue on GitHub](https://github.com/sanjaynagi/ginkgo/issues) or get in touch.
