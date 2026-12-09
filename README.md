# Liquid LFM3-1.7B vs. Bielik 11B Instruct

> [!IMPORTANT]
> **Bielik vLLM setup for tool calling and reasoning.** Use vLLM 0.24 or newer with the chat template shipped with Bielik 11B v3.2 Instruct. Enable automatic tool choice and load SpeakLeash’s `bielik_vllm_tool_parser.py` and `bielik_vllm_reasoning_parser.py`. These plugins turn Bielik’s output into the structured `tool_calls` an agent can execute and keep reasoning separate from the final answer a benchmark scores. Both plugins run inside vLLM and require no additional API calls. [SpeakLeash tools](https://github.com/speakleash/bielik-tools/tree/main/tools) · [v3.2 launch command](https://huggingface.co/speakleash/Bielik-11B-v3.2-Instruct#serving-with-vllm-tool-calling-and-reasoning)

Scores come from model reports and Fabryka evaluations. A dash means no score for that benchmark and variant was found in the cited sources. Evaluation settings may differ between publishers.

### Fabryka measurements contributed by Relaw

| Benchmark | Liquid LFM3-1.7B | Bielik 11B v3.2 Instruct |
|---|---:|---:|
| [τ³-bench, four-domain average](results/tau3-bench-4-domains-average/) | 64.91 | 14.42 |
| [IFEval](results/ifeval/) | 95.19 | 73.20 |
| [BFCL V4, multi-turn only](results/bfcl-v4/) | 61.9 | 13.4 |

Source: Walery Kusznirski, *LFM3-1.7B i Bielik 11B w układzie tabeli Liquid*, Fabryka AI, 3 December 2026.

Both models ran in vLLM with BF16 precision. Bielik used vLLM 0.32.0 with a 32,768-token context, the tool-call parser from `bielik-tools` and the chat template from its model card.

| Benchmark | Fabryka evaluation settings |
|---|---|
| τ³-bench | `tau2-bench` 1.0.1, averaged over retail, airline, telecom and banking_knowledge. Pass¹ estimated from four trials per task, with `gpt-5.2` as the simulated customer and agent temperature 0.2. |
| IFEval | Prompt-level strict accuracy on 541 prompts, temperature 0. |
| BFCL V4 | Temperature 0, up to 32,768 output tokens. The breakdown below excludes web search. |

| BFCL V4 category | LFM3-1.7B (%) | Bielik 11B v3.2 (%) |
|---|---:|---:|
| non_live | 86.9 | 87.8 |
| live | 80.6 | 76.7 |
| irrelevance | 84.5 | 61.5 |
| multi_turn | 61.9 | 13.4 |
| memory kv | 51.6 | 9.0 |
| memory vector | 71.6 | 16.8 |
| memory rec_sum | 65.8 | 32.3 |

Bielik scored within four percentage points of LFM3 on the non_live and live function-call categories. The gap widened to 48.5 points on multi-turn tasks and ranged from 33.5 to 54.8 points across the three memory categories.

Fabryka has prepared the datasets and is evaluating Bielik under a common protocol on IFBench, IFStruct, Multi-IF, GPQA, LiveCodeBench, SciCode, Claw-Eval, EnterpriseOps-Gym, AutomationBench, ToolSandbox, HLE and AA-Omniscience.

### Benchmark scores by model version

Each benchmark links to its results folder. **Can run without external APIs?** “Yes” includes self-hosted judges, simulators and task services after setup. External fees exclude local compute. Using a different judge, simulator or retrieval configuration can change the score, so record those choices with the result. 🟢 Yes · 🟡 Depends on the tasks · 🔴 External API required for the listed setup.

| Category | Benchmark | Liquid LFM3-1.7B | Bielik 11B best reported | Notes | Can run without external APIs? | Public workload per target | External API cost (self-hosted target) |
|---|---|---:| ---: | --- | --- |---|---|
| Agents | [LiveClaw](results/liveclaw/) | 45.60 | 4.02 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/374) · 134 tasks × 3, Claude judge | 🟢 **Yes**. Some tasks call a configurable LLM judge. Other tasks use local checks. [Task formats](https://github.com/Mosi-AI/LiveClawBench/blob/main/docs/en/reference/task-format.md) | 134 tasks (v0.2.1) | $0 with self-hosted helpers |
| Agents | [Claw-Eval General (EN), average](results/claw-eval-general-en-average/) | 68.64 | 32.1 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/373) · 83 tasks × 3, Claude judge | 🟡 **Depends on the tasks**. A local grader can replace Gemini. Live-search tasks require a search API key. General EN uses a Gemini 3 Flash grader. Both metrics use the same three graded trials. [Harness](https://github.com/claw-eval/claw-eval) | 107 EN tasks in the Fabryka set × 3 trials = 321 trajectories. The [Hugging Face general split](https://huggingface.co/datasets/claw-eval/Claw-Eval/viewer/default/general) contains 101 EN tasks. | Search usage + optional hosted grader |
| Agents | [Claw-Eval General (EN), pass³](results/claw-eval-general-en-pass3/) | 51.40 | 2.41 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/373) · 83 tasks × 3, Claude judge | 🟡 **Depends on the tasks**. A local grader can replace Gemini. Live-search tasks require a search API key. General EN uses a Gemini 3 Flash grader. Both metrics use the same three graded trials. [Harness](https://github.com/claw-eval/claw-eval) | Same 321 Fabryka trajectories across three trials | $0 incremental with saved grades |
| Agents | [BrowseComp-Plus (OpenClaw subset)](results/browsecomp-plus-openclaw-subset/) | 37.00 |  | No reported score. | 🟢 **Yes**. A local search index handles retrieval. The Qwen3-32B answer judge can also run locally. [Judging guide](https://github.com/texttron/BrowseComp-Plus/blob/main/docs/llm_as_judge.md) | Subset size unconfirmed (830 queries upstream) | $0 with local index and Qwen judge |
| Agents | [WebArena-Verified](results/webarena-verified/) | 38.42 |  | No reported score. | 🟢 **Yes**. Self-host the websites and score browser traces with deterministic evaluators. [Harness](https://github.com/ServiceNow/webarena-verified) | 812 tasks | $0 |
| Agents | [EnterpriseOps-Gym](results/enterpriseops-gym/) | 28.20 |  | No reported score. | 🟢 **Yes**. Run the domain servers locally. SQL checks the final database state. [Harness](https://github.com/ServiceNow/EnterpriseOps-Gym) | 649 public tasks | $0 |
| Agents | [AutomationBench (public)](results/automationbench-public/) | 41.29 | 0.00 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/326) | 🟢 **Yes**. The public tasks simulate SaaS tools and check the final state with assertions. [Harness](https://github.com/zapier/AutomationBench) | 600 public tasks | $0 |
| Tool use | [BFCL V4](results/bfcl-v4/) | 71.39 |  | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/328) · Partial coverage only | 🔴 **No for the full suite**. Function-call AST checks run locally. The web-search tasks call SerpAPI. [Liquid’s search implementation](https://github.com/Liquid4All/bfcl-liquid-public/blob/main/berkeley-function-call-leaderboard/bfcl_eval/eval_checker/multi_turn_eval/func_source_code/web_search.py) | Version-dependent; 200 web-search cases | Search credits per query issued |
| Tool use | [ToolSandbox](results/toolsandbox/) | 80.36 | 45.2 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/351) · 808 scenarios | 🔴 **No with the documented external tools**. A user simulator supplies dialogue turns (GPT-4o in the reference example). Search scenarios also call RapidAPI. [Harness](https://github.com/apple-aiml-research/ToolSandbox) | 1,032 scenarios | Optional hosted simulator + RapidAPI usage |
| Tool use | [MCP-Atlas](results/mcp-atlas/) | 32.57 | 0.60 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/371) · 500 tasks | 🔴 **No with the documented external tools**. An LLM judge scores answers. Some MCP servers also need external service keys. [Harness](https://github.com/scaleapi/mcp-atlas) | 500 public tasks | Optional hosted judge + task-specific service fees |
| Tool use | [τ³-bench (4 domains), average](results/tau3-bench-4-domains-average/) | 68.01 | 20.81 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/352) · 370/375 tasks | 🟢 **Yes**. A second LLM simulates the user. OpenAI is recommended, the simulator is configurable, and some tasks also use an LLM grader. Use offline BM25 for banking. The default alltools configuration uses hosted embeddings. [Retrieval configurations](https://github.com/sierra-research/tau2-bench/blob/main/src/tau2/knowledge/README.md) · [Protocol](https://github.com/sierra-research/tau2-bench/blob/main/docs/leaderboard-submission.md) | 375 tasks in the [Harbor release](https://hub.harborframework.com/tasks) | $0 with self-hosted helpers |
| Agentic coding | [SWE-bench Verified (OpenCode)](results/swe-bench-verified-opencode/) | 43.40 | 0.20 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/376) · 499 scored | 🟢 **Yes**. Point OpenCode at the target. Repository tests grade the patch in a container. [Harness](https://github.com/SWE-bench/SWE-bench) | 500 issues | $0 |
| Agentic coding | [SWE-bench Multilingual (OpenCode)](results/swe-bench-multilingual-opencode/) | 23.00 | 0.00 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/377) · 299 scored | 🟢 **Yes**. Point OpenCode at the target. Repository tests grade the patch in a container. [Harness](https://github.com/SWE-bench/SWE-bench) | 300 issues | $0 |
| Agentic coding | [Terminal-Bench 2.1 (OpenCode)](results/terminal-bench-2-1-opencode/) | 12.92 |  | No reported score. | 🟢 **Yes**. OpenCode uses the target model and task-specific tests grade the resulting environment. [Release notes](https://www.tbench.ai/news/terminal-bench-2-1) | 89 tasks | $0 |
| Coding | [LiveCodeBench v6](results/livecodebench-v6/) | 73.46 | 16.68 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/336) · 1,055 problems | 🟢 **Yes**. Execute generated programs against the supplied test cases. [Harness](https://github.com/LiveCodeBench/LiveCodeBench) | 454 problems (Aug 2024–May 2025 window) | $0 |
| Coding | [LiveCodeBench Pro 25Q2](results/livecodebench-pro-25q2/) | 31.74 | 1.80 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/338) · 167 problems | 🟢 **Yes**. The local contest judge compiles and tests each submission. [Harness](https://github.com/GavinZhengOI/LiveCodeBench-Pro) | 167 problems (2025 Q2 easy/medium split) | $0 |
| Coding | [SciCode](results/scicode/) | 28.47 | 2.43 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/339) · 288 subproblems | 🟢 **Yes**. Run the generated scientific code against the reference tests. [Harness](https://github.com/scicode-bench/SciCode) | 65 test problems (80 including development) | $0 |
| Instruction following | [IFEval](results/ifeval/) | 96.66 | 74.31 | [v3.2 technical report](https://arxiv.org/pdf/2612.10041) | 🟢 **Yes**. Python checkers verify the instructions. [Checkers](https://github.com/google-research/google-research/tree/master/instruction_following_eval) | 541 prompts | $0 |
| Instruction following | [IFBench](results/ifbench/) | 73.03 | 18.00 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/370) · T=0.3 | 🟢 **Yes**. Each constraint has a verification function. [Checkers](https://github.com/allenai/IFBench) | 300 prompts in the [test file](https://github.com/allenai/IFBench/blob/main/data/IFBench_test.jsonl) | $0 |
| Instruction following | [IFStruct](results/ifstruct/) | 93.72 | 32.10 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/370) · T=0.3 | 🟢 **Yes**. Local validators check JSON or YAML structure, schemas and formatting. [Validator](https://github.com/Liquid4All/ifstruct) | 2,000 prompts | $0 |
| Instruction following | [Multi-IF](results/multi-if/) | 89.10 | 48.58 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/370) · T=0.3 | 🟢 **Yes**. The turns are in the dataset. Local instruction checkers score the responses. [Harness](https://github.com/facebookresearch/Multi-IF) | 4,501 conversations × 3 turns | $0 |
| Knowledge | [GPQA Diamond](results/gpqa-diamond/) | 63.37 | 37.9 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/335) · exploratory, 8K output cap | 🟢 **Yes**. Extract the multiple-choice answer and compare it with the key. [Scorer](https://github.com/UKGovernmentBEIS/inspect_evals/blob/main/src/inspect_evals/gpqa/gpqa.py) | 198 questions | $0 |
| Knowledge | [Humanity's Last Exam (no tools)](results/humanitys-last-exam-no-tools/) | 7.17 | 5.42 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/358) · text only, Claude judge | 🟢 **Yes**. The candidate answers unaided. A separate LLM grades its answer. [Official grader](https://github.com/centerforaisafety/hle/blob/main/hle_eval/run_judge_results.py) | 2,500 public questions before modality filtering | $0 with self-hosted helpers |
| Knowledge | [Humanity's Last Exam (with tools)](results/humanitys-last-exam-with-tools/) | 13.90 |  | No reported score. | 🔴 **No with the documented external tools**. Same LLM grading step. Search-enabled setups also call a search provider. [Search harness](https://github.com/Liquid4All/search_evals) | Same pool, separate tool-enabled run | Optional hosted judge + tool usage |
| Knowledge | [AA-Omniscience (public)](results/aa-omniscience-public/) | 0.50 | -77.33 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/327) · 600 questions, GPT judge | 🟢 **Yes**. One LLM grading pass labels responses as correct, incorrect or unattempted for all three metrics. [Grading protocol](https://huggingface.co/datasets/ArtificialAnalysis/AA-Omniscience-Public-v1.1) | 600 questions in [public v1](https://huggingface.co/datasets/ArtificialAnalysis/AA-Omniscience-Public), 300 in public v1.1. Liquid’s version is unconfirmed. | $0 with self-hosted helpers |
| Knowledge | [AA-Omniscience accuracy (public)](results/aa-omniscience-accuracy-public/) | 7.07 | 11.17 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/327) | 🟢 **Yes**. One LLM grading pass labels responses as correct, incorrect or unattempted for all three metrics. [Grading protocol](https://huggingface.co/datasets/ArtificialAnalysis/AA-Omniscience-Public-v1.1) | Same responses as the index above (version unconfirmed) | $0 incremental with saved grades |
| Knowledge | [AA-Omniscience non-hallucination (public)](results/aa-omniscience-non-hallucination-public/) | 92.93 | 0.38 | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/327) · 100 − reported 99.62 hallucination rate | 🟢 **Yes**. One LLM grading pass labels responses as correct, incorrect or unattempted for all three metrics. [Grading protocol](https://huggingface.co/datasets/ArtificialAnalysis/AA-Omniscience-Public-v1.1) | Same responses as the index above (version unconfirmed) | $0 incremental with saved grades |
| Long context | [AA-LCR](results/aa-lcr/) | 52.83 |  | [v3.1](https://github.com/slayerlabs/benchmarks-fabryka-ai/pull/340) · N/A (context limit) | 🟢 **Yes**. An LLM judge checks the answer against the reference. [Scoring protocol](https://huggingface.co/datasets/ArtificialAnalysis/AA-LCR) | 100 questions (~100K input tokens each) | $0 with self-hosted helpers |
| Long context | [RULER 128K](results/ruler-128k/) | 65.56 |  | N/A for v3.1 and v3.2 (32K native context). | 🟢 **Yes**. Generate the synthetic tasks locally and score predictions against their answer keys. [Harness](https://github.com/NVIDIA/RULER) | Configurable; 6,500 at 500 examples × 13 tasks | $0 |
| **Overall** | **Average across all 29 scores** | **49.37** |  | No combined average across versions. | — | — | — |

The Notes column identifies the version with the higher available score for that row, or the only version with a reported score. The source and qualifiers describe the run. The column combines model versions and evaluation settings, so it has no overall model average. Relaw’s v3.2 measurements appear separately above.

Liquid reports the full suite and its average. [LFM3-1.7B model card](https://huggingface.co/LiquidAI/LFM3-1.7B)

Bielik reports IFEval in section 7.14 and GPQA Diamond in Appendix A. Its BFCL evaluation covers eight single-turn categories, so the overall BFCL V4 score is left open. [Bielik 11B v3.2 technical report](https://arxiv.org/pdf/2612.10041)

### Estimating a run budget

Counts describe public releases or the named evaluation windows. Liquid’s exact sample lists, token logs and bills are unavailable here. Multiply independent runs by the number of models and trials. Claw-Eval and AA-Omniscience each produce multiple metrics from one set of graded responses. [Liquid evaluation settings](https://huggingface.co/LiquidAI/LFM3-1.7B) · [LiveCodeBench split sizes](https://research.nvidia.com/labs/nemotron/files/Nemotron-Cascade.pdf) · [BrowseComp-Plus corpus](https://texttron.github.io/BrowseComp-Plus/)

External fees exclude GPU time, container hosting and storage. For each hosted judge or simulator, multiply its total input and output tokens by their respective provider rates and add tool charges. For example, 300 answers graded once at 1,000 input and 100 output tokens each use 0.30M input and 0.03M output tokens. At illustrative rates of $1/M input and $5/M output, that grading pass costs **$0.45 per target**. Agent turns, retries and long transcripts can substantially increase billed usage.

For BFCL, a web-search case can issue multiple queries. SerpAPI lists its Starter plan at **$25/month for 1,000 searches**. Budget against available monthly credits and actual search calls. [SerpAPI pricing](https://serpapi.com/pricing)
