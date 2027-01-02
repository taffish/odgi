# odgi

odgi builds pangenome variation graphs from GFA files and generates graph statistics and plots.

odgi is developed by the [odgi project](https://github.com/pangenome/odgi). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `odgi` · `0.9.4-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/odgi/0.9.4-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/odgi) and [GHCR](https://github.com/taffish/odgi/pkgs/container/odgi).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**ODGI 0.9.4** provides the CPU build of `odgi`. Its subcommands include `build` for GFAv1 input, `validate` for graph consistency and `viz` for static plots. GPU layouts are disabled.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install odgi 0.9.4-r1
```

## Data and Databases

### Resources, Databases, and Platform

No external database, reference bundle, license server, or default network
download is needed. Users provide their own graph/reference files.

Native container builds are requested for:

- `linux/amd64`
- `linux/arm64`

The package uses the standard CPU Bioconda ODGI build. Upstream documents an
optional CUDA/GPU layout build, but this TAFFISH app does not enable GPU support
or require GPU runtime arguments.

## Quick Start

Provide a GFAv1 graph as `graph.gfa` in the working directory.

```sh
taf-odgi-v0.9.4-r1 odgi build -g graph.gfa -o graph.og -O -t 16
```

Look for the compact ODGI graph in `graph.og`.

## Usage

Show the TAFFISH help:

```sh
taf-odgi --help
```

Show upstream ODGI command overview or version:

```sh
taf-odgi odgi
taf-odgi odgi version -v
```

Build an ODGI graph from GFAv1:

```sh
taf-odgi odgi build -g graph.gfa -o graph.og -O -t 16
```

Run common graph operations:

```sh
taf-odgi odgi validate -i graph.og
taf-odgi odgi stats -i graph.og -S > graph.stats.tsv
taf-odgi odgi paths -i graph.og -L > graph.paths.txt
taf-odgi odgi view -i graph.og -g > graph.roundtrip.gfa
taf-odgi odgi sort -i graph.og -o graph.sorted.og -t 16
taf-odgi odgi viz -i graph.sorted.og -o graph.png -x 2000
```

### Command Mode

This app uses the standard thin TAFFISH tool wrapper:

```taf
<taf-app:container:ghcr.io/taffish/odgi:0.9.4-r1>
odgi ::*ARGV*::
```

TAFFISH command mode treats the first non-option argument as an executable name
inside the same container. Since ODGI itself uses subcommands such as `build`,
`stats`, `paths`, and `viz`, prefer this form:

```sh
taf-odgi odgi build -g graph.gfa -o graph.og
```

Avoid `taf-odgi build ...` and `taf-odgi -- build ...`; those may ask
TAFFISH to run a container executable named `build`, not the `odgi build`
subcommand. ODGI's main command overview is printed by `taf-odgi odgi`; ODGI
subcommand help is printed by commands such as `taf-odgi odgi build --help`.

### TAFFISH help

```sh
taf-odgi-v0.9.4-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/odgi/0.9.4-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| GFAv1 | graph interchange input for `odgi build` | ODGI build currently targets GFAv1 |
| `.og` | compact ODGI graph file | used by most ODGI subcommands |
| `.lay` | graph layout coordinates | optional input to `odgi draw` |
| BED/TSV | path, region, or annotation files | subcommand-specific |

### Output Notes

Typical outputs include:

- `.og` compact graph files
- GFAv1 from `odgi view`
- TSV/YAML graph summaries from `odgi stats`
- path lists or FASTA path sequence outputs from `odgi paths`
- PNG/SVG/static visualization artifacts from visualization subcommands
- FASTA/BED projections from `odgi flatten`

Large graph operations can be CPU-, memory-, and disk-intensive. Set `-t` or
other thread/resource options deliberately, especially for `sort`, `layout`,
`viz`, `draw`, and large extraction workflows.

## Technical Details

Release: [v0.9.4-r1](https://github.com/taffish/odgi/tree/v0.9.4-r1) · [Package manifest](https://github.com/taffish/odgi/blob/c7265a53cecad18e1fb677fb488c86215486cb07/taffish.toml) · Image: `ghcr.io/taffish/odgi:0.9.4-r1`

<details>
<summary>Package overview</summary>

`odgi` packages the Optimized Dynamic Genome/Graph Implementation for TAFFISH.

Package identity:

- name: `odgi`
- command: `taf-odgi`
- kind: `tool`
- version: `0.9.4-r1`
- license: Apache-2.0 for TAFFISH packaging code and docs
- upstream: <https://github.com/pangenome/odgi>

</details>

<details>
<summary>What This App Packages</summary>

ODGI is a command-line toolkit for building, storing, transforming, analyzing,
and visualizing pangenome variation graphs. It reads GFAv1 graph input,
converts it to ODGI's compact `.og` format, and provides subcommands for graph
statistics, path inspection, sorting, extraction, layout, and static
visualization.

This TAFFISH app packages ODGI 0.9.4 from Bioconda. The container keeps the
standard upstream CLI available as `odgi`, preserves TAFFISH command mode, and
adds a small synthetic GFA fixture for offline smoke testing.

</details>

<details>
<summary>Scope</summary>

This app supports:

- ODGI graph construction from GFAv1 with `odgi build`
- graph validation, statistics, path inspection, conversion, sorting, layout,
  and visualization subcommands exposed by the upstream `odgi` binary
- command-mode access to the packaged runtime through `taf-odgi odgi ...`
- native container builds for `linux/amd64` and `linux/arm64`

This app does not:

- bundle project-specific pangenome graphs, references, or databases
- enable the upstream optional CUDA/GPU layout build
- convert GFAv1.1/W-line graph formats automatically; prepare compatible GFAv1
  input before `odgi build` when required
- replace production-scale scientific validation, benchmarking, or graph
  parameter review

</details>

<details>
<summary>Container Contents</summary>

- `odgi`: upstream ODGI command suite
- `/opt/odgi/share/testdata/odgi-smoke.sh`: tiny offline GFA smoke fixture
- `/opt/odgi/share/doc/odgi/conda-packages.txt`: resolved Bioconda package list
- `/opt/odgi/share/doc/odgi/source.txt`: runtime source and packaging notes

The Bioconda package supplies ODGI runtime libraries such as jemalloc, OpenMP,
libzlib, Python, pybind11, and shared C/C++ runtime libraries. No external
database or network service is required at runtime.

</details>

<details>
<summary>Boundaries</summary>

The smoke test builds a tiny synthetic GFA, validates the resulting `.og`,
checks stats and path listing, converts the graph back to GFA, sorts it, and
renders a small PNG. This verifies the packaged runtime and key local
dependencies, but it does not validate production graph scale, scientific
interpretation, graph construction parameters, GPU acceleration, or
pipeline-specific graph inputs.

ODGI is often used together with broader pangenome tools such as PGGB,
minigraph, Cactus, vg, and MultiQC. Those tools are not bundled here unless
they are dependencies of the Bioconda ODGI package itself; use their separate
TAFFISH apps when a workflow needs them directly.

</details>

<details>
<summary>Testing</summary>

The smoke test covers:

- wrapper metadata and help
- upstream runtime version with `odgi version -v`
- upstream command overview for `odgi`, and help for `odgi build`,
  `odgi stats`, and `odgi viz`
- dynamic library resolution for the `odgi` binary
- a tiny offline GFA workflow: `build`, `validate`, `stats`, `paths`, `view`,
  `sort`, and `viz`

Each smoke command is written to run independently in a fresh container and
does not require network access.

</details>

## Troubleshooting

- If `taf-odgi build ...` or `taf-odgi -- build ...` fails with a missing
  `build` executable, use `taf-odgi odgi build ...`.
- If `odgi build` rejects a graph, confirm it is compatible GFAv1 input.
- If `viz`, `layout`, or `sort` is slow or memory-heavy, lower thread counts or
  test on a smaller graph slice before scaling up.
- If MultiQC integration is needed, generate ODGI stats output first and pass
  it to a MultiQC runtime separately.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

TAFFISH app packaging: Apache-2.0.

Upstream ODGI: MIT.

Recommended citation:

Guarracino A., Heumos S., Nahnsen S., Prins P., and Garrison E. ODGI:
understanding pangenome graphs. Bioinformatics, 2022.
DOI: <https://doi.org/10.1093/bioinformatics/btac308>

Upstream documentation:

- <https://github.com/pangenome/odgi>
- <https://odgi.readthedocs.io/>
- <https://bioconda.github.io/recipes/odgi/README.html>

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
