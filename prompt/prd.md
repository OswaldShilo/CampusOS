# Product Requirements Document (PRD)
## Campus ERP System with OD Management

**Version:** 1.0  
**Date:** February 3, 2026  
**Status:** Draft

---

## 1. Executive Summary

A role-based campus ERP system focused on automating student lifecycle management with emphasis on On-Duty (OD) request workflow automation. The system serves three user roles: Students, Faculty (Mentor), and SuperAdmin (Student Affairs Office).

---

## 2. Problem Statement

Manual OD request processes cause delays in approvals and attendance updates. Students lack centralized access to academic records, and admins have no unified audit trail for OD lifecycle management.

---

## 3. Goals & Success Metrics

### Goals
- Automate OD approval workflow (Student → Mentor → SuperAdmin)
- Centralize transcript and timetable access
- Enable real-time notifications
- Provide AI-assisted support based on student records

### Success Metrics
- OD approval time < 48 hours
- 90% user adoption within first semester
- Zero manual attendance corrections for approved ODs

---

## 4. User Roles

### 4.1 Student
- View profile, transcript, timetable
- Submit OD requests, upload proofs
- Receive notifications
- Chat with AI assistant

### 4.2 Faculty (Mentor)
- View profile and teaching timetable
- Approve/reject OD requests from mentees
- Receive notifications

### 4.3 SuperAdmin (SAO)
- Manage all users and timetables
- Broadcast notifications
- View complete OD history (approvals + proofs)
- Verify proofs and process final attendance

---

## 5. Functional Requirements

### 5.1 Student Module

#### Profile
**FR-1.1:** Display name, DOB, gender, personal details

#### Transcript
**FR-1.2:** Display semester-wise grades  
**FR-1.3:** Show credits earned vs. required  
**FR-1.4:** Categorized marksheet view

#### Timetable
**FR-1.5:** View assigned timetable (read-only, assigned by SuperAdmin)

#### Notifications
**FR-1.6:** Receive notifications from SuperAdmin  
**FR-1.7:** View notification history

#### OD Management
**FR-1.8:** Submit OD request with event details  
**FR-1.9:** Track approval status (Mentor → SAO)  
**FR-1.10:** Upload proof after event  
**FR-1.11:** Fill final subject-wise attendance form  
**FR-1.12:** View OD history

#### AI Assistant
**FR-1.13:** Chat with AI about college, personal, and academic records  
**FR-1.14:** Context-aware responses

### 5.2 Faculty Module

#### Profile
**FR-2.1:** Display faculty profile

#### Timetable
**FR-2.2:** View assigned teaching schedule

#### Notifications
**FR-2.3:** Receive system notifications

#### OD Approval
**FR-2.4:** View pending OD requests from mentees  
**FR-2.5:** Approve/reject OD requests  
**FR-2.6:** Receive notifications for pending requests

### 5.3 SuperAdmin Module

#### User Management
**FR-3.1:** Create/edit/delete users  
**FR-3.2:** Assign roles and mentors

#### Timetable Management
**FR-3.3:** Create and assign timetables to students and faculty

#### Notifications
**FR-3.4:** Broadcast notifications to students and faculty

#### OD Management
**FR-3.5:** View complete OD request history (approvals + proofs)  
**FR-3.6:** Verify uploaded proofs  
**FR-3.7:** Process final attendance updates  
**FR-3.8:** Full privileged access to OD lifecycle

#### Academic Management
**FR-3.9:** Upload/update student transcripts

---

## 6. Technical Architecture

### 6.1 System Components

```
┌─────────────────────────────────────────────────────────┐
│                    Frontend (Next.js)                    │
│          Role-based UI + JWT Auth + REST Client          │
└──────────────────┬──────────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────────┐
│              Backend (Django + DRF)                      │
│  ┌────────────┬────────────┬───────────┬──────────────┐ │
│  │  Auth &    │ Academic   │ Timetable │ Notification │ │
│  │   User     │  Service   │  Service  │   Service    │ │
│  └────────────┴────────────┴───────────┴──────────────┘ │
│  ┌────────────────────────────────┬───────────────────┐ │
│  │   OD Management Service        │  AI Assistant     │ │
│  │ (Request → Approval → Proof)   │    Service        │ │
│  └────────────────────────────────┴───────────────────┘ │
└──────────────────┬──────────────────┬───────────────────┘
                   │                  │
        ┌──────────▼──────┐    ┌──────▼──────┐
        │   DynamoDB      │    │  S3 Bucket  │
        │ (Structured)    │    │  (Proofs)   │
        └─────────────────┘    └─────────────┘
                   │
        ┌──────────▼──────────┐
        │ Celery + Redis      │
        │ (Async/Notifications)│
        └─────────────────────┘
```

**Frontend Layer:** Next.js with role-based UI and JWT authentication

**Backend Layer:** Django + Django REST Framework with the following services:
- Auth & User Service
- Academic Service
- Timetable Service
- Notification Service
- OD Management Service
- AI Assistant Service

**Data Layer:** DynamoDB for structured data, S3 for file storage

**Async Layer:** Celery + Redis for asynchronous tasks and notifications

### 6.2 OD Workflow

```
[Student Submits] 
       ↓
[Mentor Reviews] → [Approved] → [Proof Upload by Student]
       ↓                              ↓
   [Rejected]                  [SAO Verifies Proof]
                                      ↓
                              [Attendance Processed]
```

**Workflow Steps:**
1. Student submits OD request
2. Mentor reviews and approves/rejects
3. If approved, student uploads proof after event
4. SAO verifies proof
5. Attendance is processed

### 6.3 Data Models (DynamoDB)

#### Users Table
- **PK:** `USER#{userId}`
- **SK:** `PROFILE`
- **Attributes:** name, DOB, gender, role

#### OD Requests Table
- **PK:** `STUDENT#{studentId}`
- **SK:** `OD#{requestId}`
- **Attributes:** status, mentor_approval, sao_verification, proof_url

#### Transcripts Table
- **PK:** `STUDENT#{studentId}`
- **SK:** `SEMESTER#{semesterNo}`

#### Timetables Table
- **PK:** `USER#{userId}`
- **SK:** `TIMETABLE`

#### Notifications Table
- **PK:** `USER#{userId}`
- **SK:** `NOTIF#{timestamp}`

---

## 7. Tech Stack

| Component | Technology |
|-----------|-----------|
| Frontend | Next.js |
| Backend | Django + Django REST Framework |
| Database | DynamoDB |
| File Storage | AWS S3 |
| Async Processing | Celery + Redis |
| Authentication | JWT (Firebase Auth or Django Simple JWT) |
| AI | Backend-mediated AI service |

---

## 8. Non-Functional Requirements

- API response time < 500ms
- Support 500 concurrent users
- HTTPS only with JWT token authentication
- Role-based access control enforced at API level
- 99.5% uptime SLA

---

## 9. User Stories

**US-1:** As a student, I want to submit an OD request so my mentor can approve it.

**US-2:** As a mentor, I want to approve OD requests so my mentees can attend events.

**US-3:** As SAO, I want to verify proofs so attendance is updated correctly.

**US-4:** As a student, I want to ask AI about my academic records.

---

## 10. Project Milestones

| Phase | Deliverables | Timeline |
|-------|-------------|----------|
| Phase 1 | Auth, User Management | Week 1-2 |
| Phase 2 | Transcript, Timetable | Week 3-4 |
| Phase 3 | OD Management Core | Week 5-7 |
| Phase 4 | Proof Upload, SAO Verification | Week 8-9 |
| Phase 5 | Notifications, AI Assistant | Week 10-11 |
| Phase 6 | Testing, Deployment | Week 12 |

---

**Document Owner:** Development Team
