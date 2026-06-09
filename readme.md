# 🎫 Support Ticket Auto-Classifier

An AI-powered pipeline that automatically classifies customer support tickets into categories using OpenAI's GPT model and LangChain, comparing Zero-Shot vs Few-Shot prompting strategies.

---

## 🎯 Objective

Customer support teams receive hundreds of tickets daily. Manually reading and routing each one is time-consuming and error-prone. This project automates ticket classification by leveraging a Large Language Model (LLM) to assign the top 3 relevant categories to each ticket, and evaluates two different prompting approaches to determine which performs more reliably.

---

## 🛠️ Tech Stack

- **Python**:  core language
- **LangChain**: AI pipeline framework
- **OpenAI GPT-3.5-Turbo**: language model
- **Pandas**: data handling and metric computation

---

## 🔬 Methodology / Approach

### 1. Data Preparation
- 8 realistic customer support tickets were defined covering a range of issues
- 8 possible categories were established: `billing`, `authentication`, `bug`, `data_loss`, `feature_request`, `account`, `api`, `general`

### 2. Zero-Shot Classification
- The AI was given only the category list and instructions
- No examples of correct classifications were provided
- The model relied entirely on its pre-trained knowledge

### 3. Few-Shot Classification
- The AI was given the same instructions plus 3 worked examples of correctly tagged tickets
- This guided the model toward the expected output format and reasoning pattern

### 4. Evaluation
Two agreement metrics were computed to compare both approaches:
- **Top-1 Agreement**: did both approaches assign the same primary category?
- **Average Tag Overlap**: how many of the top 3 tags were shared between both approaches?

---

## 📊 Key Results & Observations

- Few-shot prompting produced **more consistent and accurate** classifications compared to zero-shot
- Setting `temperature=0` ensured **deterministic, repeatable** outputs — critical for classification tasks
- LangChain's pipe syntax (`|`) made the pipeline **modular and easy to swap** prompting strategies
- Both approaches agreed strongly on clear-cut tickets (e.g. billing, authentication) but diverged more on ambiguous ones
