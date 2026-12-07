# Qwen4

Qwen4-Max: your new AI teammate for work, creativity, and discovery.

Qwen4-Max is built on the new Qwen4 architecture, with a 2.4-trillion-parameter backbone, native vision capabilities, and a one-million-token context window. It advances real-world productivity through greater proficiency with professional tools, stronger long-horizon task execution, and higher-quality deliverables.

[Read the blog](https://qwen.ai/blog?id=qwen4-max) · [Discussions](https://github.com/AlibabaCloud-Official/Qwen4/discussions)

## Highlights

- **A significant step up from Qwen3.8-Max.** Stronger performance across nearly every capability evaluated, spanning coding, work, and long-horizon tasks.
- **Fewer tokens, lower cost.** On Work360, token usage drops by about 24% (Xhigh effort) and 35% (High effort) versus Qwen3.8-Max. On Terminal-Bench 4.0, the reductions are about 48% and 49%. API prices are lower than Qwen3.8-Max, and the average cost per task on Work360 falls from $4.43 to $1.67, a 62% reduction.
- **Professional work.** Qwen4-Max scored 52.69 on Work360, up from 47.74 for Qwen3.8-Max. The Work360 taxonomy covers 26 Tier-1 domains, 182 Tier-2 subdomains, and 721 Tier-3 specialized fields.
- **Long-running 24/7 agents.** Autonomous planning and continuous iteration, with Live Delivery: a usable first version early, successive releases after that, and users in control throughout.
- **Scientific discovery.** Closed-loop dry and wet lab work, and autonomous drug-discovery research.

## Architecture

Qwen4-Max has 2.4T backbone parameters, 71B activated per token, and an additional 328B N-gram Embedding parameters. The architecture upgrades the sparse MoE model across attention, residual connections, and embeddings:

- **GDN + Qwen Sparse Attention (QSA):** Gated DeltaNet layers compress history into fixed-size states, and QSA selects relevant context at micro-block granularity to cut attention and indexing costs on long sequences.
- **Gated Residual (GR):** Four parallel residual branches with dynamic read and write gates improve information flow and training stability.
- **N-gram Embedding:** Context-based lookups at the second layer expand model capacity with little additional computation.

Pre-training at the 2.4T scale ran smoothly, with no loss spikes. Qwen4-Max-Base achieved the lowest bits per byte among the five checkpoints evaluated, with about 5–13% lower BPB than Qwen3.8-Max-Base while activating 25% fewer parameters.

## Real-world use cases

| Area | What Qwen4-Max does |
|---|---|
| 3D modeling | Uses Blender for geometry, scene assembly, materials, lighting, and rendering. |
| Game development | Works with Unity, Unreal Engine, and Godot to build playable games from a single natural-language brief. |
| Manufacturing | Production-line planning, part design, and machining verification. In one showcase, programming effort per workpiece fell from about 475 minutes to 24 minutes (about 95%). |
| Finance | Calls 90 MCP tools for research and delivers Excel workbooks and editable PowerPoint decks with traceable sources. |
| Law | In a pre-IPO due diligence case, organized 198 working papers into 14 folders and produced an 86-page report with working paper citations for every conclusion. |
| Healthcare | Reviews complex clinical records, including lab reports, progress notes, and 1,433 medical images, to support clinical decisions. |

## Scientific discovery

- **Coolant material:** In a 48-hour agent run on Deep Principle's Mira platform, Qwen4 screened a candidate space of 2.7 million molecules and, after four closed-loop iterations, obtained an experimentally validated new coolant molecule.
- **Drug discovery:** On DP Technology's PharmMaster platform, Qwen4-Max targeted the NLRP3 inflammasome with 454 tool calls, 3,239 computational metric evaluations, and 24 candidate molecules. The final candidate's nominal binding affinity is estimated at about 3.6 times that of the reference.

## Safety

Alibaba embeds model governance throughout the model lifecycle. On Last Secure Code Bench, Qwen4-Max's function-level pass rate for both functionality and security rose from 22.0% (Qwen3.8-Max) to 31.8%. Internal reviews found no capabilities posing large-scale cybersecurity risks and no significant uplift risk for CBRN.

## Get started

Qwen4-Max is available on QwenCloud, via the Token Plan or the API. It is also available on QwenWork, Qoder, and QwenStudio.
