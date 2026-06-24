FROM mambaorg/micromamba:1.5.10-bookworm-slim

ARG ODGI_VERSION=0.9.4

USER root

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            coreutils \
            findutils \
            grep \
            gzip \
            libc-bin \
            sed \
            tar; then \
        break; \
      fi; \
      if [ "${attempt}" = "5" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

USER mambauser

RUN micromamba install -y -n base \
      -c conda-forge \
      -c bioconda \
      "odgi=${ODGI_VERSION}" \
 && micromamba clean -a -y

ENV PATH=/opt/conda/bin:${PATH}

USER root

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN set -eux; \
    mkdir -p \
      /opt/odgi/share/doc/odgi \
      /opt/odgi/share/licenses/odgi \
      /opt/odgi/share/testdata; \
    micromamba list -n base > /opt/odgi/share/doc/odgi/conda-packages.txt; \
    { \
      printf "upstream_repo=https://github.com/pangenome/odgi\n"; \
      printf "upstream_tag=v%s\n" "${ODGI_VERSION}"; \
      printf "runtime_source=bioconda::odgi=%s\n" "${ODGI_VERSION}"; \
      printf "dependency_note=Bioconda supplies jemalloc, OpenMP, libzlib, Python, pybind11, and shared C/C++ runtime libraries.\n"; \
      printf "gpu_note=This image packages the standard CPU Bioconda build; upstream CUDA/GPU layout builds are not enabled.\n"; \
    } > /opt/odgi/share/doc/odgi/source.txt; \
    if [ -d /opt/conda/share/licenses/odgi ]; then \
      cp -a /opt/conda/share/licenses/odgi/. /opt/odgi/share/licenses/odgi/; \
    else \
      printf "ODGI is distributed under the MIT license. See https://github.com/pangenome/odgi\n" > /opt/odgi/share/licenses/odgi/LICENSE-note.txt; \
    fi

RUN cat > /opt/odgi/share/testdata/odgi-smoke.sh <<'EOF'
#!/bin/sh
set -eu

tmp="${1:-/tmp/taf-odgi-smoke-$$}"
rm -rf "$tmp"
mkdir -p "$tmp"
cd "$tmp"

cat > tiny.gfa <<'GFA'
H	VN:Z:1.0
S	1	ACGT
S	2	A
S	3	TGCA
L	1	+	2	+	0M
L	2	+	3	+	0M
L	1	+	3	+	0M
P	sampleA#1#ctg1	1+,2+,3+	0M,0M
P	sampleB#1#ctg1	1+,3+	0M
GFA

odgi build -g tiny.gfa -o tiny.og -t 1
test -s tiny.og

odgi validate -i tiny.og

odgi stats -i tiny.og -S > stats.tsv
test -s stats.tsv
grep -F "#length" stats.tsv >/dev/null

odgi paths -i tiny.og -L > paths.txt
grep -Fx "sampleA#1#ctg1" paths.txt >/dev/null
grep -Fx "sampleB#1#ctg1" paths.txt >/dev/null

odgi view -i tiny.og -g > roundtrip.gfa
test -s roundtrip.gfa
grep -F "sampleA#1#ctg1" roundtrip.gfa >/dev/null

odgi sort -i tiny.og -o sorted.og -t 1
test -s sorted.og

odgi viz -i sorted.og -o sorted.png -x 256
test -s sorted.png

rm -rf "$tmp"
EOF

RUN set -eux; \
    chmod 0755 /opt/odgi/share/testdata/odgi-smoke.sh; \
    ln -sf /opt/conda/bin/odgi /usr/local/bin/odgi; \
    micromamba list -n base | grep -E "odgi[[:space:]]+${ODGI_VERSION}" >/dev/null; \
    odgi version -v 2>&1 | grep -F "${ODGI_VERSION}" >/dev/null; \
    odgi 2>&1 | grep -F "usage: odgi <command> [options]" >/dev/null; \
    odgi build --help 2>&1 | grep -F "Construct a dynamic succinct variation graph" >/dev/null; \
    odgi stats --help 2>&1 | grep -F "odgi stats" >/dev/null; \
    odgi viz --help 2>&1 | grep -F "odgi viz" >/dev/null; \
    /opt/odgi/share/testdata/odgi-smoke.sh /tmp/odgi-build-smoke; \
    ldd "$(command -v odgi)" > /tmp/odgi-ldd.txt; \
    if grep -F "not found" /tmp/odgi-ldd.txt; then exit 1; fi; \
    rm -f /tmp/odgi-ldd.txt

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=odgi
