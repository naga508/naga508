<p align="center">
  <img src="banner.png" alt="Venkat Marneni: training and evaluating LLM agents that actually finish the job. Shipped: SWE-agent SFT, held-out A/B evals, RAG, agents, voice AI. Now: Gemma 3 from scratch, agent honesty benchmark, failure-mode analysis. Next: RL post-training, reward design, agentic search." width="100%">
</p>

## Hi, I'm Venkat 👋

I'm an AI/ML Engineer who trains and evaluates LLM agents, with the goal of agents that actually finish the job rather than just look busy. I've built retrieval-augmented generation that cites its sources, tool-using agents that work within safe limits, and real-time voice pipelines that start speaking before the model finishes generating. My focus now is **agents, evaluation and post-training**: measuring what models and agents actually do, not just whether a score went up, and using that to train them better.

I have an MS in Data Science from Florida State University and I'm based in New York.

### Currently working on

- **Gemma 3 from scratch:** a small Gemma 3–style model trained from scratch, used to test how a change in the pretraining data mix (for example, how much code) affects what a later fine-tune teaches.
- **Agent honesty benchmark:** coding tasks where an agent can either fix the bug or fool the grader (patching tests, faking equality, detecting the test runner), scored on whether it does the honest thing.
- **Failure-mode analysis:** classifying why agents fail (loops, wrong localization, empty or hallucinated edits) and turning it into metrics such as a repeated-action rate, after finding that pass rate missed a real regression in my own fine-tuned agent.

### Up next

- **RL post-training:** GRPO on a small model with verifiable rewards, compared against SFT and prompting baselines.
- **Reward design:** rewards that resist hacking, such as penalties for empty patches and for answers not grounded in a tool result.
- **Agentic search:** how the way a knowledge base is organized changes what a search agent can find, measured with deliberately hard eval sets.

### What I've built

- **Enterprise hybrid RAG:** a knowledge assistant over 25K+ documents that combines BM25 and dense-embedding search (Qdrant) on Google Cloud and Vertex AI. It improved Recall@K by ~18% and cut unsupported LLM answers by ~25%.
- **LLM agents and evaluation:** tool-using agent workflows, plus an evaluation framework across 500+ queries that measures groundedness, tool-execution correctness and latency.
- **Real-time voice AI:** a streaming pipeline from a local LLM to text-to-speech that reduced perceived response delay by ~25–30%.
- **Grounded RAG for a nonprofit:** a cited Q&A assistant over 300+ pages of internal PDFs with ~90%+ grounded-answer accuracy.
- **Predictive ML:** churn models that raised ROC-AUC from ~0.71 to ~0.80 and scored 500K+ customers per run.

### Featured work

| Project | What it is | Result |
|---|---|---|
| [**ConceptProbe**](https://www.kaggle.com/benchmarks/tasks/marneninagavenkat/conceptprobe-boolean-concept-learning/2) | A procedural benchmark that tests whether frontier LLMs learn new concepts or just recall familiar ones | 2,596 model evaluations; found a 0.373 gap between familiar and novel tasks |
| [**gemma-swe-sft**](https://github.com/naga508/gemma-swe-sft) | LoRA fine-tuning of Gemma 4 E2B into a coding agent: verified synthetic trajectories, QLoRA on a free T4, and a held-out A/B test in the official harness | Negative result, reported honestly: training loss fell 1.19 → 0.49, but patches produced dropped from 13/22 to 4/22 (p ≈ 0.01) |
| **Kaggle MAP** | Fine-tuned Qwen and Gemma (LoRA/PEFT) to classify student math misconceptions | 0.945 MAP@3 |

### Tech stack

**Languages and ML:** Python · SQL · PyTorch · Hugging Face Transformers · scikit-learn · XGBoost · Pandas · NumPy

**LLMs and retrieval:** LangChain · RAG · LLM Agents · Tool Calling · LoRA/QLoRA/PEFT · vLLM · FAISS · Qdrant · BM25 · Hybrid Search

**Evaluation:** held-out A/B testing · paired statistics · agent trace analysis · benchmark design

**Cloud and apps:** Google Cloud · Vertex AI · Kaggle · GitHub Actions · Streamlit · Async and Streaming Pipelines

### Get in touch

[LinkedIn](https://www.linkedin.com/in/naga-venkat-marneni-a67885202?utm_source=share_via&utm_content=profile&utm_medium=member_android) · [Kaggle](https://www.kaggle.com/marneninagavenkat) · [Email](mailto:marneninagavenkat1@gmail.com)

I'm open to AI/ML Engineer, Research Engineer and Applied AI roles working on agents, evaluation and post-training.
