# Qwen3.8-Flash-Next-Heretic — hybrid quantization recipe

Build recipe and runtime notes for `Qwen3.8-Flash-Next-Heretic-Hybrid-q4lean5.gguf`
(101,488,511,616 B unsplit · 4.59 BPW), a mixed-precision GGUF of a 177B / A10B MoE that
starts a 262,144-token server inside a 128 GB unified-memory budget; long-context quality untested.

## ▶ The weights

**https://huggingface.co/the-shop/Qwen3.8-Flash-Next-Heretic-Hybrid-q4lean5** — public, 114.30 GB,
10 files, every GGUF byte-verified (HF stored oid == local sha256).

| file | size |
|---|---|
| `…-q4lean5-0000{1,2,3}-of-00003.gguf` | 101.49 GB total |
| `mtp-…-BF16.gguf` / `mtp-…-Q8_0.gguf` | 7.77 / 4.14 GB — speculative draft head |
| `mmproj-…-F16.gguf` | 0.90 GB — vision projector |

Runs on **stock upstream llama.cpp** — no fork, no patches. Verified by loading on a clean build.

Related releases by the-shop (same parent weights, different formats):

- HF: [`the-shop/MLXFW-Qwen3.8-Flash-Next-Heretic-Q8_0`](https://huggingface.co/the-shop/MLXFW-Qwen3.8-Flash-Next-Heretic-Q8_0)
- HF: [`the-shop/MLXFW-Qwen3.8-Flash-Next-Heretic-MLX-8bit`](https://huggingface.co/the-shop/MLXFW-Qwen3.8-Flash-Next-Heretic-MLX-8bit)
- GitHub: [`the-shop/mlxfw-qwen38-flashnext-q8`](https://github.com/the-shop/mlxfw-qwen38-flashnext-q8)
- Runtime for the MLX 8-bit sibling: [`the-shop/TensorFold`](https://github.com/the-shop/TensorFold) `v0.3.0`
  (see [the sibling section](#sibling-mlx-8-bit-on-the-shoptensorfold-v030) below; those figures are not this file's)

This repository is the *recipe*, not the release: how the quant was built, what was measured, and
which claims survived scrutiny.

Parent: `trohrbaugh/Qwen3.8-Flash-Next-heretic` (sha256-verified) · base `Qwen/Qwen3.8-Flash-Next` @ `de4b8e4d`

## Status of this document

The winner, `q4lean5`, was built in several passes. The exact commands, including every
`--include-weights` / `--exclude-weights` argument, thread count and tool commit, were
recovered from the build session's command log and are in **[`REPRODUCE.md`](REPRODUCE.md)**,
together with the sha256 and byte size of every intermediate that still exists. (v0.1.0 said
these arguments were never recorded; they were in the session log, not in the quantize logs.)
On 2026-10-10 every step was rebuilt from the kept inputs with the recorded commands and every
output matched its recorded sha256 and byte size, including the 101,488,511,616 B q4lean5 and
all three release shards. Each step ran from the stored output of the step before it, not as
one unbroken run; details and the verified / inferred split are in `REPRODUCE.md`.

## Lineage

```
Qwen/Qwen3.8-Flash-Next                       (Alibaba, Qwen Community License 1.0)
  └─ decensored with Heretic v1.3.0+custom    (github.com/p-e-w/heretic,
     KL 0.1160, refusals 0/100 (trohrbaugh's)  fork: timrohrbaugh/heretic)
      └─ bf16 safetensors, 360 GB (335 GiB), 33 weight shards + 1 auxiliary  (trohrbaugh/Qwen3.8-Flash-Next-heretic, sha256-verified — docs/PROVENANCE.md)
          └─ convert_hf_to_gguf               (llama.cpp @ 6c84c7d5, PR #27742)
              └─ F16.gguf  354,029,928,960 B
```

## Build chain to the winner

Exact commands per step: [`REPRODUCE.md`](REPRODUCE.md).

| step | input | output | ftype | bytes |
|---|---|---|---|---|
| 3-pass hybrid (`scripts/quant-heretic-hybrid.sh 12`) | F16.gguf | Hybrid-f16.gguf | — | 180,355,022,976 (2026-10-10 rebuild; original deleted unhashed) |
| PLE table F16→q4_0 (`--include-weights per_layer_token_embd`) | Hybrid-f16.gguf | q4ple.gguf | Q4_0 | 106,754,669,696 |
| pass A: gate/up q4_K→q4_0 | q4ple.gguf | .tA.gguf | Q4_0 | — |
| pass B: dense/emb/lm_head→q8_0, exclude experts+PLE | .tA.gguf | q4lean2.gguf | Q8_0 | 102,523,604,096 |
| dense→q6_K | q4lean2.gguf | **q4lean5.gguf** | Q6_K | **101,488,511,616** |

Q6_K 423 · F32 388 · F16 169 · Q8_0 99 · Q4_0 145 (q4lean5, read from the shipped header; the pre-Q6_K tier was Q8_0 522 — that is q4lean2's census, not the winner's)

**The winner descends from an artifact that was deleted.** Reproducing from source
means rebuilding the 180 GB `Hybrid-f16.gguf` intermediate first. The 2026-10-10 rebuild did
that, and step 4 on the rebuilt file reproduced q4ple byte for byte.

## Why the format looks like this

Not taste — hard constraints discovered by measurement:

- **Block-size floors.** MoE down-proj is `ne[0]=640` and the PLE table is `ne[0]=160`.
  Neither divides 256, so any 256-block format (q4_K, q6_K) *silently falls back to
  F16/q8_0* for those tensors. q4_0-class is the floor for them. The quantize logs are
  full of `ncols 640 not divisible by 256 ... falling back`.
- **F16 PLE is unservable on Metal in the old fork** — the allocator wires every tensor
  regardless of `-ot` placement; 184 GB total exceeded the working set and produced
  `kIOGPUCommandBufferCallbackErrorOutOfMemory` with garbage output.
- **Wired memory is a placement problem.** On the #27739 fork build, `--load-mode none` plus host-pinned PLE and
  embeddings cut 32 GiB with byte-identical output (sha `2d59e26b0dab9a71`).

## Serving

```sh
MODEL=/path/to/Qwen3.8-Flash-Next-Heretic-Hybrid-q4lean5-00001-of-00003.gguf \
BIN=/path/to/stock-llama.cpp/build/bin/llama-server \
KVTYPE=q4_0 MMPROJ=off \
OT="ple_ngram_embd=CPU,per_layer_token_embd=CPU,token_embd=CPU" \
KV_UNIFIED=0 \
LLAMA_MMAP_PREFETCH=0 \
scripts/serve-flashnext-hybrid.sh
```

- `MODEL` is shard 1 of the q4lean5 split; llama.cpp opens shards 2 and 3 from the same directory.
- `BIN` points at a stock llama.cpp build (otherwise the script falls back to `$LLAMA_FORK`).
- `KV_UNIFIED` defaults to `1` in the script (passes `--kv-unified`); set `KV_UNIFIED=0` whenever SLOTS>1.
- `LLAMA_MMAP_PREFETCH=0` has no upstream equivalent; master still issues eager WILLNEED.

**`--kv-unified` with SLOTS>1 silently disables QSA** and runs dense attention. This
invalidated an entire earlier measurement set — if your throughput looks wrong, check
this first.

## Sibling: MLX 8-bit on the-shop/TensorFold v0.3.0

**Not this file.** Everything in this section was measured on the MLX 8-bit sibling,
[`the-shop/MLXFW-Qwen3.8-Flash-Next-Heretic-MLX-8bit`](https://huggingface.co/the-shop/MLXFW-Qwen3.8-Flash-Next-Heretic-MLX-8bit)
(same parent weights, different format and runtime), served by
[the-shop/TensorFold](https://github.com/the-shop/TensorFold), the-shop's fork of
[ashhart/TensorFold](https://github.com/ashhart/TensorFold) at v0.3.6.3. The fork is MIT with
Apache-2.0 portions: upstream is MIT through 0.5.0 and Apache-2.0 from 0.6.0, and three fixes are
ported from it after the relicense (indexer pricing, `17e6390f`; refusing checkpoint captures,
`e2a9ab01`; stale partial snapshot cleanup, `05b25ea5`; see its `THIRD_PARTY_NOTICES.md`). v0.3.0's
layer-major prefill and page-cache-safe expert reads credit ideas from
[oMLX](https://github.com/jundot/omlx) by jundot (Apache-2.0) and
[strata-mlx](https://github.com/yibie/strata-mlx) by yibie (MIT); no code was copied from either.
TensorFold keeps a fixed expert pool in RAM and streams the remaining experts from the internal SSD.
Launch scripts and the full measurement history live in
[`the-shop/mlxfw-qwen38-flashnext-q8`](https://github.com/the-shop/mlxfw-qwen38-flashnext-q8).

```sh
python3 -m venv .venv && . .venv/bin/activate      # Python 3.11+
pip install "tensorfold[ssd] @ git+https://github.com/the-shop/TensorFold.git@v0.3.0" "huggingface_hub>=0.34"
hf download the-shop/MLXFW-Qwen3.8-Flash-Next-Heretic-MLX-8bit --local-dir flashnext-q8

TENSORFOLD_MEMORY_LIMIT_GB=84 TF_PREFILL_LAYER_MAJOR=1 \
tensorfold serve flashnext-q8 --ssd-experts 60 --ple-on-ssd --context 77824 --parallel 1 \
  --persist-turns --checkpoint-last-user
```

`TF_PREFILL_LAYER_MAJOR=1` is **opt-in (off by default in v0.3.0)** and the 33-39 s cold figure
below needs it: prompt chunks run through each layer as a group, so the SSD expert window is
filled once per layer per group instead of once per layer per chunk. Replies, caches and saved prompt
states are bit for bit those of chunk-by-chunk prefill.

**Measured 2026-10-12**, M5 Max 128 GB, TensorFold v0.3.0 (the tag differs from the measured code
only in the version number, comments, tests, docs and licence notices) against v0.2.0, the launch
above on both (the variable is a no-op on v0.2.0), page cache evicted before every server start, 2 repetitions per build. Ranges are min-max over the
repetitions; medians in brackets. Follow-ups ran on the same warm server after the two cold
prompts.

| request | prompt / cached tokens | v0.2.0 TTFT | v0.3.0 TTFT |
|---|---|---|---|
| cold prompt, new server | 24,015 / 0 | 292.0-323.3 s (307.6) | **33.3-38.8 s** (36.0) |
| cold prompt, different first line | 24,046 / 0 | 314.0-323.5 s (318.7) | **31.8-37.8 s** (34.8) |
| follow-up, warm server | 21,889 / 21,766 | 5.25-5.43 s | 2.85-2.90 s |
| follow-up, warm server | 24,011 / 23,814 | 6.12-6.88 s | 3.27-3.44 s |
| follow-up, warm server | 24,006 / 23,814 | 5.80-6.57 s | 2.86-3.06 s |
| follow-up, 1,467 new tokens | 25,281 / 23,814 | 27.2-29.9 s | 7.26-8.07 s |
| follow-up, 648 new tokens | 25,403 / 24,755 | 15.8-16.6 s | 4.84-5.01 s |
| follow-up, 245 new tokens | 25,467 / 25,222 | 7.41-8.77 s | 2.76-2.91 s |

- **Identical tokens:** all 32 measured replies (8 requests x 2 repetitions x 2 builds) have the
  same token sha256 on v0.2.0 and v0.3.0.
- **Decode** (replies capped at 256 tokens after a ~25K-token prompt): medians 15.0, 23.4 and
  22.9 tok/s on v0.3.0 against 15.0, 19.7 and 21.6 on v0.2.0, flat to +19%. 32-token replies are dominated by draft
  acceptance and pool warmth and are not quoted as decode speed.
- **SSD reads:** a cold 24K-token prompt read 135.9 GB of experts on v0.3.0 against 1,452.1 GB on
  v0.2.0. After it, about 25 MB of expert-file pages stayed in the page cache (v0.2.0: about
  18 GB); 8.1 GB of other model files stayed cached.
- **Fresh server:** the first follow-up on a newly started v0.3.0 server, resuming its saved
  system block from disk (21,889 / 21,766 tokens), took 4.85 s (one run).
- **Memory:** expert pool 60 GiB, the rest of the experts on SSD. Peak process footprint 87.7 GB
  on v0.3.0 (highest 5-second sample; kernel lifetime peak 87.9 GB, 81.8 GiB) against 87.1 GB on
  v0.2.0, under the 84 GiB (90.19 GB) limit; MLX peak 80.3-84.2 GB. That is above the 60-80 GB this
  setup aims for and leaves about 40 GB of the 128 GB for other work; lighter launches were not
  measured on v0.3.0. Swap stayed at 7.3-8.2 GB for the whole run.
- **Without the flag** (separate run the same day, v0.3.0 tree, one repetition): the cold
  24,015-token prompt took 33.5 s with `TF_PREFILL_LAYER_MAJOR=1` and 152.8 s with it off and
  window reuse off, reading 136 GB vs 1,450 GB of experts. Cold TTFT with v0.3.0's default
  settings (flag off, window reuse on) was not measured.
- **Not measured on v0.3.0:** the older `LIMIT=76` / 16K-context launch and pool sizes other
  than 60 GiB.

The earlier sibling figures (2026-10-10, TensorFold v0.1.0, `LIMIT=76`, 16K context, short
prompts: 23.0-27.2 tok/s on new prompts with a 60 GiB pool) were measured on a different
configuration and are not comparable with the table above.

## Runtime requirements

- **Loading:** stock upstream llama.cpp (post-#27742, merged 2026-08-27). The GGUF uses
  upstream-canonical metadata keys and tensor names. The four arch patches in
  `patches/` are backports *into an older fork*, not divergences from master — a third
  party does not need them. See docs/STOCK-LOAD.md for the verification.
- **Rebuilding the quant:** requires patch 7 in `patches/qwen4exp-pr27739-local.patch`.
  Stock `--include-weights` only filters the imatrix; every tensor is otherwise
  quantized with the positional ftype, silently producing a different model.

## Attribution

This repo contains no original weights. Base model by **Qwen**, abliteration by
**trohrbaugh** using **p-e-w/heretic** (timrohrbaugh fork), architecture support by
**unslothai** (merged llama.cpp #27742) and **JJJYmmm** (closed #27739 — the branch this was
actually built on), runtime by **ggml-org**, comparison baseline by **Unsloth**.

**Full chain, licence terms and the rules for publishing from this repo:
[`docs/ATTRIBUTION.md`](docs/ATTRIBUTION.md).** It is binding — read it before writing
anything public.

## Contents

```
CLAUDE.md (AGENTS.md -> CLAUDE.md)    repo rules: releases, attribution, claims discipline
CHANGELOG.md                           release history
REPRODUCE.md                           exact rebuild chain: commands, tool commits, sha256 per step
docs/ATTRIBUTION.md                    the full chain; BINDING
docs/TYPEMAP.md                        measured type maps = the authoritative recipe
patches/qwen4exp-pr27739-local.patch   7 files, +151/-17 against JJJYmmm/llama.cpp @ dfa0c0f
patches/script-drift.patch             historical diff (bin/ paths) of the serve/logits-dump edits
                                       behind the published numbers; already applied in scripts/
scripts/                               quantize, serve, bench, exactness tooling
LICENSE                                Qwen Community License 1.0 (weights), shipped verbatim
LICENSE-CODE                           MITNC-1.0, for the scripts and patches in this repo
docs/                                  provenance, claims audit, stock-load and pre-flight
                                       verification, span investigation, risk, model card
```

## Licence

Qwen Community License 1.0 travels with the weights. A downstream card claiming Apache 2.0
is inconsistent with the LICENSE shipped in the checkpoint; follow the Qwen terms.

**Clause 1:** keep the copyright and permission notice in all copies. If a commercial product
or service using the model (or a derivative) has more than 100M monthly active users or more
than US$20M monthly revenue, the model name must be prominently displayed in its user interface.

**Clause 2:** if you or an affiliate run a Model-as-a-Service or AI Work Assistant business,
you need a separate licence from Qwen before any commercial use. The exemption for internal use
holds **only while no third party gets access** to the model, its outputs or its capabilities.

This is a summary, not legal advice; the `LICENSE` text governs.

**This repository's scripts and patches** are licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE-CODE) ([the-shop/mitnc](https://github.com/the-shop/mitnc)). The **weights** are
under the Qwen Community License 1.0 (`LICENSE`).

## Running these scripts

Paths come from environment variables — copy `.env.example` to `.env` and set them.

```sh
cp .env.example .env && $EDITOR .env && set -a && . ./.env && set +a
```

**Not shipped here:** `bench-model.sh`, `verify-model.sh`, and the campaign log files that some
docs cite as evidence. They were measurement harnesses specific to one machine;
`scripts/bench-hybrid-ladder.sh` runs them only if you point `BENCH_MODEL` / `VERIFY_MODEL` at
your own equivalents. Where a document
cites one, it is naming its evidence, not a file you will find in this repository.

**What runs on stock llama.cpp:** serving, including MTP and vision. Only *rebuilding the quant*
needs the fork patch in `patches/` — upstream's `--include-weights` still does not gate tensor
types.

## Authorship

Built and measured by the-shop (Mladen Lotar). Upstream credits: [`docs/ATTRIBUTION.md`](docs/ATTRIBUTION.md).
