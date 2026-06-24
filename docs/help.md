odgi 0.9.4-r1

Purpose:
  ODGI builds, stores, transforms, analyzes, and visualizes pangenome
  variation graphs. It reads GFAv1 graph input and uses the compact .og format
  for repeated graph operations.

Usage:
  taf-odgi odgi
  taf-odgi odgi version -v
  taf-odgi odgi build -g graph.gfa -o graph.og -t 8
  taf-odgi odgi stats -i graph.og -S
  taf-odgi odgi paths -i graph.og -L
  taf-odgi odgi viz -i graph.og -o graph.png -x 1200

Common workflows:
  taf-odgi odgi build -g graph.gfa -o graph.og -O -t 16
  taf-odgi odgi validate -i graph.og
  taf-odgi odgi stats -i graph.og -S > graph.stats.tsv
  taf-odgi odgi view -i graph.og -g > graph.roundtrip.gfa
  taf-odgi odgi sort -i graph.og -o graph.sorted.og -t 16
  taf-odgi odgi viz -i graph.sorted.og -o graph.png -x 2000

Packaged command:
  odgi    Upstream ODGI command suite.

Selected ODGI subcommands:
  build       Convert GFAv1 to ODGI .og.
  validate    Check graph/path consistency.
  stats       Produce graph statistics and MultiQC-ready YAML.
  paths       List, inspect, or emit embedded paths.
  view        Convert .og back to GFAv1.
  sort        Reorder and optimize graph node/path structure.
  layout      Compute 2D graph layouts.
  viz/draw    Render static graph visualizations.
  extract     Extract graph regions or components.
  flatten     Project graph sequence and paths to FASTA/BED.
  pathindex   Build path index files for panpos/server-style queries.

Command-mode note:
  ODGI uses subcommands such as build, stats, paths, and viz. Prefer:
    taf-odgi odgi build ...
  to run the explicit odgi executable inside the container. Do not use
  taf-odgi build ... or taf-odgi -- build ... because TAFFISH command mode may
  treat build as a container executable name. ODGI's main help is printed by
  odgi with no subcommand; subcommand help uses odgi <subcommand> --help.

Inputs:
  GFAv1       Graph interchange input for odgi build.
  .og        ODGI graph file used by most ODGI subcommands.
  .lay       Optional layout file for odgi draw.
  BED/TSV    Optional region, path, or annotation input for selected commands.

Key outputs:
  .og        Compact ODGI graph.
  GFAv1      Round-tripped graph from odgi view.
  TSV/YAML   Graph statistics and MultiQC-compatible summaries.
  PNG/SVG    Static graph visualization outputs, depending on subcommand.
  FASTA/BED  Projected sequence and path intervals from flatten/paths.

Platform and resources:
  Native container builds are requested for linux/amd64 and linux/arm64.
  No external database, reference bundle, network service, GPU, or license
  server is required for the packaged CPU build. Runtime CPU, memory, and disk
  use scale with graph size and selected layout/visualization commands.

Boundaries:
  This app packages the standard CPU Bioconda ODGI build. Upstream CUDA/GPU
  layout builds are not enabled.
  ODGI currently targets GFAv1 for odgi build. Convert GFAv1.1/W-line inputs
  with an appropriate graph tool before building when needed.
  The smoke test uses a tiny synthetic GFA and does not validate production
  graph scaling, biological interpretation, or GPU acceleration.

Detailed documentation:
  https://github.com/pangenome/odgi
  https://odgi.readthedocs.io/
  https://odgi.readthedocs.io/en/latest/rst/quick_start.html

Wrapper options:
  taf-odgi --help       Show this TAFFISH help.
  taf-odgi --version    Show TAFFISH wrapper version.
  taf-odgi --compile    Compile the TAFFISH wrapper.
  taf-odgi odgi         Show upstream ODGI command overview.

Notes:
  Use odgi version -v for the upstream runtime version. Use project-specific
  thread counts deliberately on layout, sort, viz, and large graph operations.
