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

- **vLLM:** multimodal input lengths in KV cache events ([#77822](https://github.com/vllm-project/vllm/pull/77822)); a hash algorithm check for peer-to-peer KV offloading ([#78062](https://github.com/vllm-project/vllm/pull/78062)); per-token scales in FP8 LoRA ([#75938](https://github.com/vllm-project/vllm/pull/75938))
- **llm-d:** an encoder cache in the inference simulator ([#1132](https://github.com/llm-d/llm-d-inference-sim/pull/1132)); recovery of batches whose dequeue reply was lost ([#895](https://github.com/llm-d/llm-d-batch-gateway/pull/895))

## How I work

I reproduce the fault first, with vLLM on a rented GPU when it needs one. Then I send the same requests before and after the fix, and add a test that fails without it.

**Tools:** Go, Python, TypeScript, vLLM, llama.cpp, NIXL, Kubernetes, Envoy, gRPC, LangGraph

## Writing

- [LLM load testing: three error rules](https://vadim.blog/llm-load-testing-error-rules/)
- [Simulating vLLM's encoder cache](https://vadim.blog/vllm-encoder-cache-simulator/)
- [Understanding KV cache memory](https://vadim.blog/understanding-kv-cache-memory/)
