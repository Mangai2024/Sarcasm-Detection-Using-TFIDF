# Sarcasm Detection Using TF-IDF and Logistic Regression

## 📌 Project Overview
This project demonstrates a simple **sarcasm detection model** using machine learning.  
The dataset contains news headlines labeled as sarcastic (1) or not sarcastic (0).  
We use **TF-IDF vectorization** to convert text into numbers and **Logistic Regression** for classification.

---

## 📂 Dataset
- **Name**: Sarcasm Headlines Dataset  
- **File**: `Sarcasm_Headlines_Dataset.json`  
- **Columns**:  
  - `headline` → News headline (text input)  
  - `is_sarcastic` → Target label (0 = Not sarcastic, 1 = Sarcastic)  
  - `article_link` → Dropped during preprocessing  

---

## ⚙️ Steps Performed
1. Load dataset with pandas.  
2. Explore dataset (shape, columns, missing values, unique values).  
3. Drop unnecessary columns (`article_link`).  
4. Prepare features (`headline`) and target (`is_sarcastic`).  
5. Train-Test Split (80% training, 20% testing).  
6. Convert text into numerical vectors using **TF-IDF (max_features=5000)**.  
7. Train a **Logistic Regression model**.  
8. Evaluate using accuracy score.  

---

## 🛠️ Technologies Used
- Python  
- Pandas  
- Scikit-learn (train_test_split, TfidfVectorizer, LogisticRegression)  

---

## 🚀 How to Run
1. Clone the repo:  
   ```bash
   git clone https://github.com/your-username/Sarcasm-Detection-Using-TFIDF.git
   cd Sarcasm-Detection-Using-TFIDF
Install requirements:

bash
Copy code
pip install pandas scikit-learn
Run the script in Jupyter/Colab:

bash
Copy code
python sarcasm_detection.py
Output: Model accuracy score on the test set.

📊 Sample Output
yaml
Copy code
Train vectorized shape: (20000, 5000)
Test vectorized shape: (5000, 5000)
Accuracy: 0.82
Author:Mangaiyarkarasi
