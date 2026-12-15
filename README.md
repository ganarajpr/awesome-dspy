## **Awesome DSPy** [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

A collection of awesome things regarding DSPy.

## [DSPy](https://github.com/stanfordnlp/dspy) - A library for compiling declarative language model calls into self-improving pipelines.

- [Official Documentation](https://dspy-docs.vercel.app/)


### Projects

- Code[Spy](https://github.com/khezen/codespy) - Automated code reviews for teams who care about correctness, powered by DSPy
- [DSPydantic](https://github.com/davidberenstein1957/dspydantic) - DSPydantic: Auto-Optimize Your Pydantic Models with DSP
- [Arachne](https://github.com/Strategic-Automation/arachne) - DSPy-native autonomous agent runtime. Weaves optimized execution DAGs from natural language goals, executes nodes in parallel waves, and autonomously self-heals on failure. Features GraphWeaver, WaveExecutor, TriangulatedEvaluator, AutoHealer, and MCP integration.
- [DSPy Compounding Engineering](https://github.com/Strategic-Automation/dspy-compounding-engineering) - A local-first engineering agent that **learns from its own mistakes**. Features 10+ parallel DSPy review agents, ReAct planning, and a self-optimizing Knowledge Base that compounds intelligence over time.
- [XMC](https://github.com/KarelDO/xmc.dspy) - Infer Retrieve Rank multi-label classification tasks with an extreme amount of classes (≥10,000 classes)
- [dspy-arxiv](https://github.com/S1M0N38/dspy-arxiv) - Explore the use of DSPy for extracting features from PDFs
- [DSPyGen](https://github.com/seanchatmangpt/dspygen) - A Ruby on Rails style framework for the DSPy (Demonstrate, Search, Predict) project for Language Models like GPT, BERT, and LLama.
- [dspy-inspector](https://github.com/Neoxelox/dspy-inspector) - DSPy program/pipeline inspector widget for Jupyter/VSCode Notebooks.
- [STORM](https://github.com/stanford-oval/storm) - An LLM-powered knowledge curation system that researches a topic and generates a full-length report with citations. [Paper](https://arxiv.org/abs/2402.14207)
- [DSPy with FASTAPI](https://github.com/diicellman/dspy-rag-fastapi) - a straightforward example of building a FastAPI backend with DSPy capabilities.
- [DSPy OpenTOM](https://github.com/vintrocode/dspy-opentom) - Exploration using DSPy to optimize modules to maximize performance on the OpenToM dataset.
- [Self Discover](https://colab.research.google.com/drive/1GkAQKmw1XQgg5UNzzy8OncRe79V6pADB?usp=sharing) - SELF-DISCOVER: Large Language Models Self-Compose Reasoning Structures [Paper](https://arxiv.org/abs/2402.03620) [Video](https://www.youtube.com/watch?v=iC64q1gFWiY&ab_channel=Weaviate%E2%80%A2VectorDatabase)
- [dspy-gradio-rag](https://github.com/diicellman/dspy-gradio-rag) - RAG example using DSPy, Gradio, FastAPI
- [Synthesizer](https://colab.research.google.com/drive/1CweVOu0qhTC0yOfW5QkLDRIKuAuWJKEr?usp=sharing#scrollTo=Th6MmBEiznK3) - Synthetic data generation colab.
- [Self Discover Colab](https://colab.research.google.com/drive/1GkAQKmw1XQgg5UNzzy8OncRe79V6pADB?usp=sharing) - Self Discover demo using Colab.
- [Hurricane](https://github.com/weaviate-tutorials/Hurricane) - Writing Blog Posts with Generative Feedback Loops!
- [DSPy Red Team](https://github.com/haizelabs/dspy-redteam) - Red teaming / Finding a Prompt attack for an LLM using DSPy. [Article](https://blog.haizelabs.com/posts/dspy/)
- [DSPy Indic](https://github.com/saifulhaq95/DSPy-Indic) - DSPy program for tasks in Indian Languages.
- [DSPy with LLamaIndex](https://github.com/Pavankunchala/LLM-Learn-PK/tree/main/DSP/DSPy_llamaIndex)
- [DSPy with Arize-Phoenix](https://github.com/Arize-ai/phoenix/blob/cf97ddc438fd0e075f87b156a99cc930d4b31ca9/docs/tracing/integrations-tracing/dspy.md)
- [DSPy with Opik](https://www.comet.com/docs/opik/integrations/dspy) - Log DSPy runs with tracing, evaluations, and prompt optimization workflows.
- [OpenInference DSPy Instrumentation](https://github.com/Arize-ai/openinference/tree/main/python/instrumentation/openinference-instrumentation-dspy)
- [Opentelemetry tracing for DSPy with Langtrace](https://docs.langtrace.ai/supported-integrations/llm-frameworks/dspy#dspy)
* [DSPy with Raindrop](https://docs.raindrop.ai/integrations/dspy) - Observability integration for DSPy that wraps modules (Predict, ChainOfThought, etc.) to automatically capture inputs, outputs, model, and token usage.
- [DSPy with Future AGI](https://docs.futureagi.com/integrations/dspy)
- [Chemistry Augmented Generationn](https://github.com/scottmreed/chemistry-augmented-generation) MIPRO based optimization of chemical property prediction
- [Superhighway](https://superhighway.walls.sh/guides/web-search-dspy) - Real-time web search for DSPy programs — wrap `/search`, `/news`, `/images`, `/scrape`, and `/research` as a `dspy.Tool` for ReAct agents or as a custom `dspy.Module`. Pay-per-call API with a free tier; guide includes runnable examples.
- [voicetest](https://github.com/voicetestdev/voicetest) - Open-source test harness for voice AI agents that uses DSPy signatures for LLM-based evaluation of call transcripts.
- [AlgoVoi DSPy Adapter](https://github.com/chopmob-cloud/AlgoVoi-Platform-Adapters/tree/master/ai-agent-frameworks/dspy) - Accept crypto payments (USDC, native ALGO/VOI/HBAR/XLM/ETH/SOL) inside DSPy pipelines on Algorand, VOI, Hedera, Stellar, Base, Solana, and Tempo — gate signatures behind MPP / x402 / AP2 challenges, verify on-chain payments from `dspy.Module`s.
- [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) - Records a DSPy program's LM traffic at the provider boundary and replays it offline with no model called; `orca record generic-openai -- python your_program.py` works because DSPy's LiteLLM path honours both `OPENAI_API_BASE` and `OPENAI_BASE_URL` (measured on dspy 3.3.1 / litellm 1.101.0), and replay can fork from any step onto a different model
- [PromptPotter](https://github.com/PromptPotter/prompt-potter-optimizer) - A DSPy Teleprompter (`pip install promptpotter[dspy]`) that runs an evolutionary search with early elimination over a program's prompts and parameters; `compile()` mints a campaign on disk you can pause, rewind and fork, with every measurement kept.
- [chDB tools for DSPy](https://github.com/chdb-io/cookbook/tree/main/dspy-chdb) - Analytical SQL tools for dspy.ReAct backed by chDB, the in-process ClickHouse engine. Plain typed callables (no adapter classes) that query Parquet/CSV/JSON files, S3, and remote databases with no server or credentials; wrong queries return typed engine errors in the trajectory for the model to correct.
- [TS-DSPy](https://github.com/ardada2468/LLMTypeSafe) - DSPy for TypeScript. Signatures are declared as classes or strings, model output is validated against them at runtime with zod, and OpenAI, Anthropic, and Gemini sit behind one interface. Includes Predict, ChainOfThought, and a ReAct-style tool loop.
- [llm-schema-lite](https://github.com/rohitgarud/llm-schema-lite) - Drop-in `dspy.Adapter` that swaps the JSON Schema block in DSPy prompts for a compact schema with constraints inline (typically 40-70% fewer schema tokens) and adds parse-time repair for small-model replies; also ships `JevAdapter` / `SemIfLM` for logit-based yes/no judging with local models. `pip install "llm-schema-lite[dspy]"`
- [reliopt](https://github.com/obielin/reliopt) - Reliability-constrained, multi-objective optimization for LLM/agent programs — contract-gated Pareto frontiers instead of a single blended score.
- [optimize-llm-judge](https://github.com/I-Halder/optimize-llm-judge) - Chooses `N` and `threshold` for `dspy.BestOfN` from a labelled development set: collects attempts the way BestOfN makes them, then estimates the error and mean number of attempts of every setting (experimental adapter).

### Blogs / Articles
- [Prompt engineering is a task best left to AI models](https://www.theregister.com/2024/02/22/prompt_engineering_ai_models/)
- [What makes DSPy a valuable framework for developing complex language model pipelines?](https://medium.com/@sujathamudadla1213/what-makes-dspy-a-valuable-framework-for-developing-complex-language-model-pipelines-edfa5b4bcf9b)
- [DSPy: A new framework to program your foundation models just by prompting](https://www.linkedin.com/pulse/dspy-new-framework-program-your-foundation-models-just-prompting-lli4c/?trk=organization_guest_main-feed-card_feed-article-content)
- [Intro to DSPy: Goodbye Prompting, Hello Programming](https://medium.com/towards-data-science/intro-to-dspy-goodbye-prompting-hello-programming-4ca1c6ce3eb9)
- [DSPyGen: Revolutionizing AI](https://www.linkedin.com/pulse/launch-alert-dspygen-20242252-revolutionizing-ai-sean-chatman--g9f1c/?trk=article-ssr-frontend-pulse_more-articles_related-content-card)
- [Building an AI Assistant with DSPy](https://www.linkedin.com/pulse/building-ai-assistant-dspy-valliappa-lakshmanan-vgnsc/?trackingId=Gn5TWFiY%2FUjo9FlydGla%2FA%3D%3D)
- [Hurricane: Writing Blog Posts with Generative Feedback Loops](https://weaviate.io/blog/hurricane-generative-feedback-loops)
- [DSPy - Not your average prompt engineering](https://jina.ai/news/dspy-not-your-average-prompt-engineering/)
- [Red-Teaming Language Models with DSPy](https://blog.haizelabs.com/posts/dspy/)
- [DSPy on Databricks](https://www.databricks.com/blog/dspy-databricks)
- [Decision making ai agent with DSPY](https://www.lycee.ai/blog/decision-making-ai-agent-dspy)
- [DSPy Assertions: Discussing Computational Constraints for Self-Refining Language Model Pipelines](https://arize.com/blog/dspy-assertions-computational-constraints/)
- [Why I bet on DSPy](https://blog.isaacmiller.dev/posts/dspy)
- [Monitoring & Tracing DSPy with Langtrace](https://langtrace.ai/blog/announcing-dspy-support-in-langtrace)
- [DSPy in Production](https://portkey.ai/blog/dspy-in-production/)
- [Supercharge Your LLM Apps using DSPy and Langfuse](https://towardsdatascience.com/supercharge-your-llm-apps-using-dspy-and-langfuse-f83c02ba96a1?source=friends_link&sk=0f35cba0a99393112fd1a6925115dfbf)

### Twitter Threads
- [Collection of compilers in DSPy](https://twitter.com/ecardenas300/status/1780631627275571471)
- [Improve Agent accuracy with DSPy](https://twitter.com/lateinteraction/status/1781026667798138962)

### Newsletter
- [DSPyWeekly](https://dspyweekly.com) 

### Videos
- [Automating Prompt Engineering with DSPy // Cyrus Nouroozi, Contributor at DSPy - Arize:Observe](https://www.youtube.com/watch?v=q_hTvyBeKAc)
- [DSPy: Transforming Language Model Calls into Smart Pipelines // Omar Khattab - MLOps.community](https://www.youtube.com/watch?v=NoaDWKHdkHg&t=3281s&ab_channel=MLOps.community)
- [Omar Khattab, DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines - FunctionalTV](https://www.youtube.com/watch?v=Dt3H2ninoeY&ab_channel=FunctionalTV)
- [DSPy Explained! - Connor Shorten](https://www.youtube.com/watch?v=41EfOY0Ldkc&t=788s&ab_channel=ConnorShorten)
- [Programming Foundation Models with DSPy / Multivector Semantic Search with ColBERT // Omar Khattab -- Cohere](https://www.youtube.com/watch?v=Y94tw4eDHW0&ab_channel=Cohere)
- [Getting Started with RAG in DSPy! - Connor Shorten](https://www.youtube.com/watch?v=CEuUG4Umfxs&t=60s&ab_channel=ConnorShorten)
- [Getting started with DSPy tutorial - QDrant](https://www.youtube.com/watch?v=f_7oLIF6X9o&ab_channel=Qdrant)
- [NEW DSPyG: DSPy combined w/ Graph Optimizer in PyG - code_your_own_AI](https://www.youtube.com/watch?v=rqR3LeR09gc&t=588s&ab_channel=code_your_own_AI)
- [Adding Depth to DSPy Programs](https://www.youtube.com/watch?v=0c7Ksd6BG88&t=1111s&ab_channel=ConnorShorten) - In depth on DSPy optimiser.
- [Self-Discover in DSPy with Chris Dossman - Weaviate Podcast #90!](https://www.youtube.com/watch?v=iC64q1gFWiY&ab_channel=Weaviate%E2%80%A2VectorDatabase)
- [Can You Tell Me About DSPy Optimizers: How Module Signatures & Prompts Are Modified by Optimizers](https://www.youtube.com/watch?v=bzgWbCeC0iw&ab_channel=KamalrajMM) - Best explanation of DSPy Optimizers I have seen.
- [Can You Tell Me About DSPy: How DSPy Automates Prompt Engineering Modularly](https://www.youtube.com/watch?v=zBb8XQZ4ksI&ab_channel=KamalrajMM)
- [Introducing 7 Modules Their Application & Prompts in DSPY: Can You Tell Me About DSPy Modules](https://www.youtube.com/watch?v=b2N01VnDego&ab_channel=KamalrajMM)
- [Can You Tell Me How To Connect Multiple Open Source Models With DSPy & Run Inference With Predict](https://www.youtube.com/watch?v=ELyk69DCiGQ&ab_channel=KamalrajMM)
- [DSPy Tutorial Playlist: Goes in depth on Signatures, Modules, Optimizers](https://www.youtube.com/watch?v=zBb8XQZ4ksI&list=PLbzjzOKeYPCqoCjk_rTuZA1Qobq5_D_hX&ab_channel=KamalrajMM)
- [Structured Outputs with DSPy - Connor Shorten](https://www.youtube.com/watch?v=tVw3CwrN5-8&ab_channel=ConnorShorten)
- [DSPy Assertions: Computational Constraints for Self-Refining LM Pipelines // Arnav Singhvi](https://www.youtube.com/watch?v=NRc-y5Y70xU&ab_channel=MLOps.community)
- [Building LLM Agents with Tool Use](https://www.youtube.com/watch?v=5drn2DO7gNY&ab_channel=JayAlammar)
- [Llama 3 RAG Demo with DSPy Optimization, Ollama, and Weaviate! // Connor Shorten](https://www.youtube.com/watch?v=1h3_h8t3L14&ab_channel=ConnorShorten)
- [MIPRO and DSPy with Krista Opsahl-Ong! - Weaviate Podcast #103](https://www.youtube.com/watch?v=skMH3DOV_UQ)


### Tutorials

- [Weaviate Recipes - DSPy](https://github.com/weaviate/recipes/tree/main/integrations/llm-agent-frameworks/dspy)
- [Building LLM Applications with DSPy - book](https://www.manning.com/books/building-llm-applications-with-dspy)

### Papers

- [DSPy Assertions:Computational Constraints for Self-Refining Language Model Pipelines](https://arxiv.org/pdf/2312.13382.pdf)
