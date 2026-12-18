[README.md](https://github.com/user-attachments/files/36534539/README.md)
# AI & Machine Learning Portfolio: Image and Text Classification

Final portfolio for module **6CS012 Artificial Intelligence and Machine Learning**, BSc (Hons) Computer Science, Herald College Kathmandu (University of Wolverhampton).

Two deep learning projects, each compared across several models:

| Project | Task | Best model | Test result |
|---|---|---|---|
| Image classification | Six outdoor scene classes (buildings, forest, glacier, mountain, sea, street) | VGG16 transfer learning, fine-tuned | **91.77% accuracy** |
| Text classification | Five news headline categories (Sports, Tech, Money, Culture & Arts, Education) | LSTM with GloVe embeddings | **82.83% accuracy** |

## Image classification

Notebook: `Image_Classification.ipynb`

| Model | Test accuracy |
|---|---|
| Baseline CNN (3 conv blocks) | 86.83% |
| Deeper CNN (BatchNorm + Dropout, Adam) | 86.30% |
| Deeper CNN (SGD) | 84.43% |
| Deeper CNN (no Dropout) | 87.80% |
| **VGG16 transfer learning (fine-tuned)** | **91.77%** |

- Removed 42 corrupt training images before training.
- Compared optimisers (Adam vs SGD) and ran a Dropout ablation.
- Mountain and glacier were the most confused classes in every model.

## Text classification

Notebook: `Text_Classification.ipynb`

| Model | Test accuracy |
|---|---|
| Simple RNN (trained on the original, imbalanced split) | 79.43% |
| LSTM (balanced split) | 78.24% |
| **LSTM with GloVe embeddings (balanced split)** | **82.83%** |

- Cleaned headlines (lowercasing, stopword removal, lemmatisation) and padded sequences to 30 tokens.
- Undersampled the Sports class from 5,077 to 2,000 headlines to balance the data.
- The Simple RNN was tested on a different split from the other two models, so its score is not a like-for-like comparison.
- Includes a Gradio app that predicts a headline's category with all three models.

## Tech

Python, TensorFlow / Keras, scikit-learn, NLTK, GloVe (via gensim), Gradio, Google Colab (T4 GPU)

## Running the notebooks

1. Open a notebook in Google Colab and mount Google Drive.
2. Place the datasets in your Drive and update the file paths in the first cells. The datasets were provided by the module tutor and are not included in this repository.
3. Run all cells.

## Author

Pankaj Yadav: [LinkedIn](https://www.linkedin.com/in/pankaj-yadav-314b66413)
