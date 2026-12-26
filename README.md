
# LSTM Next-Word Prediction

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)
![NLP](https://img.shields.io/badge/Domain-NLP-blue)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white)

## Project Overview

An NLP-based next-word prediction system developed using a Long Short-Term Memory (LSTM) neural network.

The system learns sequential patterns from a text dataset and predicts the most probable next words based on user input.

## Problem Statement

Predicting the next word requires understanding relationships between words and their sequential context.

This project explores how LSTM neural networks can learn these patterns and generate next-word suggestions.

## Key Features

- Text preprocessing and tokenization
- Vocabulary creation
- Input-target sequence generation
- Sequence padding
- LSTM model training
- Top-1 and Top-5 accuracy evaluation
- Interactive next-word prediction using IPywidgets

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Programming |
| TensorFlow | Deep learning |
| Keras | Neural network development |
| NumPy | Numerical operations |
| Google Colab | Model training |
| IPywidgets | Interactive interface |

## System Architecture

```mermaid
flowchart TD
    A[Text Dataset] --> B[Text Preprocessing]
    B --> C[Tokenization]
    C --> D[Sequence Generation]
    D --> E[Sequence Padding]
    E --> F[Embedding Layer]
    F --> G[LSTM Layer]
    G --> H[Dropout Layer]
    H --> I[Dense Softmax Layer]
    I --> J[Next-Word Prediction]
```

## Model Architecture

- Embedding Layer
- LSTM Layer
- Dropout Layer
- Dense Layer with Softmax Activation

## Project Workflow

1. Load and preprocess the text dataset.
2. Tokenize text and create a vocabulary.
3. Generate input-target sequences.
4. Apply sequence padding.
5. Train the LSTM neural network.
6. Evaluate model performance.
7. Generate interactive next-word suggestions.

## Model Performance

Initial experimental results:

| Evaluation Metric | Accuracy |
|-------------------|----------|
| Top-1 Accuracy | 11.67% |
| Top-5 Accuracy | 27.16% |

These results represent the initial experiment and may vary with dataset size, model configuration and evaluation methodology.

## How to Run

1. Open the project notebook in Google Colab.
2. Upload the required text dataset.
3. Run the notebook cells sequentially.
4. Train and evaluate the model.
5. Enter text in the interactive interface.
6. View the predicted next words.

## Applications

- Predictive text systems
- Autocomplete applications
- Smart typing assistants
- Natural language processing research

## Future Improvements

- Train with larger and more diverse datasets.
- Tune hyperparameters and sequence length.
- Improve prediction accuracy.
- Compare LSTM with Transformer-based models.
- Develop a standalone web interface.

## Author

**Arun A**

CSE Undergraduate | Aspiring Software Engineer

- [GitHub](https://github.com/Arun-0807)
- [LinkedIn](https://www.linkedin.com/in/arun-a-50315b353/)

---

If you find this project useful, consider giving it a star!
