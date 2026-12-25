# AI4Jobs-Fake-Recruitment-Detection
AI and NLP based Fake Job Recruitment Detection System using Machine Learning.
# 🔍 Fake Job Detection System

### An NLP-Based Web Application for Detecting Fraudulent Job Postings

## 📌 Project Overview

The **Fake Job Detection System** is a web-based application developed to identify fraudulent job postings using Natural Language Processing (NLP) techniques.

The system analyzes job descriptions entered by users and detects suspicious patterns such as payment requests, sensitive information demands, unrealistic salary offers, suspicious contact details, urgency language, and missing company information.

It uses a **Rule-Based NLP approach with Regular Expressions (Regex)** to identify fraud indicators and calculate a weighted fraud score.

Based on the calculated score, the system classifies the job posting as either **Real or Fake** and displays the confidence percentage, risk level, detected red flags, positive signals, and a detailed explanation.

## 🎯 Project Objectives

- To identify fraudulent job postings automatically.
- To analyze job descriptions using NLP techniques.
- To detect suspicious keywords and patterns using Regex.
- To calculate fraud scores based on predefined weights.
- To classify job postings as Real or Fake.
- To provide confidence percentages and risk levels.
- To display clear explanations of detected fraud indicators.
- To help job seekers avoid online recruitment scams.

## ⚠️ Problem Statement

The increasing number of fake job postings on online recruitment platforms creates serious risks for job seekers.

Fraudsters attract candidates through unrealistic salary offers, registration fees, fake company details, and requests for sensitive personal information.

Traditional manual verification methods are time-consuming and may not identify every suspicious job posting.

Therefore, this project provides an automated system that analyzes job descriptions and identifies potential fraud indicators in real time.

## 💡 Proposed System

The proposed system uses a Rule-Based Natural Language Processing approach to analyze job descriptions.

It contains more than 30 predefined Regex patterns organized into six fraud detection categories.

Each category is assigned a predefined weight. The system calculates the total fraud score and determines the final classification based on a threshold.

The application provides:

- Real/Fake job classification.
- Fraud score.
- Confidence percentage.
- Risk level (Low, Medium, High).
- Detected red flags.
- Positive legitimacy signals.
- Human-readable explanations.

## 🛠️ Technologies Used

| Component | Technologies |
|---|---|
| Frontend | HTML5, CSS3 |
| UI Framework | Bootstrap 5 |
| Client-side scripting | JavaScript |
| Backend | Python |
| Backend Framework | Flask |
| Text Analysis | Natural Language Processing |
| Pattern Matching | Regular Expressions (Regex) |
| API | Flask REST API |
| Data Exchange | JSON |
| Development Environment | Visual Studio Code |

## 🔎 Six Fraud Detection Categories

The system analyzes job descriptions using six major fraud indicators.

### 1. Payment Request Detection
Identifies suspicious requests for registration fees, training fees, joining fees, processing charges, deposits, and upfront payments.

### 2. Sensitive Information Detection
Detects requests for personal and financial information, such as bank account details, credit card information, identity documents, and other sensitive data.

### 3. Unrealistic Salary Detection
Identifies unusually high salary promises, guaranteed earnings, unlimited income claims, and unrealistic payment offers.

### 4. Suspicious Contact Details
Detects personal email addresses, suspicious communication methods, and job postings that bypass standard interview procedures.

### 5. Urgency Language Detection
Identifies high-pressure phrases such as:
- Apply Immediately
- Limited Slots
- Urgent Hiring
- No Experience Required
- Start Immediately

### 6. Missing Company Information
Identifies job postings that lack proper company or organizational information.

## ⚙️ Fraud Scoring Mechanism

Each fraud category has a predefined weight.

| Fraud Category | Weight |
|---|---:|
| Payment Request | 35 |
| Sensitive Information | 30 |
| Unrealistic Salary | 25 |
| Suspicious Contact | 20 |
| Urgency Language | 15 |
| Missing Company Information | 15 |

The system also checks positive legitimacy signals and applies score adjustments.

**Additional scoring rules:**
- Positive legitimacy signal: -8 points per detected signal.
- Excessive capital letters: +8 points.
- Excessive exclamation marks: +5 points.
- Very short job description (below 60 words): +10 points.
- Final score is restricted to a range of 0–100.
- Only one matching pattern per fraud category contributes its category weight.

### Classification Logic

| Fraud Score | Classification | Risk Level |
|---|---|---|
| 0–20 | Real Job | Low |
| 21–44 | Real Job | Medium |
| 45–64 | Fake Job | Medium |
| 65–100 | Fake Job | High |

The classification threshold is **45**.

The confidence percentage is calculated using the predefined scoring formulas in the backend.

## 🏗️ System Architecture

The application follows a full-stack architecture.

1. **User Interface:** Accepts job descriptions and displays the analysis results.
2. **Flask Backend:** Receives requests from the frontend.
3. **Input Preprocessing:** Validates and cleans the submitted text.
4. **NLP Detection Engine:** Checks predefined Regex patterns.
5. **Scoring Module:** Calculates the fraud score using weighted indicators.
6. **Classification Module:** Determines whether the job is Real or Fake.
7. **Report Generation:** Creates the final analysis result.
8. **Dashboard:** Displays the result in a user-friendly format.

## 🔄 Project Workflow

```text
User
  |
  v
Enter Job Description
  |
  v
Input Validation
  |
  v
Text Preprocessing
  |
  v
Regex Pattern Matching
  |
  v
Fraud Detection Engine
  |
  v
Calculate Fraud Score
  |
  v
Real / Fake Classification
  |
  v
Generate Analysis Report
  |
  v
Display Results Dashboard
```

## 📦 Project Modules

### 1. User Interface Module
Provides an interactive interface for entering job descriptions and viewing detection results.

### 2. Backend Server Module
Uses Python Flask to handle requests and connect the frontend with the detection engine.

### 3. Input Preprocessing Module
Validates the submitted job description, removes unnecessary spaces, and prepares the text for analysis.

### 4. Detection Engine Module
Uses NLP-based Regex pattern matching to identify suspicious job characteristics.

### 5. Scoring and Classification Module
Calculates the fraud score and determines the final job classification and risk level.

### 6. Report Generation Module
Generates confidence percentages, detected red flags, positive signals, and explanations.

### 7. API Module
Provides REST API endpoints to communicate with the frontend and backend.

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/status` | Checks application status |
| POST | `/analyze` | Analyzes a job description |
| GET | `/api/analyze?text=` | Tests job analysis using URL parameters |

### POST /analyze

**Request Body:**

```json
{
  "job_description": "Enter the job description here"
}
```

**Response Example:**

```json
{
  "prediction": "Fake Job Posting",
  "confidence": 95,
  "risk_level": "High",
  "explanation": "Suspicious job indicators detected.",
  "red_flags": [
    "Requests payment or fee from applicant"
  ],
  "positive_signals": [],
  "fraud_score": 65
}
```

*Note: This is an illustrative response format.*

## 💻 Installation and Execution

### Prerequisites

- Python 3.8 or above
- Visual Studio Code
- Google Chrome or any modern web browser
- Basic knowledge of Python and Flask

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd fake-job-detection-system
```

### Step 3: Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install flask
```

### Step 5: Run the Application

```bash
python app.py
```

*Replace `app.py` with your actual Python backend filename if it is different.*

### Step 6: Open in Browser

```text
http://localhost:5000
```

The application will be available locally.

## 🧪 Testing and Results

The system was tested with different types of job descriptions, including legitimate, fraudulent, and suspicious job postings.

| Test Case | Expected Result | Reported Result |
|---|---|---|
| Legitimate Job | Real | Real |
| Fake Job with Payment Request | Fake | Fake |
| Suspicious Job Description | Fake | Fake |

### Reported Test Results

- Legitimate job: Real classification, Low risk, 90%+ confidence.
- Fake job with payment indicators: Fake classification, High risk, 95%+ confidence.
- Suspicious job: Fake classification, Medium risk, 70–85% confidence.

These are the results documented in the project report, not a claim of independently measured production accuracy.

## ✨ Key Features

- Real-time job description analysis.
- Rule-based NLP detection.
- 30+ predefined Regex patterns.
- Six fraud detection categories.
- Weighted fraud scoring.
- Real/Fake classification.
- Confidence percentage calculation.
- Risk level identification.
- Detailed fraud explanations.
- Positive legitimacy indicators.
- Responsive user interface.
- Flask REST API integration.
- No external AI API key required.

## 🌟 Advantages

- Fast and lightweight detection.
- Easy-to-understand results.
- No machine learning model training required.
- No external API dependency.
- Cost-effective implementation.
- Easy to maintain and update Regex patterns.
- Helps job seekers identify suspicious recruitment practices.

## 🔮 Future Enhancements

The project can be improved with the following features:

1. **Machine Learning Integration:** Integrate models such as Random Forest or BERT for more advanced fraud detection.
2. **Multilingual Support:** Support Tamil, Hindi, and other languages.
3. **Continuous Rule Updates:** Add new fraud patterns as recruitment scams evolve.
4. **Browser Extension:** Analyze job postings directly on recruitment websites.
5. **Database Integration:** Store analyzed job postings and track fraud patterns.
6. **Mobile Application:** Develop an Android or iOS application.
7. **Explainable AI:** Improve the explanations and visual insights provided to users.

## 🔐 Privacy and Security

The project is designed to analyze job descriptions locally without depending on external AI APIs.

The report describes the application as not storing user data. The implementation should be checked before making any stronger data-retention or security claims.

## 📸 Project Screenshots

The project report contains screenshots of the following application features:

1. User Interface
2. Fake Job Detection Result
3. Real Job Detection Result
4. Job Detection Analysis
5. Fraud Detection Explanation
6. Recommendations

Add your actual project screenshots to a folder named `screenshots` and link them here.

Example:

```markdown
![User Interface](screenshots/home.png)

![Fake Job Result](screenshots/fake-result.png)

![Real Job Result](screenshots/real-result.png)
```
## 📜 Conclusion

The Fake Job Detection System provides a practical solution for identifying potentially fraudulent job postings using Rule-Based Natural Language Processing and Regex pattern matching.

By analyzing suspicious patterns and calculating weighted fraud scores, the system generates understandable results that help users recognize possible recruitment scams.

The project demonstrates the practical application of Python, Flask, NLP, Regex, HTML, CSS, Bootstrap, and JavaScript in developing a full-stack web application.

---

