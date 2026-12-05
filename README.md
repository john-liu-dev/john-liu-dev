<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/john-liu-dev/john-liu-dev/main/assets/banner-dark.svg">
  <img alt="Yuehua Liu — Making LLMs answer faster and agents wait less." src="assets/banner-light.svg" width="100%">
</picture>

I work on LLM and agentic inference: making models answer faster and agents wait less. I also keep an eye on what people build with agents.

做LLM和Agentic推理优化，让模型答得快一点、agent少等一会儿，也关注agent应用

**Now** · multimodal serving (Qwen3-VL video) on Dynamo + TensorRT-LLM · encode / prefill / decode disaggregation · KV-aware decode routing · agentic workloads

**Side project** · [HackerShelf](https://john-liu-dev.github.io/shelf/) · papers and free books Hacker News kept recommending over 20 years, with Chinese reading guides · [how it's built](https://github.com/john-liu-dev/open-hackershelf)

#### Writing

<!-- BLOG-POST-LIST:START -->
- *Pending — the first posts are in the works.*
<!-- BLOG-POST-LIST:END -->

#### Upstream field notes

**Merged PRs**

- **Merged** · **[AIPerf#1766](https://github.com/ai-dynamo/aiperf/pull/1766)** · replay synthetic images and videos across DAG branches.
- **Merged** · **[Dynamo#18600](https://github.com/ai-dynamo/dynamo/pull/18600)** · use uint8 frames for video-only requests when the model expects NumPy video ([issue #18599](https://github.com/ai-dynamo/dynamo/issues/18599)).
- **Merged** · **[Dynamo#18442](https://github.com/ai-dynamo/dynamo/pull/18442)** · Qwen3-VL image + video input ([issue #18441](https://github.com/ai-dynamo/dynamo/issues/18441)).
- **Merged** · **[Dynamo#17943](https://github.com/ai-dynamo/dynamo/pull/17943)** · remove unused LLaVA transceiver config ([related issue #17015](https://github.com/ai-dynamo/dynamo/issues/17015)).

**Open PRs**

| PR | Proposed change | Issue |
| --- | --- | --- |
| [Dynamo#20135](https://github.com/ai-dynamo/dynamo/pull/20135) | Refresh a stale model card when a lagging Kubernetes discovery watch misses its replacement under the same ID. | [#20100](https://github.com/ai-dynamo/dynamo/issues/20100) |
| [Dynamo#20134](https://github.com/ai-dynamo/dynamo/pull/20134) (Draft) | Offer base64 encoding for binary fields in KV event recovery snapshots while keeping the default JSON byte arrays. | [#19941](https://github.com/ai-dynamo/dynamo/issues/19941) |
| [InferenceX#5380](https://github.com/SemiAnalysisAI/InferenceX/pull/5380) | Add an AgentX benchmark configuration for GLM-5.3 FP8 on H200 using SGLang MTP and HiCache. | — |
| [AIPerf#1782](https://github.com/ai-dynamo/aiperf/pull/1782) | Honor each spawned child conversation’s first-turn delay during DAG replay. | — |
| [SGLang#54567](https://github.com/sgl-project/sglang/pull/54567) (Draft) | Reject a prefill or decode worker at registration if its transfer backend conflicts with a peer in the same pool. | — |
| [SGLang#54399](https://github.com/sgl-project/sglang/pull/54399) (Draft) | Skip the local file write check when HiCache NIXL automatically selects object storage. | — |
| [Dynamo#19782](https://github.com/ai-dynamo/dynamo/pull/19782) | Let opt-in vLLM connectors start decode with router bootstrap information before prefill finishes. | [#19443](https://github.com/ai-dynamo/dynamo/issues/19443) |
| [Dynamo#19672](https://github.com/ai-dynamo/dynamo/pull/19672) | Use `int64` index grids to avoid overflow when generating synthetic videos with NumPy 2. | [#16156](https://github.com/ai-dynamo/dynamo/issues/16156) |
| [AIPerf#1768](https://github.com/ai-dynamo/aiperf/pull/1768) | Size synthetic images and videos by visual token count. | — |
| [Dynamo#19016](https://github.com/ai-dynamo/dynamo/pull/19016) | Let FileStore delete a missing key without an error. | [#19014](https://github.com/ai-dynamo/dynamo/issues/19014) |
| [Dynamo#19013](https://github.com/ai-dynamo/dynamo/pull/19013) | Clarify that the Mocker runs at normal speed with `--speedup-ratio 0`. | [#19012](https://github.com/ai-dynamo/dynamo/issues/19012) |
| [Dynamo#19011](https://github.com/ai-dynamo/dynamo/pull/19011) | Fix contributor guide links to the “good first issue” and “help wanted” labels. | [#19007](https://github.com/ai-dynamo/dynamo/issues/19007) |
| [Dynamo#18224](https://github.com/ai-dynamo/dynamo/pull/18224) | Select decode workers by available KV cache capacity. | [#18223](https://github.com/ai-dynamo/dynamo/issues/18223) |

**Reports**

- Reported · **Fixed upstream** · [TRT-LLM#20138](https://github.com/NVIDIA/TensorRT-LLM/issues/20138) native Python video E/PD layout ([fix #20497](https://github.com/NVIDIA/TensorRT-LLM/pull/20497)).

[Merged PRs](https://github.com/search?q=is%3Apr%20is%3Amerged%20author%3Ajohn-liu-dev%20-user%3Ajohn-liu-dev%20is%3Apublic%20sort%3Acreated-desc&type=pullrequests) · [All PRs](https://github.com/search?q=is%3Apr%20author%3Ajohn-liu-dev%20-user%3Ajohn-liu-dev%20is%3Apublic%20sort%3Acreated-desc&type=pullrequests) · [All issues](https://github.com/search?q=is%3Aissue%20author%3Ajohn-liu-dev%20-user%3Ajohn-liu-dev%20is%3Apublic%20sort%3Acreated-desc&type=issues)

<details>
<summary>Full contribution list</summary>

**Pull requests**

- **Merged · 2026-11-28 (UTC+8)** · [AIPerf#1766](https://github.com/ai-dynamo/aiperf/pull/1766) — replay the same synthetic images and videos across turns and branches in `dag_jsonl` benchmarks.
- **Merged · 2026-11-25 (UTC+8)** · [Dynamo#18600](https://github.com/ai-dynamo/dynamo/pull/18600) — use uint8 frames for video-only requests when the model expects NumPy video ([issue #18599](https://github.com/ai-dynamo/dynamo/issues/18599); closed).
- **Merged · 2026-11-11 (UTC+8)** · [Dynamo#18442](https://github.com/ai-dynamo/dynamo/pull/18442) — mixed image/video requests ([issue #18441](https://github.com/ai-dynamo/dynamo/issues/18441); closed).
- **Merged · 2026-11-11 (UTC+8)** · [Dynamo#17943](https://github.com/ai-dynamo/dynamo/pull/17943) — unused LLaVA transceiver config ([issue #17015](https://github.com/ai-dynamo/dynamo/issues/17015); closed).
- Open PR · [Dynamo#20135](https://github.com/ai-dynamo/dynamo/pull/20135) — reconcile same-ID model card replacements after a Kubernetes discovery watch falls behind ([related issue #20100](https://github.com/ai-dynamo/dynamo/issues/20100)).
- Draft PR · [Dynamo#20134](https://github.com/ai-dynamo/dynamo/pull/20134) — let peers request base64-encoded buffers in JSON recovery snapshots without changing the default wire format ([related issue #19941](https://github.com/ai-dynamo/dynamo/issues/19941)).
- Open PR · [InferenceX#5380](https://github.com/SemiAnalysisAI/InferenceX/pull/5380) — add an AgentX benchmark configuration for GLM-5.3 FP8 on a single 8×H200 node with SGLang MTP and HiCache.
- Open PR · [AIPerf#1782](https://github.com/ai-dynamo/aiperf/pull/1782) — schedule each `SPAWN` child’s first turn after its configured delay in `dag_jsonl` replay.
- Draft PR · [SGLang#54567](https://github.com/sgl-project/sglang/pull/54567) — check for conflicting transfer backends when registering prefill or decode workers for the same model and version group. Workers that omit the backend remain compatible.
- Draft PR · [SGLang#54399](https://github.com/sgl-project/sglang/pull/54399) — check local storage for writes only when HiCache NIXL selects a file backend, not when `auto` selects `OBJ`.
- Open PR · [Dynamo#19782](https://github.com/ai-dynamo/dynamo/pull/19782) — pass router bootstrap information to opt-in vLLM connectors for decode while prefill is still running ([related issue #19443](https://github.com/ai-dynamo/dynamo/issues/19443)).
- Open PR · [Dynamo#19672](https://github.com/ai-dynamo/dynamo/pull/19672) — widen synthetic video index grids from `uint16` to `int64` for NumPy 2 ([issue #16156](https://github.com/ai-dynamo/dynamo/issues/16156); open).
- Open PR · [AIPerf#1768](https://github.com/ai-dynamo/aiperf/pull/1768) — derive image and video dimensions from `vis_tokens` in `dag_jsonl` benchmarks for Qwen3-VL and Qwen2.5-VL.
- Open PR · [Dynamo#19016](https://github.com/ai-dynamo/dynamo/pull/19016) — idempotent FileStore delete ([issue #19014](https://github.com/ai-dynamo/dynamo/issues/19014); open).
- Open PR · [Dynamo#19013](https://github.com/ai-dynamo/dynamo/pull/19013) — Mocker `--speedup-ratio 0` timing docs ([issue #19012](https://github.com/ai-dynamo/dynamo/issues/19012); open).
- Open PR · [Dynamo#19011](https://github.com/ai-dynamo/dynamo/pull/19011) — contributor label links ([issue #19007](https://github.com/ai-dynamo/dynamo/issues/19007); open).
- Open PR · [Dynamo#18224](https://github.com/ai-dynamo/dynamo/pull/18224) — KV-capacity-aware decode selection ([issue #18223](https://github.com/ai-dynamo/dynamo/issues/18223); open).
- Closed, not merged · [SGLang#55232](https://github.com/sgl-project/sglang/pull/55232) — document the H200 deployment settings for GLM-5.3 FP8, including attention backends, chunked prefill and HiCache sizing.
- Closed, not merged · [Dynamo#17016](https://github.com/ai-dynamo/dynamo/pull/17016) — Qwen3-VL transceiver config ([issue #17015](https://github.com/ai-dynamo/dynamo/issues/17015); closed).

**Additional reports**

- Open issue · [Dynamo#16768](https://github.com/ai-dynamo/dynamo/issues/16768) — multimodal preprocessing blocks token streaming.
- Open issue · [TRT-LLM#20141](https://github.com/NVIDIA/TensorRT-LLM/issues/20141) — video sampling and timestamp metadata.
- Open issue · [Dynamo#16155](https://github.com/ai-dynamo/dynamo/issues/16155) — encode-worker request-ack timeout.
- Open issue · [Dynamo#16154](https://github.com/ai-dynamo/dynamo/issues/16154) — redundant decode-side video processing.
- **Fixed upstream · 2026-11-13 (UTC+8)** · [TRT-LLM#20138](https://github.com/NVIDIA/TensorRT-LLM/issues/20138) — video timestamps and frame markers in native Python E/PD ([upstream fix #20497](https://github.com/NVIDIA/TensorRT-LLM/pull/20497)).

</details>

<sub>[NVIDIA 博客作者页](https://blogs.nvidia.cn/blog/author/liujohn/) · Views are my own.</sub>
