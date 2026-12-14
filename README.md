# ManglishGPT 🇮🇳

### A culturally aware conversational AI for native Malayalam speakers.

**Project Status:** Early Development  
**Language:** Manglish (Romanized Malayalam)  
**Domain:** Artificial Intelligence · NLP · Large Language Models

## 📌 Overview

ManglishGPT is an AI-powered conversational language model designed to understand and communicate in natural Manglish — Malayalam written using the English alphabet.

Unlike conventional Malayalam chatbots that predominantly use formal or textbook language, ManglishGPT aims to understand regional dialects, informal expressions, humour, sarcasm, code-mixing and context-dependent profanity, delivering conversations that feel natural and culturally authentic.

## 🎯 Project Objectives

- Develop a language model specifically adapted to natural Manglish conversations.
- Understand regional Malayalam dialects and spelling variations.
- Generate culturally relevant and context-aware responses.
- Understand friendly profanity, humour, sarcasm and banter.
- Maintain context across multi-turn conversations.
- Develop an accessible, locally runnable AI chatting application.
- Build a high-quality, human-validated Manglish conversational dataset.

## 💬 Expected Conversation Style

**User:** Eda maire evde aayirunnu 😂

**ManglishGPT:** Ivde thanne undayirunnallo maire 😂 nee evdeya?

**User:** Nale exam aan da onnum padichilla.

**ManglishGPT:** Ayyo moonjallo 😂 eth subject aa? Namuk important topics aadyam nokkam.

*These are illustrative examples of the intended behaviour, not actual model outputs.*

## ✨ Planned Features

- Native Manglish comprehension and generation
- Malayalam-English code-mixing
- Regional dialect recognition
- Context-aware profanity
- Friendly banter and roasting
- Humour and sarcasm understanding
- Emotional context recognition
- Adjustable conversation and profanity preferences
- Multi-turn conversation memory
- Offline inference
- Privacy-conscious data handling

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Hugging Face | Pretrained models and datasets |
| Qwen / Malayalam LLMs | Candidate foundation models |
| PyTorch | Deep learning framework |
| Transformers | Model loading and processing |
| Unsloth | Efficient model fine-tuning |
| LoRA / QLoRA | Parameter-efficient training |
| Google Colab | GPU-based training |
| GGUF | Quantized model format |
| Ollama | Local model inference |
| FastAPI | Backend API |
| React | Chat application frontend |
| Git & GitHub | Version control |

## 🧠 Model Development Pipeline

1. Select and benchmark pretrained language models.
2. Collect authentic Manglish conversational data.
3. Clean, annotate and prepare the dataset in JSONL format.
4. Split the dataset into training, validation and testing sets.
5. Perform supervised fine-tuning using QLoRA.
6. Evaluate responses with native Malayalam speakers.
7. Refine the dataset and retrain the model.
8. Merge the trained adapter with the base model and export to GGUF, where supported.
9. Run the custom model locally using Ollama.
10. Integrate the model with the chatting application.

## 📊 Dataset Development

The dataset will combine:

- Existing licensed Manglish datasets
- Consented human-written conversations
- Regional Malayalam dialects
- Everyday informal conversations
- Friendly profanity and slang
- Malayalam internet culture
- Emotional conversations
- Human-validated synthetic conversations
- Multi-turn conversational examples

### Dataset Targets

| Milestone | Conversational Examples |
|---|---:|
| Initial experiment | 500 |
| First prototype | 1,000 |
| Intermediate model | 3,000 |
| Target V1 dataset | 10,000 |
| Future expansion | 50,000+ |

Dataset targets are provisional and will be adjusted according to quality and evaluation results.

## 🗺️ Development Roadmap

### Phase 1 — Research and Foundations

- [ ] Learn LLM and fine-tuning fundamentals
- [ ] Configure the development environment
- [ ] Research available Malayalam language models
- [ ] Benchmark candidate models
- [ ] Select the foundation model

### Phase 2 — Dataset Preparation

- [ ] Identify and download licensed datasets
- [ ] Collect authentic Manglish conversations
- [ ] Collect regional slang and friendly profanity
- [ ] Clean and anonymize collected data
- [ ] Prepare JSONL training datasets
- [ ] Create independent evaluation datasets

### Phase 3 — Model Training

- [ ] Configure Google Colab GPU environment
- [ ] Implement LoRA / QLoRA fine-tuning
- [ ] Train ManglishGPT V1
- [ ] Save model checkpoints and adapters
- [ ] Export the trained model
- [ ] Integrate with Ollama

### Phase 4 — Evaluation and Optimization

- [ ] Compare baseline and fine-tuned models
- [ ] Conduct native-speaker evaluation
- [ ] Improve contextual understanding
- [ ] Refine slang and profanity handling
- [ ] Expand training dataset
- [ ] Train an improved model

### Phase 5 — Application Development

- [ ] Develop backend API
- [ ] Create chatting interface
- [ ] Implement conversation history
- [ ] Implement adjustable conversation styles
- [ ] Enable offline inference
- [ ] Conduct application testing

### Phase 6 — Release

- [ ] Conduct beta testing
- [ ] Publish eligible model weights on Hugging Face
- [ ] Publish shareable datasets with appropriate licenses
- [ ] Complete technical documentation
- [ ] Release application prototype

## 📈 Evaluation Metrics

The model will be evaluated based on:

- Manglish comprehension
- Response naturalness
- Regional dialect understanding
- Context retention
- Slang and profanity appropriateness
- Humour and sarcasm understanding
- Emotional awareness
- Response latency
- Factual accuracy

Human evaluation by native Malayalam speakers will be a central component of the project.

## 📁 Proposed Repository Structure

    ManglishGPT/
    ├── datasets/
    │   ├── raw/
    │   ├── processed/
    │   └── evaluation/
    ├── notebooks/
    ├── scripts/
    ├── training/
    ├── models/
    ├── evaluation/
    ├── backend/
    ├── frontend/
    ├── docs/
    ├── requirements.txt
    ├── .gitignore
    ├── LICENSE
    └── README.md

## 🔒 Privacy and Responsible AI

ManglishGPT aims to understand informal language without encouraging harmful behaviour.

Training data will be collected with appropriate consent and licensing. Personally identifiable information will be removed wherever possible.

The model will distinguish friendly profanity and culturally appropriate banter from targeted harassment, threats and harmful interactions.

## 🤝 Contributions

Contributions from native Malayalam speakers, developers, researchers and NLP enthusiasts are welcome as the project develops.

Potential contributions include:

- Authentic Manglish conversations
- Regional dialect examples
- Dataset annotation
- Model evaluation
- Bug reports
- Application development
- Technical documentation

## 📜 License

The project license will be finalized based on the selected foundation model, training datasets and distribution requirements.

## 🚧 Development Status

ManglishGPT is currently in its research and initial development phase. Features, architecture, model selection and dataset specifications are subject to change.

Installation instructions and trained model downloads will be added once a working prototype is available.

---

### Our Vision

To build an AI that doesn't just understand Malayalam, but understands how Malayalis actually communicate.

**Built for Malayalis. Inspired by real conversations. Powered by AI.**# ManglishGPT
