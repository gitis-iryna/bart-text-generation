# 🧠 Attention Models in NLP: Text Generation with BART

## 📌 Project Overview
This project explores the application of deep neural networks, specifically Attention-based models, for advanced Natural Language Processing (NLP) tasks. Utilizing the **BART** architecture, the study focuses on text generation and investigates the trade-offs between generated sequence length and semantic quality.

## 🛠 Tech Stack
* **Language:** Python
* **NLP Ecosystem:** Hugging Face `transformers`, `datasets`
* **Deep Learning Framework:** PyTorch
* **Evaluation:** `evaluate`, `rouge-score`

## 🧠 Model Architecture & Hugging Face Integration
* **Model:** The core engine is **BART (Bidirectional and Auto-Regressive Transformers)**, loaded directly via the Hugging Face Hub. BART's seq2seq architecture—combining a bidirectional encoder (like BERT) and a left-to-right decoder (like GPT)—makes it exceptionally well-suited for text comprehension and generation.
* **Implementation:** Leveraged the `transformers` library for efficient model loading, tokenization, and inference, ensuring state-of-the-art performance with minimal overhead.

## 🔬 Experiment: Generation Length vs. Quality
Rather than standard out-of-the-box inference, this project conducted an in-depth comparative analysis:
* **Hyperparameter Tuning:** Systematically varied generation parameters such as `max_length` and `min_length` during the decoding phase.
* **Length Constraints:** Analyzed how forcing the model to generate extremely concise vs. highly detailed text impacts its output.
* **Quality Assessment:** Investigated phenomena such as information retention, hallucination reduction, and grammatical fluency across different length configurations.

## 📈 Evaluation & Results
The generated texts were evaluated to quantify the balance between conciseness and quality.
* **Metrics:** Evaluated using **ROUGE** scores (ROUGE-1, ROUGE-L) to measure the overlap between generated text and reference material.
> **Evaluation Results:** ![Evaluation_Results](./images/Evaluation_Results.png)
* **Key Findings:** The best quality was achieved with the shortest resume length setting – the model effectively selects the most meaningful words while filtering out noise, and generates sentences whose syntactic structure most closely resembles human writing style.

> **Generation Comparison Example:**
> * **Short Generation (`max_length=50`):** The Transformer is a deep learning architecture developed by Google. It has since become the model of choice for NLP problems. The key innovation is
the "self-attention" mechanism.
> * **Medium Generation (`max_length=100`):** The Transformer is a deep learning architecture developed by Google. It has since become the model of choice for NLP problems. The key innovation is
the "self-attention" mechanism. This allows the model to weigh the importance of different words in a sentence.
> * **Long Generation (`max_length=200`):** The Transformer is a deep learning architecture developed by Google. It has since become the model of choice for NLP problems. The key innovation is
the "self-attention" mechanism. This allows the model to weigh the importance of different words in a sentence regardless of their distance from each
other. This enables parallel processing of data, making training much faster than RNNs, which process words sequentially. Transformers are the
foundation of famous models like BERT, GPT, and T5.


## ⚙️ How to Run Locally
1. Clone the repository: `git clone https://github.com/gitis-iryna/bart-text-generation.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the Jupyter notebook to view the preprocessing steps and model training.

## 📄 Full Academic Report
The complete research methodology (in Ukrainian) are available in the `docs/` directory [here](./docs/Full_Report.pdf).
