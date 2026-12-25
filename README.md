# Yurii Tseplitskiy

Machine Learning Engineer in Lviv, Ukraine. Two years of experience in computer vision, NLP, LLM evaluation and AI agents.

[Email](mailto:yura05032004@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yurii-tseplitskiy-4a743927a/) · [Hugging Face](https://huggingface.co/Gepe55o)

## Projects

**AI agents and LLM evaluation**

| Project | What it is for | Result | Tags |
|---|---|---|---|
| [Lapathon](https://github.com/YuriiTseplitskyi/Lapathon) | Agent that turns public-registry data into a graph and finds corruption risks. Team of three; my part is the agent. | 3rd place, LAPATHON 2026, National Anti-Corruption Bureau of Ukraine track | `LangGraph` `Neo4j` `FastAPI` `AI agents` `Python` |
| [customer-support-agent](https://github.com/YuriiTseplitskyi/customer-support-agent) | The support agent itself: answers from account data and policies, and hands risky dialogues to a person. Team of two; both agents and the interface are mine. | HTTP API and web UI in Docker, can be tried without a key; 163 tests | `LangGraph` `FastAPI` `OpenAI API` `Docker` `Python` |
| [customer-support-eval](https://github.com/YuriiTseplitskyi/customer-support-eval) | Tests the judges, not the agent: generates support dialogues with known flaws and checks how well a council of LLM judges finds them. | 495 dialogues with known ground truth, 13 judge calls per dialogue | `LLM evaluation` `Synthetic data` `OpenAI API` `Pydantic` `Python` |

**Machine learning on tabular data**

| Project | What it is for | Result | Tags |
|---|---|---|---|
| [card-fraud-detection](https://github.com/YuriiTseplitskyi/card-fraud-detection) | Finds fraudulent users from their card payments. Team of three; I made the final model, the family ablation and the leakage audit. | Semifinal winner, SKELAR x mono AI Competition 2026. Nested F1 0.733 on 395,381 users; some features also count test users, so a live score would probably be lower | `LightGBM` `scikit-learn` `Fraud detection` `Synthetic data` `Python` |
| [listing-price-advisor](https://github.com/YuriiTseplitskyi/listing-price-advisor) | Suggests a price for a second-hand listing and refuses when the evidence is weak. Team of three; most of the app is mine. | Top 10 in the final, SKELAR x mono AI Competition 2026 | `LightGBM` `FastAPI` `Vector search` `SHAP` `Synthetic data` `Python` |

**NLP and computer vision**

| Project | What it is for | Result | Tags |
|---|---|---|---|
| [sentiment-fine-tuning](https://github.com/YuriiTseplitskyi/sentiment-fine-tuning) | Compares ways to fine-tune one small transformer, DistilBERT, on one set of tweets. | Prompt tuning scored highest, accuracy 0.919 on 828 tweets. 71.5% of them were also in the training data, so a clean split is now included | `Hugging Face` `PyTorch` `PEFT` `Optuna` `Python` |
| [PEFT-sentiment](https://github.com/YuriiTseplitskyi/PEFT-sentiment) | Moves ModernBERT from one domain (YouTube comments or financial news) to tweets with small adapters: LoRA, IA3, prompt tuning. | Notebooks, no results reported | `Hugging Face` `PEFT` `LoRA` `ModernBERT` `Python` |
| [mountain-ner](https://github.com/YuriiTseplitskyi/mountain-ner) | Finds mountain names in text with a fine-tuned BERT. | F1 0.905 on 22,110 sentences (word level) | `Hugging Face` `BERT` `PyTorch` `Python` |
| [satellite-matching](https://github.com/YuriiTseplitskyi/satellite-matching) | Matches satellite images of one place from different dates. | SIFT aligned all 5 image pairs, ORB 3 of 5 | `OpenCV` `SIFT` `ORB` `Python` |

**Personal agent harness**

My own skills and tools for working with coding agents.

| Project | What it is for | Result | Tags |
|---|---|---|---|
| [agent-skills](https://github.com/YuriiTseplitskyi/agent-skills) | Skills for coding agents: chat review, usage limits, a council for decisions, experiment storage. | Tested in Claude Code and Codex | `AI agents` `Claude Code` `Codex` |
| [agent-chat-manager](https://github.com/YuriiTseplitskyi/agent-chat-manager) | One chat that starts, follows and reports on task chats. | Tested in Claude Code and Codex | `AI agents` `Claude Code` `Codex` `Notion` |
| [agent-scheduled-tasks](https://github.com/YuriiTseplitskyi/agent-scheduled-tasks) | Recipes for agent tasks that run on a schedule. | Five recipes | `AI agents` `Claude Code` `Automation` |

**Other**

| Project | What it is for | Result | Tags |
|---|---|---|---|
| [feature-selection](https://github.com/YuriiTseplitskyi/feature-selection) | Workshop I gave at the Data Science Club, Lviv Polytechnic: notebook, slides, homework. | Scaling raised F1 from 0.831 to 0.945 on 54 test wines; no selection method beat that | `scikit-learn` `pandas` `Python` |
| [imdb-spark-project](https://github.com/YuriiTseplitskyi/imdb-spark-project) | Questions about films answered with PySpark on the full IMDb tables. Team of five. | 30 questions, 6 of them mine | `PySpark` `Big Data` `IMDb` `Python` |

Each project page says how to run it and what its numbers were measured on.

## Awards

- SKELAR x mono AI Competition 2026: semifinal winner, top 10 in the final
- LAPATHON 2026: 3rd place, National Anti-Corruption Bureau of Ukraine track
- INT20H Hackathon 2025: winner

## Skills

- **Machine learning:** computer vision (detection, segmentation), NLP, LLM evaluation, AI agents, prompt compression, anomaly detection, clustering, classification, regression, forecasting, data quality
- **Frameworks and models:** Python, PyTorch, YOLO, SegFormer, scikit-learn, Hugging Face, LlamaIndex, LangGraph, LLMLingua, pandas, NumPy
- **Tools:** Git, Docker, CI/CD, Linux, Raspberry Pi, DepthAI, GCP, Azure, SQL, NoSQL, PostgreSQL, MySQL, SQLAlchemy, Elasticsearch, OpenAI API, Gemini API, MCP, Claude, Claude Code, Codex, Copilot Studio, Langfuse, Pydantic, Label Studio, Blender
