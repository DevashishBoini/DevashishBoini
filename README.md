# Devashish Boini

Inference and ML systems engineer. I work on how LLMs are served: scheduling, KV cache memory and GPU kernels. Software Engineer at Salesforce, B.Tech from IIT Hyderabad, based in Hyderabad.

## Featured: [token-tram](https://github.com/DevashishBoini/token-tram)

An LLM inference engine written from scratch in PyTorch and Triton, built one stage at a time (continuous batching, paged KV cache, a prefix cache on a radix tree, fused kernels, CUDA graphs, split-key attention) and measured against vLLM and SGLang on one RTX 5070 Ti.

| Qwen3-0.6B, RTX 5070 Ti | token-tram | vLLM | SGLang |
|---|---|---|---|
| Decode step at 4,096 tokens | 2.6 ms | 2.5 ms | 2.6 ms |
| First token, typical load | 10.9 ms | 11.7 ms | 13.7 ms |
| Offline throughput | within 6% of the faster of the two | | |

[Write-up with interactive charts](https://devashish-boini.vercel.app/projects/token-tram) · [All twelve stages](https://github.com/DevashishBoini/token-tram#stages)

## Other work

- [openRouter](https://github.com/DevashishBoini/openRouter): a multi-tenant LLM API gateway with one OpenAI-compatible endpoint
- [tiny-kiwi](https://github.com/DevashishBoini/tiny-kiwi): multi-hop hybrid RAG over codebases
- [nl2sql](https://github.com/DevashishBoini/nl2sql): natural language to SQL with read-only execution

## Working with

Python, PyTorch, Triton, C++, FastAPI, vLLM and SGLang (as comparison points), Postgres, Redis, Docker.

[Portfolio](https://devashish-boini.vercel.app) · [LinkedIn](https://www.linkedin.com/in/devashish-boini) · [X](https://x.com/bdevashish957)
