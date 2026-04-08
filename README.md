# PyTorch-Sentiment: The Embedding Debate 🥊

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
