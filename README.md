# Vadim Nicolai

I contribute to open-source LLM inference: request routing, prefill/decode disaggregation and GPU serving. AI engineer, 13+ years shipping production software.

## Merged

[Narwhal](https://github.com/narwhal-inference/Narwhal), adaptive prefill/decode disaggregation (8 pull requests):

- Decode overflow no longer piles onto one engine when no sequence limit is attested ([#969](https://github.com/narwhal-inference/Narwhal/pull/969))
- Local target on Apple silicon with Metal ([#924](https://github.com/narwhal-inference/Narwhal/pull/924))
- Runtime package checks accept CUDA builds of torch ([#1014](https://github.com/narwhal-inference/Narwhal/pull/1014))
- Clear error when the fabric interface is unavailable ([#1016](https://github.com/narwhal-inference/Narwhal/pull/1016))

[llm-d router](https://github.com/llm-d/llm-d-router), the request router for llm-d (2 pull requests):

- Eviction benchmark that had evicted nothing for 10 nights ([#5847](https://github.com/llm-d/llm-d-router/pull/5847), [write-up](https://vadim.blog/llm-d-router-eviction-benchmark/))
- Flaky prefill-cancel test in the sidecar ([#5823](https://github.com/llm-d/llm-d-router/pull/5823), [write-up](https://vadim.blog/llm-d-router-flaky-test-fix/))

## In review

- vLLM: per-token activation scales in FP8 LoRA ([#75938](https://github.com/vllm-project/vllm/pull/75938))
- amd-kernels: whole-tree test collection ([#69](https://github.com/Inferact/amd-kernels/pull/69))

## Also

- [nautilus_trader](https://github.com/nautechsystems/nautilus_trader): 96 merged pull requests
- LangGraph agents and evals, written up at [vadim.blog](https://vadim.blog)
