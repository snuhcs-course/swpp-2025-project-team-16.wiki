# Project: Sportify

## Table of contents
* [1. Document Revision History](#1-document-revision-history)
* [2. System Design](#2-system-design)
  * [2.1. System Architecture](#21-system-architecture)
  * [2.2. Class Diagrams and Data Models](#22-class-diagrams-and-data-models)
    * [2.2.2. Backend Class Diagram](#222-backend-class-diagram)
    * [2.2.3. Database Design](#223-database-design)
  * [2.3. Implementation Details](#23-implementation-details)
    * [2.3.1. Frontend](#231-frontend)
    * [2.3.2. Backend](#232-backend)
* [3. Testing plan](#3-testing-plan) (Upcoming)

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
|Rev.2.4|2025-11-15|Backend detailed|


# 2. System Design

## 2.1. System Architecture

### Overview

The system consists of a **Django-based REST API server**, a **MySQL database**, and an **Android application (client)**, forming a local backend–frontend architecture. All backend logic runs on a **local GPU server**, where both the Django server and MySQL instance are executed concurrently.  Core business logic — including **user authentication, data management, and LLM integration** — is processed on the server, while the Android client communicates via RESTful APIs.

![System Diagram](images/System.png)

### System Components

| Component | Technology Stack | Role |
|------------|------------------|------|
| **Backend Server** | Django (Python) | Provides REST APIs and handles business logic |
| **Database** | MySQL | Stores user information and service data |
| **Client Application** | Android (Kotlin) | Manages user interface and client-side logic |
| **LLM API Integration** | OpenAI / Other APIs | Provides AI-generated exercise equipment recommendations and shopping tab content |
| **Pose Estimation Module** | On-device ML Model (MediaPipe, MoveNet, etc.) | Performs real-time posture recognition on the client device (no GPU required) |

---

### System Flow

####  User Authentication and Data Management
- The Android app sends signup and login requests to the Django REST API.  
- The Django server validates and stores user data in the MySQL database.  
- Session management is handled through token-based authentication (e.g., JWT).  

#### Private Schedule Management and Making GuideLine with AI
- The Android app sends making,deleting,fetching training schedule request to the Django REST API.
- The Django server works with stored sports data in the MySQL database.
- Further, for generating AI-based guideline, the Django server sends queries to an LLM API.

####  Pose Estimation (On-device)
- Real-time pose estimation is handled entirely on the Android client using MediaPipe PoseLandmarker.
- Each camera frame is processed through PoseLandmarkerHelper, returning 33 body landmarks (x, y, z).
- AiCoachFragment smooths these landmarks (smoothPose()) and forwards them to the active BaseCounter.
- Depending on the exercise type (PlankTimer, PushUpCounter, SitUpCounter, SquatCounter),
the counter’s state machine tracks repetitions or posture-hold duration.
- 2D keypoints are rendered via OverlayView, and 3D visualization uses Pose3DView.

####  Equipment Recommendation and Shopping Features
- When the user accesses the “Equipment Recommendation” tab, the Django server sends a query to an **LLM API (e.g., OpenAI)**.  
- The LLM returns recommended fitness equipment and shopping information based on user goals and activity history.  
- The Django server reformats the LLM’s response into JSON and delivers it to the Android client.  
- The Android app dynamically generates the UI based on the received data.  

####  Data Storage and Retrieval
- All user profiles, workout logs, and recommendation histories are stored in the **MySQL database**.  
- Django ORM handles CRUD (Create, Read, Update, Delete) operations.  


### Deployment & Environment

| Item | Description |
|------|--------------|
| **Server Environment** | Local GPU server (Linux, SSH accessible) |
| **Execution Method** | `python manage.py runserver 0.0.0.0:8000` (local deployment) |
| **Database** | Local MySQL instance running on the same server |
| **Model Inference** | On-device (Android), no GPU usage |
| **LLM Communication** | API key–authenticated REST requests handled by the Django server |

---

## 2.2. Class Diagrams and Data Models

### UI Flow & Classes


The system follows an **MVVM architecture** on Android.  
It is composed of three main layers: **UI (Activity/Fragment)**, **ViewModel**, and **Model**.  
External libraries are integrated for AI posture correction and shopping recommendation.  

```

[ Android App (MVVM) ]
android-studio-app/
├── app/
│   ├── src/main/
│   │   ├── java/com/aisportspt/app/
│   │   │   ├── MainActivity.kt              # 앱 메인 (BottomNavigation)
│   │   │   ├── LoginActivity.kt             # 로그인 컨테이너
│   │   │   │
│   │   │   ├── model/                       # 데이터 모델
│   │   │   │   ├── Sport.kt                 # 스포츠 데이터
│   │   │   │   └── ShoppingItem.kt          # 쇼핑 아이템 데이터
│   │   │   │
│   │   │   └── ui/
│   │   │       ├── fragments/               # 주요 화면 (Fragment 중심)
│   │   │       │   ├── SportsFragment.kt        # 🏆 스포츠 관리
│   │   │       │   ├── AiCoachFragment.kt       # 🤖 AI 코치
│   │   │       │   ├── TrainingFragment.kt      # 🏋️ 훈련 계획
│   │   │       │   ├── ShoppingFragment.kt      # 🛍 쇼핑
│   │   │       │   ├── UserFragment.kt          # 👤 사용자 프로필
│   │   │       │   │
│   │   │       │   └── login/                   # 🔑 로그인/회원가입 플로우
│   │   │       │       ├── LoginEmailFragment.kt     # Step1: 이메일 입력
│   │   │       │       ├── LoginPasswordFragment.kt  # Step2: 비밀번호 입력
│   │   │       │       ├── SignupStep1Fragment.kt    # Step3-1: 기본 정보
│   │   │       │       ├── SignupStep2Fragment.kt    # Step3-2: 관심 운동
│   │   │       │       └── SignupStep3Fragment.kt    # Step3-3: 운동 수준 → MainActivity
│   │   │       │
│   │   │       ├── dialogs/                 # 다이얼로그 모음
│   │   │       │   ├── AddSessionDialogFragment.kt       # 세션 추가
│   │   │       │   ├── AddSportDialogFragment.kt         # 스포츠 추가
│   │   │       │   ├── CreateTrainingPlanDialogFragment.kt # 훈련 계획 생성
│   │   │       │   ├── ModifyDateDialogFragment.kt       # 날짜 수정
│   │   │       │   └── ModifyPlanDialogFragment.kt       # 계획 수정
│   │   │       │
│   │   │       ├── adapters/                # RecyclerView 어댑터
│   │   │       │   ├── AchievementAdapter.kt
│   │   │       │   ├── FeedbackAdapter.kt
│   │   │       │   ├── ShoppingAdapter.kt
│   │   │       │   ├── SportsAdapter.kt
│   │   │       │   └── TrainingPlanAdapter.kt
│   │   │       │
│   │   │       └── viewmodels/
│   │   │           └── MainViewModel.kt     # MVVM 데이터 관리
│   |── ...
|── ...
|-- External Libraries
|-- MediaPipe (real-time pose detection & analysis)
|-- Amazon Shopping API (fetch shopping items / recommendations)


[Server]

├── accounts
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── migrations
│   │   ├── __init__.py
│   │   ├── 0001_initial.py
│   │   └── 0002_account_groups_account_is_staff_account_is_superuser_and_more.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── manage.py
├── README.md
├── schedule
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── migrations
│   │   ├── __init__.py
│   │   ├── 0001_initial.py
│   │   └── 0002_remove_schedule_userid_remove_sport_userid_and_more.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
└── sportify
    ├── __init__.py
    ├── asgi.py
    ├── settings.py
    ├── urls.py
    └── wsgi.py

```

```

            +-------------------+
            |   LoginActivity    |
            +-------------------+
            | - handleLogin()    |
            | - startSignup()    |
            +-------------------+
                      |
                      v

+------------------------------------------+
|           Login Fragments                |
+------------------------------------------+
| LoginEmailFragment                       |
| LoginPasswordFragment                    |
| SignupStep1Fragment (basic info)         |
| SignupStep2Fragment (sports interest)    |
| SignupStep3Fragment (level)              |
+------------------------------------------+

            +-------------------+
            |   MainActivity     |
            +-------------------+
            | - bottomNav()      |
            +-------------------+
                      |
------------------------------------------------------
|           |              |             |           |
v           v              v             v           v

SportsFragment AiCoachFragment TrainingFragment ShoppingFragment UserFragment

* SportsFragment : Manage sports, show progress, AddSportDialog
* AiCoachFragment : Camera preview, MediaPipe analysis, FeedbackAdapter
* TrainingFragment : Training plan cards, Create/Modify dialogs
* ShoppingFragment : Amazon API integration, ShoppingAdapter
* UserFragment : Profile, settings


```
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

- **UI Layer**  
  - `LoginActivity` and `MainActivity` control navigation.  
  - Fragments represent core modules: Sports, AI Coach, Training, Shopping, and User Profile.  
  - DialogFragments handle CRUD operations for training sessions and plans.  

- **ViewModel Layer**  
  - `MainViewModel` stores UI state and interacts with models.  

- **Model Layer**  
  - `Sport.kt` and `ShoppingItem.kt` define data objects.  

- **External Libraries**  
  - **MediaPipe**: Provides real-time AI posture analysis through the device camera.  
  - **Amazon Shopping API**: Supplies product info and recommendations for sports equipment.  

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
our system follows MVVM architecture
so we aim at testing coverage with Fragments(View), ViewModel in Android Studio
and testing coverage with Model & API  in backend
for unit test, each individual coders write test codes.
only when testing coverage satisfied with criterion,  merge to dev branch.
so Unit test will run before merging after PM approve.
for Integration test, all participants write test code together.
Before the iteration ends, Integration test will run and finally merge to main/demo branch.

```

---