# Hi, I'm Suhail 👋

**ML Engineer & Data Scientist in Berlin.** I take AI products from proof-of-concept to production: LLMs and agentic RAG, speech AI, computer vision and time-series, plus the MLOps that keeps them running.

- 🧠 **Now:** building enterprise LLM / agentic RAG systems and speech-to-speech pipelines at [semvox](https://www.semvox.de)
- 🔬 **Before:** Research Scientist at Fraunhofer IBMT, working on medical speech AI for automated clinical documentation
- 🎓 M.Sc. Biomedical Engineering (Data Science), grade 1.1 · 3 AI patents · 2 publications

## What I work with

- **LLMs & agents:** Pydantic · Pydantic AI · Qdrant · LangGraph · LangChain · OpenAI · Ollama · Unsloth · Langfuse · RAG · FAISS · ChromaDB
- **ML / DL:** PyTorch · TensorFlow · Hugging Face Transformers · Whisper · NLTK
- **Data:** Apache Spark · Databricks · Pandas · Polars · MongoDB · Redis
- **MLOps & serving:** Docker · MLflow · FastAPI · gRPC · GitHub Actions · Microsoft Azure

## Featured

**[agentic-rag-blueprint](https://github.com/suhail1011/agentic-rag-blueprint)**: production-style agentic RAG with Pydantic AI and Qdrant. Hybrid dense + BM25 search, cross-encoder reranking, citations validated against retrieved text, prompt-injection guardrails, pydantic-evals, FastAPI and Docker. Live demo: [Ask the EU AI Act](https://huggingface.co/spaces/Suhail1011/ask-eu-ai-act) on Hugging Face Spaces. End-to-end evals on 16 questions (Gemini flash-lite): section recall, scope correctness and citation checks 1.00 on all 16; LLM-judge faithfulness 15/15 in the judged run.

**[whisper-malayalam](https://github.com/suhail1011/whisper-malayalam)**: LoRA fine-tune of Whisper large-v3-turbo for Malayalam, trained on a free Colab T4. It cuts character error rate to 8.0% on a speaker never seen in training (zero-shot Whisper: over 100%, mostly output in the wrong script), measured with a Malayalam-aware normalizer, speaker-disjoint splits and bootstrap confidence intervals. Model: [Suhail1011/whisper-large-v3-turbo-malayalam](https://huggingface.co/Suhail1011/whisper-large-v3-turbo-malayalam).

**[asr-continuous-training](https://github.com/suhail1011/asr-continuous-training)**: continuous training for Whisper. Pinned dataset revisions, Pydantic-validated configs, MLflow-tracked runs, a statistical eval gate against the published champion, provenance manifests, and automatic model-card publishing from a self-hosted GPU runner. On a 6 GB laptop GPU, whisper-small with LoRA reached 22.6% WER on a speaker never seen in training (zero-shot: over 100%); a later config change pushed to main was trained on the self-hosted runner and promoted by the gate at 18.2% WER / 2.8% CER, published as [Suhail1011/whisper-small-malayalam](https://huggingface.co/Suhail1011/whisper-small-malayalam).

**[structured-extraction-qlora](https://github.com/suhail1011/structured-extraction-qlora)**: QLoRA fine-tune (Unsloth) of Qwen3-4B on a 6 GB laptop GPU for entity extraction into a Pydantic schema. On 1,000 held-out Few-NERD sentences, micro F1 rises from 54.0% (zero-shot) to 77.4% and exact match from 20.7% to 55.5%, with bootstrap CIs and a model card generated from the results. Adapter: [Suhail1011/qwen3-4b-entity-extraction-lora](https://huggingface.co/Suhail1011/qwen3-4b-entity-extraction-lora).

## Open-source

| Project | What it does |
| --- | --- |
| [agentic-rag-blueprint](https://github.com/suhail1011/agentic-rag-blueprint) | Agentic RAG with Pydantic AI and Qdrant: hybrid search, reranking, validated citations, evals |
| [ai-job-search](https://github.com/suhail1011/ai-job-search) | Local-first AI job application framework built on Claude Code: evaluates postings, tailors CVs, writes cover letters, preps interviews |
| [whisper-malayalam](https://github.com/suhail1011/whisper-malayalam) | LoRA fine-tuning of Whisper large-v3-turbo for Malayalam: 8.0% CER on an unseen speaker (zero-shot Whisper: >100%, wrong script), with a Malayalam-aware normalizer and bootstrap CIs |
| [asr-continuous-training](https://github.com/suhail1011/asr-continuous-training) | Continuous-training pipeline for Whisper: pinned data, MLflow, a statistical promotion gate, provenance and Hub publishing; whisper-small at 18.2% WER on an unseen speaker, promoted automatically by the gate |
| [structured-extraction-qlora](https://github.com/suhail1011/structured-extraction-qlora) | QLoRA fine-tune of Qwen3-4B for entity extraction into a Pydantic schema: micro F1 54.0% → 77.4% on held-out Few-NERD |
| [custom-asr](https://github.com/suhail1011/custom-asr) | Reproducible noisy-speech ASR benchmark (URGENT 2024, NVIDIA NeMo): clean vs. noisy WER/CER with bootstrap confidence intervals |
| [asr-dataset-generator](https://github.com/suhail1011/asr-dataset-generator) | Record and package your own ASR datasets |
| [jira-plugin-ticket-response](https://github.com/suhail1011/jira-plugin-ticket-response) | Atlassian Forge app that answers new Jira tickets with an LLM grounded in Confluence docs (RAG) |

🤗 Models, datasets and demos: [huggingface.co/Suhail1011](https://huggingface.co/Suhail1011)

## Get in touch

[LinkedIn](https://www.linkedin.com/in/suhail-ahamed-6ba483178) · [Hugging Face](https://huggingface.co/Suhail1011)
