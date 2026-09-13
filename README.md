# PyTorch-Sentiment: The Embedding Debate 🥊

[![Open In Colab (Frozen)](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SrinivasaChivukula/PyTorch-Sentiment-Embeddings/blob/main/frozen_embeddings.ipynb)
[![Open In Colab (Learnable)](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SrinivasaChivukula/PyTorch-Sentiment-Embeddings/blob/main/learnable_embeddings.ipynb)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org)
[![NLP](https://img.shields.io/badge/Domain-NLP%20%26%20Embeddings-blue?style=for-the-badge)](https://github.com/SrinivasaChivukula/PyTorch-Sentiment-Embeddings)

🚀 **Interactive Google Colab Notebooks:**
- **[Launch Frozen Embeddings Notebook](https://colab.research.google.com/github/SrinivasaChivukula/PyTorch-Sentiment-Embeddings/blob/main/frozen_embeddings.ipynb)**
- **[Launch Learnable Embeddings Notebook](https://colab.research.google.com/github/SrinivasaChivukula/PyTorch-Sentiment-Embeddings/blob/main/learnable_embeddings.ipynb)**


In this deep learning project, I tackled a fundamental NLP question: Is it better to keep pre-trained word embeddings **Frozen** (static), or let them be **Learnable** (fine-tuned) during training?

### 🥊 The Showdown
I built a sentiment classifier for the **TweetEval** dataset and compared two distinct PyTorch architectures. One uses Word2Vec vectors as fixed features, while the other fine-tunes them for the specific slang and structure of Twitter data.

### ⚙️ The Tech
- **PyTorch:** Custom `Dataset` and `DataLoader` for efficient tweet processing.
- **Regularization:** Implemented Dropout and the Adam optimizer for model stability.
- **Transfer Learning:** Integrated pre-trained Word2Vec vectors as the linguistic foundation.

### 🚀 Get Started
Explore `frozen_embeddings.ipynb` for the baseline and `learnable_embeddings.ipynb` for the fine-tuned model.

---
"Fine-tuning vs. Fixation: A Deep Learning study." 🔥🥊
