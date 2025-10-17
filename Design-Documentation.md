# Project: Sportify

## Table of contents
* [1. Document Revision History](#1-document-revision-history)

* [2. System Design](#2-system-design)
> * [2.1 System Architecture](#21-system-architecture) 
> * [2.2 Class Diagrams](#22-class-diagrams) 
> * [2.3 Implementation Details](#23-implementation-details)

* [3. Testing plan](#3-testing-plan) (Upcoming)

# 1. Document Revision History

|Version|Date|Description|
|-------|----|-----------|
|Rev.1.0|2025-09-29|Initial Version| 
|Rev.1.1|2025-10-04|Initial contents applied|
|Rev.1.2|2025-10-05|Supplementary contents applied|
|Rev.1.3|2025-10-17|Class diagram updated|

# 2. System Design

## 2.1 System Architecture


---

## 2.2 Class Diagrams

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

---

## 2.3 Implementation Details
### 2.3.1. Fontend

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

### 2.3.3 **API Endpoints**

---

# 3. Testing plan

(Upcoming)
```

---