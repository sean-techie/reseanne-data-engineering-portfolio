# reseanne-data-engineering-portfolio
# Product Requirements Document (PRD)

## Project Name
Reseanne Data Engineering Portfolio

## Project Owner
Reseanne Rampou

## Project Type
Full-Stack Data Application

## Status
MVP

---

## 1. Project Overview

The Reseanne Data Engineering Portfolio is an end-to-end data-driven application that demonstrates skills in data engineering, data science, and frontend development.

The system implements a complete data workflow including:

- Data ingestion
- Data cleaning and transformation
- Database storage
- Machine learning modeling
- API development
- Interactive dashboard visualization

This project serves as a flagship portfolio project to showcase practical implementation of data systems.

---

## 2. Problem Statement

Organizations require structured systems to:

- Collect raw data from multiple sources
- Process and clean data efficiently
- Store structured data securely
- Apply analytics or machine learning models
- Visualize insights for decision-making

Many students only demonstrate isolated notebooks or scripts without showing full system integration.

This project solves that gap by building a complete working data pipeline with visualization.

---

## 3. Target Users

- Recruiters
- Hiring Managers
- Data Engineering Teams
- Data Science Interviewers
- Technical Evaluators

---

## 4. Goals and Objectives

Primary Goals:

- Build a complete data pipeline from ingestion to visualization
- Store processed data in a database
- Train and evaluate a machine learning model
- Expose data through an API
- Build an interactive dashboard frontend

Secondary Goals:

- Demonstrate applied data engineering skills
- Demonstrate practical machine learning implementation
- Strengthen professional portfolio

---

## 5. Core Features (MVP)

### 1. Data Ingestion

- Load data from CSV or API
- Read raw data into the system
- Store raw dataset for tracking

---

### 2. Data Processing (ETL Pipeline)

- Clean missing values
- Remove duplicates
- Transform data types
- Feature engineering
- Normalize or encode data where necessary
- Store processed data in a database

---

### 3. Database Storage

- Store raw data
- Store processed data
- Store model predictions
- Store evaluation metrics

Recommended database:

- SQLite (for simplicity)
- PostgreSQL (if deployed)

---

### 4. Machine Learning Model

- Train a supervised learning model
- Perform predictions on processed data
- Evaluate model performance
- Save trained model for reuse

Example use cases:

- Sales prediction
- Trend prediction
- Classification task
- Customer behavior prediction

---

### 5. API Layer

- Build a REST API to expose:
  - Processed data
  - Predictions
  - Model metrics

Technology:

- Python
- FastAPI or Flask

---

### 6. Frontend Dashboard

- Display summary statistics
- Visualize data using charts
- Show model predictions
- Show key performance indicators

Technology:

- Next.js
- TailwindCSS
- Chart visualization library

---

## 6. Technical Requirements

Backend:
- Python
- Pandas
- NumPy
- Scikit-learn
- SQLAlchemy
- FastAPI

Database:
- SQLite or PostgreSQL

Frontend:
- Next.js
- TailwindCSS
- Chart library

Version Control:
- Git
- GitHub

Deployment:
- Frontend: Vercel
- Backend: Render / Railway / VPS

---

## 7. Non-Functional Requirements

- Modular and clean project structure
- Reproducible pipeline
- API documentation available
- Responsive dashboard
- Optimized data processing
- Clear code documentation

---

## 8. Success Criteria

The project is successful if:

- Data flows from ingestion to dashboard
- Machine learning model produces predictions
- Dashboard displays dynamic data
- API returns structured responses
- Application is deployable
- Code is clean and well organized

---

## 9. Future Enhancements

- Real-time streaming data
- Automated pipeline scheduling
- User authentication
- Role-based dashboard access
- Multiple dataset support
- Advanced machine learning models
- Cloud database integration

---

## 10. Timeline

Week 1:
- Setup project structure
- Implement data ingestion
- Build database layer

Week 2:
- Build ETL pipeline
- Train and evaluate model
- Save model

Week 3:
- Build API layer
- Connect to frontend

Week 4:
- Build dashboard
- Testing
- Deployment
