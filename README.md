#  Spam Message Classification using Multinomial Naive Bayes

This notebook demonstrates how to build a **spam message classifier from scratch** using the **Multinomial Naive Bayes algorithm**.  
We use the **SMS Spam Collection Dataset**, which contains SMS messages labeled as either **"spam"** or **"ham"** (not spam), to train and evaluate our model.

---

## 📂 Project Overview
The workflow followed in this notebook includes:

1. **Loading & Exploring Data**  
   - Understand the structure and characteristics of the SMS Spam dataset.  

2. **Splitting Data**  
   - Divide the dataset into **training** and **testing** sets.  

3. **Preprocessing Text**  
   - Clean SMS messages by removing special characters.  
   - Create a **vocabulary** of unique words.  

4. **Probability Calculation**  
   - Compute prior and conditional probabilities for the Naive Bayes algorithm.  

5. **Building the Classifier**  
   - Implement the **classification function** to predict whether a message is spam or ham.  

6. **Evaluation**  
   - Measure the accuracy of the classifier on the test set.  

---

## 📊 Dataset
- **Name:** SMS Spam Collection Dataset  

## 📈 Results
By the end of this notebook, you will:  
- Have a **working spam classifier** built from scratch using Naive Bayes.  
- Understand each step involved in **text preprocessing, probability calculation, and classification**.  

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/spam-message-classifier.git
   cd spam-message-classifier
