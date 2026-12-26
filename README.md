\# RNN-Based Movie Review Sentiment Analysis



\## Project Overview



This project implements a \*\*Sentiment Analysis system using Recurrent Neural Networks (RNN)\*\* to classify movie reviews as positive or negative. Using the IMDB Movie Reviews dataset, the project explores Natural Language Processing (NLP) techniques for text cleaning, preprocessing, feature extraction, and deep learning-based binary classification.



The model is implemented using \*\*PyTorch\*\*, with a custom vanilla RNN architecture.



\## Problem Statement



Movie reviews contain valuable opinions and feedback, but manually analysing thousands of reviews is time-consuming. The objective is to build a deep learning model that can automatically identify the sentiment expressed in a movie review and classify it into one of two categories:



\- Positive

\- Negative



\## Dataset



The project uses the IMDB Movie Reviews dataset containing 50,000 movie reviews.



| Attribute | Description |

|---|---|

| Dataset | IMDB Movie Reviews |

| Original samples | 50,000 |

| Samples after duplicate removal | 49,582 |

| Features | Review, Sentiment |

| Target classes | Positive, Negative |

| Training samples | 39,665 |

| Testing samples | 9,917 |



The dataset is included as `IMDB Dataset.csv` in this repository.



\## Technologies Used



\- Python

\- PyTorch

\- Pandas and NumPy

\- NLTK

\- Scikit-learn

\- Regular Expressions (re)

\- Jupyter Notebook



\## Project Workflow



\### 1. Data Loading and Exploration

\- Load the IMDB dataset using Pandas.

\- Explore the dataset structure and sample reviews.

\- Remove duplicate records.



\### 2. Text Preprocessing



The following NLP preprocessing techniques are applied:



\- \*\*Lowercase Conversion:\*\* Converts all text into lowercase.

\- \*\*URL Removal:\*\* Removes URLs using regular expressions.

\- \*\*Punctuation Removal:\*\* Removes unwanted punctuation and special characters.

\- \*\*HTML Tag Removal:\*\* Cleans HTML tags from movie reviews.

\- \*\*Stopword Removal:\*\* Removes common English stopwords using NLTK.

\- \*\*Stemming:\*\* Applies Porter Stemming to reduce words to their root forms.



\### 3. Label Encoding



The sentiment labels are converted into numerical values using Scikit-learn's LabelEncoder for binary classification.



\### 4. Text Vectorization



TF-IDF (Term Frequency–Inverse Document Frequency) is used to transform preprocessed movie reviews into numerical feature vectors.



\- Maximum features: 5,000

\- Output: Numerical feature matrix



\### 5. Dataset Splitting and Data Loaders



The dataset is divided into training and testing subsets using an 80:20 split.



PyTorch's `TensorDataset` and `DataLoader` are used to prepare data for model training.



\- Batch size: 64

\- Training samples: 39,665

\- Testing samples: 9,917



\### 6. RNN Model Architecture



A custom vanilla Recurrent Neural Network is implemented using PyTorch.



\*\*Architecture configuration:\*\*



| Parameter | Value |

|---|---|

| RNN Type | Vanilla RNN |

| Hidden Size | 128 |

| Number of Layers | 1 |

| Fully Connected Layer | 128 → 1 |

| Optimizer | Adam |

| Loss Function | Binary Cross Entropy |

| Epochs | 10 |



The RNN processes the input representation and passes its final hidden representation to a fully connected layer. A sigmoid activation is applied to obtain a binary classification probability.



\### 7. Model Training and Evaluation



The model is trained using a custom PyTorch training loop involving:

\- Forward propagation

\- Loss calculation

\- Backpropagation

\- Gradient updates using Adam



The model is evaluated on the test dataset using a threshold of 0.5 for binary classification.



\*\*Note:\*\* The initial implementation's evaluation logic and input sequence representation require further refinement before its accuracy can be treated as a reliable final performance metric.



\## Repository Structure



```text

RNN-Sentiment-Analysis/

│

├── RNN\_sentiment\_analysis.ipynb

├── IMDB Dataset.csv

├── README.md

└── .gitignore

```



\## Installation and Execution



\### 1. Clone the repository



```bash

git clone https://github.com/Tanishq-Kaushik-123/RNN-Sentiment-Analysis.git

```



\### 2. Navigate to the project directory



```bash

cd RNN-Sentiment-Analysis

```



\### 3. Install the required libraries



```bash

pip install pandas numpy torch nltk scikit-learn jupyter

```



\### 4. Launch Jupyter Notebook



```bash

jupyter notebook

```



Open `RNN\_sentiment\_analysis.ipynb` and execute the notebook cells.



The NLTK resources required for preprocessing are downloaded within the notebook.



\## Future Improvements



\- Implement word-level tokenization and meaningful sequential input representations.

\- Explore embedding layers for learning dense word representations.

\- Experiment with LSTM and GRU architectures.

\- Improve model evaluation using accuracy, precision, recall, F1-score and confusion matrix.

\- Tune hyperparameters to improve classification performance.



\---



\*\*Developed using Python, PyTorch and Natural Language Processing techniques.\*\*

