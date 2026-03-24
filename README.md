# Prediction of Admission in Engineering College

## Overview
The **College Admission Predictor** system is a web-based Python application that assists students in predicting their admission chances into engineering colleges. By collecting data such as student rank, gender, caste, region, and desired branch, the application uses trained Machine Learning algorithms (like Random Forest, Decision Tree, and SVM) to predict the allotted college. 

## Features
- **Admin Module**: Allows administrators to log in, securely load college datasets, and dynamically train machine learning models.
- **Machine Learning Integration**: Evaluates dataset using Random Forest, Decision Tree, and Support Vector Machine (SVM) models. Displays classification metrics including Accuracy, Precision, Recall, and F-Score for performance evaluation.
- **Student Module**: New users can securely sign up, log in, and enter their ranking and demographic details to get an instant prediction for their potential college allocation.
- **No External Database Required**: The project has been refactored to use Python's built-in `sqlite3` driver—removing the necessity of running a background MySQL server.

## Technologies Used
- Python 3.x
- Django Framework 3.2+
- Scikit-Learn
- Pandas & Numpy
- Seaborn & Matplotlib
- SQLite Database
- HTML/CSS

## Setup and Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/sunithareddyy/Prediction-of-Admission-in-Engineering-College.git
   cd "Prediction of Admission in Engineering College"
   ```

2. **Create a virtual environment and activate it:**
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   ```

3. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Initialize the database:**
   Execute the setup script, run migrations, and start the application:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

## Running the Application

1. **Start the Django Development Server**:
   ```bash
   python manage.py runserver
   ```
2. Navigate to `http://127.0.0.1:8000/index.html` in your browser.

## Using the Application (Important Demonstration Flow)

Due to the dynamic nature of the models, the machine learning algorithms must be trained by an admin during runtime before any predictions can be made.

1. **Train the ML Model (Admin)**: 
   - Click "Admin Login" and use **Username:** `admin` / **Password:** `admin`.
   - Click **Train ML**. Wait for the algorithms to train and display their evaluation metrics.
2. **Predict (User)**:
   - Click **New User Signup Here** to create an account.
   - Click **User Login**, enter your details, and navigate to Predict College. Enter your rank and details to view the prediction!

## Note on Files
- `DB.txt`: Reference raw SQL queries.
- `requirements.txt`: Locked module dependencies.
- `CollegeDataset/Dataset.csv`: Sample required dataset.
