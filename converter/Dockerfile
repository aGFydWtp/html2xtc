# SPDX-License-Identifier: AGPL-3.0-or-later
# Copyright (C) 2026 aGFydWtp

# --- builder: clone + install xtctool into a venv -------------------------
# xtctool needs Python 3.11+ (tomllib); all deps ship amd64 wheels, so no
# build-essential is required — only git for the clone.
FROM python:3.12-slim AS builder

RUN apt-get update \
    && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# All pip dependencies (including xtctool's transitive deps) are fully pinned
# with hashes in requirements.lock, so a rebuild from the same Git revision
# reproduces the same dependency versions (AGPL Corresponding Source support).
# Regenerate requirements.lock as described in its header when updating deps.
COPY requirements.lock /tmp/requirements.lock
RUN pip install --no-cache-dir --require-hashes -r /tmp/requirements.lock

# Pinned to the commit verified in Phase 0 (2026-07-17: build + Japanese PDF
# conversion checked on linux/amd64).
# sed: upstream packaging bug — [tool.hatch.build.targets.wheel.force-include]
# duplicates files already shipped via packages=["xtctool"] and newer hatchling
# rejects the duplicate, so the section is stripped before install.
# [markdown] extra is required in practice: xtctool's assets/__init__.py
# unconditionally imports jinja2, which only the markdown extra pulls in.
# --no-deps: every dependency (extras included) is already installed from
# requirements.lock above, so nothing unpinned can slip in here.
# xtctool-packbits.patch: build-time performance patch (see the patch header
# for details). Replaces the pure-Python per-pixel bitmap packing loop in
# xtctool/core/xtg.py with np.packbits; output is byte-identical (verified
# against commit d7bff34) but ~2000x faster per page, which keeps long PDFs
# (600+ pages) well inside the conversion timeout on 1/4 vCPU.
# xtctool-chapters.patch: build-time feature patch (see the patch header for
# details). Adds a working chapter/table-of-contents write+read path to
# xtctool/core/xtc.py (56-byte header with a chapterOffset field, matching
# what the real Xteink X3 firmware requires to recognize chapters) and wires
# a config [[chapters]] array through cli/convert.py's write_xtc() into it.
# xtctool-pymupdf.patch: build-time compatibility patch (see the patch header).
# Changes `import fitz` to `import pymupdf as fitz` in xtctool/utils/pdf.py,
# because PyMuPDF 2.x only keeps `fitz` as a deprecated alias that warns on
# import.
# The three patches touch different files; the order of the `git apply`
# calls does not matter.
COPY xtctool-packbits.patch /tmp/xtctool-packbits.patch
COPY xtctool-chapters.patch /tmp/xtctool-chapters.patch
COPY xtctool-pymupdf.patch /tmp/xtctool-pymupdf.patch
RUN git clone https://github.com/chazeon/xtctool.git /opt/xtctool \
    && git -C /opt/xtctool checkout d7bff34ff835889e158ca8ff2253de06a3e825cf \
    && sed -i '/force-include/,+1d' /opt/xtctool/pyproject.toml \
    && git -C /opt/xtctool apply --stat --apply /tmp/xtctool-packbits.patch \
    && git -C /opt/xtctool apply --stat --apply /tmp/xtctool-chapters.patch \
    && git -C /opt/xtctool apply --stat --apply /tmp/xtctool-pymupdf.patch \
    && pip install --no-cache-dir --no-deps "/opt/xtctool[performance,markdown]"

# --- runtime: slim image without git or the source checkout ---------------
FROM python:3.12-slim

COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

RUN useradd -m -u 10001 appuser

# numba's @njit(cache=True) (used by xtctool's dithering) writes its compiled
# cache next to the source files under /opt/venv, which appuser cannot write —
# without this every xtctool subprocess silently re-JIT-compiles (several
# seconds each on 1/4 vCPU). Point the cache at a directory appuser owns.
# /tmp may be wiped between runs; numba recreates the directory as needed.
ENV NUMBA_CACHE_DIR=/tmp/numba-cache
RUN mkdir -p /tmp/numba-cache && chown appuser:appuser /tmp/numba-cache

WORKDIR /app

COPY app.py /app/app.py
COPY pdf_upload.py /app/pdf_upload.py
# Child-process entry point for /convert/uploaded-pdf; pdf_upload.py launches
# it by path, so the image is broken for uploads without this line.
COPY pdf_worker.py /app/pdf_worker.py
COPY config-x3.toml /app/config-x3.toml
COPY config-x4.toml /app/config-x4.toml

USER appuser

# Required for port discovery in local `wrangler dev`; harmless in production.
EXPOSE 8080

CMD ["python", "/app/app.py"]
