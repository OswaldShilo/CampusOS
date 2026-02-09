1. High-Level Architecture Diagram
┌──────────────────────────┐
│        Frontend UI        │
│  (Web App / Static Site)  │
│                            │
│  - Student Interface       │
│  - AI Query Interface      │
│  - Firebase Auth SDK       │
└─────────────┬────────────┘
              │
              │ Firebase ID Token
              ▼
┌──────────────────────────┐
│    FastAPI Backend        │
│    (Python 3.11)          │
│    Deployed on AWS EC2    │
│                            │
│  Responsibilities:        │
│  - Verify Firebase token  │
│  - Fetch academic data    │
│  - Compute CGPA / credits │
│  - Query semantic memory  │
│  - Call LLM for reasoning │
└─────────────┬────────────┘
              │
              │ boto3 (AWS SDK)
              ▼
┌──────────────────────────┐
│     AWS DynamoDB          │
│  (Authoritative Database) │
│                            │
│  - Institutions           │
│  - Students               │
│  - Programs               │
│  - Semesters              │
│  - Courses                │
│  - Enrollments            │
│  - Grades                 │
│  - Embeddings             │
└─────────────┬────────────┘
              │
              │ Relevant context
              ▼
┌──────────────────────────┐
│   External LLM API        │
│  (Reasoning Layer Only)   │
│                            │
│  - Receives curated data  │
│  - Generates explanations │
│  - No data storage        │
└──────────────────────────┘

2. Layer-by-Layer Architecture Explanation
2.1 Frontend Layer (UI)

Role

Provides student-facing interface

Handles login and user interaction

Sends authenticated requests to backend

Key Characteristics

Uses Firebase Authentication

Never accesses DynamoDB directly

Never calls the LLM directly

Responsibility Boundary

UI displays data; it does not decide meaning.

2.2 Backend Layer (FastAPI on AWS EC2)

Role

Central orchestration layer

Owns all business logic

Enforces correctness and scope

Core Responsibilities

Verify Firebase ID tokens

Resolve user → student → institution

Fetch academic records from DynamoDB

Compute:

CGPA

Credit completion

Eligibility

Retrieve relevant semantic memory

Call LLM with deterministic context

Return grounded responses

Core API Endpoints

GET  /me
GET  /academic/records
GET  /academic/summary
POST /chat


Critical Rule

The backend never delegates academic logic to the LLM.

2.3 Database Layer (AWS DynamoDB)

Role

Authoritative source of truth

Persistent memory for the system

What DynamoDB Stores

Institutional data

Student profiles

Academic structure

Grades and enrollments

Precomputed academic summaries

Semantic memory (embeddings)

Design Principles

Data scoped by institution and student

Access patterns defined upfront

No joins at query time

Embeddings stored, not recomputed per request

2.4 AI Reasoning Layer (External LLM)

Role

Reasoning and explanation only

What the LLM Does

Explains academic status

Answers natural language questions

Summarizes performance trends

What the LLM Does NOT Do

❌ Store memory

❌ Compute grades

❌ Modify data

❌ Access the database

Trust Model

The LLM is not a source of truth.
DynamoDB + backend logic are.

3. AI & Persistent Memory Flow
User Question
   ↓
Backend embeds question
   ↓
Relevant embeddings retrieved from DynamoDB
   ↓
Academic records fetched (deterministic)
   ↓
Context assembled in backend
   ↓
LLM generates answer using only that context


This guarantees:

Correctness

Explainability

No hallucinated data

4. Authentication Architecture
User Login
   ↓
Firebase Authentication
   ↓
Firebase ID Token
   ↓
FastAPI verifies token
   ↓
User mapped to student record


Why this matters

No custom auth logic

Secure by default

Faster delivery

5. Deployment Architecture
Component	Platform
Backend	AWS EC2 (t3.micro)
Database	AWS DynamoDB
Frontend	Firebase Hosting / Vercel
AI	External LLM API

AWS is used only where it adds value:

Persistence

Deployment

6. Why This Architecture Is Correct (Hackathon Lens)

✅ Simple and explainable in under 1 minute

✅ Production-minded boundaries

✅ Avoids unnecessary AWS complexity

✅ Clear ownership of logic

✅ AI used responsibly

One-Sentence Architecture Summary (Use This)

“A FastAPI-based academic ERP deployed on AWS EC2, using DynamoDB as the authoritative data store and an external LLM purely for reasoning over persistent institutional data.”