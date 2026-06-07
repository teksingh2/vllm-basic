# vLLM Basic Tutorial

This repository contains a sequence of practical tasks designed to introduce you to [vLLM](https://github.com/vllm-project/vllm) and its core concepts, such as PagedAttention, offline inference, API serving, and performance tuning.

## Files Overview

Here is a short description of each file in this codebase:

- **`task_1_hf_baseline.py`**  
  **Naive HuggingFace Inference**: Sets the baseline for comparison by measuring the inference speed using raw HuggingFace transformers.

- **`task_2_vllm_inference.py`**  
  **vLLM Offline Inference**: Demonstrates offline inference with vLLM, allowing you to compare its optimized speed directly against the HuggingFace baseline.

- **`task_3_kv_cache_problem.py`**  
  **The KV Cache Problem**: Explains why memory matters by simulating KV cache memory fragmentation typical in contiguous memory allocation.

- **`task_4_paged_attention.py`**  
  **PagedAttention**: Showcases vLLM's core innovation by comparing paged memory allocation against contiguous allocation for the KV cache.

- **`task_5_api_server.py`**  
  **vLLM API Server**: Shows how to launch vLLM as an OpenAI-compatible API server, allowing you to interact with your models via HTTP requests.

- **`task_6_multi_user_load.py`**  
  **Multi-User Throughput**: Stress-tests the vLLM server by simulating asynchronous, concurrent user requests to analyze performance under load.

- **`task_7_tuning.py`**  
  **Tuning Parameters**: Explores various vLLM configuration options and parameters for production optimizations.

- **`task_8_dashboard.py`**  
  **Production Monitoring Dashboard**: A capstone script that builds a live Gradio dashboard to monitor vLLM inference metrics in real-time.

## Getting Started

To run any of the tasks, simply execute them as Python scripts. For example:

```bash
python task_1_hf_baseline.py
```

*Note: Some scripts may require specific dependencies like `vllm`, `transformers`, `asyncio`, or `gradio`. Ensure your environment is fully set up before running.*
