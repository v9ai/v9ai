# Vadim Nicolai

I work on open-source LLM inference: request routing, prefix caching and prefill/decode disaggregation. AI engineer with 13+ years in production software. I write Go, Python and TypeScript.

**Open to remote LLM inference and serving roles.** Based in Romania (EU). [contact@vadim.blog](mailto:contact@vadim.blog) · [LinkedIn](https://www.linkedin.com/in/v9ai/) · [vadim.blog](https://vadim.blog)

## Merged in the llm-d organization

[llm-d router](https://github.com/llm-d/llm-d-router) (7 pull requests), the request router for vLLM and other engines on Kubernetes. [Live list of everything merged in the organization](https://github.com/search?q=org%3Allm-d+author%3Av9ai+is%3Apr+is%3Amerged&type=pullrequests).

| Pull request | Problem or change | Result |
|---|---|---|
| [#5933](https://github.com/llm-d/llm-d-router/pull/5933) | Under prefill/decode disaggregation with the NIXL or Mooncake connector, a request with several prompts could be answered from another prompt's KV cache. The sidecar now sends such requests to the decode worker only | Second prompt wrong in 30 of 30 requests before, 0 of 30 after (vLLM, NIXL) |
| [#6036](https://github.com/llm-d/llm-d-router/pull/6036) | The router reused connections that vLLM was closing. Its default idle timeout to the pods is now shorter than vLLM's | 502 errors in requests timed to hit the race: 353 of 6,480 before, 0 after |
| [#5951](https://github.com/llm-d/llm-d-router/pull/5951) | Prefix-cache routing matched only the first block of a text prompt with a cache salt, when vLLM's blocks are a larger multiple of the router's (vLLM 0.20 and later) | Cached tokens found per follow-up request: 16 before, 4,512 after |
| [#6024](https://github.com/llm-d/llm-d-router/pull/6024) | Benchmark for streamed chat at 16 concurrent requests, in both router topologies | Reports median and p99 time to first token, CPU and allocations |
| [#5847](https://github.com/llm-d/llm-d-router/pull/5847) | Eviction benchmark that had evicted nothing for 10 nights | Evicts again ([write-up](https://vadim.blog/llm-d-router-eviction-benchmark/)) |
| [#6095](https://github.com/llm-d/llm-d-router/pull/6095) | CI compiled the multimodal benchmark's tests but never ran them | They now run in CI |
| [#5823](https://github.com/llm-d/llm-d-router/pull/5823) | Flaky prefill-cancel test in the sidecar | Fixed ([write-up](https://vadim.blog/llm-d-router-flaky-test-fix/)) |

## Merged in Narwhal

[Narwhal](https://github.com/narwhal-inference/Narwhal) (9 pull requests), adaptive prefill/decode disaggregation:

- One of two decode engines took about 85% of a request burst on a local llama.cpp fleet. I traced the cause, and my first version split the requests almost evenly (118 to 139 per engine). It merged with the maintainer's changes ([#969](https://github.com/narwhal-inference/Narwhal/pull/969))
- Native Apple silicon target with Metal ([#924](https://github.com/narwhal-inference/Narwhal/pull/924))
- Size checks for inline BMP and AVIF images, so oversized ones are rejected before they reach an engine ([#1357](https://github.com/narwhal-inference/Narwhal/pull/1357))
- Runtime package checks accept CUDA builds of torch ([#1014](https://github.com/narwhal-inference/Narwhal/pull/1014))
- The error for an unavailable fabric interface names the interfaces the host has ([#1016](https://github.com/narwhal-inference/Narwhal/pull/1016))
- Documentation on credentials, destructive commands, upgrades and the Helm chart ([#1063](https://github.com/narwhal-inference/Narwhal/pull/1063), [#1064](https://github.com/narwhal-inference/Narwhal/pull/1064), [#1065](https://github.com/narwhal-inference/Narwhal/pull/1065), [#1068](https://github.com/narwhal-inference/Narwhal/pull/1068))

## In review

22 open pull requests ([live list](https://github.com/search?q=author%3Av9ai+is%3Apr+is%3Aopen&type=pullrequests)).

**[vLLM](https://github.com/vllm-project/vllm)**

- Multimodal input lengths in KV cache events, so a router can match text that follows an image ([#77822](https://github.com/vllm-project/vllm/pull/77822))
- Hash algorithm check in the handshake for peer-to-peer KV offloading ([#78062](https://github.com/vllm-project/vllm/pull/78062))
- Per-token activation scales in FP8 LoRA ([#75938](https://github.com/vllm-project/vllm/pull/75938))
- Docs: DeepSeek R1 supports tool calling ([#77930](https://github.com/vllm-project/vllm/pull/77930))

**[vLLM Router](https://github.com/vllm-project/router)**

- Accept the new multimodal lengths field in KV cache events ([#802](https://github.com/vllm-project/router/pull/802))

**[llm-d router](https://github.com/llm-d/llm-d-router)**

- Close idle connections before vLLM does, in the sidecar ([#6038](https://github.com/llm-d/llm-d-router/pull/6038))
- The same for the render step in the coordinator ([#6148](https://github.com/llm-d/llm-d-router/pull/6148))
- The same for Envoy in the standalone chart ([#6045](https://github.com/llm-d/llm-d-router/pull/6045))
- Leave a noisy benchmark out of the nightly memory comparison ([#5845](https://github.com/llm-d/llm-d-router/pull/5845))

**Other llm-d projects**

- Inference simulator: simulate vLLM's encoder cache ([#1132](https://github.com/llm-d/llm-d-inference-sim/pull/1132))
- Batch gateway: recover a batch whose dequeue reply was lost ([#895](https://github.com/llm-d/llm-d-batch-gateway/pull/895))
- Async processor: a Prometheus query that never answers no longer stops the queue ([#673](https://github.com/llm-d/llm-d-async/pull/673))
- Async processor: report the backlog of a Pub/Sub subscription given by its full path ([#675](https://github.com/llm-d/llm-d-async/pull/675))
- Benchmark: keep waiting for harness pods when one status read fails ([#2361](https://github.com/llm-d/llm-d-benchmark/pull/2361))
- Benchmark: quote the dataset URL in the harness command ([#2359](https://github.com/llm-d/llm-d-benchmark/pull/2359))
- Guides: leave finished pods out of the readiness count ([#3387](https://github.com/llm-d/llm-d/pull/3387))
- Guides: install Istio 1.32.2 in the gateway guide ([#3404](https://github.com/llm-d/llm-d/pull/3404))

**Other projects**

- LightLLM: FP32 cast before the dot product in flash decoding ([#1984](https://github.com/ModelTC/LightLLM/pull/1984))
- mlx-vlm: load fused GLM-5 projections with their checkpoint quantization ([#3038](https://github.com/Neywa-Labs/mlx-vlm/pull/3038))
- LiveKit agents-js: run Silero voice detection on CUDA, with a CPU fallback ([#3269](https://github.com/livekit/agents-js/pull/3269))
- amd-kernels: collect tests from the whole tree ([#69](https://github.com/Inferact/amd-kernels/pull/69))
- Nebius cookbook: disable thinking in the vLLM endpoint's test request ([#54](https://github.com/nebius/serverless-ai-cookbook/pull/54))

## Writing

- [LLM load testing: three error rules](https://vadim.blog/llm-load-testing-error-rules/)
- [Simulating vLLM's encoder cache](https://vadim.blog/vllm-encoder-cache-simulator/)
- [Understanding KV cache memory](https://vadim.blog/understanding-kv-cache-memory/)
