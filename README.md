# IBM Deep Learning with PyTorch, Keras and TensorFlow Professional Certificate

My coursework, labs, and projects from the [IBM Deep Learning with PyTorch, Keras and TensorFlow Professional Certificate](https://www.coursera.org/professional-certificates/ibm-deep-learning-with-pytorch-keras-tensorflow) on Coursera.

> **Status:** In progress`
> **Certificate:** [[Add your Coursera certificate link here](https://www.coursera.org/account/accomplishments/records/Y4M2JW0Z2DZ1)]

---

## About

This 5-course intermediate program covers how to build, train, and evaluate deep learning models. It starts with neural network fundamentals in Keras, moves through TensorFlow 2 and PyTorch, and ends with a capstone project on image classification. The recommended background is working knowledge of Python plus machine learning and neural network basics.

This repository collects my notebooks, labs, and projects from the program.

> 📌 **Part of a larger certificate:** these 5 courses are also included in the [IBM AI Engineering Professional Certificate](https://www.coursera.org/professional-certificates/ai-engineer) (courses 2 to 6 of 13).

## 🎯 My Goal

My goal is to complete the full **[IBM AI Engineering Professional Certificate](https://www.coursera.org/professional-certificates/ai-engineer)**, a 13-course program that goes from machine learning and deep learning to generative AI, LLM fine-tuning, and RAG applications. This Deep Learning certificate is the core of that path, so I'm treating it as a first milestone.

### Roadmap

| # | AI Engineering course | Status |
|---|-----------------------|--------|
| 1 | Machine Learning with Python | ⬜ To do |
| 2 | Introduction to Deep Learning & Neural Networks with Keras | ✅ Covered here |
| 3 | Deep Learning with Keras and TensorFlow | ✅ Covered here |
| 4 | Introduction to Neural Networks and PyTorch | ✅ Covered here |
| 5 | Deep Learning with PyTorch | ✅ Covered here |
| 6 | AI Capstone Project with Deep Learning | ✅ Covered here |
| 7 | Generative AI and LLMs: Architecture and Data Preparation | ⬜ To do |
| 8 | Gen AI Foundational Models for NLP & Language Understanding | ⬜ To do |
| 9 | Generative AI Language Modeling with Transformers | ⬜ To do |
| 10 | Generative AI Engineering and Fine-Tuning Transformers | ⬜ To do |
| 11 | Generative AI Advanced Fine-Tuning for LLMs | ⬜ To do |
| 12 | Fundamentals of AI Agents Using RAG and LangChain | ⬜ To do |
| 13 | Project: Generative AI Applications with RAG and LangChain | ⬜ To do |

<!-- Update the statuses (⬜ To do / 🚧 In progress / ✅ Done) as you go -->

## Skills & Tools

**Frameworks:** Keras, TensorFlow 2.x, PyTorch
**Languages:** Python
**Architectures:** Artificial neural networks, CNNs, RNNs, Transformers, Autoencoders, GANs, Deep Q-Networks
**Concepts:** Regression, classification, gradient descent, mini-batch optimization, transfer learning, unsupervised learning, reinforcement learning, time series prediction, computer vision, model evaluation

## Courses

| # | Course | Topics | Folder |
|---|--------|--------|--------|
| 1 | Introduction to Deep Learning & Neural Networks with Keras | Neural network basics, regression and classification in Keras, CNNs, RNNs, transformers | [`01-intro-deep-learning-keras`](./01-intro-deep-learning-keras) |
| 2 | Deep Learning with Keras and TensorFlow | Custom layers and models, Keras with TensorFlow 2.x, advanced CNNs, transformers for time series, unsupervised learning, DQNs | [`02-keras-and-tensorflow`](./02-keras-and-tensorflow) |
| 3 | Introduction to Neural Networks and PyTorch | Tensors, autograd, DataLoader, linear and logistic regression, gradient descent | [`03-neural-networks-and-pytorch`](./03-neural-networks-and-pytorch) |
| 4 | Deep Learning with PyTorch | Shallow and deep networks, Softmax, dropout, batch normalization, CNNs | [`04-deep-learning-with-pytorch`](./04-deep-learning-with-pytorch) |
| 5 | AI Capstone Project with Deep Learning | Image classification pipeline with Keras and PyTorch, CNNs, vision transformers | [`05-capstone`](./05-capstone) |

## Featured Projects

<!-- Replace the descriptions below with your own results, findings, and screenshots -->

### 🔹 AI Capstone: Image Classification
**Goal:** Build a complete deep learning pipeline to classify images, including geospatial land classification.
**Approach:** Data loading, augmentation, CNNs and vision transformers in Keras and PyTorch, and model validation and evaluation.
**Result:** [Best model and accuracy/score]
**Links:** [Notebook](./05-capstone) · [Report/Slides](#)

### 🔹 PyTorch Regression Models
Linear and logistic regression trained with gradient descent, mini-batch optimization, and cross-entropy loss.
**Links:** [Notebook](./03-neural-networks-and-pytorch)

### 🔹 Custom Keras Models
Custom layers and models in Keras integrated with TensorFlow 2.x, plus advanced CNNs and transformers for sequential data.
**Links:** [Notebook](./02-keras-and-tensorflow)

## Repository Structure

```
.
├── 01-intro-deep-learning-keras/
├── 02-keras-and-tensorflow/
├── 03-neural-networks-and-pytorch/
├── 04-deep-learning-with-pytorch/
├── 05-capstone/
├── requirements.txt
└── README.md
```

## Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter lab
```

## Key Takeaways

- **Neural networks learn through iterative optimization.** Training linear and logistic regression with gradient descent and mini-batch optimization in PyTorch gave me a clear view of how a loss function drives learning, which carries over to every deeper model.
- **Frameworks differ in style but share the same ideas.** Keras offers fast, high-level model building, while PyTorch exposes tensors, autograd, and training loops directly. Using both showed me when each is the better fit.
- **Architecture should match the data.** CNNs suit images, RNNs and transformers suit sequences and time series, and autoencoders suit unsupervised tasks. Choosing the right structure matters as much as tuning it.
- **Deep networks are hard to train, and there are tools for that.** Techniques like dropout, weight initialization, and batch normalization help with overfitting and unstable training, and I learned why each one is used.
- **Transfer learning saves time and data.** Reusing pretrained models for a new image task was often more practical than training from scratch.
- **A project needs a full pipeline, not just a model.** The capstone showed me that data loading, augmentation, validation, and honest evaluation are as important as the network, especially for real tasks like land classification.
- **Deep learning goes beyond supervised learning.** Exploring unsupervised learning, GANs, and Deep Q-Networks gave me a first look at generative AI and reinforcement learning.

## Acknowledgements

Course content and datasets are provided by [IBM](https://www.coursera.org/partners/ibm-skills-network) via [Coursera](https://www.coursera.org). This repository contains my own solutions and notes for learning purposes.

## Contact

**[Your Name]**
[LinkedIn](https://linkedin.com/in/your-profile) · [Email](mailto:you@example.com) · [Portfolio](#)
