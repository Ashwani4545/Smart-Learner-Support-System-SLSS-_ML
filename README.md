📚 AI-Based System to Identify Slow Learners and Improve Grades

✅ Project Overview

This project is an Artificial Intelligence (Machine Learning)-based system designed to automatically identify slow learners in schools by analyzing academic, attendance, and socio-economic data. The system provides actionable insights and personalized recommendations to help improve students' academic performance.

🎯 Objective

Predict whether a student is a slow learner based on structured data.
Provide clear reasons for the classification (e.g., low attendance, poor grades).
Generate actionable recommendations to help teachers and administrators support struggling students.

⚙️ Features

Predicts slow learners vs. normal learners using ML classification models.
Visual representation of key reasons behind predictions (feature importance).
Generates simple and actionable recommendations for intervention.
Interactive dashboard to display student predictions and reports.
Exportable reports for teachers.

📊 How It Works

Collects structured data such as academic scores, attendance, socio-economic factors, and behavior.
Preprocesses and cleans the data.
Trains machine learning models (Decision Tree, Random Forest, Logistic Regression, etc.).
Predicts student category (Slow Learner / Normal Learner).
Displays key reasons for the prediction using explainable AI techniques.
Provides recommendations for improving grades.

📚 Sample Dataset Used

Public Dataset from UCI Machine Learning Repository:
Student Performance Dataset
Fields include:
Grades (G1, G2, G3)
Attendance
Study time
Parental education
Extra support needed

🚀 Technology Stack

Python (Pandas, Scikit-learn, Matplotlib, Seaborn)
Jupyter Notebook (for development)
Streamlit (for dashboard and UI)
Git & GitHub (Version Control)
Optionally Flask + Heroku (for deployment)

🎯 Usage Instructions

Clone the repository:
git clone https://github.com/Ashwani4545/slow-learner-prediction.git
cd slow-learner-prediction

Install dependencies:
pip install -r requirements.txt

Run the Streamlit app:
streamlit run app.py

Upload student dataset or use sample dataset provided.
View predictions, feature importance, and recommendations in the dashboard.

✅ Expected Output Example

Student Name Prediction Key Reasons Recommendations
Rahul Kumar Slow Learner Attendance < 60%, Poor Math Score Extra Math Tutoring + Attendance Monitoring
Priya Sharma Normal Learner Good Attendance & Grades Continue Current Study Plan

📊 Benefits of the System

Helps identify students needing academic support early.
Provides interpretable reasons for slow learnings.
Empowers teachers with actionable strategies.
Facilitates data-driven decisions in schools.

🛠️ Future Enhancements

Incorporate real-time data entry by teachers.
Add natural language explanations of recommendations.
Deploy as a web app with authentication.
Integrate parental feedback for better data collection.

⚡ License

MIT License

👤 Author

Ashwani Pandey

