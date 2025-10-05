# Project: Sportify

## Table of contents
* [1. Document Revision History](#1-document-revision-history)
* [2. Project Abstract](#2-project-abstract)
* [3. Customer](#3-customer)
* [4. Competitive Landscape](#4-competitive-landscape)
* [5. Functional Requirements](#5-functional-requirements)
* [6. Non-Functional Requirements](#6-non-Functional-requirements)
* [7. User Interface Requirements](#7-user-interface-requirements)
# 1. Document Revision History

|Version|Date|Description|
|-------|----|-----------|
|Rev.1.0|2025-09-29|Initial Version|
|Rev.1.1|2025-10-04|Initial Contents applied|

# 2. Project Abstract

An AI-powered virtual sports personal trainer (PT) application.  
Sportify leverages smartphone cameras and AI models to provide real-time posture correction, personalized training plans, smart equipment recommendations, and a social sports-mate matching feature.

# 3. Customer
* Amateur athletes and sports enthusiasts who want structured training without hiring an expensive coach.
* Beginners who want to learn sports safely with proper posture guidance.
* Individuals seeking motivation and personalized support to sustain consistent exercise habits.

# 4. Competitive Landscape

Market competitors include **Nike Training Club** and **Freeletics**.  
These apps mainly provide workout videos and general training plans.  

Sportify differentiates itself by providing **real-time AI posture correction** and **personalized, AI-driven training plans**.  

| Feature                        | Nike Training Club | Freeletics | Sportify |
|--------------------------------|--------------------|------------|----------|
| Generic workout videos         | O                  | O          | X        |
| Personalized AI training plan  | X                  | O          | O        |
| Real-time posture correction   | X                  | X          | O        |
| Smart equipment recommendations| X                  | X          | O        |

# 5. Functional Requirements

Functional requirements specify the mandatory features the application must include. They are described through **user stories** with acceptance criteria.  

## 5.1 User Stories

### User Story 1
**As a first-time app user,** I can register in the app by selecting the sports I am interested in, my level of interest in those sports (e.g., beginner, advanced), and by providing personal information such as name, ID, and password, **so that I can create my own account.**

*Acceptance Criteria:*  
- **Given** I open the app for the first time,  
- **When** I provide my personal information and select my sports preferences,  
- **Then** a new account should be created and saved in the system.  

---

### User Story 2
**As a logged-in user,** I can 1) authenticate against my profile, 2) view my current sport level, and 3) view my personal workout schedule that I have set, **so that I can keep track of my training progress.**

*Acceptance Criteria:*  
- **Given** I log into my profile,  
- **When** I access the “My Profile” page,  
- **Then** I should see my current sport level and my saved workout schedule.  

---

### User Story 3
**As a sports lover,** I can correct my posture while following the workout schedule provided by the app with just one image upload, **so that I prevent injuries and promote proper muscle growth.**

*Acceptance Criteria:*  
- **Given** I upload an exercise image,  
- **When** the AI analyzes my posture,  
- **Then** I should receive feedback on posture corrections and recommendations.  

---

### User Story 4
**As a registered app user,** I can make my own exercise schedule using AI to generate a person-optimized plan, **so that I improve sports level and exercise with this schedule.**

*Acceptance Criteria:*  
- **Given** I request a training plan,  
- **When** I provide my sport level and goals,  
- **Then** the AI should generate a personalized schedule.  

---

### User Story 5
**As a logged-in user,** I can sync my exercise schedule with my calendar, **so that it can give alarms and help me manage my time with exercise.**

*Acceptance Criteria:*  
- **Given** I have a workout schedule,  
- **When** I enable sync with my calendar,  
- **Then** I should receive reminders/alarms before each scheduled workout.  

---

### User Story 6
**As a novice of sports,** I can identify which equipment I need for my course level, **so that I can avoid problems by preparing proper equipment information.**

*Acceptance Criteria:*  
- **Given** I select a course or workout plan,  
- **When** I check the equipment list,  
- **Then** the app should display all required items for my level.  

---
# 6. Non-Functional Requirements

Non-functional requirements describe how the application should perform, focusing on usability and reliability rather than specific features.  

- **Performance / Latency**: The system should process real-time video input and provide posture correction feedback with minimal delay (e.g., within 1–2 seconds).  
- **Scalability**: The service should support at least several thousand concurrent users without performance degradation.  
- **Security & Privacy**: All personal data (ID, password, workout history) must be stored securely and encrypted. User data should not be shared with third parties without explicit consent.  
- **Availability**: The application should be available 24/7 with minimal downtime.  
- **Usability**: The interface should be intuitive and easy to navigate for users of all ages, with clear guidance for first-time users.  
- **Compatibility**: The app should work on modern Android devices (Samsung Galaxy Note 20 and above), with optional integration to wearables (e.g., Galaxy Watch).  

# 7. User Interface Requirements

The following wireframes illustrate the main user flows of the Sportify application.  
Each screen shows the user inputs, allowed interactions, and transitions to the next step.  

---

## 7.1 Login Flow
![Login Flow](https://github.com/snuhcs-course/swpp-2025-project-team-16/blob/iteration-1-demo/docs/images/workflow1.png)

- User enters email address → proceed to either sign up or password login.  
- If registered → password screen → login success.  
- If not registered → move to sign-up flow.  

---

## 7.2 Sign-up Flow
![Sign-up Flow](https://github.com/snuhcs-course/swpp-2025-project-team-16/blob/iteration-1-demo/docs/images/workflow2-signup.png)

- New users provide **name, email, password, password confirmation**.  
- System validates inputs (e.g., mismatched passwords → error message).  
- User selects **preferred sports** (soccer, basketball, fitness, etc.).  
- User selects **skill level** (beginner, intermediate, advanced).  
- After completion, account is created.  

---

## 7.3 AI Posture Correction Flow
![AI Posture Correction Flow](https://github.com/snuhcs-course/swpp-2025-project-team-16/blob/iteration-1-demo/docs/images/workflow3-aipose.png)

- User selects a sport and starts real-time video analysis.  
- Camera captures posture and AI model provides feedback.  
- Feedback is given in both **visual indicator (accuracy %)** and **text instructions**.  
- User can reset or stop analysis anytime.  

---

## 7.4 Training Plan Flow
![Training Plan Flow](https://github.com/snuhcs-course/swpp-2025-project-team-16/blob/iteration-1-demo/docs/images/workflow4-plan.png)

- User views **monthly calendar** with training schedule.  
- User can **create new plan** by selecting available days and times.  
- Progress bar shows completion rate (e.g., “68% of this month’s plan achieved”).  
- Plans can be updated (change date/time) or deleted.  

---

## 7.5 My Page Flow (Not yet)
![My Page Flow](https://github.com/snuhcs-course/swpp-2025-project-team-16/blob/iteration-1-demo/docs/images/Mypage1.png)

---

## 7.6 Shop Flow (Not yet)
![Shop Flow](https://github.com/snuhcs-course/swpp-2025-project-team-16/blob/iteration-1-demo/docs/images/Shop1-main.png)

---
