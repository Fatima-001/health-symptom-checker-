# Health Symptom Checker and Medicine Recommender

**Health System Checker v2** is an AI-assisted healthcare web application developed as a Bachelor of Science in Computer Science final-year project. It combines Natural Language Processing (NLP), rule-based reasoning, and machine learning to analyze user-reported symptoms and provide informational health recommendations.

## 1. Project Overview

The application allows users to describe their symptoms in natural language and receive predictions about possible medical conditions.

It processes symptom descriptions, identifies relevant symptoms, and evaluates possible conditions using a rule-based prediction engine supported by an optional machine-learning pipeline.

When the initial information is insufficient to distinguish between possible conditions, the system can ask targeted follow-up questions. The user's responses are incorporated into subsequent predictions to provide a more informed evaluation.

The application also includes user accounts, symptom history, report generation, health articles, and administrative functionality.

## 2. Key Features

- **AI-Powered Symptom Checker:** Analyzes natural-language symptom descriptions and predicts possible medical conditions.
- **Symptom Extraction and Normalization:** Recognizes medical phrases, different symptom descriptions, synonyms, and common typing errors.
- **Interactive Follow-up Questions:** Asks targeted questions when additional information is needed to distinguish between possible conditions. User responses are incorporated into updated predictions.
- **Rule-Based Prediction:** Uses a deterministic rule-based engine as the primary mechanism for evaluating symptoms and identifying possible conditions.
- **Machine Learning Integration:** Includes an optional machine-learning pipeline that provides an additional supporting prediction signal.
- **Medicine Recommendations:** Provides medicine-related information, including dosage, frequency, and notes available in the application's knowledge base.
- **User History:** Allows users to review previous symptom checks, download PDF reports, and receive reports by email.
- **Admin Panel:** Allows administrators to manage users and articles and view platform statistics.
- **Content Management:** Supports publishing health articles for users.

## 3. Technology Stack

| Component | Technologies |
|---|---|
| Backend | Python, Flask |
| Frontend | React, TypeScript, Tailwind CSS |
| Database | SQLite, PostgreSQL support |
| ORM | Flask-SQLAlchemy |
| Authentication | Flask-Login, Flask-Bcrypt |
| Natural Language Processing | NLTK, Regex, Fuzzy Matching |
| Machine Learning | Scikit-learn |
| PDF Reporting | ReportLab |
| Email Functionality | Flask-Mail |

## 4. System Architecture

The application follows a full-stack architecture consisting of a React frontend, a Flask backend, and a relational database.

**Frontend:** Provides the user interface for symptom submission, follow-up questions, prediction results, user history, and administrative functions.

**Backend:** Handles authentication, symptom processing, prediction logic, safety checks, report generation, and application functionality through REST API endpoints.

**Database:** Uses SQLite as the default database and supports PostgreSQL through SQLAlchemy configuration.

## 5. Symptom Prediction Workflow

The prediction process follows these main stages:

1. **Symptom Input:** The user describes their symptoms in natural language.
2. **Input Processing:** The system validates the input and extracts relevant medical symptoms.
3. **Symptom Normalization:** Recognized symptoms are normalized to account for variations in wording, synonyms, and common typing errors.
4. **Safety Evaluation:** The backend checks whether sufficient symptom information is available and evaluates serious-symptom and mental-health-related cases.
5. **Initial Prediction:** The rule-based engine evaluates the recognized symptoms and identifies possible conditions.
6. **Follow-up Questions:** When additional clarification is required, the system asks targeted questions about relevant symptoms.
7. **Updated Evaluation:** The user's answers are incorporated into the symptom information, allowing the system to update its prediction.
8. **Machine Learning Support:** When enabled, the machine-learning pipeline provides an additional supporting signal.
9. **Results:** The application presents the most likely condition, alternative possibilities where appropriate, and relevant medicine information.

## 6. Safety and Responsible Design

The application incorporates backend-enforced safety mechanisms to reduce misleading or overly confident outputs.

These include:

- **Minimum Evidence Requirement:** Requires at least two specific, non-generic symptoms before producing a prediction.
- **Serious Symptom Override:** Blocks ordinary predictions when potentially serious symptoms are detected and provides urgent-care guidance.
- **Mental Health Routing:** Routes mental-health-related inputs to supportive guidance rather than generating a physical-condition prediction.
- **Confidence Limitations:** Applies confidence caps to avoid presenting predictions as absolute certainty.
- **Insufficient Information Handling:** Provides appropriate responses when the reported symptoms are not sufficient for evaluation.

## 7. User and Administrative Functionality

**User functionality**
- Account registration and authentication.
- Symptom checking and interactive clarification.
- Access to previous symptom checks.
- PDF report downloads.
- Email delivery of reports.

**Administrative functionality**
- User management.
- Health article management.
- Platform statistics and usage monitoring.

## 8. Academic Context

This project was developed as a final-year project for the BS Computer Science degree.

It demonstrates the practical application of:

- Artificial Intelligence and Machine Learning.
- Natural Language Processing.
- Rule-Based Reasoning.
- Full-Stack Web Development.
- Database Management.
- Healthcare-oriented software design.
- Safety-conscious application development.

## 9. Future Improvements

Potential areas for further development include:

- Further evaluation and validation of prediction performance.
- Expansion and improvement of the medical knowledge base.
- More extensive testing of symptom extraction and follow-up questions.
- Further evaluation of the machine-learning pipeline.
- Improvements to application security, privacy, and scalability.

## 10. Disclaimer

This application is an academic prototype and has not been clinically validated. Its predictions and medicine-related information are intended for informational purposes only. The application must not be used as a substitute for professional medical advice, diagnosis, or treatment.