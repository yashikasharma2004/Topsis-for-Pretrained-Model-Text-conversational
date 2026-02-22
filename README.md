# Ranking Pre-trained Conversational Models using TOPSIS

**Author:** Yashika Sharma  
**Roll Number:** 102317089  
**Category:** Text Conversational  

---

## 📌 Overview
This repository implements the **TOPSIS** (Technique for Order Preference by Similarity to Ideal Solution) method to evaluate and rank several pre-trained **Conversational AI** models. Based on my roll number (ending in 9), this study specifically focuses on dialogue-based models.

The project benchmarks these models on various performance and efficiency metrics to identify the most balanced model for real-world conversational applications.

---

## 🎯 Objective
To apply a multi-criteria decision-making (MCDM) approach to rank conversational models by balancing their linguistic accuracy (BLEU, ROUGE) against their resource consumption (Latency, Size, Perplexity).

---

## 🧠 Models Evaluated
I selected five diverse models from the Hugging Face Hub optimized for dialogue:
* **DialoGPT-small** & **DialoGPT-medium**: Specialized for multi-turn conversations.
* **BlenderBot-400M**: A high-performance conversational model by Meta.
* **DistilGPT2**: A lightweight version of GPT-2 used as a speed baseline.
* **MiniLM-L6**: Used to evaluate structural response consistency.

---

## 📊 Evaluation Criteria
The models were compared based on the following five criteria:

| Criterion | Description | Impact | Weight |
| :--- | :--- | :--- | :--- |
| **BLEU Score** | Precision of generated text vs reference | Benefit (+) | 0.25 |
| **ROUGE-L** | Longest common subsequence (fluency) | Benefit (+) | 0.25 |
| **Latency** | Average inference time per response | Cost (–) | 0.20 |
| **Model Size** | Total memory footprint in MB | Cost (–) | 0.15 |
| **Perplexity** | Model's uncertainty (lower is better) | Cost (–) | 0.15 |

---

## 🛠 Methodology

### 1. Automated Benchmarking
The code programmatically downloads the models and tests them against a set of standardized chat inputs (e.g., *"How are you today?"*, *"Explain quantum computing"*).

### 2. Decision Matrix Generation
Raw metrics are collected during the benchmarking phase and saved into `102317089_matrix.csv`.

### 3. TOPSIS Logic
The implementation follows these mathematical steps:
* **Normalization:** Making all criteria comparable.
* **Weighted Matrix:** Applying the assigned importance weights.
* **Ideal Best/Worst:** Identifying the optimal and least optimal values per column.
* **Performance Calculation:** Finding the relative closeness of each model to the ideal solution.

---

## 📈 Results
The output of the TOPSIS analysis is saved in:
* **Final Rankings:** `102317089_final_results.csv`
* **Visualization:** `102317089_graph.png` (Bar chart displaying the final ranking scores)

---

## 📂 Project Structure
```text
📁 Topsis-for-Pretrained-Model-Text-conversational
 ├── 102317089_matrix.csv         # The initial decision matrix
 ├── 102317089_final_results.csv  # Final TOPSIS scores and rankings
 ├── 102317089_graph.png          # Bar chart of model performance
 ├── Topsis_Conversational.ipynb   # Jupyter notebook with full logic
 └── README.md                    # Project documentation
