# Project: Sportify

## Table of contents
* [1. Document Revision History](#1-document-revision-history)

* [2. System Design](#2-system-design)
> * [2.1. System Architecture](#21-system-architecture) 
> * [2.2. Class Diagrams](#22-class-diagrams) 
> * [2.3. Implementation Details](#23-implementation-details)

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

## 2.2. Class Diagrams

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

- **Future Database (Optional)**  
  - `User(id, name, email, password, level)`  
  - `Sport(id, name, level, progress)`  
  - `TrainingPlan(id, userId, date, exercises)`  
  - `ShoppingItem(id, name, category, price, link)`


### 2.3.2. Backend

#### Framework

- Django (Python) + Django REST Framework
- MySQL 8.0 as the relational database.
- Authentication via JWT tokens.
- Deployed on local GPU server accessible via SSH tunnel (port 2204).

#### Architecture

- accounts app handles authentication and user registration.
- schedule app manages user-specific schedules, sessions, and sports.
- Django ORM used for all data access; REST API endpoints return JSON responses.
- PyJWT library provides secure, expiring tokens for authentication.

|Module | Responsibility|
|-- | --|
|accounts/models.py | Defines Account model extending AbstractBaseUser|
|accounts/views.py | Handles signup, login, and email verification APIs|
|schedule/models.py | Defines Schedule, Session, Sport, and related status models|
|schedule/views.py | Implements authenticated CRUD operations for user-specific schedules|
|urls.py | Registers API routes under /api/accounts/ and /schedule/|


### 2.3.3. **API Endpoints**
(pose part api is not yet implemented)
|Method | Endpoint | Description | Auth | Request Body | Response|
|-- | -- | -- | -- | -- | --|
|POST | /api/accounts/check_email/ | Check if an email exists | ❌ | { "email": "user@example.com" } | { "exists": true/false }|
|POST | /api/accounts/signup/ | Register new user | ❌ | { "name": "...", "email": "...", "password": "..." } | { "message": "Signup success" }|
|POST | /api/accounts/login/ | Login and receive JWT | ❌ | { "email": "...", "password": "..." } | { "token": "...", "name": "..." }|
|GET | /schedule/ | Fetch schedules of logged-in user | ✅ | – | [ { "id": 1, "name": "드라이버 연습", "date": "2025-10-18", ... } ]|
|POST | /schedule/ | Create a new schedule | ✅ | { "sessionId": 3, "date": "2025-10-18", "startTime": "09:00:00", "endTime": "10:30:00" } | { "message": "Schedule created successfully" }|
|DELETE | /schedule/?id= | Delete a schedule | ✅ | – | { "message": "Schedule deleted successfully" }|
|POST | /pose/upload/ | Upload raw landmark data from on-device model for optional logging or analysis | ✅ | { "userId": 3, "exerciseType": "pushup", "landmarks": [ { "x": 0.52, "y": 0.73, "z": -0.14 }, ... ] } | { "message": "Pose data received" }|
|POST | /pose/evaluate/ | Evaluate correctness of a single frame or sequence (server-side optional) | ✅ | { "exerciseType": "squat", "landmarks": [ ... ], "frameIndex": 42 } | { "score": 0.92, "feedback": "Keep your back straight" }|
|GET | /pose/models/ | Retrieve available on-device model metadata (version, size, keypoint schema) | ❌ | – | [ { "model": "PoseLandmarker", "version": "0.10.2", "keypoints": 33 } ]|
|POST | /pose/session/ | Start or update a live pose estimation session (sync with training plan) | ✅ | { "sessionId": 12, "exerciseType": "plank", "status": "start" } | { "message": "Session started", "sessionId": 12 }|
|POST | /pose/feedback/ | Send AI Coach feedback summary after session | ✅ | { "sessionId": 12, "avgScore": 0.88, "duration": 300, "reps": 20, "feedback": "Good form, slight hip drop" } | { "message": "Feedback saved" }|

#### 참고: [Postman Collection 링크](https://thoner-team16.postman.co/workspace/Team16~b1f67106-fb88-4589-81ba-82b0c2388639/collection/48567760-80b27f25-4ebb-445a-ac9c-5aff701ddfd5?action=share&source=collection_link&creator=48567760)

### 2.3.4. DB
|Table | Fields | Relationships|
|-- | -- | -- |
|accounts | id, name, email, password, date_joined | N/A|
|schedule_user | username, email, password | Legacy user table (deprecated)|
|schedule_sport | id, name, description, total_sessions | Many-to-Many with User|
|schedule_session | id, title, description, difficulty_level, length, sport_id | FK → schedule_sport|
|schedule_schedule | id, user_id, session_id, date, start_time, end_time, is_finished | FK → accounts, schedule_session|
|schedule_sportstatus | id, user_id, sport_id, proficiency_level, last_practiced | FK → accounts, schedule_sport|


#### Entity Relationships

- Account (1) — (N) Schedule
- Sport (1) — (N) Session
- User (N) — (M) Sport
- Schedule (N) — (1) Session

#### Migration Layer

- Fully synchronized via makemigrations / migrate
- All relations use explicit ForeignKey or ManyToManyField with clear related_name bindings.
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