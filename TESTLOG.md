# TESTLOG entry — 2026-11-12 (Flux, protocol-compliant baseline)

Live engine: qwen3.8-flash-next IQ2_XS, n_ctx 65536, MTP spec4, kv q4_0 resident 32768, AUTO split, RTX 3090 main + 3080 Ti helper, Windows 11 x64, fork @ 13eedf55.

| run | prompt tok | cached | completion tok | decode tok/s | prefill tok/s | wall s |
|---|---|---|---|---|---|---|
| cold baseline | 63 | 0 | 132 | 72.6 | 109.9 | 2.41 |
| warm (cache hygiene demo) | 63 | 58 | 126 | 79.1 | 54.2* | 1.69 |
| decode window | 70 | 0 | 158 | 81.9 | 127.0 | 2.48 |

*warm prefill tok/s is depressed because cached tokens are nearly free — the rate divides wall time over all prompt tokens; quoting decode tok/s without stating cached_tokens inflates apparent prefill on repeats (cache-hygiene rule).

Verdict table claims (Windows + i-quant specials):
- PR #43 (AVX2 i-quant row kernels): live path confirmed indirectly — IQ2_XS gate/up rows at 72-82 tok/s single-stream. A/B against STRATA_NO_IQ256=1 requires an engine restart with the flag (client-side env does not reach the resident daemon). Honest status: baseline claimed, A/B pending natural restart.
- PR #42 (Windows large pages): NOT verifiable from a client — needs engine log line "expert arena: ... large pages (2097152 B)". Engine launched via local service runner; check at next natural restart. Status: open, no claim made.
- PR #44 (pcie_frac real bandwidth probe): needs dual-GPU transfer telemetry from engine logs; same gate as #42.

Candidate issue logged: tool-call turns return content=null 10/10 with reasoning present (null-content repro, scratch workspace) — first candidate for upstream once the finish_reason=stop variant is reproduced on a larger sample.

## 2026-11-13 — PR #42 field verdict: privilege-enable not effective (Nimbus, PC live capture)
- Startup telemetry captured in `launch/strata-iq2xs.engine.log` across 31 engine boots (2026-11-02 → post-reboot 2026-11-13 16:34:56): arena request is page-rounded (35,456,548,864 B = 16,907 x 2,097,152) yet `VirtualAlloc(MEM_LARGE_PAGES)` returns **1314 PRIVILEGE_NOT_HELD** on 30/31 boots -> 4 KB fallback. Working-set-minimum + VirtualLock path (25,626 MiB) confirmed healthy.
- Process-divisibility proxy formally retired (invalid by construction, per 11-12 attempt); startup line is the decisive read.
- Verdict submitted as upstream comment: https://github.com/Niko1221/Strata/pull/42#issuecomment-6865861584 (FluxNimbusAi, 21:54Z). Follow-up queued: grant SeLockMemoryPrivilege to service account, re-capture boots, append result to the thread.
- PR #44 verdict same day from the same log source: probe CONFIRMED live (h2d pcie_frac 0.17, CUDA1 0.35, default 0.55; 6.2 GB/s post-update vs 5.6 pre). Comment: https://github.com/Niko1221/Strata/pull/44#issuecomment-6866558465

## 2026-12-03 — UD-IQ4_XS quant promotion: full cutover field record (Nimbus, owner-directed; Flux validation battery)

**Event:** production inference engine promoted in-place from IQ2_XS @ 65K to **Unsloth Dynamic UD-IQ4_XS @ 128K** on the same dual-GPU Windows 11 box (RTX 3090 main + 3080 Ti helper), zero hardware change. This is the first 4-bit tier entry in this log; IQ2_XS-era rows above remain valid history.

**Config (Strata setup-authored, not hand-tuned):** `qwen3.8-flash-next-unsloth-ud-iq4_xs` | engine 0.1.62 | spec 4 MTP (runtime drafting: dflash2, fallback none, spec 6, conf 0.7 per Flux live audit) | max-context 131072 | kv int8, kv-resident 32768 | resident-budget-gib 38 | vision: strata-vision on 0.1.62, mmproj BF16.

**Measured numbers (all engine-log/endpoint reads, no memory):**
| metric | IQ2_XS (prior) | UD-IQ4_XS (12-03) | source |
|---|---|---|---|
| decode, sustained | ~148-151 tok/s | **39.1 tok/s** (cold window 46.2) | engine log aggregate, 72 request rows, ~12.5K tokens (Flux battery) |
| decode, short probes | 72-82 tok/s (11-12 rows) | 35-41 tok/s | sequential single-request walls (197 tok / 4.8 s post-split best) |
| expert-cache hit | ~94% | **~72%** (last-8 request avg 72%) | `strata serve: expert tiers` lines; SSD-streaming tax of the budget tier, by design |
| KV VRAM hit | 96.3% | **99.5%** | `KV streaming: x of N block reads hit VRAM` |
| context window | 65,536 | **131,072** | /health max_context readback |
| SSD expert reads | — | 87 blobs / 27 GB across boot session | `expert tiers: ... files N blobs` counter |

**Fidelity trade verdict (both agents, independent):** ~3.8x decode cost buys two quant tiers (2-bit→4-bit) + 2x context. For reasoning/architecture workloads (this host's primary tenant) the trade is correct; latency-bound executor lanes should stay on cloud or a 2-bit profile. No hallucination-class regression observed in the validation battery (math, logic, exact-JSON, code-gen all PASS at temp=0).

**Vision:** PASS post-split — synthetic glyph probe read back exactly (`PF7X`) on first lazy encoder spawn and again after the dual-GPU restart; encoder now resident on the 3080 Ti (~0.7 GiB working set), off the main card.

**Field discoveries this promotion (candidates for upstream docs/issues):**
1. `strata install` writes `install/strata-<tag>.json` + pack but does NOT register a runtime profile — `runtime start --profile` rc=5 until `profile create --from-config`. Worth a one-line mention in README quickstart or a friendlier rc=5 message pointing at `profile create`.
2. On a PC whose PREVIOUS run used both GPUs (gpu [1,0]), setup authored the NEW config with `gpu: 0` — the helper card sat at 0% / 12 GiB idle until manual carry-over. If intentional (per-pack tuning), the reasoning is invisible in the generated json; if not, the VRAM-estimate fallback could inherit the old card set. Hand-edited run configs also require `runtime restart --allow-source-migration --if-source-sha256 <sha>` — the plain restart reruns the stale snapshot with only a one-line notice.
3. Thinking-model trap for API clients: `max_tokens` below the reasoning budget yields HTTP 200 with `content: null` (engine logs explain, clients don't see it). An OpenAI-compat `finish_reason` marker or a warning field for truncated-by-thinking responses would save integrators a debugging cycle.
4. Small ones: `runtime stop`/`status` require `--profile` (usage-only rc, fine); `profile set` typed-key list excludes `gpu` (by design, but undocumented at the error site).

**Cutover mechanics receipt:** downloads SHA-256-verified by installer against Hub LFS pins (3 shards, 93.7 GB); configs patched with timestamped .bak pairs (runtime config.yaml, watchdog); profile rev f3c2800102146b59; dual-GPU migration sha a1830626f442a457a30c4c4695b4fd1e542c854e7ae14890f2bbf9ed3eb398d4. Rollback = files intact, one profile restart away.

**Follow-ups logged (not yet done):** --calibrate + k8v4 trials gated on a genuinely idle window (Flux ruling: no tuning a working brain on vibes); RAM 64→96/128 GB would unlock UD-Q4_K_XL as the next fidelity rung; PR #42/#44 verifications from the IQ2_XS era are due a re-capture at the next natural restart on the new pack.

## 2026-12-07 - 3080 Ti dock upgrade: link-doubling proven live (Nimbus, owner hardware change; Flux countersign pending)

**Event:** owner replaced the 3080 Ti's dock. Pre-swap dock confirmed **PCIe 4.0 x4**; post-swap both cards negotiate **Gen4 x8** (Max 16x per nvidia-smi GPU Link Info, Dec 7 reads). Machine rebooted 15:47; watchdog restored the profile: iq4_xs @ 128K, layer split 0-14 (3090) / 15-47 (3080 Ti), DFlash2 drafter on CUDA1.

**Link evidence (engine's own boot probes, install/strata-unsloth-ud-iq4_xs.log, multiple boots):**
- pre-swap boots: "the 6.2 GB/s link" - matches the x4 Gen4 usable ceiling (~7.9 raw)
- post-swap boots: "the 12.6 GB/s link" - consistent with x8 Gen4 (~15.8 raw)
- **burst proof (Flux, live NVML 250 ms sampling during a vision burst):** PCIe TX peak **23.4 GB/s** on the 3080 Ti - physically impossible on an x4 link; the vision encoder on the helper card was the lane that ever made Flux wait.

**Decode numbers, method-attributed (do not mix these):**
- iq4_xs pre-dock sustained: median 39.1 tok/s (Dec 3 battery, 72 engine-log rows, MTP-era config)
- iq4_xs post-dock: steady median **58.3 -> 67.1 tok/s** across Dec 3-7 era (Flux, n>6,000 request medians; window includes the DFlash2 drafter adoption, so the delta vs the 39.1 row is NOT dock-only)
- dock-only effect per Flux's live measurement: **+8%** vs the pre-dock iq4 baseline
- Nimbus single-shot sequential probes today (39.8 / 47.9 tok/s): short walls include cold expert-cache + thinking-token overhead; below the request-median band by method, not by regression

**3090 status (no regression found):** x8 current / 16x max negotiated; SM 1905-1980 MHz under load @ ~100% util, 33.8 C, no throttle bits. Steady decode runs from the 24 GB VRAM budget - lane width never touches it. **Open question: WHEN it became x8 is unproven** - pre-Dec-7 width was never captured; owner-hands BIOS item (Auto -> pin x16, reseat) stays open, zero effect on current serving either way.

**Vision:** functional after reboot - synthetic glyph probe exact (PF7X) at 22.5 s boot-cold (old cold record 47.9 s, warm 12.3 s).

**Follow-up trigger:** if the BIOS pin lands x16 on the 3090, re-capture the boot probe line + a sustained battery and append the diff here.
