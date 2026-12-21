# Awesome Local LLM Servers

A curated list of open source servers, desktop apps and proxies that run language models on your own hardware and expose them through OpenAI-, Anthropic- or Ollama-compatible APIs.

Many tools that use large language models, such as coding assistants, chat front ends, agent frameworks and the official client libraries, are written against a hosted provider's HTTP API: most often OpenAI's Chat Completions API, Anthropic's Messages API or Ollama's API. A local server that speaks the same API lets those tools run against a model on your own machine or network instead, usually by changing only the base URL. Servers differ in which of these APIs they implement and how completely (streaming, tool calls, embeddings, the Anthropic `/v1/messages` endpoint). This list collects the open projects that do this, says which APIs each one documents, and adds the proxies, test tools and API references that help when you run them.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" or "(maintained by the list authors' affiliates)" are disclosed in [Disclosure](#disclosure).

## Contents

- [Inference servers](#inference-servers)
- [Desktop apps with a local API](#desktop-apps-with-a-local-api)
- [Proxies, routers and model switchers](#proxies-routers-and-model-switchers)
- [Testing and benchmarking](#testing-and-benchmarking)
- [API references](#api-references)
- [Related lists](#related-lists)

## Inference servers

- [exo](https://github.com/exo-explore/exo) - Runs models across several local devices as one cluster and serves them through OpenAI-compatible endpoints and the Anthropic Messages format at `/v1/messages`.
- [FastChat](https://github.com/lm-sys/FastChat) - Platform for training, serving and evaluating chat models, with an OpenAI-compatible REST API server.
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) - Single-file GGUF runner based on llama.cpp with a web UI and KoboldAI-, OpenAI-, Anthropic- and Ollama-compatible APIs.
- [Lemonade](https://github.com/lemonade-sdk/lemonade) - Local model server that installs as a service and exposes OpenAI-, Anthropic- and Ollama-compatible APIs.
- [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) - Python bindings for llama.cpp that include an OpenAI-compatible web server (`python -m llama_cpp.server`).
- [llama.cpp server](https://github.com/ggml-org/llama.cpp/tree/master/tools/server) - The `llama-server` HTTP server from llama.cpp, with OpenAI-compatible chat, completion and embedding endpoints and an Anthropic-compatible `/v1/messages` endpoint.
- [LMDeploy](https://github.com/InternLM/lmdeploy) - Toolkit for compressing, deploying and serving LLMs, with OpenAI- and Anthropic-compatible API endpoints.
- [LocalAI](https://github.com/mudler/LocalAI) - Runs open models for text, images, audio and embeddings behind one API in the OpenAI and Anthropic formats.
- [mistral.rs](https://github.com/EricLBuehler/mistral.rs) - Rust inference engine whose `mistralrs serve` command exposes OpenAI-compatible endpoints and Anthropic-compatible Messages endpoints.
- [MLX LM](https://github.com/ml-explore/mlx-lm) - Package for running language models on Apple silicon with MLX, including an OpenAI-compatible HTTP server.
- [mullama](https://github.com/local-llm-net/mullama) - Local LLM runtime built on llama.cpp with an Ollama-style CLI and a server with OpenAI- and Anthropic-compatible HTTP APIs (maintained by the list authors).
- [Ollama](https://github.com/ollama/ollama) - Downloads and runs open models locally behind its own REST API, with OpenAI- and Anthropic-compatible endpoints.
- [rullur](https://github.com/local-llm-net/rullur) - Rust inference engine that breaks every model into inspectable micro-operations and serves OpenAI- and vLLM-compatible endpoints (maintained by the list authors).
- [SGLang](https://github.com/sgl-project/sglang) - Serving framework for language and multimodal models with an OpenAI-compatible API server.
- [Shimmy](https://github.com/Michael-A-Kuykendall/shimmy) - Local GGUF inference server and CLI written in Rust with an OpenAI-compatible API.
- [unillm](https://github.com/local-llm-net/unillm) - Modular Rust inference runtime with a CLI that pulls models from the Ollama registry and an OpenAI-compatible server (maintained by the list authors).
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput serving engine with an OpenAI-compatible API server and Anthropic Messages API support.
- [vllm-mlx](https://github.com/waybarrios/vllm-mlx) - Inference server for Apple silicon built on MLX, with OpenAI- and Anthropic-compatible APIs.
- [Xinference](https://github.com/xorbitsai/inference) - Inference platform for language, embedding, reranking, image and audio models with OpenAI- and Anthropic-compatible endpoints.

## Desktop apps with a local API

- [Clowd](https://github.com/local-llm-net/clowd) - CPU-first desktop assistant (Tauri and Rust) whose local API server speaks the OpenAI, Anthropic and Ollama formats; it has no release yet (maintained by the list authors).
- [GPT4All](https://github.com/nomic-ai/gpt4all) - Desktop app and Python SDK for running local models, with an OpenAI-compatible API server.
- [Jan](https://github.com/janhq/jan) - Offline desktop chat app with an OpenAI-compatible local API server on `localhost:1337`.
- [lms](https://github.com/lmstudio-ai/lms) - Open source command line for LM Studio that loads models and starts or stops its local API server; the LM Studio app itself is not open source.
- [Text Generation WebUI](https://github.com/oobabooga/textgen) - Desktop app for local models with OpenAI- and Anthropic-compatible Chat, Completions and Messages endpoints, including tool calling.

## Proxies, routers and model switchers

- [Claude Code Router](https://github.com/musistudio/claude-code-router) - Local control plane that routes coding-agent requests to other providers, translating between the OpenAI, Anthropic Messages and Gemini formats.
- [LiteLLM](https://github.com/BerriAI/litellm) - Python SDK and proxy server that calls many LLM providers through an OpenAI-format API; the `enterprise` directory has its own licence.
- [llama-swap](https://github.com/mostlygeek/llama-swap) - Proxy that starts and swaps local model servers on demand behind one OpenAI- and Anthropic-compatible endpoint.
- [route-switch](https://github.com/goodput-dev/route-switch) - OpenAI-compatible LLM router written in Go, with prompt optimisation, a prompt registry and per-route analytics (maintained by the list authors' affiliates).
- [ultrallm](https://github.com/goodput-dev/ultrallm) - OpenAI-compatible LLM gateway written in Rust, with about 50 provider integrations, including Ollama and vLLM, and plugin hooks (maintained by the list authors' affiliates).

## Testing and benchmarking

- [AIPerf](https://github.com/ai-dynamo/aiperf) - Benchmarking tool that measures latency and throughput of generative AI inference servers.
- [GuideLLM](https://github.com/vllm-project/guidellm) - Tool for benchmarking and evaluating LLM deployments under realistic load.
- [inference-benchmarker](https://github.com/huggingface/inference-benchmarker) - Hugging Face tool for benchmarking inference servers.
- [simllm](https://github.com/goodput-dev/simllm) - Synthetic LLM provider that answers in the OpenAI, Anthropic and other providers' wire formats, for testing gateways, SDKs and clients without a real model (maintained by the list authors' affiliates).

## API references

- [Anthropic Messages API](https://platform.claude.com/docs/en/api/messages) - Reference for the Messages API that Anthropic-compatible local servers implement.
- [Ollama API](https://github.com/ollama/ollama/blob/main/docs/api.md) - Reference for Ollama's native REST API, which several other servers and front ends also implement.
- [OpenAI OpenAPI specification](https://github.com/openai/openai-openapi) - Machine-readable OpenAPI description of the OpenAI API, useful for checking a server's compatibility.

## Related lists

- [Awesome llama.cpp Bindings](https://github.com/local-llm-net/awesome-llama-cpp-bindings) - Bindings that run llama.cpp in-process from other languages (maintained by the list authors).
- [Awesome Local LLM](https://github.com/rafska/awesome-local-llm) - Platforms, tools and resources for running LLMs locally.
- [Awesome Local LLMs](https://github.com/vince-lam/awesome-local-llms) - Comparison of open source local LLM projects by repository metrics.
- [Awesome Rust LLM Inference](https://github.com/local-llm-net/awesome-rust-llm-inference) - Rust crates and tools for running and serving LLMs (maintained by the list authors).

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by local-llm-net, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by goodput-dev, an organisation affiliated with the maintainers of this list. Both kinds are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
