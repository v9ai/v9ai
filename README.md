# Vadim Nicolai

I work on open-source LLM inference: request routing, prefix caching and prefill/decode disaggregation. AI engineer with 13+ years in production software. I write Go, Python and TypeScript.

**Open to remote LLM inference and serving roles.** Based in Romania (EU). [contact@vadim.blog](mailto:contact@vadim.blog) · [LinkedIn](https://www.linkedin.com/in/v9ai/) · [vadim.blog](https://vadim.blog)

## Merged in the llm-d organization

12 pull requests: 8 in the [llm-d router](https://github.com/llm-d/llm-d-router), the request router for vLLM and other engines on Kubernetes, 2 in the [async processor](https://github.com/llm-d/llm-d-async), 1 in the [inference simulator](https://github.com/llm-d/llm-d-inference-sim) and 1 in the [guides](https://github.com/llm-d/llm-d). [Live list of everything merged in the organization](https://github.com/search?q=org%3Allm-d+author%3Av9ai+is%3Apr+is%3Amerged&type=pullrequests).

| Pull request | Problem or change | Result |
|---|---|---|
| [#5933](https://github.com/llm-d/llm-d-router/pull/5933) | Under prefill/decode disaggregation with the NIXL or Mooncake connector, a request with several prompts could be answered from another prompt's KV cache. The sidecar now sends such requests to the decode worker only | Second prompt wrong in 30 of 30 requests before, 0 of 30 after (vLLM, NIXL) |
| [#6036](https://github.com/llm-d/llm-d-router/pull/6036) | The router reused connections that vLLM was closing. Its default idle timeout to the pods is now shorter than vLLM's | 502 errors in requests timed to hit the race: 353 of 6,480 before, 0 after |
| [#6038](https://github.com/llm-d/llm-d-router/pull/6038) | The same race in the prefill/decode sidecar, which kept idle connections to vLLM for 90 s. It now closes them after 4 s | 502 errors in requests timed to hit the race: 119 of 6,480 before, 0 after |
| [#5951](https://github.com/llm-d/llm-d-router/pull/5951) | Prefix-cache routing matched only the first block of a text prompt with a cache salt, when vLLM's blocks are a larger multiple of the router's (vLLM 0.20 and later) | Cached tokens found per follow-up request: 16 before, 4,512 after |
| [simulator #1132](https://github.com/llm-d/llm-d-inference-sim/pull/1132) | In encoder-only mode the simulator answered a new image as fast as a repeated one. It can now simulate vLLM's encoder cache | With an encode time set, only images that are not in the cache add to the time to first token ([write-up](https://vadim.blog/vllm-encoder-cache-simulator/)) |
| [async #673](https://github.com/llm-d/llm-d-async/pull/673) | A Prometheus that accepted a query and never answered stopped the queue. The query now ends after 10 s and the gate uses its fallback | Requests taken in 40 s with a silent Prometheus: 0 of 200 before, 200 after |
| [async #675](https://github.com/llm-d/llm-d-async/pull/675) | The backlog metric stayed 0 for a Pub/Sub subscription given by its full path | The backlog is found for short names and full paths, also in another project (tested with a fake Cloud Monitoring server) |
| [#6024](https://github.com/llm-d/llm-d-router/pull/6024) | Benchmark for streamed chat at 16 concurrent requests, in both router topologies | Reports median and p99 time to first token, CPU and allocations |
| [#5847](https://github.com/llm-d/llm-d-router/pull/5847) | Eviction benchmark that had evicted nothing for 10 nights | Evicts again ([write-up](https://vadim.blog/llm-d-router-eviction-benchmark/)) |
| [#6095](https://github.com/llm-d/llm-d-router/pull/6095) | CI compiled the multimodal benchmark's tests but never ran them | They now run in CI |
| [#5823](https://github.com/llm-d/llm-d-router/pull/5823) | Flaky prefill-cancel test in the sidecar | Fixed ([write-up](https://vadim.blog/llm-d-router-flaky-test-fix/)) |
| [guides #3387](https://github.com/llm-d/llm-d/pull/3387) | The quickstart's readiness script waited until its timeout when an evicted pod was left over | Finished pods are no longer counted |

## Merged in vLLM

- Peers that share KV blocks must use the same prefix-caching hash algorithm, but the handshake for peer-to-peer KV offloading did not check it. A mismatch ended in a timeout after 30 s that did not name the cause. It now fails in 0.01 s, and the error names the option ([#78062](https://github.com/vllm-project/vllm/pull/78062))

## Merged in NVIDIA projects

- [cuDNN frontend](https://github.com/NVIDIA/cudnn-frontend): for packed attention batches with more than 4,096 sequences, some native cuDNN engines built a plan and failed only when it ran. The Python API now keeps those engines off such graphs. If no other engine fits, it fails at planning with an error that names the limit ([#4192](https://github.com/NVIDIA/cudnn-frontend/pull/4192))
- cuDNN frontend: MXFP8 tests of grouped GEMM failed on some GPUs because of rounding at a power of two. The check now accepts that case and is otherwise stricter than before ([#4185](https://github.com/NVIDIA/cudnn-frontend/pull/4185))
- [NVSentinel](https://github.com/NVIDIA/NVSentinel): one health event that the receiving server rejected could stop the event exporter at every start. Operators can now list status codes to skip, so later events still arrive ([#2898](https://github.com/NVIDIA/NVSentinel/pull/2898))

## Merged in Narwhal

[Narwhal](https://github.com/narwhal-inference/Narwhal) (9 pull requests), adaptive prefill/decode disaggregation:

- One of two decode engines took about 85% of a request burst on a local llama.cpp fleet. I traced the cause, and my first version split the requests almost evenly (118 to 139 per engine). It merged with the maintainer's changes ([#969](https://github.com/narwhal-inference/Narwhal/pull/969))
- Native Apple silicon target with Metal ([#924](https://github.com/narwhal-inference/Narwhal/pull/924))
- Size checks for inline BMP and AVIF images, so oversized ones are rejected before they reach an engine ([#1357](https://github.com/narwhal-inference/Narwhal/pull/1357))
- Runtime package checks accept CUDA builds of torch ([#1014](https://github.com/narwhal-inference/Narwhal/pull/1014))
- The error for an unavailable fabric interface names the interfaces the host has ([#1016](https://github.com/narwhal-inference/Narwhal/pull/1016))
- Documentation on credentials, destructive commands, upgrades and the Helm chart ([#1063](https://github.com/narwhal-inference/Narwhal/pull/1063), [#1064](https://github.com/narwhal-inference/Narwhal/pull/1064), [#1065](https://github.com/narwhal-inference/Narwhal/pull/1065), [#1068](https://github.com/narwhal-inference/Narwhal/pull/1068))

## Merged in Istio

Two backports of [another contributor's fix](https://github.com/istio/istio/pull/63555): when the endpoint picker of an `InferencePool` changes, the gateway no longer keeps calling the old one. I ported it to release 1.32 ([#63620](https://github.com/istio/istio/pull/63620)) and 1.31 ([#63621](https://github.com/istio/istio/pull/63621)). [Istio member](https://github.com/istio/community/pull/1851) since December 2026.

## In review

63 open pull requests on 2027-01-01 ([live list](https://github.com/search?q=author%3Av9ai+is%3Apr+is%3Aopen&type=pullrequests)).

**[vLLM](https://github.com/vllm-project/vllm)**

- Prefill/decode over NIXL: load remote KV only for the tokens it was computed for, so a prompt is not answered from the KV of a different one ([#78181](https://github.com/vllm-project/vllm/pull/78181))
- Multimodal input lengths in KV cache events, so a router can match text that follows an image ([#77822](https://github.com/vllm-project/vllm/pull/77822))
- Announce the HTTP keep-alive timeout in responses, so clients can close idle connections first ([#78841](https://github.com/vllm-project/vllm/pull/78841))
- Per-token activation scales in FP8 LoRA ([#75938](https://github.com/vllm-project/vllm/pull/75938))
- Docs: DeepSeek R1 supports tool calling ([#77930](https://github.com/vllm-project/vllm/pull/77930))

**vLLM Router and production stack**

- Router: accept the new multimodal lengths field in KV cache events ([#802](https://github.com/vllm-project/router/pull/802))
- Production stack, Helm chart: do not turn off prefix caching when it is not configured ([#1286](https://github.com/vllm-project/production-stack/pull/1286))
- Production stack, operator: the same for prefix caching and chunked prefill ([#1287](https://github.com/vllm-project/production-stack/pull/1287))
- Production stack, operator: let a runtime scale down while requests arrive ([#1292](https://github.com/vllm-project/production-stack/pull/1292))
- Production stack, operator: apply the autoscaling defaults when optional blocks are left out, instead of a panic ([#1294](https://github.com/vllm-project/production-stack/pull/1294))

**SGLang, NIXL and UCX**

- SGLang: expire sessions by one clock on every rank, so ranks do not prefill different lengths ([#62049](https://github.com/sgl-project/sglang/pull/62049))
- UCX: fix a use after free when an endpoint is force closed with a flush in the queue. 34 of 240 test runs crashed before, 0 of 240 after ([#12716](https://github.com/openucx/ucx/pull/12716))
- NIXL (draft): cancel transfers to a peer that stopped answering ([#3048](https://github.com/ai-dynamo/nixl/pull/3048))

**[llm-d router](https://github.com/llm-d/llm-d-router)**

- Backport of #5933 to release 1.1 ([#6197](https://github.com/llm-d/llm-d-router/pull/6197))
- Close idle connections before vLLM does, for the render step in the coordinator ([#6148](https://github.com/llm-d/llm-d-router/pull/6148))
- The same for Envoy in the standalone chart ([#6045](https://github.com/llm-d/llm-d-router/pull/6045))
- Keep up to 128 holders of a shared prefix by default, instead of 10 ([#6349](https://github.com/llm-d/llm-d-router/pull/6349))
- Option to schedule requests with several prompts without a prefill worker ([#6342](https://github.com/llm-d/llm-d-router/pull/6342))
- Draft: share the global byte limit equally among priority bands ([#6599](https://github.com/llm-d/llm-d-router/pull/6599))
- Fail the eviction benchmark when nothing is evicted ([#6301](https://github.com/llm-d/llm-d-router/pull/6301))
- Fix flaky KV event tests by setting a root logger ([#6355](https://github.com/llm-d/llm-d-router/pull/6355))
- Leave a noisy benchmark out of the nightly memory comparison ([#5845](https://github.com/llm-d/llm-d-router/pull/5845))

**[llm-d guides](https://github.com/llm-d/llm-d)**

- vLLM options that stop the server at startup: YaRN settings ([#3411](https://github.com/llm-d/llm-d/pull/3411)), a removed KV transfer field on TPU ([#3412](https://github.com/llm-d/llm-d/pull/3412)) and offloading keys that vLLM 0.36 rejects ([#3407](https://github.com/llm-d/llm-d/pull/3407))
- KV cache stores: match the Mooncake Store image to the version in vLLM ([#3406](https://github.com/llm-d/llm-d/pull/3406)) and use gRPC for the LMCache server on Intel XPU ([#3418](https://github.com/llm-d/llm-d/pull/3418))
- Autoscaling: patch the DisaggregatedSet, so a later `kubectl apply` works ([#3416](https://github.com/llm-d/llm-d/pull/3416))
- Gateways: Istio 1.32.2 ([#3404](https://github.com/llm-d/llm-d/pull/3404)), agentgateway 1.8.1 ([#3415](https://github.com/llm-d/llm-d/pull/3415)) and Envoy 1.40.2 ([#3417](https://github.com/llm-d/llm-d/pull/3417))
- Docs on failures under disaggregation: prefill restarts with vLLM ([#3405](https://github.com/llm-d/llm-d/pull/3405)) and the bootstrap timeout in SGLang ([#3413](https://github.com/llm-d/llm-d/pull/3413))

**Other llm-d projects**

- Batch gateway: recover a batch whose dequeue reply was lost ([#895](https://github.com/llm-d/llm-d-batch-gateway/pull/895))
- Benchmark: keep waiting for harness pods when one status read fails ([#2361](https://github.com/llm-d/llm-d-benchmark/pull/2361))
- Benchmark: quote the dataset URL in the harness command ([#2359](https://github.com/llm-d/llm-d-benchmark/pull/2359))

**Kubernetes serving and gateways**

- KServe: keep the prefill/decode KV transfer when KV cache offloading is on ([#6978](https://github.com/kserve/kserve/pull/6978))
- KServe: turn off a KV transfer option in the Nemotron sample that holds decode memory for nothing ([#6977](https://github.com/kserve/kserve/pull/6977))
- KAITO: score the prefix cache in the default prefill/decode routing. About 45% less prefill work in a test with simulated model servers ([#2665](https://github.com/kaito-project/kaito/pull/2665))
- Dynamo: publish vLLM KV events in two gpt-oss-120b recipes, carrying over another contributor's closed pull request ([#21519](https://github.com/ai-dynamo/dynamo/pull/21519))
- Dynamo: the planner's default load forecast follows the load after it changes, so GPUs do not stay on after a drop. 108 GPU hours instead of 139 in a simulated office-hours day ([#21545](https://github.com/ai-dynamo/dynamo/pull/21545))
- Dynamo: accept scale requests that bring the fleet closer to its GPU limits ([#21548](https://github.com/ai-dynamo/dynamo/pull/21548))
- Istio: update the gateway when an `InferencePool` gets or loses a parent Gateway ([#63622](https://github.com/istio/istio/pull/63622))
- agentgateway: report an error when a model server dies in the middle of an answer ([#5134](https://github.com/agentgateway/agentgateway/pull/5134))
- agentgateway: retry when no healthy endpoint is found ([#5127](https://github.com/agentgateway/agentgateway/pull/5127))
- LeaderWorkerSet: backport of another contributor's fix for evicted prefill and decode pods to release 1.1 ([#1510](https://github.com/kubernetes-sigs/lws/pull/1510))
- NVIDIA DRA driver: backport of another contributor's fix for a stale node label to release 0.5 ([#1746](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1746))
- Examples that reserve more GPUs than the server uses: Google Cloud ([#2224](https://github.com/GoogleCloudPlatform/kubernetes-engine-samples/pull/2224)), AI on GKE ([#203](https://github.com/ai-on-gke/tutorials-and-examples/pull/203)) and Nebius ([#1383](https://github.com/nebius/nebius-solutions-library/pull/1383))

**NVIDIA libraries and tools**

- cuDNN frontend: pass an INT32 alpha for a single convolution with INT32 output ([#4190](https://github.com/NVIDIA/cudnn-frontend/pull/4190))
- cuDNN frontend: withhold int8 and FP8 convolution plans that need channels-last operands ([#4198](https://github.com/NVIDIA/cudnn-frontend/pull/4198))
- cuDNN frontend: refuse an attention backward pass whose tensor shapes do not follow Q and V ([#4199](https://github.com/NVIDIA/cudnn-frontend/pull/4199))
- cuDNN frontend: cleanup in the attention engine guard ([#4206](https://github.com/NVIDIA/cudnn-frontend/pull/4206))
- Multi-Storage Client: a recursive delete removes directory symlinks and keeps the files behind them ([#372](https://github.com/NVIDIA/multi-storage-client/pull/372))
- AICR: design document on component version drift in validation evidence ([#4859](https://github.com/NVIDIA/aicr/pull/4859))

**Benchmarking**

- inference-perf: leave the simulated tool-call pause out of request latency ([#1352](https://github.com/kubernetes-sigs/inference-perf/pull/1352))
- inference-perf: report metrics that the engine does not provide as missing, not as 0 ([#1353](https://github.com/kubernetes-sigs/inference-perf/pull/1353))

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
