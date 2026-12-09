# Liquid LFM3-1.7B vs. Bielik 11B v3.2 Instruct

Scores come from each model's published evaluation. A dash means no score for that benchmark and variant was found in the cited sources. Evaluation settings may differ between publishers.

Each benchmark links to its results folder. **Target model alone?** covers both generating and grading a run after setup. “Yes” allows local code, containers and self-hosted task services. “No” identifies an extra judge, user simulator or external tool API. A self-hosted judge still counts as an extra model call. The dependencies describe the documented harnesses. Liquid’s exact service configuration is only partially documented.

| Category | Benchmark | Liquid LFM3-1.7B | Bielik 11B v3.2 Instruct | Target model alone? |
|---|---|---:|---:| --- |
| Agents | [LiveClaw](results/liveclaw/) | 45.60 | — | **No**. Some tasks call a configurable LLM judge. Other tasks use local checks. [Task formats](https://github.com/Mosi-AI/LiveClawBench/blob/main/docs/en/reference/task-format.md) |
| Agents | [Claw-Eval General (EN), average](results/claw-eval-general-en-average/) | 68.64 | — | **No**. General EN uses a Gemini 3 Flash grader. Both metrics use the same three graded trials. [Harness](https://github.com/claw-eval/claw-eval) |
| Agents | [Claw-Eval General (EN), pass³](results/claw-eval-general-en-pass3/) | 51.40 | — | **No**. General EN uses a Gemini 3 Flash grader. Both metrics use the same three graded trials. [Harness](https://github.com/claw-eval/claw-eval) |
| Agents | [BrowseComp-Plus (OpenClaw subset)](results/browsecomp-plus-openclaw-subset/) | 37.00 | — | **No**. A local search index handles retrieval. The Qwen3-32B answer judge can also run locally. [Judging guide](https://github.com/texttron/BrowseComp-Plus/blob/main/docs/llm_as_judge.md) |
| Agents | [WebArena-Verified](results/webarena-verified/) | 38.42 | — | **Yes**. Self-host the websites and score browser traces with deterministic evaluators. [Harness](https://github.com/ServiceNow/webarena-verified) |
| Agents | [EnterpriseOps-Gym](results/enterpriseops-gym/) | 28.20 | — | **Yes**. Run the domain servers locally. SQL checks the final database state. [Harness](https://github.com/ServiceNow/EnterpriseOps-Gym) |
| Agents | [AutomationBench (public)](results/automationbench-public/) | 41.29 | — | **Yes**. The public tasks simulate SaaS tools and check the final state with assertions. [Harness](https://github.com/zapier/AutomationBench) |
| Tool use | [BFCL V4](results/bfcl-v4/) | 71.39 | — | **No for the full suite**. Function-call AST checks run locally. The web-search tasks call SerpAPI. [Liquid’s search implementation](https://github.com/Liquid4All/bfcl-liquid-public/blob/main/berkeley-function-call-leaderboard/bfcl_eval/eval_checker/multi_turn_eval/func_source_code/web_search.py) |
| Tool use | [ToolSandbox](results/toolsandbox/) | 80.36 | — | **No**. A user simulator supplies dialogue turns (GPT-4o in the reference example). Search scenarios also call RapidAPI. [Harness](https://github.com/apple-aiml-research/ToolSandbox) |
| Tool use | [MCP-Atlas](results/mcp-atlas/) | 32.57 | — | **No**. An LLM judge scores answers. Some MCP servers also need external service keys. [Harness](https://github.com/scaleapi/mcp-atlas) |
| Tool use | [τ³-bench (4 domains), average](results/tau3-bench-4-domains-average/) | 68.01 | — | **No**. A second LLM simulates the user. OpenAI is recommended, the simulator is configurable, and some tasks also use an LLM grader. [Protocol](https://github.com/sierra-research/tau2-bench/blob/main/docs/leaderboard-submission.md) |
| Agentic coding | [SWE-bench Verified (OpenCode)](results/swe-bench-verified-opencode/) | 43.40 | — | **Yes**. Point OpenCode at the target. Repository tests grade the patch in a container. [Harness](https://github.com/SWE-bench/SWE-bench) |
| Agentic coding | [SWE-bench Multilingual (OpenCode)](results/swe-bench-multilingual-opencode/) | 23.00 | — | **Yes**. Point OpenCode at the target. Repository tests grade the patch in a container. [Harness](https://github.com/SWE-bench/SWE-bench) |
| Agentic coding | [Terminal-Bench 2.1 (OpenCode)](results/terminal-bench-2-1-opencode/) | 12.92 | — | **Yes**. OpenCode uses the target model and task-specific tests grade the resulting environment. [Release notes](https://www.tbench.ai/news/terminal-bench-2-1) |
| Coding | [LiveCodeBench v6](results/livecodebench-v6/) | 73.46 | — | **Yes**. Execute generated programs against the supplied test cases. [Harness](https://github.com/LiveCodeBench/LiveCodeBench) |
| Coding | [LiveCodeBench Pro 25Q2](results/livecodebench-pro-25q2/) | 31.74 | — | **Yes**. The local contest judge compiles and tests each submission. [Harness](https://github.com/GavinZhengOI/LiveCodeBench-Pro) |
| Coding | [SciCode](results/scicode/) | 28.47 | — | **Yes**. Run the generated scientific code against the reference tests. [Harness](https://github.com/scicode-bench/SciCode) |
| Instruction following | [IFEval](results/ifeval/) | 96.66 | 74.31 | **Yes**. Python checkers verify the instructions. [Checkers](https://github.com/google-research/google-research/tree/master/instruction_following_eval) |
| Instruction following | [IFBench](results/ifbench/) | 73.03 | — | **Yes**. Each constraint has a verification function. [Checkers](https://github.com/allenai/IFBench) |
| Instruction following | [IFStruct](results/ifstruct/) | 93.72 | — | **Yes**. Local validators check JSON or YAML structure, schemas and formatting. [Validator](https://github.com/Liquid4All/ifstruct) |
| Instruction following | [Multi-IF](results/multi-if/) | 89.10 | — | **Yes**. The turns are in the dataset. Local instruction checkers score the responses. [Harness](https://github.com/facebookresearch/Multi-IF) |
| Knowledge | [GPQA Diamond](results/gpqa-diamond/) | 63.37 | 36.36 | **Yes**. Extract the multiple-choice answer and compare it with the key. [Scorer](https://github.com/UKGovernmentBEIS/inspect_evals/blob/main/src/inspect_evals/gpqa/gpqa.py) |
| Knowledge | [Humanity's Last Exam (no tools)](results/humanitys-last-exam-no-tools/) | 7.17 | — | **No**. The candidate answers unaided. A separate LLM grades its answer. [Official grader](https://github.com/centerforaisafety/hle/blob/main/hle_eval/run_judge_results.py) |
| Knowledge | [Humanity's Last Exam (with tools)](results/humanitys-last-exam-with-tools/) | 13.90 | — | **No**. Same LLM grading step. Search-enabled setups also call a search provider. [Search harness](https://github.com/Liquid4All/search_evals) |
| Knowledge | [AA-Omniscience (public)](results/aa-omniscience-public/) | 0.50 | — | **No**. One LLM grading pass labels responses as correct, incorrect or unattempted for all three metrics. [Grading protocol](https://huggingface.co/datasets/ArtificialAnalysis/AA-Omniscience-Public-v1.1) |
| Knowledge | [AA-Omniscience accuracy (public)](results/aa-omniscience-accuracy-public/) | 7.07 | — | **No**. One LLM grading pass labels responses as correct, incorrect or unattempted for all three metrics. [Grading protocol](https://huggingface.co/datasets/ArtificialAnalysis/AA-Omniscience-Public-v1.1) |
| Knowledge | [AA-Omniscience non-hallucination (public)](results/aa-omniscience-non-hallucination-public/) | 92.93 | — | **No**. One LLM grading pass labels responses as correct, incorrect or unattempted for all three metrics. [Grading protocol](https://huggingface.co/datasets/ArtificialAnalysis/AA-Omniscience-Public-v1.1) |
| Long context | [AA-LCR](results/aa-lcr/) | 52.83 | — | **No**. An LLM judge checks the answer against the reference. [Scoring protocol](https://huggingface.co/datasets/ArtificialAnalysis/AA-LCR) |
| Long context | [RULER 128K](results/ruler-128k/) | 65.56 | — | **Yes**. Generate the synthetic tasks locally and score predictions against their answer keys. [Harness](https://github.com/NVIDIA/RULER) |
| **Overall** | **Average across all 29 scores** | **49.37** | **—** | — |

Liquid reports the full suite and its average. [LFM3-1.7B model card](https://huggingface.co/LiquidAI/LFM3-1.7B)

Bielik reports IFEval in section 7.14 and GPQA Diamond in Appendix A. Its BFCL evaluation covers eight single-turn categories, so the overall BFCL V4 score is left open. [Bielik 11B v3.2 technical report](https://arxiv.org/pdf/2612.10041)
