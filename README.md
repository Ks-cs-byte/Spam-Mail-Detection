# 📧 Spam Mail Detection using Machine Learning

A machine learning project that classifies emails as **Spam** or **Ham (Legitimate)** using **Logistic Regression** and **TF-IDF Vectorization**. The model is trained on a labeled email dataset and predicts whether an incoming email is spam based on its textual content.

---

## 🚀 Features

- Classifies emails into **Spam** or **Ham**
- Uses **TF-IDF Vectorization** for text feature extraction
- Trained using **Logistic Regression**
- Handles text preprocessing and missing values
- Predicts custom email messages entered by the user

---

## 🛠️ Tech Stack

- Python
- NumPy
- Pandas
- Scikit-learn
- Google Colab / Jupyter Notebook

---

## 📂 Dataset

The project uses a labeled email dataset (`combined_data.csv`) containing:

- **Label**
  - `0` → Spam
  - `1` → Ham (Legitimate)
- **Text**
  - Email content

Dataset Size:
- **20,772 emails**

---

## ⚙️ Workflow

1. Load the dataset
2. Handle missing values
3. Split the data into training and testing sets
4. Convert text into numerical features using **TF-IDF**
5. Train a **Logistic Regression** classifier
6. Evaluate model performance
7. Predict whether a custom email is Spam or Ham

---

## 📊 Model Performance

| Metric | Score |
|---------|-------|
| Training Accuracy | **98.71%** |
| Testing Accuracy | **~96%** |

---

## 📌 Libraries Used

```python
numpy
pandas
scikit-learn
```

---

## 📈 Example Prediction

**Input**

```text
I've been searching for the right words to thank you for this breather...
```

**Prediction**

```text
Ham Mail
```

---

## 🧠 Key Learnings

- Text preprocessing for NLP
- TF-IDF feature extraction
- Logistic Regression for text classification
- Model evaluation using Scikit-learn
- Building an end-to-end machine learning pipeline

---

## 👩‍💻 Author

**Kshama R Rao**
