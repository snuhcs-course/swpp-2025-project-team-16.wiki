# Project: FitQuest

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
|Rev.2.7|2025-11-30|Backend DB model & API spec updated|
|Rev.2.8|2025-12-04|Frontend class diagram updated|
|Rev.2.9|2025-12-05|Backend class diagram updated|
|Rev.2.10|2025-12-07|Testing plan updated|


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
This class diagram represents the Android frontend architecture, showing the login flow via `LoginActivity` and its associated fragments, the transition to `MainActivity` with core fragments (`JourneyFragment`, `AiCoachFragment`, `PoseFragment`, `ProfileFragment`), and fragment-to-fragment navigation. Each fragment internally uses one or more view models and may incorporate managers or helper components. Functions shown are high-level abstractions summarizing key responsibilities and interactions, not necessarily mapping one-to-one to method implementations. Data models utilized across the frontend are also indicated, demonstrating the types of structured data exchanged between fragments, view models, and backend services. The diagram thus serves as a comprehensive high-level reference for both navigation flows and functional responsibilities within the frontend architecture. 

![Frontend_class_diagram drawio](https://github.com/user-attachments/assets/743f65eb-c878-428a-8588-bd0d5b46decc)

---

![AIpose_diagram](https://github.com/user-attachments/assets/9129cf28-6b73-4182-bbba-54307f10d383)


### 2.2.2. Backend Class Diagram
  
![Backend Class Diagram drawio](https://github.com/user-attachments/assets/ec52e0df-33cc-4cd5-8801-75d1a453abb2)

Link: [Gamified PT App's Backend Class Diagram](https://drive.google.com/file/d/10VoPCsR3hYAceVT62t1A6T2sr6ddwcqY/view?usp=sharing)

### 2.2.3. Database Design
#### 2.2.3.1. Overview
This database stores user information, workout schedules, sessions, daily summaries, and pose analysis data. It is designed to support both count-based and duration-based activities and track user progress, performance metrics.
 
![ER diagram](https://github.com/user-attachments/assets/822d6f0b-e01f-468d-80fc-d10bc486194e)

Link: [Gamified PT App's ER diagram](https://dbdiagram.io/d/Gamified-PT-App-6904cdb66735e11170aefc01)

#### 2.2.3.2. Core Entities and Descriptions
| Table Name | Description | Key Fields | Relationships |
| ---------- | ----------- | ---------- | ------------- |
| accounts | Stores user profiles and overall progress metrics. | id (PK), email (Unique), name, xp, level, total_time | 1:N with schedules, sessions, feedbacks, pose_analyses |
| schedules | Represents planned workouts. Tracks targets and progress towards them. | id (PK), user_id (FK), scheduled_date, activity, reps_target, reps_done, duration_target, duration_done, status | N:1 with accounts; 1:1 with feedbacks; 1:N with sessions, pose_analyses (optional) |
| sessions | Records actual workout executions. Can be linked to a schedule or performed ad-hoc. | id (PK), user_id (FK), activity, reps_count, duration, schedule_id (FK) | N:1 with accounts, schedules (optional); 1:N with pose_analyses (optional) |
| daily_summaries | Stores daily summary for all workouts of a user on a specific day | id (PK), user_id (FK), date, summary_text | N:1 with accounts (user_id, date unique per user) |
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

### 2.3.2. Backend

#### Framework
- Django (Python) + Django REST Framework
- MySQL 8.0 as the relational database
- JWT Authentication
- Deployed on GPU server via SSH tunnel (port 2204)

#### Architecture
- accounts app: authentication & user registration
- schedule app: user schedules, sessions, daily summaries
- Django ORM + REST API JSON
- PyJWT for tokens

#### API Specification
**Base URL:** `http://147.46.78.29:8004/`  
**Authentication:** JWT Bearer token required for protected endpoints

**1. Accounts**  

| Endpoint | Method | Auth | Request Body | Response | Status Codes | Description |
| -------- | ------ | ---- | ------------ | -------- | ------------ | ----------- |
| /accounts/check_email/ | POST | No | `{ "email": "user@example.com" }` | `{ "exists": true/false }` | 200 | Check if email is already registered.
| /accounts/signup/ | POST | No | `{ "email": "...", "name": "...", "password": "..." }` | `{ "message": "Signup success!", "token": "..." }` | 201, 400 | Register a new account. |
| /accounts/login/ | POST | No | `{ "email": "...", "password": "..." }` | `{ "token": "...", "name": "...", "level": 1, "xp": 10 }` | 200, 400 | Get logged-in user info & Obtain JWT tokens. |
| /accounts/update_initial_reps/ | PATCH | Yes | `{ "initial_reps": 10 }` | `{ "message": "Initial reps saved successfully", "initial_reps": 10 }` | 200 | Update the initial exercise reps. |
| /accounts/rankings/ | GET | Yes | None | List of users with ranks | 200 | Get user rankings by level, total XP. |
| /accounts/ | GET | Yes | None | User profile info | 200 | Retrieve current user's profile including rank. |

**2. Schedules**  

| Endpoint | Method | Auth | Request Body | Response | Status Codes | Description |
| -------- | ------ | ---- | ------------ | -------- | ------------ | ----------- |
| /schedules/ | GET | Yes | None | List of schedule objects | 200 | Retrieve all schedules for the user. Optional query param: `status`. |
| /schedules/auto-generate/ | POST | Yes | None | `{ "created_count": int, "dates_generated": list[str], "errors": list[dict] }` | 201 | AI-powered auto-generation of schedules. Returns created count, generated dates, and any errors. |
| /schedules/mark-missed/ | POST | Yes | None | `{ "detail": "Missed schedules processed" }` or `{ "error": str }` | 200, 500 | Mark past schedules as missed. Returns detail on success, error on failure. |

**3. Sessions**  

| Endpoint | Method | Auth | Request Body | Response | Status Codes | Description |
| -------- | ------ | ---- | ------------ | -------- | ------------ | ----------- |
| /sessions/ | GET | Yes | None | List of session objects | 200 | Retrieve all sessions for the user. |
| /sessions/start/ | POST | Yes | `{ "activity": str, "schedule_id": int (optional) }` | Session object | 201, 400 | Start a session. Returns the created session with ID. |
| /sessions/<session_id>/end/ | PATCH | Yes | `{ "reps_count": int (optional), "duration": int (seconds, optional), "session_duration_seconds": float }` | Session object with updated fields | 200, 400, 404 | End a session. Updates session fields, user XP, total time, last session time, and schedule status. |

**4. Daily Summaries**  

| Endpoint | Method | Auth | Request Body | Response | Status Codes | Description |
| -------- | ------ | ---- | ------------ | -------- | ------------ | ----------- |
| /daily-summaries/ | GET | Yes | None | List of daily summary objects | 200 | Retrieve all daily summaries for the user. |
| /daily-summaries/auto-generate/ | POST | Yes | None | If new summaries generated: `{ "message": "Daily summaries generated successfully.", "count": int }`  If no new summaries: `{ "message": "No new daily summaries needed." }`  On API error: `{ "error": str }` | 201, 200, 502, 503, 500 | AI-powered auto-generation of daily summaries. |

**5. Pose Analysis**  
| Endpoint | Method | Auth | Request Body | Response | Status Codes | Description |
| -------- | ------ | ---- | ------------ | -------- | ------------ | ----------- |
| /pose-analysis/evaluate_posture/ | POST | Yes | `{ "image_base64": ..., "category": "squat", "schedule_id": int (optional), "session_id": int (optional) }` | `{ "id": 101, "good_points": "...", "improvement_points": "...", "improvement_methods": "..." }` | 201, 400, 500 | Upload image for pose analysis. |

- Date format: ```YYYY-MM-DD```; time format: ```HH:MM:SS```
- All authenticated endpoints require ```Authorization: Bearer <token>```

Link: [Postman Collection](https://thoner-team16.postman.co/workspace/Team16~b1f67106-fb88-4589-81ba-82b0c2388639/collection/48567760-80b27f25-4ebb-445a-ac9c-5aff701ddfd5?action=share&source=collection_link&creator=48567760)

---

# 3. Testing plan
- Our system is designed based on the MVVM architecture.
- Accordingly, we target testing coverage for Fragments (View) and ViewModels in Android Studio, as well as Models and APIs in Django.

## 3.1 Frontend Test
- On 2025‑11‑16, unit tests for ViewModels in Android Studio were implemented, achieving 86% line coverage and 83% method coverage.
- Subsequently, integration tests were added in Android Studio, but they did not provide coverage metrics.
- To address this, the Jacoco tool was introduced; however, coverage reporting was not supported on Windows OS.
- Therefore, the testing process was divided into two steps: execution on real devices and coverage reporting within the CI pipeline.


### 3.1.1 Setup Environment
- In order to support the build process, the necessary Gradle configuration must be defined in build.gradle.kts.
```
plugins{
    id("jacoco")
}
android{
    buildTypes{
        getByName("debug") {
            isTestCoverageEnabled=true
        }
    }
    // 실제 test
    tasks.register<JacocoReport>("jacocoAndroidTestReport") {
        dependsOn(":app:connectedDebugAndroidTest")

        reports {
            xml.required.set(true)
            html.required.set(true)
        }

        val fileFilter = listOf(
            "**/R.class",
            "**/R$*.class",
            "**/BuildConfig.*",
            "**/Manifest*.*",
            "**/*Test*.*"
        )

        
        val kotlinDebugTree = fileTree("${project(":app").buildDir}/tmp/kotlin-classes/debug") {
            exclude(fileFilter)
        }
        val javaDebugTree = fileTree("${project(":app").buildDir}/intermediates/javac/debug/classes") {
            exclude(fileFilter)
        }


        val mainSrc = "${project(":app").projectDir}/src/main/java"

        sourceDirectories.setFrom(files(mainSrc))
        classDirectories.setFrom(files(kotlinDebugTree, javaDebugTree))

        
        executionData.setFrom(fileTree("${project(":app").buildDir}/outputs/code_coverage/debugAndroidTest/connected/SM-S918N - 13") {
            include("coverage.ec")
        })
    }
    // .ec 파일을 통해 리포트 생성
    tasks.register<JacocoReport>("pixel6DebugAndroidTestCoverage") {
        reports {
            xml.required.set(true)
            html.required.set(true)
        }

        val fileFilter = listOf(
            "**/R.class",
            "**/R$*.class",
            "**/BuildConfig.*",
            "**/Manifest*.*",
            "**/*Test*.*"
        )

        
        val kotlinDebugTree = fileTree("${project(":app").buildDir}/tmp/kotlin-classes/debug") {
            exclude(fileFilter)
        }
        val javaDebugTree = fileTree("${project(":app").buildDir}/intermediates/javac/debug/compileDebugJavaWithJavac/classes") {
            exclude(fileFilter)
        }


        val mainSrc = "${project(":app").projectDir}/src/main/java"

        sourceDirectories.setFrom(files(mainSrc))
        classDirectories.setFrom(files(kotlinDebugTree, javaDebugTree))

        
        executionData.setFrom(fileTree(rootProject.projectDir) {
            include("**/coverage.ec")
        })

    }
}
```

### 3.2.2 Run test
- for running test, use this gradle command.
```
./gradlew jacocoAndroidTestReport
```
- for making report, use this gradle command.
```
./gradlew pixel6DebugAndroidTestCoverage
```

### 3.2.3 Test Result

![테스트 결과](https://github.com/snuhcs-course/swpp-2025-project-team-16/blob/main/docs/images/integration_test_coverage.png)

- Our objective was to achieve 80% coverage in integration testing.
- To reach this goal, we conducted exercises such as squats, planks, and lunges on real devices.
- Detailed information is available in the docs/results directory, where the generated HTML reports are stored.

## 3.2 Backend Test
- Backend testing was performed using pytest, aligned with the Python‑based backend server architecture.

### 3.2.1 Setup environment
```
pip install pytest pytest-django pytest-cov
```
### 3.2.2 Run test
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

### 3.2.3 Test Result
```
========================================================== tests coverage ===========================================================
_________________________________________ coverage: platform linux, python 3.10.19-final-0 __________________________________________

Name                                                                                  Stmts   Miss  Cover
---------------------------------------------------------------------------------------------------------
accounts/__init__.py                                                                      0      0   100%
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
pose/models.py                                                                           14      0   100%
pose/serializers.py                                                                       7      0   100%
pose/tests/test_pose_views.py                                                            53      0   100%
pose/urls.py                                                                              3      0   100%
pose/views.py                                                                            91     46    49%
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
schedule/views.py                                                                       185     47    75%
sportify/__init__.py                                                                      2      0   100%
sportify/celery.py                                                                        8      0   100%
sportify/settings.py                                                                     37      0   100%
sportify/urls.py                                                                          3      0   100%
sportify/wsgi.py                                                                          4      4     0%
tests/test_integration_schedules.py                                                       3      0   100%
---------------------------------------------------------------------------------------------------------
TOTAL                                                                                  1180    160    86%
Coverage HTML written to dir htmlcov
======================================================== 36 passed in 26.61s ========================================================
```

---