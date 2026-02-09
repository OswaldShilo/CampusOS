
---

## 📄 `tasks.md`

```md
# Task Breakdown

This document defines the build order and task ownership for the project.
Tasks are ordered to minimize rework and maximize delivery speed.

---

## Phase 1: Data & Foundations (Highest Priority)

### 1. DynamoDB Design
- Define entities and access patterns
- Decide PK/SK strategy
- Document queries needed by backend
- Create tables locally or in AWS

### 2. Academic Data Model
- Institution
- Student
- Program
- Semester
- Course
- Enrollment
- Grade

Deliverable:
- Locked schema + sample data

---

## Phase 2: Backend Core (FastAPI)

### 3. Backend Skeleton
- FastAPI project structure
- Environment configuration
- DynamoDB client setup

### 4. Deterministic Logic
- CGPA calculation
- Credit completion
- Graduation eligibility rules

These must be implemented **before** AI integration.

---

## Phase 3: Authentication

### 5. Firebase Auth Integration
- Verify Firebase ID token in backend
- Map Firebase UID → user record
- Protect endpoints

---

## Phase 4: AI & Persistent Memory

### 6. Semantic Memory
- Define what data is summarized
- Generate embeddings
- Store embeddings in DynamoDB

### 7. Retrieval Logic
- Embed user question
- Retrieve relevant academic context
- Assemble prompt context

---

## Phase 5: AI Query Endpoint

### 8. Chat Endpoint
- POST `/chat`
- Context-grounded LLM call
- Return structured response

---

## Phase 6: Deployment

### 9. AWS Deployment
- Deploy FastAPI on EC2
- Attach IAM role for DynamoDB
- Configure security groups
- Test end-to-end flow

---

## Phase 7: Polish & Demo

### 10. Demo Readiness
- Seed realistic academic data
- Test common student questions
- Validate failure cases
- Write README explanation

---

## Explicit Non-Goals
- Attendance system
- Fees or finance
- Timetables
- Notifications
- Faculty workflows
- Advanced permissions

These are intentionally excluded.
