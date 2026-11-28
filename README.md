# Hokori — AI-Powered Japanese Learning Web Application

**Hokori** is a full-featured Japanese learning platform and course marketplace developed as a Graduation Capstone Project (**FA25SE183**, Fall 2025) at FPT University, Ho Chi Minh City.

> **Full BA Case Study, Diagrams & Sample BA Spec:**
> [https://dang-duc-anh-portfolio.vercel.app/#hokori](https://dang-duc-anh-portfolio.vercel.app/#hokori)

---

## Project Overview

Hokori unifies self-paced Japanese courses, JLPT mock exams, spaced-repetition flashcards, and AI-assisted practice into a single web platform serving five roles: **Guest**, **Learner**, **Teacher**, **Moderator**, and **Administrator**.

### Core Platform Modules
- **AI Learning Tools:** AI Kaiwa (voice recording + pronunciation/speaking feedback), AI Conversation, and AI Sentence Analysis, governed by a unified **Shared AI Quota** package system.
- **JLPT Mock Tests:** Timed exam sessions supporting Multiple Choice, Reading, Listening, answer overwrite during active sessions, and score/history tracking.
- **Flashcards & Study Progress:** Personal and course-linked vocabulary flashcard sets, daily review tracking, and study streak calculation (`streakDays`).
- **Course Marketplace & Payments:** Course catalog with filtering, shopping cart, checkout/enrollment validation, and role-based policies.
- **Admin & Moderation Portals:** AI Package lifecycle management (`ACTIVE`/`INACTIVE` with purchase/usage immutability rules), course approval queues, policy management, and teacher verification.

---

## My Role & Key Contributions (Đặng Đức Anh)

**Role:** Business Analyst (Documentation & Testing) & Front-end Developer (ReactJS) | **Official Team Contribution:** 21% (5-member team) | **144 / 275 Non-Merge Commits**

1. **Business Analysis & Documentation:**
   - Co-authored most non-BE project deliverables across the SDLC (Project Introduction, SRS sections, Software User Guides, Final Project Report).
   - Produced **Use Case Diagrams**, **Flowcharts**, **Screens Flow**, and **User/Admin Flows** across Learner and Admin portals *(BE-specific diagrams such as sequence diagrams and ERD were owned by BE members)*.
   - Owned the analysis and flows for all **3 AI features** (AI Kaiwa, AI Conversation, AI Sentence Analysis) and Admin AI Package management.
   - Wrote business rules including the **Shared AI Quota** model (`TOTAL_AI_QUOTA` shared credit pool across all AI features), **5 CRUD immutability & fairness rules** protecting purchased packages (`purchase_count > 0` or `usage_count > 0` cannot be retroactively edited or deleted), and the Learner Business Rules (`BR-LR` series).
2. **Front-end Development & RESTful API Integration (ReactJS):**
   - **AI Practice Modules:** Built `AiKaiwaPage`, `RecordingPanel` (browser audio recording via MediaRecorder), `FeedbackPanel`, `AiConversationPage`, `AiAnalyse`, and live quota indicators (`AiQuotaOverview`, `AISidebar`).
   - **JLPT Learner Suite:** Integrated full learner JLPT APIs (`jlptLearnerSlice`) and built `JLPTList`, `JLPTTestPage`, `MultipleChoice`, `Reading`, `Listening`, and `Result`.
   - **Flashcards & Dashboard:** Integrated Flashcard CRUD APIs (`MyFlashcards`, `StudyModal`), daily streak tracking, `progressSlice`, and `LearnerDashboard`.
   - **Admin AI Package CRUD:** Built `Admin/pages/AiPackages.jsx` and `adminAiPackageSlice` enforcing package validation and immutability rules.
   - **Core App Infrastructure:** Configured centralized `axios.js`, global routing (`Route.jsx`), `Header`, `Marketplace` filters, `Cart`, `Policies`, and `Profile/Avatar` APIs.
3. **Functional & System Testing:**
   - Participated in functional and system testing across the team's **14-module test suite (212 test cases)** to verify JWT-authenticated API responses, quota deduction logic, JLPT scoring, and UI consistency prior to delivery.

---

## Tech Stack

- **Front-end:** React 19, Vite, JavaScript (ES6+), SCSS Modules, Ant Design
- **State & Routing:** Redux Toolkit, Redux Persist, React Router v7
- **API & Media:** Axios (JWT Bearer Auth), MediaRecorder / Web Audio, Firebase Auth, Recharts / Chart.js
- **Deployment:** Vercel

---

## Local Setup

```bash
git clone https://github.com/danh0999/Hokori-Learning.git
cd Hokori-Learning/Hokori-Learning
npm install
npm run dev
```

*(Configure your `.env` file with the back-end API base URL and Firebase credentials before running locally.)*
