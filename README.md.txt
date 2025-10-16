# NLP Projects Repository

## 1. Overview
This repository contains a wide range of Natural Language Processing (NLP) projects, covering classical NLP techniques, probabilistic models, word sense disambiguation, statistical tests, parsing, and neural network-based sequence modeling.  
Each project is implemented in a separate Jupyter notebook with explanations and examples.

---

## 2. Project Structure

nlp-projects/
│
├── Basic text processing/        
│   └── textprocessing.ipynb                # Tokenization, POS tagging, Named Entity Recognition, parse tree, ambiguity analysis
│
├── collocation/       
│   ├── t_testing.ipynb                     # Perform t-Test to check whether a sequence of words forms a collocation
│   └── chi_square.ipynb                    # Perform Chi-Square test to check whether a sequence of words forms a collocation
│
├── word_sense_disambiguation/             
│   └── word_sense_disambiguation.ipynb     # Decision-rule based Naïve Bayes for word sense disambiguation
│
├── Hindle and Rooth Algorithm/       
│   └── hindle_rooth.ipynb                  # Hindle and Rooth algorithm for attachment ambiguity
│
├── Hidden Markov Model/
│   ├── forward.ipynb                        # Forward procedure using Hidden Markov Model
│   └── backward.ipynb                       # Backward procedure using Hidden Markov Model
│
├── Probabilistic Context Free Grammar/
│   └── pcfg_inside_probability.ipynb       # Probabilistic CFG and inside probability calculation
│
├── MLP for text classification/
│   └── Multilayerperceptron.ipynb          # Multi-Layer Perceptron to classify surnames by country of origin
│
├── text_generation/
│   └── lstmtextgenerator.ipynb             # LSTM-based text generation (30-word sequences)
│
├── rnn_machine_translation/
│   └── machinetranslation.ipynb            # RNN-based machine translation system
│
├── requirements.txt                         # Python dependencies
└── README.md                                # This file

---

## 3. How to Run
1. Clone the repository:
```bash
git clone https://github.com/paritosh-srivastava20/nlp-projects.git

2. Install depepndencies:
pip install -r requirements.txt

3.Open Jupyter notebooks in VSCode, Jupyter Lab, or Jupyter Notebook and run the cells.