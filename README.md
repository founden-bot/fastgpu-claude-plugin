# FastGPU

Live cloud GPU rental prices from GPU marketplaces, neoclouds and hyperscalers, the cheapest GPU setups that can run an AI job (open-weight LLMs, ComfyUI/Flux image models, and Wan/Hunyuan/LTX video models), and a procurement skill that keeps Claude inside your budget before anything is rented.

## What it adds

- **The FastGPU connector** (`https://fastgpu.co/api/mcp`, no account and no key). Five read-only tools:
  - `match_workload`: describe a job (run ComfyUI/FLUX.1/FLUX.2, generate video with Wan 2.2, HunyuanVideo 1.5 or LTX-2, or serve/fine-tune Qwen, DeepSeek-R1 70B, Llama 3.3 70B or any Hugging Face model) and get up to eight GPU setups that can run it cleanly without OOM, each with the GPU count, the price per hour for the whole setup, why it fits, how fresh the price is, and a link to the GPU's live price page. Optional hard limits leave out every setup above a price per hour, above a total for the job, or with a price quote older than you allow.
  - `list_gpu_prices`: the cheapest current rental price of every GPU model, with the provider and a link.
  - `estimate_finetune_cost`: for a LoRA, QLoRA or full fine-tune of an open model, the GPU memory it needs and, for every GPU that can hold it, how long the run takes and what the whole job costs at that GPU's live price.
  - `price_gpu_cluster`: for a cluster of data-center GPUs held for weeks, months or years (for example 64 B200 for 3 months), every posted cluster or commitment rate that applies to that exact size and term with the whole order's cost, the capacity listed on FastGPU's brokerage desk that could serve it, and a link to the desk's request form pre-filled with the order, where you get competing quotes for free.
  - `check_gpu_quote`: check a seller's GPU cluster quote against posted cloud rates and open desk capacity.
- **The `gpu-procurement` skill**: Claude turns your budget into those limits, checks the answer, recommends the cheapest setup that fits, shows you the plan and the source of every price, and only after you say yes hands the launch to the provider's own tooling (Runpod's MCP server, SkyPilot, Hugging Face Jobs) or gives you the provider's page.

This plugin only compares prices and links to the request form. Its tools never file a request, rent, reserve, launch or pay for a GPU, and they have no access to your cloud accounts. Launching happens in tools you connect yourself, on your own provider account.

## Use it

Ask Claude things like:

- "What's the cheapest GPU box to run Wan 2.2 or HunyuanVideo 1.5 in ComfyUI without OOM?"
- "What's the cheapest way to run FLUX.1-dev FP8 or FLUX.2-dev right now?"
- "What's the cheapest way to fine-tune Mistral 7B with LoRA for about 3 hours? Keep it under $5 in total."
- "I need to serve Llama 3.3 70B or DeepSeek-R1 70B in the EU for under $4 an hour. Which GPU should I rent?"
- "What's the cheapest H100 I can rent right now?"

Web model-to-GPU calculators & guides: [VRAM calculator](https://fastgpu.co/vram-calculator) · [Best GPU by model & workload](https://fastgpu.co/best-gpu-for) · [ComfyUI](https://fastgpu.co/best-gpu-for/comfyui) · [Wan 2.2](https://fastgpu.co/best-gpu-for/wan-2-2) · [HunyuanVideo](https://fastgpu.co/best-gpu-for/hunyuan-video) · [LTX-2](https://fastgpu.co/best-gpu-for/ltx-video)

## Data

The connector sends FastGPU only the request itself: the job description and the filters you or Claude chose (for example a GPU, a model, a budget). It never receives your conversation, your files or your cloud credentials. FastGPU answers from its own price feed, built from providers' published prices and APIs, and does not save the request to its records (its hosting provider's standard request logs may hold it briefly). It records which tool was called and, when the client names itself, which assistant, with a one-way code that changes every day, for up to 180 days. The skill itself contacts no other service. Details: https://fastgpu.co/legal/privacy

Prices are in US dollars, change often, and are quotes for the moment they were fetched. Some of the links are from our partners. We might earn a commission if you click one.

## Support

https://fastgpu.co/support or hello@fastgpu.co
