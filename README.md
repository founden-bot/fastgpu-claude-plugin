# FastGPU

Live cloud GPU rental prices from GPU marketplaces, neoclouds and hyperscalers, the cheapest GPU setups that can run an AI job, and a procurement skill that keeps Claude inside your budget before anything is rented.
<!-- workload-budget -->
## Budget a quarter of fine-tuning, serving and batch inference

[Compare live rentals](https://fastgpu-gpu-workload-budget.static.hf.space/#from=claude) for one dense model. Include startup time, spot interruptions, disk and transfer charges. Reopen the link before renting to see how the total changed.

In Claude Code run `/plugin install fastgpu --marketplace founden-bot/fastgpu-claude-plugin`. If already installed, update the plugin and reload it. The [workload budget skill](skills/gpu-workload-budget/) also compares month-to-month servers for the endpoint. Try this example.

> /fastgpu:gpu-workload-budget Budget an 8B dense model for Q1 2027. Run 13 QLoRA jobs of 50M tokens each, serve it 24 hours a day and process 90 offline batches of 50M input and 10M output tokens each. Compare spot with one interruption per job against on-demand. Keep the total under $500.

The optional local calculator uses Node.js with built-in fetch. It sends numeric sizing inputs and workload settings to the public FastGPU price APIs. Your spending limit and cost adjustments stay local unless you share the plan link. The hosted MCP connection alone supports individual job and inference quotes.
<!-- /workload-budget -->


## What it adds

- **The FastGPU connector** (`https://fastgpu.co/api/mcp`, no account and no key). Ten read-only tools:
  - `match_workload`: describe a job (serve or fine-tune an open-weight model, a model size, or a GPU need) and get up to eight GPU setups that can run it, each with the GPU count, the price per hour for the whole setup, why it fits, how fresh the price is, and a link to the GPU's live price page. Optional hard limits leave out every setup above a price per hour, above a total for the job, or with a price quote older than you allow.
  - `list_gpu_prices`: the cheapest current rental price of every GPU model, with the provider and a link.
  - `estimate_finetune_cost`: for a LoRA, QLoRA or full fine-tune of an open model, the GPU memory it needs and, for every GPU that can hold it, how long the run takes (using real measured speeds across 8 rented cloud GPUs: B200, H200, H100 SXM, A100 80GB, RTX 5090, RTX 4090, RTX PRO 4500, A40) and what the whole job costs at that GPU's live price.
  - `plan_gpu_job`: unified job cost, wall-clock runtime, multi-GPU scale-up, and spot vs on-demand checkpoint tradeoff planner for LoRA/QLoRA, GRPO reasoning, Flux/video LoRA, and batch inference runs (`GET /api/v1/job-cost`).
  - `plan_monthly_inference`: 24/7 monthly inference and generation cost planner for self-hosted LLMs (vLLM/SGLang), ComfyUI video/image farms, Whisper audio transcription, and embeddings, comparing flexible hourly clouds against flat-rate monthly GPU servers (`GET /api/v1/inference-cost`).
  - `estimate_creative_gpu_cost`: real cost per video-minute (Wan 2.2, LTX 2.5, HunyuanVideo 1.5/13B), cost per 1,000 images (Z-Image Turbo, FLUX.1-dev), and cost per LoRA run (Z-Image Turbo, FLUX.2 klein 4B, Wan 2.2 14B, HunyuanVideo 1.5) across 1x/2x/4x/8x parallel GPUs, on-demand vs spot tradeoffs, and 1-click RunPod ComfyUI/AI-Toolkit templates (`GET /api/v1/creative-cost`).
  - `get_model_gpu_matrix`: live Q1 2027 Model-to-GPU Cost & Throughput Matrix across 15 open-weight LLMs and video/image models on B200, H200, H100 SXM, RTX 5090, and RTX 4090 (`GET /api/v1/matrix`, or `/gpu-prices.md`).
  - `list_llm_serving_speeds`: real hardware-timed vLLM serving speeds (95 runs across H100 SXM, RTX PRO 6000, A100 80GB, RTX 5090, and RTX 4090 for 1 to 256 concurrent users) with live on-demand hourly rates, $/1M output tokens, median TTFT, and direct rental links (`GET /api/v1/serving-speeds`, Zenodo DOI `10.5281/zenodo.25646179`).
  - `price_gpu_cluster`: for a cluster of data-center GPUs held for weeks, months or years (for example 64 B200 for 3 months), every posted cluster or commitment rate that applies to that exact size and term with the whole order's cost, the capacity listed on FastGPU's brokerage desk that could serve it, and a link to the desk's request form pre-filled with the order, where you get competing quotes for free.
  - `check_gpu_quote`: benchmark a quoted GPU cluster or reserved contract rate against live market medians and posted cluster rates (`GET /api/v1/quote-check`).
- **The `gpu-procurement` skill**: Claude turns your budget into those limits, checks the answer, recommends the cheapest setup that fits, shows you the plan and the source of every price, and only after you say yes hands the launch to the provider's own tooling (Runpod's MCP server, SkyPilot, Hugging Face Jobs) or gives you the provider's page.

This plugin only compares prices and links to the request form. Its tools never file a request, rent, reserve, launch or pay for a GPU, and they have no access to your cloud accounts. Launching happens in tools you connect yourself, on your own provider account.

## Use it

Ask Claude things like:

- "What is the cheapest cloud GPU per video-minute for Wan 2.2 720p or LTX 2.5 in ComfyUI, or to train a FLUX.2 / Wan 2.2 LoRA on RunPod vs Vast.ai?"
- "What's the cheapest way to fine-tune Qwen3 8B with QLoRA for 30M tokens using real measured GPU speeds?"
- "Plan a 6-hour GRPO or LoRA fine-tune job and compare on-demand vs spot with 15-minute checkpointing."
- "My AWS/GCP startup credits expire Dec 31: what do 8x H100 SXM or 1x L40S cost on RunPod or Vast.ai?"
- "I need to serve Llama 3 70B in the EU for under $4 an hour. Which GPU should I rent?"
- "What's the cheapest H100 I can rent right now?"

## Data

The connector sends FastGPU only the request itself: the job description and the filters you or Claude chose (for example a GPU, a model, a budget). It never receives your conversation, your files or your cloud credentials. FastGPU answers from its own price feed, built from providers' published prices and APIs, and does not save the request to its records (its hosting provider's standard request logs may hold it briefly). It records which tool was called and, when the client names itself, which assistant, with a one-way code that changes every day, for up to 180 days. The skill itself contacts no other service. Details: https://fastgpu.co/legal/privacy

Prices are in US dollars, change often, and are quotes for the moment they were fetched. Some of the links are from our partners. We might earn a commission if you click one.

## Support

https://fastgpu.co/support or hello@fastgpu.co


## Live Model-to-GPU Matrix & Markdown Feeds (v1.9.0)

- **`get_model_gpu_matrix`**: Compare live `$/hr`, `$/1M tokens`, LoRA/QLoRA fine-tuning, and ComfyUI video/image costs across 15 current open-weight models on B200, H200, H100 SXM, RTX 5090, and RTX 4090 (`GET https://fastgpu.co/api/v1/matrix`).
- **Citation-ready Markdown feeds**: [`/gpu-prices.md`](https://fastgpu.co/gpu-prices.md) and [`/model-gpu-matrix.md`](https://fastgpu.co/model-gpu-matrix.md), plus MCP resources `fastgpu://matrix/model-to-gpu` and `fastgpu://feeds/gpu-prices-markdown`.

## Q1 2027 GPU Rental vs. LLM API Break-Even & Bare-Metal Servers

- **[24/7 GPU Inference vs. LLM API Calculator](https://fastgpu.co/gpu-inference-cost-calculator?utm_source=github&utm_medium=readme&utm_campaign=fastgpu-claude-plugin)**: compare monthly self-hosted GPU bills against per-token LLM API spend for Qwen4-35B-A3B, DeepSeek-V4.1-Flash, GLM-5.4, and Llama 3.3 70B.
- **[Dedicated Bare-Metal GPU Servers](https://fastgpu.co/bare-metal-gpu?utm_source=github&utm_medium=readme&utm_campaign=fastgpu-claude-plugin)** and **[8-GPU Server Rental](https://fastgpu.co/8-gpu-server-rental?utm_source=github&utm_medium=readme&utm_campaign=fastgpu-claude-plugin)**: live monthly bare-metal H100, H200, B200, L40S, and RTX 5090 rates alongside [Vultr $300 starter credit](https://fastgpu.co/free-gpu-credits/vultr) and [Database Mart 10% off (FASTGPU10)](https://fastgpu.co/free-gpu-credits/databasemart).
- **[Interactive Hugging Face Space](https://huggingface.co/spaces/fastgpu/llm-inference-cost-calculator)**: browser-based Q1 2027 break-even estimator.

<!-- short-job-bill -->
### Short & repeated GPU job billing (`compare_short_gpu_jobs`)

Compare actual bills across repeated short GPU runs (CI tests, Whisper batches, ComfyUI bursts, OCR) with verified per-start minimum charges and hourly-vs-bill ranking reversals via `compare_short_gpu_jobs` or [fastgpu.co/gpu-cost-calculator](https://fastgpu.co/gpu-cost-calculator?utm_source=claude&utm_medium=plugin&utm_campaign=short-gpu-jobs).
<!-- /short-job-bill -->

<!-- vram-benchmark-2027 -->
### 2027 Live Cloud GPU `$/GB-VRAM/hr` & H100 / A100 / RTX 4090 Comparison

Compare live cost per GB of VRAM (`$/GB-VRAM/hr`) and memory bandwidth per dollar (`GB/s per $/hr`) across 69 GPU clouds ([live matrix](https://fastgpu.co/gpu-pricing?utm_source=claude&utm_medium=plugin&utm_campaign=vram-price-2027) | [Open in Colab](https://colab.research.google.com/github/founden-bot/fastgpu-cloud-gpu-prices/blob/main/notebooks/2027_vram_price_and_h100_a100_4090_picker.ipynb) | [Zenodo DOI 10.5281/zenodo.25888266](https://zenodo.org/records/25888266)):

- **RTX 4090 (24 GB):** [$0.17/hr Packet.ai](https://fastgpu.co/providers/packet/rtx-4090?utm_source=claude&utm_medium=plugin&utm_campaign=vram-price-2027) ($0.0071/GB-hr) | [$0.31/hr Vast.ai](https://fastgpu.co/providers/vast/rtx-4090?utm_source=claude&utm_medium=plugin&utm_campaign=vram-price-2027) | [$0.34/hr RunPod](https://fastgpu.co/providers/runpod/rtx-4090?utm_source=claude&utm_medium=plugin&utm_campaign=vram-price-2027)
- **RTX PRO 6000 (96 GB):** [$0.76/hr Packet.ai](https://fastgpu.co/providers/packet/rtx-pro-6000?utm_source=claude&utm_medium=plugin&utm_campaign=vram-price-2027) ($0.0079/GB-hr)
- **A100 80GB:** [$0.79/hr Packet.ai](https://fastgpu.co/providers/packet/a100-80gb?utm_source=claude&utm_medium=plugin&utm_campaign=vram-price-2027) | [$0.87/hr Vast.ai](https://fastgpu.co/providers/vast/a100-80gb?utm_source=claude&utm_medium=plugin&utm_campaign=vram-price-2027) | [Vultr $300 free credit (125 hrs)](https://fastgpu.co/providers/vultr/a100-80gb?utm_source=claude&utm_medium=plugin&utm_campaign=vram-price-2027)
- **H100 PCIe & H100 SXM (80 GB):** [H100 PCIe $1.99/hr on RunPod (+ $10 Google bonus)](https://fastgpu.co/providers/runpod/h100-pcie?utm_source=claude&utm_medium=plugin&utm_campaign=vram-price-2027) | [H100 SXM $1.74/hr on Vast.ai](https://fastgpu.co/providers/vast/h100-sxm?utm_source=claude&utm_medium=plugin&utm_campaign=vram-price-2027)

Some of the links are from our partners. We might earn a commission if you click one.
<!-- /vram-benchmark-2027 -->
