Spam Mail Classification (Flask + ML)
📌 Overview

Spam Mail Classification is a web-based Machine Learning application that classifies emails/messages as Spam or Ham (Not Spam).
It includes a complete authentication system (Register/Login), real-time classification, and a user dashboard to track classification history.

🚀 Features

✅ Spam / Ham Classification using a trained ML model

✅ User Registration & Login System

✅ Real-Time Prediction through the web interface

✅ User Dashboard to view classification results

✅ MySQL Database Integration for storing user data

✅ Clean UI using HTML, CSS, JavaScript

🛠️ Tech Stack
Backend

Python

Flask

Scikit-learn

NLTK

Frontend

HTML

CSS

JavaScript

Database

MySQL

⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/YOUR_USERNAME/spam-mail-classification.git
cd spam-mail-classification

2️⃣ Install Python Dependencies
pip install flask nltk mysql-connector-python scikit-learn

3️⃣ Setup MySQL Database

Login to MySQL and run:

CREATE DATABASE smc;
USE smc;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(255) NOT NULL,
    username VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(15) NOT NULL,
    password VARCHAR(255) NOT NULL
);

4️⃣ Run the Flask Application
python app.py

5️⃣ Open in Browser
http://127.0.0.1:5000/

📌 Output

Users can login/register

Enter an email/message

The system predicts: Spam / Ham

Classification results can be tracked via dashboard

👨‍💻 Author

Yaswanth Kumar Abotula
B.Tech CSE (AI & ML), ANITS

📜 License

This project is open-source and available under the MIT License.

🙏 Acknowledgements

Flask Documentation

Scikit-learn

NLTK

✅ This version looks 100% professional, and it will help in shortlisting.

If you want, I can also write a perfect GitHub description + topics + pinned repo title for this project.