---
title: Introducing Ginkgo
shorttitle: Introducing Ginkgo
slug: introducing-ginkgo
date: 12/21/2026
thumbnail: '/thumbnails/ginkgo.png'
tag: python
canonicalUrl: 'https://sanjaycnagi.com/blog/2026-12-16-introducing-ginkgo/'
---

<figure className="blog-gif-figure">

![Snakemake CLI output scrolling green before failing in red](/blog/snakemake-fail.gif)

  <figcaption>
    <em>"Gemini, create a gif representation of my PhD"</em>
  </figcaption>
</figure>

Since getting into computational genomics, I’ve spent a lot of my time building and running bioinformatics pipelines, mostly in [Snakemake](https://snakemake.github.io/) and more recently some [Nextflow](https://www.nextflow.io/). Both tools are clearly good at what they do: since their inception, they’ve become the standard workhorses of genomics, enabling repeatable, reproducible analysis across compute environments. Still, after living in them day to day, I began to wonder whether we could do better.

Nextflow has become the de facto standard, particularly in industry, backed by a massive community and [Seqera](https://seqera.io/), the company that maintains it. I work with Nextflow much more now than I did in academia, and whilst that’s helped me to understand why it’s a popular tool, it hasn’t changed my objections towards it. First, Nextflow is built on the Groovy programming language: I personally don’t think bioinformaticians and data scientists should attempt to code in a JVM language they otherwise never use, and one that is gradually becoming less popular over time, too. Second, channels: every workflow manager builds a dataflow graph, but Nextflow makes you wire it together by hand with channel operators, which adds boilerplate and makes it harder to onboard new users. In contrast, Snakemake and [Dagster](https://dagster.io/) infer this graph automatically. I take the view that the user should not have to be explicit with data flows. 

Snakemake, on the other hand, is conceptually straightforward. Learning Snakemake at the start of my PhD was one of the best decisions I made, and I would still encourage new genomics students to do the same. It’s *mostly* Python, and it made building pipelines *mostly* fun. Unlike Nextflow, there are no explicit channels to wire up. It has its peculiarities, for example: wildcard matching has always felt hacky and fragile. But one limitation has always stood out. The reason Snakemake is able to infer the dataflow graph is because it works backwards from the files you ask for, like `make`. This means it needs to generate the whole task graph (DAG) before anything runs. Whilst that’s a sensible design when you know your outputs in advance, in science you often don’t: how many clusters, chunks, or candidate regions a step produces can depend on the data. Snakemake’s answer to this is checkpoints, which pause the workflow and re-evaluate the graph partway through. They work, but they just don’t feel right. Again, the user shouldn’t have to code this into their workflow explicitly.

All of this made me dream of a world where scientific workflows are:

- Written in pure, standard Python.
- Dynamic: a task can spawn zero, one, or 1,000 new tasks, and the DAG changes with it.

As AI agents have become part of how we actually write and run analyses, a third requirement crept in: workflows should be easy for them to build, operate, and even participate in.

And so in this post I’d like to introduce a new scientific workflow engine, [Ginkgo](https://github.com/sanjaynagi/ginkgo). I thought I would need a two-year sabbatical to build it, but then came the era of coding agents in 2026...

<div className="blog-logo-banner">
  <div className="theme-light-only">

![Ginkgo](/blog/ginkgo-logo.png)

  </div>
  <div className="theme-dark-only">

![Ginkgo](/blog/ginkgo-logo-dark.png)

  </div>
</div>

## Ginkgo in brief

A Ginkgo workflow is ordinary Python. You decorate functions with `@task()`, and a function decorated with `@flow` wires them together. Calling a task inside a flow doesn’t run it immediately. Instead, it returns a placeholder for the result, which you pass to other tasks as if it were a normal value. Ginkgo builds the graph from those calls, so the dataflow comes from plain function calls, with no channels or operators to learn.

Here’s a small population genetics workflow. It streams VCFs per chromosome arm from cloud storage, filters them in parallel with `bcftools`, runs a windowed H12 selection scan with `scikit-allel` on each arm to find candidate sweep regions, runs a haplotype analysis on every peak it discovers, hands the peak summaries to a coding agent to annotate candidate genes, and renders a summary [marimo](https://marimo.io/) notebook:

```python
from ginkgo import file, flow, folder, remote_file, shell, task
from ginkgo_agent import agent
from ginkgo_notebook import notebook

CONTIGS = ["2L", "2R", "3L", "3R"]


@task("shell", env="genomics_tools")
def filter_snps(vcf_path: file, contig: str, min_maf: float) -> file:
    output = f"results/{contig}.filtered.vcf.gz"
    return shell(
        cmd=f"bcftools view -m2 -M2 -v snps -i 'MAF>={min_maf}' {vcf_path} -Oz -o {output}",
        output=output,
    )


@task()
def find_selection_peaks(vcf_path: file, h12_threshold: float) -> list[str]:
    ...  # windowed H12 scan with scikit-allel; returns intervals like ["2L:2350000-2450000", ...]


@task()
def analyse_peak(vcf_path: file, region: str) -> file:
    ...  # extract haplotypes in region, compute LD and diplotype clusters, save results


@task()
def analyse_all_peaks(vcf_files: list[file], regions_per_contig: list[list[str]]) -> list[file]:
    return [
        analyse_peak(vcf_path=vcf_path, region=region)
        for vcf_path, regions in zip(vcf_files, regions_per_contig)
        for region in regions
    ]


@task("agent", resources={"agents": 1})
def interpret_peaks(peak_files: list[file], brief: file, schema: file) -> folder:
    return agent(brief=brief, reads=peak_files, output_schema=schema)


@task("notebook")
def selection_report(
    peak_files: list[file],
    interpretation: folder,
    regions: list[list[str]],
) -> file:
    return notebook("notebooks/selection_report.py")


@flow
def main():
    vcfs = [remote_file(f"gs://agam-genomics/chr{c}.vcf.gz") for c in CONTIGS]
    filtered = filter_snps(min_maf=0.05).map(vcf_path=vcfs, contig=CONTIGS)
    peaks = find_selection_peaks(h12_threshold=0.2).map(vcf_path=filtered)
    peak_results = analyse_all_peaks(vcf_files=filtered, regions_per_contig=peaks)
    interpretation = interpret_peaks(
        peak_files=peak_results,
        brief=file("prompts/interpret_peaks.md"),
        schema=file("schemas/peak_summary.json"),
    )
    return selection_report(
        peak_files=peak_results,
        interpretation=interpretation,
        regions=peaks,
    )
```

You run it with `ginkgo run`. Shell, Python, agent, and notebook tasks mix freely, each task can run in its own [Pixi](/blog/2026-01-16-use-pixi) or container environment, `remote_file()` streams or stages inputs straight from object storage, `.map()` fans a task out across inputs, and independent tasks run in parallel. If you want to check the wiring first, `ginkgo run --dry-run` shows the plan without executing anything.

## Dynamic workflows

Look closely at `analyse_all_peaks` in the example above. We don’t know how many selection peaks `find_selection_peaks` will find on each chromosome arm until the scans have actually run. Because a task receives real values when it executes, `analyse_all_peaks` can inspect the resolved lists of genomic regions and return one `analyse_peak` task per peak. Ginkgo adds those tasks to the running graph, runs them in parallel, and `selection_report` waits for all of them, whether there are zero peaks or fifty.

Doing the same thing in Snakemake requires a `checkpoint`, a directory output, and an input function that queries the checkpoint and globs its directory to work out what to run next. In Ginkgo, it’s just a function returning tasks.

## Caching

Ginkgo caches every task result. The cache key covers the task’s source code, the local modules it imports, its inputs, and its environment, and files are hashed by their contents rather than their timestamps. Editing a function reruns it and anything downstream whose inputs change, whilst touching a file without modifying it reruns nothing. When something reruns unexpectedly, `ginkgo cache explain` tells you why.

## Built for AI agents

A big part of Ginkgo’s design is making workflows easy for AI coding agents to work with, not just to build, but to run and even participate in.

**Building workflows.** Agents are much better at writing plain Python than a workflow DSL. A Ginkgo workflow is normal Python that an agent can read, test, and type-check like any other codebase. `ginkgo init` also writes an `AGENTS.md` and a `skills/` folder of plain Markdown files describing the project layout, config, CLI commands, and workflow patterns, so an agent picks up the conventions immediately.

**Running and debugging workflows.** Terminal UIs are awkward for agents to parse, and long-running pipelines easily hit tool timeouts. `ginkgo run --agent-output` replaces the live display with a stream of JSONL events, and `--detach` paired with `ginkgo runs wait` lets an agent start a long run and poll it cleanly. Every run is also recorded in a SQLite ledger that an agent (or you) can query directly:

```shell
ginkgo query "SELECT name, status, count(*) FROM tasks GROUP BY name, status"
```

**Agents as steps in the DAG.** With the `ginkgo-agent` plugin, you can put a coding agent like Claude Code or Codex directly inside a workflow as a `@task("agent")` step. You give it a prompt file (`brief`), the paths it is allowed to read (`reads`), and an optional JSON Schema (`output_schema`) to validate its output. Each attempt runs in an isolated workspace, concurrency can be capped with a resource budget (`resources={"agents": 1}`), and transcripts and token usage are logged alongside the rest of the run. Because agent tasks go through the same content-addressed cache, an unchanged brief and inputs won’t trigger another model call.

<figure className="blog-video-figure">
  <video
    controls
    playsInline
    preload="metadata"
    poster="https://sanjaynagi.github.io/ginkgo/_static/walkthrough-poster.jpg"
  >
    <source src="https://sanjaynagi.github.io/ginkgo/_static/walkthrough.mp4" type="video/mp4" />
  </video>
  <figcaption>
    <em>A walkthrough of Ginkgo running a bacterial GWAS workflow.</em>
  </figcaption>
</figure>

## Try it

Ginkgo is alpha software. As a workflow engine with a single user so far, it has not been tested extensively. The core (tasks, flows, dynamic expansion, caching, and environments) is what I use day to day, but expect rough edges and breaking changes.

You can install it in one line (requires [uv](https://docs.astral.sh/uv/getting-started/installation/)):

```shell
curl -LsSf https://raw.githubusercontent.com/sanjaynagi/ginkgo/main/install.sh | sh
```

The documentation is at [sanjaynagi.github.io/ginkgo](https://sanjaynagi.github.io/ginkgo/). If you have a workflow that Snakemake or Nextflow makes awkward, especially one whose shape depends on the data, perhaps give Ginkgo a try, and let me know what you think. Add a comment below, [open an issue on GitHub](https://github.com/sanjaynagi/ginkgo/issues), or get in touch.
