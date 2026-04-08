# PyTorch Sentiment Analysis: Frozen vs. Learnable Embeddings 🚀

Hey! This project is a deep dive into **Deep Learning for NLP** using the PyTorch framework. I wanted to see how much of a difference it makes when you let a model "learn" word meanings versus using static, pre-trained knowledge.

## 🧐 What's the goal?
I used the **TweetEval** sentiment dataset and pitted two architectural approaches against each other:
1.  **Frozen Embeddings:** Using pre-trained `glove-twitter-100` vectors as static "features." The model learns how to combine them but doesn't touch the word meanings themselves.
2.  **Learnable Embeddings:** Starting with the same GloVe vectors but allowing the model to **fine-tune** them during backpropagation. This lets the model adapt word meanings specifically for the Twitter "vibe."

---

## 🛠 The PyTorch Stack
I built the entire pipeline using the standard PyTorch workflow:
- **Custom `Dataset` & `DataLoader`**: For efficient batching and swapping of data.
- **`nn.Module` Architecture**: A clean linear stack with ReLU activation and a Softmax output.
- **Loss & Optimizer**: Hooked up `CrossEntropyLoss` with the **Adam Optimizer** for that sweet, fast convergence.
- **Asynchronous Data Handling**: Optimized the tokenization, padding, and truncation to handle the messy nature of social media text.

---

## 📊 Evaluation & Insights
- **Confusion Matrices:** I generated detailed metrics to see exactly where the model gets confused (hint: Neutral/Negative is always a tricky boundary).
- **Macro F1 Scores:** Focused on F1 instead of just accuracy to make sure we're actually performing well across all sentiment classes, not just the "easy" ones.

---

## 📂 Project Structure
- `frozen_embeddings.ipynb`: Implementation using static pre-trained vectors.
- `learnable_embeddings.ipynb`: Implementation with fine-tuned/learnable vectors.
- `archive/`: Contains a "Simple" starter version of the PyTorch implementation and the original assignment specs for reference.
- `data.txt`: Supporting text data used during various tasks.

---

## 🚀 How to Run
1. **Clone the Repo:**
   ```bash
   git clone https://github.com/SrinivasaChivukula/PyTorch-Sentiment-Embeddings.git
   cd PyTorch-Sentiment-Embeddings
   ```
2. **Setup Dependencies:**
   ```bash
   pip install torch gensim pandas numpy scikit-learn
   ```
3. **Execution:**
   Launch either `frozen_embeddings.ipynb` or `learnable_embeddings.ipynb`. The notebooks will automatically handle the downloading of TweetEval data and the 400MB GloVe embedding file on the first run.

---

## 🧠 Lessons Learned
- **Transfer Learning Trade-offs:** Frozen embeddings are great for saving time and memory, but fine-tuning (Learnable) almost always gives that extra performance bump if you have enough data.
- **Preprocessing matters:** Padding and tokenization are tedious but they’re the literal foundation of any NLP model.
- **PyTorch Flexibility:** Love how easy it is to switch between static and dynamic layers with just one boolean flag (`freeze=True/False`).

---

## 👨‍💻 Author
**Srinivasa Chivukula**  
*Computer Science Major | AIML, CyberSecurity, and Cloud Technologies*

---
"Building smarter models, one tensor at a time." 🤖
