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

## 5.1. User Stories

### 1. Onboarding & Initial Reps (Baseline)
As a fitness novice, I can perform an initial exercise attempt in front of my camera when I first open the app, so that my baseline ability is measured and stored, giving me an immediate sense of engagement and a reference for future progress.

*Acceptance Criteria:*  
- Given I am an authenticated user,
- When I perform my first squat attempt via the camera,
- Then the on-device model (e.g., MediaPipe) counts my reps and shows the number in the UI,
- And the app sends the session data to the server,
- And the server stores `initial_reps` in the database as an immutable baseline,
- And returns a confirmation of successful save for both session and baseline.

---

### 2. Manual Schedule Creation
As a user, I can manually create a workout schedule specifying date, time, activity, and target reps, so that I can structure my workouts according to my preferences.

*Acceptance Criteria:*  
- Given I am an authenticated user,
- When I POST `/schedules/` with date, time, activity, and reps_target,
- Then the server should return 201 Created with the schedule details,
- And the schedule should be retrievable with GET `/schedules/`.


---

### 3. Auto-Generated Schedule (Guided for Novices)
As a beginner, I can auto-generate a workout schedule based on my initial baseline and goals, so that I can follow a recommended plan without guessing how to structure exercises.

*Acceptance Criteria:*  
- Given I have initial_reps recorded,
- When I POST `/schedules/auto-generate/` with goal and days,
- Then the server should return 201 Created with the computed schedule,
- And each exercise should be tailored to my baseline.

---

### 4. Session Tracking
As a user, I can start a session linked to a schedule or stand-alone, so that all my exercises are tracked, even those outside predefined schedules.

*Acceptance Criteria:*  
- Given I am an authenticated user,
- When I POST `/sessions/` with `schedule_id` (optional),
- Then a session record is created,
- And I can PATCH `/sessions/<session_id>/` to end the session with `reps_count`,
- And the session data is stored regardless of schedule linkage.

---

### 5. Feedback System
As a user, I receive AI-generated feedback based on the sessions I completed, so that I am continuously motivated and aware of my progress.

*Acceptance Criteria:*  
- Given I completed a session linked to a schedule,
- When the server processes the session,
- Then a feedback entry is created for that schedule,
- And GET `/feedbacks/<schedule_id>/` returns AI feedback including partial or full success recognition.

---

### 6. Pose Analysis
As a user, I can upload exercise images for pose analysis, so that I get visual feedback about my form.

*Acceptance Criteria:*  
- Given I am a user (authenticated or not),
- When I POST `/pose-analysis/upload/` with an image (and optional `session_id`),
- Then the server returns a processing status immediately,
- And when processing is complete, the server provides AI comments,
- And I can GET `/pose-analysis/<pose_analysis_id>/` to retrieve the result.

---

### 7. Leaderboards & Motivation
As a user, I can view my ranking and total exercise stats compared to others, so that I feel motivated to continue consistently.

*Acceptance Criteria:*  
- Given I am an authenticated user,
- When I GET `/accounts/rankings/`,
- Then the server returns a list of users sorted by level, total exercise time, and XP,
- And my personal ranking is included if a valid token is provided.

---

### 8. Experience & Level Progression
As a user, my experience points and level update based on completed schedules, so that I can see my growth and get feedback on achievements.

*Acceptance Criteria:*  
- Given I complete a schedule-linked session,
- When reps_done are compared to reps_target,
- Then XP is updated proportionally,
- And level-up occurs if XP threshold is met,
- And GET `/accounts/me/` reflects updated XP and level.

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

## 7.1. Login / Sign-up Flow
- Login via email & password  
- Automatic login within session  
- Sign-up requires name, email, password, sports, and skill level  
- Validation for mismatched passwords / invalid inputs  

## 7.2. AI Pose Analysis Flow
- Start camera session → MediaPipe detects keypoints  
- Correct posture increases repetition count  
- Incorrect posture → feedback only, no counting  
- OpenAI API provides textual coaching prompts in real-time  

## 7.3. Training Plan & Schedule Flow
- View personal schedule (calendar)  
- Create, update, delete exercise sessions  
- AI-generated schedule automatically integrates past progress  
- Sync to personal calendar for reminders  

## 7.4. Summary / Feedback
- After each session: summary of repetitions, posture accuracy, AI feedback  
- Progress visualized on profile page  
- Optionally share results with friends or social network  

## 7.5. Profile & Stats
- View username, avatar, current level, stats  
- Edit profile info, skill level, or preferred sports  
- See accumulated training data and historical AI feedback
