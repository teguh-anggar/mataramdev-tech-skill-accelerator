# Tech Skills Accelerator: Refined Curriculum & Learning Schedule
## Track: AI/ML Engineering — Q2-Q3 2026 Cohort

---

## Program Overview

| Item | Details |
|------|---------|
| Duration | 16 Weeks (4 Months) |
| Commitment | 10-12 hours/week per participant |
| Class Schedule | Friday 17:00 - 18:00 & Saturday 16:00 - 17:00 (WITA) |
| Self-Study | ~8-10 hours/week (assignments, projects, reading) |
| Group Size | 5-10 participants |
| Output | Portfolio projects + Industry readiness |
| Target Cert | AWS Machine Learning Specialty or Google Professional ML Engineer |

**Market Context:** Agentic AI, LLM fine-tuning, MLOps, and edge AI deployment are driving 40% YoY growth in AI engineering roles.

---

## Session Time Block

Each weekly session (1 hour) is structured as:

| Block | Duration | Activity |
|-------|----------|----------|
| Review & Q&A | 10 min | Discuss previous week's assignment, troubleshoot blockers |
| Lecture & Demo | 30 min | Core concepts with live coding/demo |
| Lab Kickoff | 15 min | Start hands-on exercise, get initial guidance |
| Wrap-up | 5 min | Assignment briefing, resources for self-study |

Remaining 8-10 hours/week: self-study, project work, and practice.

---

## Phase I: Foundations (Week 1-4)

### Week 1 — Python for Data Science, NumPy/Pandas

**Learning Objectives:**
- Perform exploratory data analysis (EDA) on real-world datasets
- Clean, transform, and visualize data using Pandas and Matplotlib/Seaborn
- Write vectorized operations with NumPy for performance

**Materials:**
1. Python data types, control flow, functions, list/dict comprehensions
2. NumPy: arrays, broadcasting, vectorized operations, indexing
3. Pandas: DataFrames, Series, read_csv, groupby, merge, pivot_table
4. Data cleaning: handling missing values, duplicates, outliers, data types
5. Visualization: Matplotlib basics, Seaborn (histogram, boxplot, heatmap, pairplot)
6. Jupyter Notebook workflows

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Lecture: NumPy/Pandas deep dive + live EDA demo |
| Saturday | 16:00 - 17:00 | Lab: EDA on provided dataset (Kaggle Titanic or similar) |

**Self-Study Assignments:**
- Complete a full EDA notebook on a dataset of your choice
- Write 10 vectorized operations and compare performance vs loops

**Recommended Resources:**
- Free: [Kaggle Learn - Pandas](https://www.kaggle.com/learn/pandas), [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/) (online)
- Free: [StatQuest YouTube - Statistics](https://www.youtube.com/@statquest)
- Paid: [Coursera - Applied Data Science with Python (UMich)](https://www.coursera.org/specializations/data-science-python)

**Weekly Milestone:**
- [ ] Can load a CSV, inspect shape/types, and identify data quality issues
- [ ] Can use groupby, merge, and pivot_table to answer business questions
- [ ] Can create 4+ meaningful visualizations from a dataset
- [ ] Submitted: EDA notebook on real dataset

**Deliverable:** EDA notebook on real dataset (Jupyter + GitHub)

---

### Week 2 — ML Algorithms (Supervised/Unsupervised)

**Learning Objectives:**
- Implement and evaluate classification and regression models
- Understand bias-variance tradeoff, cross-validation, and model selection
- Apply unsupervised techniques (clustering, dimensionality reduction)

**Materials:**
1. Supervised learning: Linear/Logistic Regression, Decision Trees, Random Forest, SVM, KNN
2. Model evaluation: accuracy, precision, recall, F1, ROC-AUC, confusion matrix
3. Bias-variance tradeoff, overfitting/underfitting, cross-validation (k-fold)
4. Feature engineering: encoding, scaling, feature selection, polynomial features
5. Unsupervised: K-Means, DBSCAN, PCA, hierarchical clustering
6. Scikit-learn pipeline: `Pipeline`, `GridSearchCV`, `train_test_split`

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Lecture: supervised algorithms + model evaluation demo |
| Saturday | 16:00 - 17:00 | Lab: build classification model, tune hyperparameters |

**Self-Study Assignments:**
- Build a classification model achieving 85%+ accuracy on a Kaggle dataset
- Compare 3+ algorithms and document findings

**Recommended Resources:**
- Free: [Scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)
- Free: [StatQuest YouTube - ML playlist](https://www.youtube.com/playlist?list=PLblh5JKOoLUICTaGLRoHQDuF_7kB9S4aR)
- Free: [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course)
- Paid: [Coursera - ML Specialization (Andrew Ng)](https://www.coursera.org/specializations/machine-learning-introduction)

**Weekly Milestone:**
- [ ] Can explain the difference between classification and regression
- [ ] Can split data, train a model, and evaluate with appropriate metrics
- [ ] Can use GridSearchCV for hyperparameter tuning
- [ ] Can explain bias-variance tradeoff in your own words
- [ ] Submitted: classification model with 85%+ accuracy

**Deliverable:** Classification model with 85%+ accuracy + analysis report

---

### Week 3 — Deep Learning Basics (PyTorch/TensorFlow)

**Learning Objectives:**
- Build and train neural networks using PyTorch or TensorFlow
- Understand backpropagation, activation functions, and optimization
- Apply CNNs for image classification tasks

**Materials:**
1. Neural network fundamentals: perceptron, layers, activation functions (ReLU, sigmoid, softmax)
2. Forward propagation, loss functions (MSE, cross-entropy), backpropagation
3. Optimizers: SGD, Adam, learning rate scheduling
4. Regularization: dropout, batch normalization, L2 regularization
5. CNN architecture: convolution, pooling, fully connected layers
6. PyTorch: tensors, `nn.Module`, `DataLoader`, training loop
7. Transfer learning basics: fine-tuning pre-trained models (ResNet, EfficientNet)

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Lecture: neural network theory + PyTorch training loop demo |
| Saturday | 16:00 - 17:00 | Lab: build CNN for image classification (CIFAR-10/MNIST) |

**Self-Study Assignments:**
- Train a CNN achieving 90%+ on CIFAR-10
- Experiment with different architectures and document accuracy differences
- Implement transfer learning with a pre-trained model

**Recommended Resources:**
- Free: [PyTorch Official Tutorials](https://pytorch.org/tutorials/)
- Free: [Fast.ai Practical Deep Learning course](https://course.fast.ai/)
- Free: [3Blue1Brown - Neural Networks YouTube](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)
- Paid: [Coursera - Deep Learning Specialization (Andrew Ng)](https://www.coursera.org/specializations/deep-learning)

**Weekly Milestone:**
- [ ] Can explain how backpropagation works
- [ ] Can build and train a neural network from scratch in PyTorch
- [ ] Can implement a CNN and achieve 90%+ on image classification
- [ ] Can apply transfer learning to a new dataset
- [ ] Submitted: neural network for image classification

**Deliverable:** Neural network for image classification + training report

---

### Week 4 — LLM Fundamentals & Prompt Engineering

**Learning Objectives:**
- Understand transformer architecture and how LLMs work
- Master prompt engineering techniques for various tasks
- Use OpenAI/Anthropic APIs to build AI-powered applications

**Materials:**
1. Transformer architecture: attention mechanism, encoder-decoder, GPT architecture
2. Tokenization: BPE, WordPiece, tiktoken
3. Prompt engineering: zero-shot, few-shot, chain-of-thought, role prompting
4. Advanced techniques: ReAct, self-consistency, tree-of-thought
5. API usage: OpenAI API, Anthropic API, structured outputs
6. Token economics: context windows, cost estimation, caching
7. Embeddings and vector similarity (intro for RAG prep)

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Lecture: transformer basics + prompt engineering patterns demo |
| Saturday | 16:00 - 17:00 | Lab: build a prompt engineering cookbook, test techniques |

**Self-Study Assignments:**
- Create a prompt engineering cookbook with 15+ tested prompts
- Build a simple AI assistant using API calls
- Benchmark 3+ prompting techniques on the same task

**Recommended Resources:**
- Free: [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)
- Free: [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- Free: [Andrej Karpathy - Let's build GPT YouTube](https://www.youtube.com/watch?v=kCc8FmEb1nY)
- Free: [Learn Prompting](https://learnprompting.org/)
- Paid: [DeepLearning.AI - ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/)

**Weekly Milestone:**
- [ ] Can explain how the attention mechanism works
- [ ] Can write effective prompts using 4+ techniques
- [ ] Can make API calls to an LLM and parse responses
- [ ] Understand token economics and context windows
- [ ] Submitted: prompt engineering playbook

**Deliverable:** Prompt engineering playbook (GitHub repo with examples)

---

## Phase II: Applied AI (Week 5-8)

### Week 5 — RAG (Retrieval-Augmented Generation)

**Learning Objectives:**
- Build a RAG pipeline that grounds LLM responses in custom data
- Implement vector search with embedding models
- Evaluate RAG system quality (relevance, faithfulness)

**Materials:**
1. RAG architecture: retrieval + generation pipeline
2. Embedding models: OpenAI embeddings, sentence-transformers, Cohere
3. Vector databases: ChromaDB, Pinecone, Weaviate, FAISS
4. Document processing: chunking strategies, text splitting, metadata
5. Retrieval: similarity search, hybrid search, re-ranking
6. Generation: context injection, citation, source attribution
7. Evaluation: relevance scoring, faithfulness checking, RAGAS framework
8. LangChain / LlamaIndex framework basics

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Lecture: RAG pipeline architecture + vector DB demo |
| Saturday | 16:00 - 17:00 | Lab: build RAG-powered Q&A bot on custom documents |

**Self-Study Assignments:**
- Build a Q&A bot over a PDF/website knowledge base
- Experiment with 3+ chunking strategies and compare results
- Add citation/source attribution to responses

**Recommended Resources:**
- Free: [LangChain Docs](https://python.langchain.com/docs/)
- Free: [LlamaIndex Docs](https://docs.llamaindex.ai/)
- Free: [ChromaDB Docs](https://docs.trychroma.com/)
- Free: [Pinecone Learning Center](https://www.pinecone.io/learn/)
- Paid: [DeepLearning.AI - Building Systems with ChatGPT](https://www.deeplearning.ai/short-courses/)

**Weekly Milestone:**
- [ ] Can explain the RAG pipeline and why it matters
- [ ] Can chunk documents and store embeddings in a vector DB
- [ ] Can retrieve relevant context and generate grounded responses
- [ ] Can evaluate RAG quality with metrics
- [ ] Submitted: RAG-powered Q&A bot

**Deliverable:** RAG-powered Q&A bot (GitHub repo + demo)

---

### Week 6 — AI Agents & Autonomous Systems

**Learning Objectives:**
- Build AI agents that use tools and make autonomous decisions
- Implement multi-agent systems with collaboration patterns
- Understand agent architectures (ReAct, function calling, planning)

**Materials:**
1. Agent architectures: ReAct, Plan-and-Execute, Reflexion
2. Tool use and function calling: defining tools, API integration
3. Memory systems: short-term, long-term, episodic memory
4. Multi-agent patterns: delegation, collaboration, debate
5. Frameworks: LangChain Agents, CrewAI, AutoGen, Claude Agent SDK
6. Safety and guardrails: output validation, sandboxing, human-in-the-loop
7. Planning and reasoning: task decomposition, self-reflection

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Lecture: agent architecture + function calling demo |
| Saturday | 16:00 - 17:00 | Lab: build multi-agent workflow for a real task |

**Self-Study Assignments:**
- Build a single agent with 3+ tools (web search, code execution, file I/O)
- Create a multi-agent system where agents collaborate on a task
- Add guardrails and error handling to your agents

**Recommended Resources:**
- Free: [LangChain Agents Docs](https://python.langchain.com/docs/modules/agents/)
- Free: [CrewAI Docs](https://docs.crewai.com/)
- Free: [Anthropic - Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- Free: [Andrew Ng - Agentic Design Patterns](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/)
- Paid: [DeepLearning.AI - AI Agents in LangGraph](https://www.deeplearning.ai/short-courses/)

**Weekly Milestone:**
- [ ] Can build an agent that uses tools via function calling
- [ ] Can implement a multi-agent workflow
- [ ] Understand safety considerations for autonomous agents
- [ ] Submitted: multi-agent workflow automation

**Deliverable:** Multi-agent workflow automation (GitHub repo + demo)

---

### Week 7 — MLOps & Model Deployment (Docker, Kubernetes)

**Learning Objectives:**
- Package and deploy ML models as production APIs
- Set up CI/CD pipelines for ML workflows
- Implement model monitoring and versioning

**Materials:**
1. Model serving: FastAPI, Flask, Streamlit for model APIs
2. Containerization: Docker basics, Dockerfile for ML, docker-compose
3. Container orchestration: Kubernetes basics, pods, services, deployments
4. CI/CD for ML: GitHub Actions, automated testing, model validation
5. Model versioning: MLflow, DVC, experiment tracking
6. Monitoring: model drift detection, data quality, performance metrics
7. Cloud deployment: AWS SageMaker, GCP Vertex AI, or Azure ML
8. A/B testing for models in production

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Lecture: Docker + model serving demo with FastAPI |
| Saturday | 16:00 - 17:00 | Lab: containerize model, deploy, set up CI/CD |

**Self-Study Assignments:**
- Containerize your best ML model with Docker
- Build a FastAPI endpoint for inference
- Set up GitHub Actions pipeline for automated testing and deployment
- Track experiments with MLflow

**Recommended Resources:**
- Free: [FastAPI Docs](https://fastapi.tiangolo.com/)
- Free: [Docker Official Tutorial](https://docs.docker.com/get-started/)
- Free: [MLflow Docs](https://mlflow.org/docs/latest/index.html)
- Free: [Made With ML - MLOps Course](https://madewithml.com/)
- Paid: [Coursera - MLOps Specialization (Duke)](https://www.coursera.org/specializations/machine-learning-engineering-for-production-mlops)

**Weekly Milestone:**
- [ ] Can write a Dockerfile for an ML model
- [ ] Can serve a model via REST API (FastAPI)
- [ ] Can set up a CI/CD pipeline for model deployment
- [ ] Can track experiments with MLflow
- [ ] Submitted: deployed model with CI/CD pipeline

**Deliverable:** Deployed model with CI/CD pipeline (GitHub repo + live endpoint)

---

### Week 8 — Edge AI & Model Optimization

**Learning Objectives:**
- Optimize ML models for resource-constrained environments
- Apply quantization, pruning, and knowledge distillation
- Deploy models on edge devices or mobile platforms

**Materials:**
1. Model optimization: quantization (INT8, FP16), pruning, knowledge distillation
2. ONNX format: export models, ONNX Runtime inference
3. TensorFlow Lite / PyTorch Mobile for edge deployment
4. Model compression: weight sharing, Huffman coding
5. Hardware awareness: GPU, TPU, NPU, edge accelerators (Coral, Jetson)
6. Latency vs accuracy tradeoffs and benchmarking
7. Edge deployment patterns: offline inference, model updates, telemetry

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Lecture: optimization techniques + ONNX export demo |
| Saturday | 16:00 - 17:00 | Lab: optimize and benchmark a model for edge inference |

**Self-Study Assignments:**
- Export your best model to ONNX and benchmark inference time
- Apply INT8 quantization and compare accuracy vs speed
- Deploy a model using TensorFlow Lite or ONNX Runtime

**Recommended Resources:**
- Free: [ONNX Runtime Docs](https://onnxruntime.ai/)
- Free: [TensorFlow Lite Guide](https://www.tensorflow.org/lite/guide)
- Free: [PyTorch Mobile Tutorial](https://pytorch.org/mobile/)
- Free: [NVIDIA - TensorRT Documentation](https://docs.nvidia.com/deeplearning/tensorrt/)

**Weekly Milestone:**
- [ ] Can export a model to ONNX format
- [ ] Can apply quantization and measure accuracy/latency impact
- [ ] Understand the tradeoffs between model size, speed, and accuracy
- [ ] Submitted: optimized model for edge inference

**Deliverable:** Optimized model for edge inference (GitHub repo + benchmark report)

---

## Phase III: Capstone (Week 9-12)

### Week 9 — Capstone Kickoff & Ideation

**Learning Objectives:**
- Define a real-world AI/ML problem with clear business value
- Design system architecture for an end-to-end ML application
- Create a project charter with timeline and milestones

**Materials:**
1. Problem framing: business context, success metrics, constraints
2. Data strategy: data sources, collection, labeling, privacy considerations
3. System architecture: data pipeline, model training, serving, monitoring
4. Project planning: timeline, milestones, risk assessment
5. Technology stack selection and justification

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Workshop: problem framing + architecture design |
| Saturday | 16:00 - 17:00 | Pitch session: present project idea, get feedback |

**Self-Study Assignments:**
- Write a project charter (problem, data, approach, timeline)
- Design system architecture diagram
- Set up project repository with initial structure

**Weekly Milestone:**
- [ ] Have a clearly defined ML problem with business justification
- [ ] System architecture diagram is complete
- [ ] Project repo is set up with README and project charter
- [ ] Submitted: Project Charter & Architecture

**Deliverable:** Project Charter & Architecture document

---

### Week 10 — AI Model Development

**Learning Objectives:**
- Implement and iterate on ML models for the capstone project
- Apply proper ML workflow: data prep, training, evaluation, iteration
- Document experiments and justify model choices

**Materials:**
1. Data pipeline implementation
2. Model selection and training workflow
3. Experiment tracking and version control
4. Error analysis and model improvement strategies

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Work session: model training + instructor office hours |
| Saturday | 16:00 - 17:00 | Progress review: share initial results, get feedback |

**Self-Study Assignments:**
- Implement baseline model
- Iterate and improve (feature engineering, hyperparameter tuning)
- Track all experiments in MLflow

**Weekly Milestone:**
- [ ] Data pipeline is functional
- [ ] Baseline model is trained and evaluated
- [ ] At least 2 iterations of improvement documented
- [ ] Submitted: working ML model draft

**Deliverable:** Working ML model draft + experiment log

---

### Week 11 — Backend Integration

**Learning Objectives:**
- Integrate ML model into a backend API
- Implement proper error handling, logging, and monitoring
- Connect frontend to ML backend

**Materials:**
1. FastAPI model serving with input validation
2. API design: endpoints, request/response schemas, async processing
3. Error handling and logging for ML-specific issues
4. Frontend-backend integration: streaming responses, websockets
5. Authentication and rate limiting

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Workshop: API integration patterns + debugging session |
| Saturday | 16:00 - 17:00 | Work session: build and test API endpoints |

**Self-Study Assignments:**
- Build FastAPI backend serving the capstone model
- Implement input validation and error handling
- Create API documentation (OpenAPI/Swagger)

**Weekly Milestone:**
- [ ] Model is served via REST API
- [ ] API has proper error handling and logging
- [ ] API documentation is complete
- [ ] Submitted: integrated API endpoints

**Deliverable:** Integrated API endpoints (GitHub repo + API docs)

---

### Week 12 — MVP Deployment

**Learning Objectives:**
- Deploy the full ML application to a cloud platform
- Implement monitoring and alerting
- Prepare for production readiness

**Materials:**
1. Cloud deployment: AWS / GCP / Azure
2. Infrastructure as Code basics
3. Monitoring setup: logging, metrics, alerts
4. Cost optimization and scaling considerations
5. Documentation and handoff preparation

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Workshop: deployment walkthrough + monitoring setup |
| Saturday | 16:00 - 17:00 | Demo: live deployment, load testing |

**Self-Study Assignments:**
- Deploy full application to cloud
- Set up monitoring dashboard
- Write comprehensive README and deployment guide

**Weekly Milestone:**
- [ ] Application is deployed and accessible
- [ ] Monitoring is in place with alerts
- [ ] Documentation is complete
- [ ] Submitted: deployed MVP

**Deliverable:** Deployed MVP (live URL + documentation) — Target: AWS/Google Cert readiness

---

## Phase IV: Launch (Week 13-16)

### Week 13 — Final Security Audit & Optimization

**Learning Objectives:**
- Audit AI application for security vulnerabilities
- Optimize model and infrastructure performance
- Implement best practices for AI safety

**Materials:**
1. AI security: prompt injection, data poisoning, model extraction
2. API security: authentication, rate limiting, input validation
3. Performance optimization: caching, async processing, model batching
4. Privacy: data anonymization, GDPR compliance, PII handling
5. Responsible AI: fairness, bias detection, explainability

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Lecture: AI security threats + hardening demo |
| Saturday | 16:00 - 17:00 | Lab: audit your capstone project, fix issues |

**Weekly Milestone:**
- [ ] Security audit completed with findings documented
- [ ] Top 3 security issues are resolved
- [ ] Performance benchmarks show acceptable latency
- [ ] Submitted: optimized application

**Deliverable:** Optimized application + security audit report

---

### Week 14 — Cross-functional Review

**Learning Objectives:**
- Present technical work to non-technical audiences
- Receive and incorporate feedback from peers and mentors
- Prepare documentation for portfolio

**Materials:**
1. Code review best practices
2. Technical documentation writing
3. Presentation skills for technical demos

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Peer code review session |
| Saturday | 16:00 - 17:00 | Cross-track presentation practice |

**Weekly Milestone:**
- [ ] Received and addressed code review feedback
- [ ] Portfolio documentation is polished
- [ ] Submitted: code review reports

**Deliverable:** Code review reports + updated portfolio

---

### Week 15 — Interview & Cert Prep

**Learning Objectives:**
- Pass technical ML engineering interviews
- Prepare for AWS ML Specialty or Google Professional ML Engineer exam
- Build confidence in system design interviews

**Materials:**
1. Common ML interview questions: theory, coding, system design
2. System design for ML: scalability, real-time inference, data pipelines
3. Cert exam topics overview and study plan
4. Behavioral interview prep: STAR method for ML projects
5. Practice problems and mock interviews

**Class Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Mock technical interview session |
| Saturday | 16:00 - 17:00 | Practice exam + Q&A |

**Recommended Resources:**
- Free: [AWS ML Specialty Exam Guide](https://aws.amazon.com/certification/certified-machine-learning-specialty/)
- Free: [Google Professional ML Engineer Guide](https://cloud.google.com/certification/machine-learning-engineer)
- Paid: [A Cloud Guru / Pluralsight - Cert Prep](https://acloudguru.com/)
- Book: *Designing Machine Learning Systems* by Chip Huyen

**Weekly Milestone:**
- [ ] Completed at least 2 mock interviews
- [ ] Can explain end-to-end ML system design
- [ ] Submitted: practice exams & case studies

**Deliverable:** Practice exams & case studies

---

### Week 16 — Demo Day & Graduation

**Schedule:**

| Day | Time | Activity |
|-----|------|----------|
| Friday | 17:00 - 18:00 | Final demo presentations |
| Saturday | 16:00 - 17:00 | Feedback, career guidance, graduation |

**Requirements:**
- 10-minute live demo of your capstone project
- Q&A from panel
- Published portfolio (GitHub, blog post, or personal site)

**Deliverable:** Final portfolio published + live demo

---

## Appendix: Recommended Tools & Setup

### Development Environment
- **Python 3.10+** with `venv` or `conda`
- **Jupyter Notebook / VS Code** with Python extension
- **Git & GitHub** for version control

### Key Libraries
- Data: `numpy`, `pandas`, `matplotlib`, `seaborn`
- ML: `scikit-learn`, `xgboost`, `lightgbm`
- Deep Learning: `pytorch`, `tensorflow`
- LLM: `openai`, `anthropic`, `langchain`, `llama-index`
- Deployment: `fastapi`, `docker`, `mlflow`

### Certifications (Target)
| Cert | Provider | Cost | Focus |
|------|----------|------|-------|
| AWS Certified Machine Learning - Specialty | AWS | ~$300 | ML on AWS |
| Google Professional ML Engineer | Google | ~$200 | ML on GCP |
| TensorFlow Developer Certificate | Google | ~$100 | TensorFlow proficiency |

### Weekly Time Budget (10-12 hours)
| Activity | Hours |
|----------|-------|
| Class sessions (Fri + Sat) | 2 |
| Reading & tutorials | 2-3 |
| Hands-on labs & coding | 3-4 |
| Project work & assignments | 3 |
