# Project: Sportify

## Table of contents
* [1. Document Revision History](#1-document-revision-history)
* [2. Project Abstract](#2-project-abstract)
* [3. Customer](#3-customer)
* [4. Competitive Landscape](#4-competitive-landscape)
* [5. Functional Requirements](#5-functional-requirements)
* [6. Non-Functional Requirements](#6-non-functional-requirements)
* [7. User Interface Requirements](#7-user-interface-requirements)

# 1. Document Revision History

|Version|Date|Description|
|-------|----|-----------|
|Rev.1.0|2025-09-29|Initial Version|
|Rev.1.1|2025-10-04|Initial Contents applied|
|Rev.2.0|2025-10-19|Backend structure outlined|
|Rev.3.0|2025-10-24|Focused on Correct Posture Counting & Coaching & Schedules Integration|
|Rev.3.1|2025-11-02|Game-like PT App|

# 2. Project Abstract

This project is a gamified fitness application that harnesses users’ initial burst of enthusiasm—their “first three days” of motivation—to drive consistent exercise. On first use, users perform a baseline set of exercises, such as three squats, via an intuitive camera interface, establishing early commitment and a foundation for personalized workout plans. The system tracks progress with adaptive schedules, feedback, and motivational cues that reward effort and foster positive habits. Gamified elements like experience points, levels, and social rankings sustain engagement and provide a sense of achievement. By focusing on beginner-friendly exercises and interactive feedback, the application transforms early motivation into lasting exercise habits, keeping users active, confident, and consistently engaged.

# 3. Customer
The primary target customers are novice exercisers—individuals who are new to regular physical activity and often struggle to maintain motivation beyond the first few days of exercise. These users may have tried traditional fitness apps or routines but tend to give up quickly due to lack of engagement, guidance, or immediate feedback.

Specifically, the app focuses on users who:
- Want a simple, beginner-friendly introduction to exercise without being overwhelmed by complex routines.
- Benefit from real-time feedback and gamified rewards that track progress, celebrate achievements, and reinforce consistency.
- Appreciate interactive, personalized experiences, such as auto-generated schedules based on initial performance or AI-driven feedback.
- Are motivated by social comparison, rankings, and gamified progress but need encouragement rather than harsh judgement.

In short, the app is designed for beginners seeking a supportive, engaging, and motivating fitness experience that leverages their initial enthusiasm to build long-term exercise habits. It turns common “first three days” motivational bursts into a structured path toward consistent physical activity.

# 4. Competitive Landscape

Market competitors include **Nike Training Club** and **Freeletics**.  
These apps mainly provide workout videos and general training plans.  

Sportify differentiates itself by providing **real-time AI posture correction** and **personalized, AI-driven training plans**, focused on accuracy and immediate user feedback.

| Feature                        | Nike Training Club | Freeletics | Sportify |
|--------------------------------|------------------|------------|----------|
| Generic workout videos          | O                | O          | X        |
| Personalized AI training plan   | X                | O          | O        |
| Real-time posture correction    | X                | X          | O        |
| Accurate repetition counting    | X                | X          | O        |
| AI feedback prompts             | X                | X          | O        |
| Schedule integration            | X                | O          | O        |

# 5. Functional Requirements

## 5.1 User Stories

### User Story 1
**As a first-time user,** I can register by selecting sports of interest and providing personal info, **so that I can create my account.**

*Acceptance Criteria:*  
- Given I open the app for the first time  
- When I provide personal info and sports preferences  
- Then a new account is created and saved  

---

### User Story 2
**As a logged-in user,** I can authenticate and view my sport level and workout schedule, **so that I can track my progress.**

*Acceptance Criteria:*  
- Given I log into my profile  
- When I access “My Profile”  
- Then I see current sport level and schedule  

---

### User Story 3
**As a sports user,** I can start a real-time exercise session with camera input, **so that I receive accurate repetition counting and posture feedback.**

*Acceptance Criteria:*  
- Given I start a session  
- When camera captures movements  
- Then AI analyzes posture in real-time and only counts correct repetitions  
- And prompts immediate corrective feedback using OpenAI API  

---

### User Story 4
**As a user,** I can generate a personalized exercise schedule based on AI evaluation, **so that my training is optimized.**

*Acceptance Criteria:*  
- Given my current level and goals  
- When I request a training plan  
- Then AI generates a personalized schedule  
- And the schedule is stored and editable  

---

### User Story 5
**As a user,** I can sync my exercise schedule with a calendar, **so that I receive reminders and manage my time efficiently.**

*Acceptance Criteria:*  
- Given I have a workout schedule  
- When sync is enabled  
- Then alarms/reminders are generated before each session  

---

### User Story 6
**As a beginner,** I can view necessary equipment for each workout, **so that I prepare properly and avoid problems.**

*Acceptance Criteria:*  
- Given I select a workout  
- When I check equipment list  
- Then all required items for my level are displayed  

# 6. Non-Functional Requirements

- **Performance**:
    - Real-time exercise counting prioritizes speed over absolute pose accuracy.
    - Pose analysis may take up to 10 seconds per exercise but must provide accurate evaluation using AI/pose estimation models.
- **Response Latency**: API responses for typical user actions (e.g., fetching schedules, submitting session data) should return within 500ms under normal load.
- **Scalability**: The application should support up to 100,000 concurrent users performing workouts and generating feedback simultaneously.
- **Reliability**: User data, including session history and progress metrics, must be persisted reliably with <1% data loss tolerance.
- **Security**:
    - All user login credentials must be securely hashed using a modern algorithm (e.g., bcrypt or Argon2).
    - API communication will be encrypted with HTTPS/TLS in production.
    - Exercise records and personal data are stored securely in the database.
    - JWT authentication is used for secure management.
    - OpenAI API keys are securely stored and managed; they are never exposed to clients.
- **Usability**:
    - The camera interface must be intuitive for first-time users to complete baseline exercises without guidance.
    - System should provide meaningful feedback or error messages to guide users during failed actions (e.g., invalid login) and display contextual notifications such as welcome-back messages to enhance engagement.
- **Availability**: The system should maintain >99% uptime, ensuring users can log workouts and receive feedback reliably.
- **Interoperability**: API endpoints must adhere to RESTful standards, allowing easy integration with other services or front-end applications.

# 7. User Interface Requirements

## 7.1 Login / Sign-up Flow
- Login via email & password  
- Automatic login within session  
- Sign-up requires name, email, password, sports, and skill level  
- Validation for mismatched passwords / invalid inputs  

## 7.2 AI Pose Analysis Flow
- Start camera session → MediaPipe detects keypoints  
- Correct posture increases repetition count  
- Incorrect posture → feedback only, no counting  
- OpenAI API provides textual coaching prompts in real-time  

## 7.3 Training Plan & Schedule Flow
- View personal schedule (calendar)  
- Create, update, delete exercise sessions  
- AI-generated schedule automatically integrates past progress  
- Sync to personal calendar for reminders  

## 7.4 Summary / Feedback
- After each session: summary of repetitions, posture accuracy, AI feedback  
- Progress visualized on profile page  
- Optionally share results with friends or social network  

## 7.5 Profile & Stats
- View username, avatar, current level, stats  
- Edit profile info, skill level, or preferred sports  
- See accumulated training data and historical AI feedback
