# Liquid LFM3-1.7B vs. Bielik 11B v3.2 Instruct

Scores come from each model's published evaluation. A dash means no score for that benchmark and variant was found in the cited sources. Evaluation settings may differ between publishers.

Each benchmark links to its results folder.

| Category | Benchmark | Liquid LFM3-1.7B | Bielik 11B v3.2 Instruct |
|---|---|---:|---:|
| Agents | [LiveClaw](results/liveclaw/) | 45.60 | — |
| Agents | [Claw-Eval General (EN), average](results/claw-eval-general-en-average/) | 68.64 | — |
| Agents | [Claw-Eval General (EN), pass³](results/claw-eval-general-en-pass3/) | 51.40 | — |
| Agents | [BrowseComp-Plus (OpenClaw subset)](results/browsecomp-plus-openclaw-subset/) | 37.00 | — |
| Agents | [WebArena-Verified](results/webarena-verified/) | 38.42 | — |
| Agents | [EnterpriseOps-Gym](results/enterpriseops-gym/) | 28.20 | — |
| Agents | [AutomationBench (public)](results/automationbench-public/) | 41.29 | — |
| Tool use | [BFCL V4](results/bfcl-v4/) | 71.39 | — |
| Tool use | [ToolSandbox](results/toolsandbox/) | 80.36 | — |
| Tool use | [MCP-Atlas](results/mcp-atlas/) | 32.57 | — |
| Tool use | [τ³-bench (4 domains), average](results/tau3-bench-4-domains-average/) | 68.01 | — |
| Agentic coding | [SWE-bench Verified (OpenCode)](results/swe-bench-verified-opencode/) | 43.40 | — |
| Agentic coding | [SWE-bench Multilingual (OpenCode)](results/swe-bench-multilingual-opencode/) | 23.00 | — |
| Agentic coding | [Terminal-Bench 2.1 (OpenCode)](results/terminal-bench-2-1-opencode/) | 12.92 | — |
| Coding | [LiveCodeBench v6](results/livecodebench-v6/) | 73.46 | — |
| Coding | [LiveCodeBench Pro 25Q2](results/livecodebench-pro-25q2/) | 31.74 | — |
| Coding | [SciCode](results/scicode/) | 28.47 | — |
| Instruction following | [IFEval](results/ifeval/) | 96.66 | 74.31 |
| Instruction following | [IFBench](results/ifbench/) | 73.03 | — |
| Instruction following | [IFStruct](results/ifstruct/) | 93.72 | — |
| Instruction following | [Multi-IF](results/multi-if/) | 89.10 | — |
| Knowledge | [GPQA Diamond](results/gpqa-diamond/) | 63.37 | 36.36 |
| Knowledge | [Humanity's Last Exam (no tools)](results/humanitys-last-exam-no-tools/) | 7.17 | — |
| Knowledge | [Humanity's Last Exam (with tools)](results/humanitys-last-exam-with-tools/) | 13.90 | — |
| Knowledge | [AA-Omniscience (public)](results/aa-omniscience-public/) | 0.50 | — |
| Knowledge | [AA-Omniscience accuracy (public)](results/aa-omniscience-accuracy-public/) | 7.07 | — |
| Knowledge | [AA-Omniscience non-hallucination (public)](results/aa-omniscience-non-hallucination-public/) | 92.93 | — |
| Long context | [AA-LCR](results/aa-lcr/) | 52.83 | — |
| Long context | [RULER 128K](results/ruler-128k/) | 65.56 | — |
| **Overall** | **Average across all 29 scores** | **49.37** | **—** |

Liquid reports the full suite and its average. [LFM3-1.7B model card](https://huggingface.co/LiquidAI/LFM3-1.7B)

Bielik reports IFEval in section 7.14 and GPQA Diamond in Appendix A. Its BFCL evaluation covers eight single-turn categories, so the overall BFCL V4 score is left open. [Bielik 11B v3.2 technical report](https://arxiv.org/pdf/2612.10041)
