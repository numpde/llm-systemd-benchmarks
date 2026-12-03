# Local model benchmarks

[Open the results](https://numpde.github.io/llm-systemd-benchmarks/)

## System

- GPU 0: NVIDIA RTX PRO 4000 Blackwell · 24,467 MiB VRAM · 145 W
- GPU 1: NVIDIA RTX 2000 Ada Generation · 16,380 MiB VRAM · 70 W
- CPU: AMD Ryzen 9 7900X · 12 cores / 24 threads
- RAM: 192 GiB DDR5-5200 installed · about 188 GiB usable
- OS: Ubuntu 24.04.5 LTS · Linux 7.0.0-38-generic · x86-64
- NVIDIA driver: 595.99.02 · GPU link: PCIe, no NVLink

## Models

Package sizes count files on disk, including bundled helpers. Per-run RAM and VRAM measurements are on the results page.

| Model | Package | Source |
|---|---:|---|
| deepseek-v4_1-flash-1017-gsq-rco-coder-iq2_xxs | 171.08 GiB | [Upstream](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017); download origin unrecorded |
| ernie-5_5-flash-preview-mxfp4 | 155.27 GiB | [Download](https://huggingface.co/florian862-art/ERNIE-5.5-Flash-Preview-Basalt/tree/55ed83de7bf83a7e70c6741526acec10486489d9) |
| flint-1_1-ud-q4_k_xl | 23.38 GiB | [Download](https://huggingface.co/unsloth/flint-v1.1-GGUF/tree/3a53d35c54c9cc25c24d535df4d262e10ab04b33) |
| gpt-oss-120b-mxfp4 | 59.03 GiB | [Upstream](https://huggingface.co/openai/gpt-oss-120b); download origin unrecorded |
| gpt-oss-20b-antidoom-q4_k_m | 14.72 GiB | [Download](https://huggingface.co/mradermacher/gpt-oss-20b-antidoom-GGUF/tree/a468956b1aaf42d526e29c4f1c5c496673ff695e) |
| gpt-oss-20b-mxfp4 | 11.28 GiB | [Upstream](https://huggingface.co/openai/gpt-oss-20b); download origin unrecorded |
| inkling-2-mini-nvfp4-mx8 | 18.26 GiB | [Download](https://huggingface.co/jesdga/Inkling-2-Mini-Basalt/tree/8f4f9b050b077bd5173f3c8721ef3df538fb6a49) |
| minimax-m3_1-flash-maya-s | 114.05 GiB | [Download](https://huggingface.co/peasantsmith/MiniMax-M3.1-Flash-Maya-GGUF/tree/0ac574071c3322f02b540f3547f9ef1bc48eb494) |
| qwen3-coder-30b-a3b-instruct-q4_k_m | 17.28 GiB | [GGUF repository](https://huggingface.co/mradermacher/Qwen3-Coder-30B-A3B-Instruct-GGUF) |
| qwen3_8-27b-quasar-nvfp4 | 19.70 GiB | [Download](https://huggingface.co/jesdga/Qwen3.8-27B-Basalt/tree/10c9a90e0bf9e0809c37ae439c735647b835b74e) |
| qwen3_8-27b-ud-q6_k_xl | 24.14 GiB | [Upstream](https://huggingface.co/Qwen/Qwen3.8-27B); download origin unrecorded |
| qwen3_8-flash-next-gsq-rco-coder-iq1_m | 55.24 GiB | [Download](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-Coder-GGUF/tree/bba88856f8c3c0c9e40e45f82d05e228b814ac43) |
| qwen3_8-flash-next-nvfp4-dq6_k | 122.64 GiB | [Download](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt/tree/fc721830e519ab52012d372e89b90d9a7df30ff2) |
| ternary-bonsai-2_5-27b-q2_0-mtp | 7.37 GiB | [Download](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF/tree/f71afa90d5f8f07f0518b6105eaf9b50e2c6d210) |

Package sizes use captured acquisition manifests or dated model-store inspections, linked under Setup / config on the results page.

Container images, context, KV cache and speculative decoding settings are under Setup / config on the results page.
