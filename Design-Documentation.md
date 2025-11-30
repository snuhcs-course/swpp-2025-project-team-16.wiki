# Project: Sportify

## Table of contents
* [1. Document Revision History](#1-document-revision-history)
* [2. System Design](#2-system-design)
  * [2.1. System Architecture](#21-system-architecture)
    * [2.1.1. High-Level Architecture](#211-high-level-architecture)
    * [2.1.2. Component Description and Design Patterns](#212-component-description-and-design-patterns)
    * [2.1.3. Key Feature Data Flows and Latency](#213-key-feature-data-flows-and-latency)
  * [2.2. Class Diagrams and Data Models](#22-class-diagrams-and-data-models)
    * [2.2.1. Frontend Class Diagram](#221-frontend-class-diagram)
    * [2.2.2. Backend Class Diagram](#222-backend-class-diagram)
    * [2.2.3. Database Design](#223-database-design)
  * [2.3. Implementation Details](#23-implementation-details)
    * [2.3.1. Frontend](#231-frontend)
    * [2.3.2. Backend](#232-backend)
* [3. Testing plan](#3-testing-plan)
  * [3.1. Development Testing](#31-development-testing)
    * [3.1.1. Frontend Test](#311-frontend-test)
    * [3.1.2. Backend Test](#312-backend-test)

# 1. Document Revision History

|Version|Date|Description|
|-------|----|-----------|
|Rev.1.0|2025-09-29|Initial Version| 
|Rev.1.1|2025-10-04|Initial contents applied|
|Rev.1.2|2025-10-05|Supplementary contents applied|
|Rev.1.3|2025-10-17|Class diagram updated|
|Rev.2.0|2025-10-17|System architecture initialize|
|Rev.2.1|2025-10-19|System architecture modified|
|Rev.2.2|2025-10-19|System architecture detailed add|
|Rev.2.3|2025-11-02|Testing Plan add|
|Rev.2.4|2025-11-15|Backend & Frontend for Gamified PT App|
|Rev.2.5|2025-11-16|Testing Plan modify|
|Rev.2.6|2025-11-23|Backend Test added|


# 2. System Design

## 2.1. System Architecture

### 2.1.1. High-Level Architecture

The Gamified PT App is designed to provide users with a comprehensive personal training experience through a mobile application, featuring real-time pose correction, AI-driven feedback, automated schedule generation, and gamified elements.

The system utilizes a Client-Server Architecture to balance the need for low-latency, real-time feedback with the computational demands of advanced AI analysis and scheduling. The Android client adheres to the MVVM (Model-View-ViewModel) pattern for maintainable, testable code, clearly separating the user interface from the business logic.

![system_architecture_height_balanced](https://github.com/user-attachments/assets/69669e24-73c7-46c3-8dc4-4ef5841dcdf6)

**Key Components in the Diagram:**  
1. **Client (Android App)**
2. **Backend Server (Django)**
3. **Remote Database (MySQL)**
4. **On-Device Pose Estimation (MediaPipe)**
5. **Backend Pose Analysis (Pose VLM Model)**
6. **External Intelligence (OpenAI API)**


### 2.1.2. Component Description and Design Patterns

| Component | Role & Function | Architectural Pattern | Location |
| --------- | --------------- | --------------------- | -------- |
| Android App | User Interface, Real-Time Feedback, API Requests, On-Device Processing. | MVVM (Model-View-ViewModel) | Client Device |
| Django Server | Business Logic, Data Management, External API Orchestration (VLM, OpenAI), Endpoint Management. | Multi-Tier/Client-Server | Remote Server |
|MySQL DB | Persistent Storage for User Profiles, Workout History, and Generated Schedules. | - | Remote Server (Co-located with Django) |


### 2.1.3. Key Feature Data Flows and Latency

| Feature | Core Process Flow | Latency Characteristic | Primary Libraries |
| ------- | ----------------- | ---------------------- | ----------------- |
| Real-Time Correction & Counting | Camera Input $\to$ MediaPipe (On-Device) $\to$ UI Feedback | Low Latency (Real-Time) | MediaPipe |
| Advanced Pose Analysis | Photo Upload $\to$ Django $\to$ Pose VLM (Joints) $\to$ OpenAI API (Feedback) $\to$ Client | High Latency (Multi-hop API Call) | Pose VLM, OpenAI API |
| Automated Schedule Generation | Client Request $\to$ Django (History Check) $\to$ OpenAI API (Schedule Request) $\to$ Client | Moderate Latency (API Call) | OpenAI API |

---

## 2.2. Class Diagrams and Data Models

### 2.2.1. Frontend Class Diagram
The system follows an **MVVM architecture** on Android.  
It is composed of three main layers: **UI (Activity/Fragment)**, **ViewModel**, and **Model**.  
External libraries are integrated for AI posture correction.  

![Gamified_PT_App_Frontend_Class_Diagram](https://github.com/user-attachments/assets/044ce0ba-fdd0-44ca-b452-bc2f790661de)

![AIpose_diagram](images/AIpose_diagram.png)

### 2.2.2. Backend Class Diagram
![Gamified_PT_App drawio](https://github.com/user-attachments/assets/835b5563-ce48-43ba-8352-066bdf2387d4)  
Link: [Gamified PT App's Backend Class Diagram](https://drive.google.com/file/d/1KSFtdMrkkE2EDeEgCG3yCgKJN2rtHL18/view?usp=sharing)

### 2.2.3. Database Design
#### 2.2.3.1. Overview
This database stores user information, workout schedules, sessions, feedback, and pose analysis data. It is designed to support both count-based and duration-based activities and track user progress, performance metrics.

![Gamified PT App](https://github.com/user-attachments/assets/437366f8-5d5f-4a51-9caa-b9a4f3a6e7cf)  
Link: [Gamified PT App's ER diagram](https://dbdiagram.io/d/Gamified-PT-App-6904cdb66735e11170aefc01)

#### 2.2.3.2. Core Entities and Descriptions
| Table Name | Description | Key Fields | Relationships |
| ---------- | ----------- | ---------- | ------------- |
| accounts | Stores user profiles and overall progress metrics. | id (PK), email (Unique), name, xp, level, total_time | 1:N with schedules, sessions, feedbacks, pose_analyses |
| schedules | Represents planned workouts. Tracks targets and progress towards them. | id (PK), user_id (FK), scheduled_date, activity, reps_target, reps_done, duration_target, duration_done, status | N:1 with accounts; 1:1 with feedbacks; 1:N with sessions, pose_analyses (optional) |
| sessions | Records actual workout executions. Can be linked to a schedule or performed ad-hoc. | id (PK), user_id (FK), activity, reps_count, duration, schedule_id (FK) | N:1 with accounts, schedules (optional); 1:N with pose_analyses (optional) |
| feedbacks | Stores summary feedback provided for completed schedules. | id (PK), user_id (FK), schedule_id (FK, Unique), summary_text | 1:1 with schedules |
| pose_analyses | Detailed records of pose data, including images, technical data, and AI comments. | id (PK), user_id (FK), session_id (FK), schedule_id (FK), image_url, pose_data, ai_comment | N:1 with accounts, sessions (optional), schedules (optional) |

**Activity Type:** The `activity` field uses an enumeration that currently includes: `squat`, `plank`, and `lunge`.

#### 2.2.3.3. Activity-Specific Tracking Rules
The design incorporates rules to ensure the correct performance metric fields are populated based on the activity type.

##### 2.2.3.3.1. Activity Typing and Mutual Exclusivity
The system supports two distinct measurement types:
- Count-based activities (e.g., `squat`, `lunge`): Performance is measured by repetitions.
    - In schedules: `reps_target` / `reps_done` are mandatory.
    - In sessions: `reps_count` is mandatory.
    - Duration fields (`duration_target`, `duration_done`, `duration`) are set to `0` or `NULL`.
- Duration-based activities (e.g., `plank`): Performance is measured by time (seconds).
    - In schedules: `duration_target` / `duration_done` are mandatory.
    - In sessions: `duration` is mandatory.
    - Reps fields (`reps_target`, `reps_done`, `reps_count`) are set to `0` or `NULL`.

##### 2.2.3.3.2. Schedule Status Management
The status field in the schedules table tracks the progress of a planned workout.  
The possible states are: `planned`, `completed`, `partial`, `missed`
- **Schedule Update Logic:**  
A session linked to a schedule updates the schedule's progress only if the recorded performance is non-zero:  
    - If a scheduled session records 0 repetitions or 0 duration, the linked schedule entry is not updated. The schedule's status remains as planned (or its current status), allowing the user to attempt the workout again until a non-zero session is successfully recorded or the schedule is marked as missed.

---

## 2.3. Implementation Details

### 2.3.1. Frontend

#### 2.3.1.1. Coaching Session State Management and Navigation Control

This is the most critical part of the application's state, directly impacting user experience and stability.

- **Global Session Lock (Bottom Navigation Bar Lock):**
    - The `AiCoachViewModel` maintains the `sessionActive` LiveData, which **consolidates** the `_sessionPreparing` (during countdown) and `_isTraining` (during workout) states.
    - The `MainActivity` observes this `sessionActive` flag. When the value is `true`, it `disables (locks)` the Bottom Navigation Bar. This serves as a crucial **UX safeguard** to prevent users from accidentally exiting the session and interrupting the workout or data tracking.

- **Session Start Lifecycle:**
    1. The user taps 'Begin Training' $\rightarrow$ `AiCoachFragment` calls `startCountdownThenBegin()`.
    2. `coachViewModel.setSessionPreparing(true)` is called $\rightarrow$ **Navigation Lock is initiated.**
    3. After the 10-second countdown, the `onFinish()` method calls `beginWorkout()`.
    4. `coachViewModel.beginTraining()` is called (sends a Start Session API request to the server).
    5. Upon successful API response $\rightarrow$ `_sessionPreparing.value = false` and `_isTraining.value = true` are set $\rightarrow$ **Training state begins and camera analysis is bound.**

#### 2.3.1.2. Pose Estimation and Counter Logic

This section defines the core mechanics of the real-time coaching feature, demanding high accuracy and responsiveness.

- **Camera and Analysis Binding (CameraX):**
    - The `AiCoachFragment` uses **CameraX** to manage the camera preview and image analysis (`ImageAnalysis`).
    - `bindCameraUseCases(includeAnalyzer = true)` is only called when `isTraining == true` to activate `ImageAnalysis`. This analysis is then delegated to the `PoseLandmarkerHelper` to perform pose detection on a **background executor thread** to maintain performance.

- **Dynamic Counter Instantiation:**
    - During `beginWorkout()`, a specific counter class (e.g., `SquatCounter`, `PlankTimer`, or `LungeCounter`), which inherits from `BaseCounter`, is **dynamically instantiated** based on the `selectedExercise` key.
    - For duration-based exercises like "plank," the fragment and ViewModel implement separate logic to track and display `SECONDS` instead of Reps, using the `PlankTimer` class.

- **Tracking Lock State Machine (FSM):**
    - A visibility-based FSM ensures the counting logic only runs when the user is properly positioned.
    - The system checks if at least `LOWER_REQUIRED` **(5 out of 6)** lower body landmarks (hips, knees, ankles) are within the frame and have a visibility score above `VIS_THRESH` **(0.95f)**.
    - If the visibility is poor for a sustained period (`BAD_VIS_LIMIT`), the state switches to `trackingLocked = true`, displaying a **"STEP BACK"** message to the user, thereby preventing inaccurate rep counting.

#### 2.3.1.3. Schedule UI Integration and Highlighting

Implementation details for efficiently displaying user goals and system-generated schedules in the `ScheduleFragment`.

- **Schedule Locking in Coach Fragment:**
    - When the `AiCoachFragment` is launched via a scheduled item (i.e., `scheduleId` is not null), the exercise selection spinner (`spinnerExercise`) is **disabled and locked** to the activity defined in the schedule. This enforces the completion of the planned workout.
    - The `updateTargetUi()` function displays the exact target (Reps/Duration) specified in the schedule, providing a clear goal context.

- **New Schedule Highlighting:**
    - Upon successful `autoGenerateSchedules()` call, the `ScheduleViewModel` publishes the IDs of the newly created schedules to the `newlyGeneratedIds` LiveData.
    - The `ScheduleAdapter` observes this set of IDs. It changes the **card background and stroke color** of the corresponding list items to visually highlight them for the user (e.g., using `R.color.cyan`). The ViewModel includes a built-in delay (5 seconds) to automatically clear this highlight state for a better UX.

### 2.3.2. Backend

#### Framework
- Django (Python) + Django REST Framework
- MySQL 8.0 as the relational database
- JWT Authentication
- Deployed on GPU server via SSH tunnel (port 2204)

#### Architecture
- accounts app: authentication & user registration
- schedule app: user schedules, sessions, feedbacks
- Django ORM + REST API JSON
- PyJWT for tokens

|Module | Responsibility|
|-- | --|
|accounts/models.py | Defines Account model extending AbstractBaseUser |
|accounts/views.py | Handles signup, login, and email verification APIs |
|schedule/models.py | Defines Schedule, Session, Feedback, and related status models |
|schedule/views.py | Implements authenticated CRUD operations for user-specific workouts |
|urls.py | Registers API routes under /api/accounts/ and /schedule/|

#### API Specification
**Base URL:** `http://147.46.78.29/api/v1`  
**Authentication:** JWT Bearer token required for protected endpoints



**1. Accounts**  
| Endpoint | Method | Auth | Request Body | Response | Status Codes | Description |
| -------- | ------ | ---- | ------------ | -------- | ------------ | ----------- |
| /accounts/check_email/ | POST | No | ```{ "email": "user@example.com" }``` | ```{ "exists": true/false }``` | 200 | Check if email is already registered. |
| /accounts/signup/ | POST | No | ```{ "email": "...", "name": "...", "password": "..." }``` | ```{ "message": "Signup success!", "token": "..." }```  | 201, 400 | Register a new account. |
| /accounts/login/ | POST | No | ```{ "email": "...", "password": "..." }``` | ```{ "token": "...", "name": "...", "level": 1, "xp": 10 }``` | 200, 400, 401 | Get logged-in user info & Obtain JWT tokens. |
| /accounts/update_initial_reps/ | PATCH | Yes | ```{ "initial_reps": 10 }``` | ```{ "message": "Initial reps saved successfully", "initial_reps": 10 }``` | 200, 400 | Set initial exercise reps (used once). |
| /accounts/rankings/ | GET | Yes | None | List of users with ranks | 200 | Get user rankings by level, total time, XP. |

**2. Schedules**  
| Endpoint | Method | Auth | Request Body | Response | Status Codes | Description |
| -------- | ------ | ---- | ------------ | -------- | ------------ | ----------- |
| /schedules/ | GET | Yes | None | List of schedule objects | 200 | Retrieve all schedules for the user. Optional query param: `status`.
| /schedules/ | POST | Yes | ```{ "scheduled_date": "2025-11-02", "start_time": "07:00:00", "end_time": "07:30:00", "activity": "squat", "reps_target": 20 }``` | Created schedule object | 201, 400 | Create a schedule manually. |
| /schedules/<schedule_id>/ | PATCH | Yes | Partial schedule fields | Updated schedule object | 200, 400, 404 | Update schedule fields (partial allowed). |
| /schedules/<schedule_id>/ | DELETE | Yes | None | ```{ "message": "Schedule deleted successfully" }``` | 200, 404 | Delete a schedule. |
| /schedules/auto-generate/ | POST | Yes | None | List of created schedules | 201, 500, 503 | AI-powered auto-generation of schedules. |

**3. Sessions**  
| Endpoint | Method | Auth | Request Body | Response | Status Codes | Description |
| -------- | ------ | ---- | ------------ | -------- | ------------ | ----------- |
| /sessions/start/ | POST | Yes | ```{ "activity": "squat", "schedule_id": 1 (optional) }``` | Created session object | 201, 400 | Start a session. Returns session with ID. |
| /sessions/<session_id>/end/ | PATCH | Yes | ```{ "reps_count": 20 }``` | Updated session object, XP added, feedback generated if linked to schedule | 200, 400, 404 | End a session, update reps/duration, auto-generate feedback. |
| /sessions/ | GET | Yes | None | List of session objects | 200 | Retrieve all sessions for the user. |
| /sessions/<session_id>/pose-analyses/ | GET | Yes | None | List of pose analyses for the session | 200, 404 | Retrieve all pose analyses for a session. |


**4. Feedbacks**  
| Endpoint | Method | Auth | Request Body | Response | Status Codes | Description |
| -------- | ------ | ---- | ------------ | -------- | ------------ | ----------- |
| /feedbacks/<schedule_id>/ | GET | Yes | None | Feedback object | 200, 404 | Retrieve feedback for a specific schedule.

**5. Pose Analysis**  
| Endpoint | Method | Auth | Request Body | Response | Status Codes | Description |
| -------- | ------ | ---- | ------------ | -------- | ------------ | ----------- |
| /pose-analysis/upload/ | POST | Yes | Form-data: image file, optional session_id or schedule_id | { "id": 101, "status": "processing", "ai_comment": null } | 201, 400 | Upload image for pose analysis. |
| /pose-analysis/<pose_analysis_id>/ | GET | Yes | None | Pose analysis result object | 200, 404 | Retrieve result of a specific pose analysis. |

- Date format: ```YYYY-MM-DD```; time format: ```HH:MM:SS```
- All authenticated endpoints require ```Authorization: Bearer <token>```
- Feedback is auto-generated when sessions are linked to schedules
- AI-generated schedules are limited in number to avoid user overload

Link: [Postman Collection](https://thoner-team16.postman.co/workspace/Team16~b1f67106-fb88-4589-81ba-82b0c2388639/collection/48567760-80b27f25-4ebb-445a-ac9c-5aff701ddfd5?action=share&source=collection_link&creator=48567760)

---

# 3. Testing plan

## 3.1. Development Test
- our system follows MVVM architecture
- so we aim at testing coverage with Fragments(View), ViewModel in Android Studio and testing coverage with Model & API in backend

### 3.1.1. Frontend Test
- In 2025-11-16, unit tests for viewmodels in Android Studio were implemented, with Coverage 86% Line Coverage & 83% Method Coverage.
- In iter5, we will finish integration Test then we can increase coverage with Fragments.
- ![test coverage](https://github.com/snuhcs-course/swpp-2025-project-team-16/blob/iteration-4-demo/docs/images/unit_test_coverage.png)

### 3.1.2. Backend Test
- Setup environment
```
pip install pytest pytest-django pytest-cov
```
- Run test
```
pytest
```
Optionally,
- add `--cov` to check coverage (limited for files imported by test, if you want to check the real coverage use `--cov=.`)
- add `--cov-report=html` to make report
- add `--cov-report=term` to view summary in terminal

e.g.
```
pytest --cov=. --cov-report=term --cov-report=html
```

- Test Result
```
========================================================== tests coverage ===========================================================
_________________________________________ coverage: platform linux, python 3.10.19-final-0 __________________________________________

Name                                                                                  Stmts   Miss  Cover
---------------------------------------------------------------------------------------------------------
accounts/__init__.py                                                                      0      0   100%
accounts/management/__init__.py                                                           0      0   100%
accounts/management/commands/__init__.py                                                  0      0   100%
accounts/management/commands/seed_fake_data.py                                           49     49     0%
accounts/migrations/0001_initial.py                                                       5      0   100%
accounts/migrations/__init__.py                                                           0      0   100%
accounts/models.py                                                                       34      2    94%
accounts/serializers.py                                                                  10      0   100%
accounts/tests/test_accounts_models.py                                                   14      0   100%
accounts/tests/test_accounts_views.py                                                    53      0   100%
accounts/urls.py                                                                          3      0   100%
accounts/views.py                                                                        75      1    99%
conftest.py                                                                              14      0   100%
factories/schedule_factory.py                                                            30      0   100%
factories/user_factory.py                                                                15      1    93%
manage.py                                                                                11     11     0%
pose/__init__.py                                                                          0      0   100%
pose/migrations/0001_initial.py                                                           7      0   100%
pose/migrations/__init__.py                                                               0      0   100%
pose/models.py                                                                           12      0   100%
pose/serializers.py                                                                      18      2    89%
pose/tests.py                                                                             1      1     0%
pose/tests/test_pose_views.py                                                            57      0   100%
pose/urls.py                                                                              3      0   100%
pose/views.py                                                                            94     46    51%
schedule/__init__.py                                                                      0      0   100%
schedule/migrations/0001_initial.py                                                       8      0   100%
schedule/migrations/0002_alter_schedule_activity_alter_session_activity_and_more.py       5      0   100%
schedule/migrations/0003_alter_feedback_summary_text.py                                   4      0   100%
schedule/migrations/0004_dailysummary.py                                                  6      0   100%
schedule/migrations/__init__.py                                                           0      0   100%
schedule/models.py                                                                       72      7    90%
schedule/serializers.py                                                                  52      4    92%
schedule/services/daily_summary_ai_service.py                                            80     33    59%
schedule/services/schedule_ai_service.py                                                 45      2    96%
schedule/tasks.py                                                                        23      2    91%
schedule/tests/test_daily_summary_ai_service.py                                          46      0   100%
schedule/tests/test_schedule_ai_service.py                                               44      0   100%
schedule/tests/test_schedule_models.py                                                   16      0   100%
schedule/tests/test_schedule_tasks.py                                                    16      0   100%
schedule/tests/test_schedule_views.py                                                    79      0   100%
schedule/urls.py                                                                          3      0   100%
schedule/views.py                                                                       187     48    74%
sportify/__init__.py                                                                      2      0   100%
sportify/celery.py                                                                        8      0   100%
sportify/settings.py                                                                     35      0   100%
sportify/urls.py                                                                          3      0   100%
sportify/wsgi.py                                                                          4      4     0%
tests/test_integration_schedules.py                                                       3      0   100%
---------------------------------------------------------------------------------------------------------
TOTAL                                                                                  1246    213    83%
Coverage HTML written to dir htmlcov
======================================================== 39 passed in 25.49s ========================================================
```

---