# STRIVE-Platform
Cross-platform AI fitness &amp; telehealth physiotherapy marketplace (Player App, Doctor App, Admin Web Dashboard) with seed-library AI planning, live online sessions, and a closed-loop wallet system. Built with React Native, ASP.NET, PostgreSQL, and OpenAI.
# STRIVE Platform

A cross-platform **Fitness & Telehealth Physiotherapy Marketplace** combining AI-assisted weekly workout and nutrition planning with verified physiotherapy doctors, live online sessions, a closed-loop wallet system, and an Admin Web Dashboard[cite: 1].

Built by a 7-member engineering team over a 9-month development cycle (October–June), aligned with **UN SDG 3** (Good Health and Well-being) and **UN SDG 9** (Industry, Innovation, and Infrastructure)[cite: 1].

---

## System Architecture

STRIVE consists of three integrated applications[cite: 1]:

1. **Player Mobile App (7 Modules)**
   * Onboarding & Auth (Email/Phone login, Email OTP password reset)[cite: 1]
   * Initial Fitness Assessment (12 questions + optional InBody upload)[cite: 1]
   * Home Dashboard (Calendar, Workout/Nutrition Adherence, Stateless AI Chat)[cite: 1]
   * Weekly Workout Planning & Tracking (Seed Exercise Library + OpenAI API)[cite: 1]
   * Weekly Nutrition Planning & Tracking (Seed Nutrition Library + OpenAI API)[cite: 1]
   * Physiotherapy Booking & Live Online Sessions[cite: 1]
   * Profile, Closed-Loop Wallet, Subscriptions & Complaints[cite: 1]

2. **Doctor Mobile App (6 Modules + 1 Planned)**
   * Shares the mobile app binary with Player via Role Selection[cite: 1]
   * Certificate Upload & Verification Workflow (`Pending` / `Approved` / `Rejected`)[cite: 1]
   * Availability Slot & Session Pricing Management[cite: 1]
   * Live Online Physiotherapy Sessions (no recording allowed)[cite: 1]
   * Restricted Profile Update Requests (Admin-approved)[cite: 1]
   * Instant Wallet Withdrawals (80% Doctor / 20% Platform commission)[cite: 1]

3. **Admin Web Dashboard (8 Modules)**
   * Account provisioning solely by System Owner[cite: 1]
   * Doctor Registration, Profile Update & Cancellation Request Approvals[cite: 1]
   * Player & Doctor Account Moderation / Blocking[cite: 1]
   * Subscription Plan Lifecycle Management[cite: 1]
   * Financial Rules, Booking Fees, Commission Rates & Full Refunds[cite: 1]
   * Complaint Management with Admin-only Internal Notes[cite: 1]

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Mobile Front-End** | React Native, JavaScript |
| **UI/UX Design** | Figma (115 Player screens + 63 Doctor screens) |
| **Back-End & Database** | C#, ASP.NET (RESTful APIs), PostgreSQL |
| **Artificial Intelligence** | Python, OpenAI API (grounded in read-only seed libraries) |
| **Version Control** | Git & GitHub |[cite: 1]

---

## Key Engineering Highlights

* **Anti-Hallucination AI Guardrails:** AI generates weekly workout and nutrition plans strictly from pre-populated, read-only Exercise and Nutrition seed libraries[cite: 1].
* **Closed-Loop Financial Engine:** Wallet top-ups via Visa/bank card, rate-locked booking fees (initial 10%) and platform commissions (initial 20%), automatic 100% refunds on doctor cancellations/blocks, and a fixed 10% deduction on player cancellations (5% Doctor / 5% Platform)[cite: 1].
* **Complete System Modeling:** 65 mapped UML 2.5 Use Cases across 5 subsystem diagrams and 1 unified master diagram, plus 12 formal academic specifications[cite: 1].

---

## Team

* **Mobile Development (React Native):** Rashad & Omar
* **UI/UX Design (Figma):** Malak & Habiba
* **Back-End & Database (ASP.NET / PostgreSQL):** Ziad
* **AI Engineering (Python / OpenAI):** Youssef & Mousa[cite: 1]
