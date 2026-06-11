# Gender Detection Using Machine Learning

## Project Overview

Gender Detection Using Machine Learning is a web-based application that predicts a person's gender based on their name. The system uses a Machine Learning classification model trained on a dataset containing names and their corresponding genders.

The project is developed using Python, Flask, Scikit-learn, HTML, and CSS. Users can enter a name through a simple web interface, and the trained model predicts whether the name is Male or Female.

---

## Features

* Gender prediction from names
* Machine Learning classification model
* User-friendly web interface
* Flask backend integration
* CSV-based dataset
* Real-time prediction results
* Lightweight and easy to deploy

---

## Technologies Used

### Frontend

* HTML5
* CSS3

### Backend

* Python
* Flask

### Machine Learning

* Scikit-learn
* CountVectorizer
* Multinomial Naive Bayes

### Dataset

* CSV File

---

## Project Structure

```text
gender_detection_project/
│
├── app.py
├── train.py
├── model.pkl
├── requirements.txt
│
├── data/
│   └── names_gender.csv
│
├── templates/
│   └── index.html
│
├── static/
│   └── styles.css
│
└── README.md
```

---

## Dataset Format

```csv
name,gender
Jairam,male
Sneha,female
Rahul,male
Priya,female
Arjun,male
Anjali,female
```

---

## Installation

### Step 1: Clone Repository

```bash
git clone <repository-url>
cd gender_detection_project
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Train the Model

```bash
python train.py
```

Output:

```text
Model Trained Successfully!
```

This creates:

```text
model.pkl
```

---

## Run the Application

```bash
python app.py
```

Flask server starts at:

```text
http://127.0.0.1:5000
```

Open the URL in your browser.

---

## How It Works

1. User enters a name.
2. Flask receives the input.
3. The trained Machine Learning model processes the name.
4. The classifier predicts the gender.
5. The result is displayed on the webpage.

---

## Machine Learning Workflow

1. Data Collection
2. Data Preprocessing
3. Feature Extraction using CountVectorizer
4. Model Training using Multinomial Naive Bayes
5. Model Evaluation
6. Prediction Deployment using Flask

---

## Future Enhancements

* Large-scale dataset support
* Deep Learning-based prediction
* REST API integration
* Database storage
* User prediction history
* Accuracy improvement using advanced NLP techniques
* Dark mode UI

---

## Sample Output

Input:

```text
Name: Jairam
```

Output:

```text
Predicted Gender: Male
```

Input:

```text
Name: Sneha
```

Output:

```text
Predicted Gender: Female
```

---

## Author

Jairam Kurapati

B.Tech – Artificial Intelligence & Machine Learning

Machine Learning Mini Project
