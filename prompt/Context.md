# Project Context

## Problem
Educational institutions use complex ERP systems that are difficult for students to understand and interact with. While data such as grades, credits, and academic progress exists, students often struggle to extract meaningful answers from it (e.g., eligibility, performance trends, or requirements).

The hackathon problem asks for a foundational School/University ERP system that:
- Works end to end
- Is intentionally limited in scope
- Scales across institutions
- Demonstrates strong engineering judgment
- Ships fast with production-minded choices

## Core Idea
We are building a **student-centric academic ERP** with an **AI-powered query interface**.

Instead of dashboards full of raw data, students can:
- View their academic records
- Ask natural language questions
- Receive answers grounded strictly in official institutional data

The AI does not replace the system of record. It reasons over it.

## Target User
Primary user:
- Student

Secondary user (minimal support):
- Admin (only for data onboarding)

The system is optimized for the student experience and academic decision-making.

## Core User Flow
1. Student logs in
2. Student is associated with an institution and academic program
3. Student views academic records (courses, grades, credits)
4. Student asks questions such as:
   - "What is my CGPA?"
   - "Am I eligible for graduation?"
   - "Which subjects need improvement?"
5. System answers using persistent academic data

If this flow works without explanation, the product succeeds.

## What We Intentionally Do Not Build
To maintain focus and delivery speed, the following are explicitly excluded:
- Attendance tracking
- Fees and finance
- Timetables
- Notifications
- Messaging
- HR or faculty workflows
- Fine-grained permission systems

These features are outside the core academic reasoning workflow.

## Guiding Principles
- Multi-tenant by default
- Backend-first, data-first design
- Deterministic logic for academic rules
- AI used only for reasoning and explanation
- Minimal infrastructure, maximum clarity
