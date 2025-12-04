# Project: FitQuest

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
|Rev.4.0|2025-11-12|User stories detailed|
|Rev.4.1|2025-11-15|Wireframe|
|Rev.5.0|2025-11-30|Wireframe and UI updating|
|Rev.5.1|2025-12-04|Wireframe and UI minor update|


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

FitQuest differentiates itself by providing **real-time AI posture correction** and **personalized, AI-driven training plans**, focused on accuracy and immediate user feedback.

| Feature                        | Nike Training Club | Freeletics | FitQuest |
|--------------------------------|------------------|------------|----------|
| Generic workout videos          | O                | O          | X        |
| Personalized AI training plan   | X                | O          | O        |
| Real-time posture correction    | X                | X          | O        |
| Accurate repetition counting    | X                | X          | O        |
| AI feedback prompts             | X                | X          | O        |
| Schedule integration            | X                | O          | O        |

# 5. Functional Requirements

## 5.1. User Stories

### 1. Onboarding & Initial Baseline Assessment

As a new app user who wants to start exercising immediately,  
I want to try a workout and see the app’s core features before creating an account,  
So that I can experience the value of the app first and decide if I want to continue using it.

*Acceptance Criteria:*  

**Scenario 1-1: First-Time App Launch (Current Implementation)**  
- **GIVEN** I have just installed and opened the app for the first time
- **WHEN** the app launches
- **THEN** I should see the **Login screen first**
- **AND** the screen should provide two options: “Log In” and “Sign Up”
- **AND** selecting “Sign Up” should lead me to the **Camera screen** for initial reps measurement before completing registration

🟨 *Note:* This flow reflects the **current development setup**, where camera processing depends on a remote run server and cannot initialize immediately upon launch.

**Scenario 1-2: First-Time App Launch (Final Version)**  
- **GIVEN** I have just installed and opened the app for the first time
- **WHEN** the app launches
- **THEN** I should immediately see the **Camera screen** with a prompt:  
    “Let’s try your first workout! Do 10 squats.”    
- **AND** I should **not** be required to log in or sign up at this point

🟩 *Note:* This represents the **final launch experience** — true “instant try” onboarding with local session handling and token persistence.

**Scenario 2: Recording Baseline (During Sign-Up)**  
- **GIVEN** I have selected “Sign Up” and reached the **initial camera screen** to record my baseline
- **WHEN** I perform squats while the camera tracks my movements
- **THEN** the app should count and display my reps in real time (e.g., “1… 2… 3…”)
- **AND** when I complete the set (or tap “Finish”), I should see:  
    “Great! You completed [X] squats!”
- **AND** the result should be **temporarily stored locally** until my sign-up is completed

**Scenario 3: Prompt to Save Progress (During Sign-Up)**  
- **GIVEN** I have just completed my initial baseline workout during the sign-up process
- **WHEN** the workout ends
- **THEN** I should see a confirmation and motivation prompt:
    - “Amazing! You did [X] squats! 🎉”
    - “Create your account now to save your progress and start improving”
    - “If you exit now, this data won’t be saved”
- **AND** I should have options: **“Create Account”** or **“Log In.”**

**Scenario 4: Sign-Up Flow with Initial Reps**  
- **GIVEN** I am a new user who selects “Sign Up”
- **WHEN** I proceed through registration
- **THEN** I should first perform the **initial reps measurement** through the camera screen
- **AND** once I complete the workout and finish entering my information
- **THEN** the app should automatically save my baseline as my **official starting point** after successful sign-up
- **AND** I should see a confirmation message:  
    “Your baseline of [X] squats has been saved to your profile!”  

**Scenario 5: Returning User with Account (Persistent Login)**  
- **GIVEN** I already have an account and am logged in
- **WHEN** I reopen the app after closing it
- **THEN** I should be taken directly to my **dashboard**
- **AND** I should not see the camera screen or be asked to measure again
- **AND** my session should remain active unless:
    - I manually log out
    - I reinstall the app
    - My session expires (e.g., after 30 days)

**Scenario 6: Session Persistence**  
- **GIVEN** I am logged in
- **WHEN** I minimize or switch apps temporarily
- **THEN** my login session should remain active
- **AND** I should return to the same screen when I reopen the app

**Scenario 7: Log-Out Behavior**  
- **GIVEN** I am a logged-in user
- **WHEN** I manually log out
- **THEN** I should be returned to the **Login screen**
- **AND** if I close and reopen the app after logging out,  
    I should again start from the **Camera screen** (simulating a “fresh start”).  

🟪 *Developer Notes*  
**Current release constraint:** camera-based tracking runs on a remote inference server, so direct launch-to-camera is not yet possible.  
**Planned release behavior:** first-time app launch will bypass login and load the camera view instantly.  
**Session management:** token persistence should ensure returning users skip the camera view unless explicitly logged out.

---

### 2. Manual Workout Planning
As a user who likes to plan my own workouts,  
I want to create a custom workout schedule by choosing the date, time, exercise type, and my target number of reps,  
So that I can organize my fitness routine according to my personal preferences and availability.

*Acceptance Criteria:*  

**Scenario 1: Creating a New Workout Plan**  
- **GIVEN** I am logged into the app
- **WHEN** I navigate to the "Create Workout" screen and enter:
    - A future date (e.g., "November 15, 2025")
    - A specific time (e.g., "7:00 AM")
    - An exercise type (e.g., "Squat")
    - A target number of reps (e.g., "20 squats")
- **AND** I tap the "Save" button
- **THEN** the app should show a success message "Workout scheduled successfully"
- **AND** the new workout should appear in my workout calendar

**Scenario 2: Viewing My Scheduled Workouts**  
- **GIVEN** I have created at least one workout schedule
- **WHEN** I open my workout calendar or schedule list
- **THEN** I should see all my planned workouts displayed with their date, time, exercise type, and target reps
- **AND** the workouts should be sorted by date and time

**Scenario 3: Invalid Input Handling**  
- **GIVEN** I am creating a new workout
- **WHEN** I try to save without filling in required fields (date, time, exercise, or target reps)
- **THEN** the app should show an error message indicating which fields are missing
- **AND** the workout should not be saved until all required information is provided

---

### 3. AI-Powered Workout Plan Generation
As a user who wants personalized workout recommendations,  
I want to let the AI automatically generate my next workout schedule based on my past performance and current progress,  
So that I can continue improving without manually planning each workout session.  

*Acceptance Criteria:*  

**Scenario 1: Generating Next Workouts Based on History**  
- **GIVEN** I have completed multiple workout sessions over the past week (e.g., 3 squat sessions, 1 plank session)
- **WHEN** I tap "Generate My Next Workouts" or "AI Recommend"
- **THEN** the AI should analyze:
    - All my completed schedules and their completion rates
    - My current workout frequency and exercise distribution
    - My performance trends (improving, plateauing, declining)
- **AND** generate a new schedule that could be:
    - A single workout for today or tomorrow (if I work out daily)
    - Multiple workouts for the next 3-7 days (if I have a consistent pattern)
    - Balanced across exercise types I've been doing (squats, planks, push-ups)

**Scenario 2: AI Considers Completion Rate**  
- **GIVEN** I have 5 scheduled workouts in my history:  
    3 squats: completed 100%, 90%, 85%  
    2 planks: completed 50%, 60% (struggling)
- **WHEN** the AI generates my next schedule
- **THEN** it should:
    - Increase squat targets slightly (since I'm doing well)
    - Keep plank targets steady or reduce slightly (since I'm struggling)
    - Possibly suggest more plank sessions to build consistency
- **AND** show a brief explanation:  
    "I noticed you're improving at squats but finding planks challenging. Let's work on planks more this week."

**Scenario 3: First Auto-Generate (No Schedule History)**  
- **GIVEN** I am a new user who only has a baseline recorded (e.g., 10 squats)
- **AND** I have not yet created or completed any scheduled workouts
- **WHEN** I request "Generate My Workout Plan"
- **THEN** the AI should:
    - Use my baseline as the starting point
    - Generate a beginner-friendly schedule (e.g., 3 workouts for the next week)
    - Set initial targets slightly above baseline (e.g., 12 squats, 20-second plank, 5 push-ups)
- **AND** show a message: "Here's your starter plan based on your baseline. Let's build from here!"

**Scenario 4: Exercise Distribution Intelligence**  
- **GIVEN** my workout history shows:  
    Last 7 days: 5 squat sessions, 0 plank, 0 push-ups
- **WHEN** the AI generates my next schedule
- **THEN** it should suggest more variety:  
    "I see you've been focusing on squats. Let's add some planks and push-ups for balanced fitness."
- **AND** the generated schedule should include at least one plank or push-up session
- **AND** not just repeat squats every day

**Scenario 5: Adapting to User's Workout Frequency**  
- **GIVEN** my workout pattern shows I typically exercise every other day (3-4 times per week)
- **WHEN** the AI generates a schedule
- **THEN** it should NOT create daily workouts
- **AND** instead schedule workouts on alternate days matching my pattern
- **AND** if my pattern is inconsistent, it might suggest:  
    "Try working out every Monday, Wednesday, and Friday for consistency"

**Scenario 6: Progressive Overload Logic**  
- **GIVEN** I completed a squat workout yesterday with target 20, achieved 20 (100%)
- **WHEN** the AI generates my next squat workout
- **THEN** the new target should be 21-22 squats (5-10% increase)
- **AND** the AI should avoid increasing by more than 20% to prevent injury
- **AND** if I failed to meet targets in recent sessions, the AI should maintain or slightly decrease targets

**Scenario 7: Viewing Generated Schedule**  
- **GIVEN** the AI successfully generated a new workout schedule
- **WHEN** I view the result
- **THEN** I should see:
  - Each workout with date, time (suggested based on my past workout times), exercise type, and target reps
  - A brief AI explanation: "Based on your progress, here's what I recommend..."
  - Option to accept all, modify individual workouts, or regenerate
- **AND** the schedule should be automatically saved to my workout calendar upon acceptance

**Scenario 8: No Recent Activity**  
- **GIVEN** I haven't worked out in the past 14 days
- **WHEN** I request an auto-generated schedule
- **THEN** the AI should gently restart my routine:
  - Use my last known performance (not baseline, to avoid regression)
  - Set conservative targets: "Welcome back! Let's ease into it with manageable goals."
  - Suggest fewer workouts initially (e.g., 2 times this week instead of 4)

**Scenario 9: Real-Time Generation Feedback**  
- **GIVEN** I requested an auto-generated schedule
- **WHEN** the AI is processing my workout history
- **THEN** I should see a loading indicator: "Analyzing your workout history..."
- **AND** generation should complete within 3-5 seconds
- **AND** if it takes longer, show: "Hang tight, creating your personalized plan..."

---

### 4. Workout Session Recording
As a user exercising regularly,  
I want to track my workout sessions whether they're part of a planned schedule or spontaneous,  
So that all my fitness activity is recorded and contributes to my progress.  

*Acceptance Criteria:*  

**Scenario 1: Starting a Scheduled Workout**  
- **GIVEN** I have a workout scheduled for today at 7:00 AM (20 squats)
- **WHEN** I open the app and tap "Start Workout" on my scheduled session
- **THEN** the camera should activate and begin tracking my movements
- **AND** a timer should start counting the workout duration
- **AND** I should see "Scheduled Workout: 20 squats target" displayed on screen

**Scenario 2: Completing a Scheduled Workout**  
- **GIVEN** I have started a scheduled workout session
- **WHEN** I finish exercising and tap "End Workout"
- **AND** the app has counted 18 squats completed
- **THEN** the app should save the session with:
  - Actual reps completed: 18
  - Duration: [actual time taken]
  - Linked to my original schedule
- **AND** I should see a completion message "Workout saved: 18/20 squats completed"

**Scenario 3: Starting an Unscheduled Workout**  
- **GIVEN** I am logged in but have no workout scheduled for today
- **WHEN** I tap "Quick Workout" and select an exercise type (e.g., "Squats")
- **AND** I start exercising without a specific rep target
- **THEN** the app should track my session independently
- **AND** the session should still be saved and count toward my total workout statistics

**Scenario 4: Workout Session Details**  
- **GIVEN** I have completed multiple workout sessions
- **WHEN** I view my workout history
- **THEN** each session should display:
  - Date and time
  - Exercise type
  - Reps completed
  - Duration
  - Whether it was scheduled or spontaneous
  - Performance compared to target (if scheduled)

---

### 5. AI-Generated Progress Feedback
As a user who completed a workout,  
I want to receive personalized feedback from the AI,  
So that I stay motivated and understand how well I'm progressing toward my goals.  

*Acceptance Criteria:*  

**Scenario 1: Feedback After Achieving Target**  
- **GIVEN** I completed a scheduled workout with a target of 20 squats
- **WHEN** I finish the session and complete exactly 20 or more squats
- **THEN** I should immediately see encouraging feedback such as:
    - "🎉 Excellent work! You hit your target of 20 squats!"
    - "You're 5% stronger than your baseline. Keep it up!"
- **AND** the feedback should be saved and accessible later

**Scenario 2: Feedback After Partial Completion**  
- **GIVEN** I completed a scheduled workout with a target of 20 squats
- **WHEN** I finish the session but only complete 15 squats (75% of target)
- **THEN** I should receive supportive feedback such as:
    - "Great effort! You completed 15 out of 20 squats (75%)."
    - "You're building consistency. Try to reach 17 squats next time!"
- **AND** the feedback should provide a realistic next goal

**Scenario 3: Viewing Past Feedback**  
- **GIVEN** I have completed multiple workouts with feedback
- **WHEN** I navigate to my workout history and select a specific workout
- **THEN** I should be able to view the AI feedback that was generated for that session
- **AND** the feedback should include both performance metrics and motivational comments

**Scenario 4: Feedback Considers Long-term Progress**  
- **GIVEN** I have been consistently working out for 3 weeks
- **WHEN** I complete my latest workout
- **THEN** the feedback should reference my overall progress such as:
    - "You've improved by 40% since your first workout!"
    - "This is your 9th consecutive workout this month. You're building a strong habit!"

---

### 6. Exercise Form Analysis with Camera
As a user concerned about proper exercise form,  
I want to upload photos or video frames of my workout for AI analysis,  
So that I can receive feedback on my posture and technique to prevent injury and improve effectiveness.  

*Acceptance Criteria:*

**Scenario 1: Uploading Image During Workout**  
- **GIVEN** I am in the middle of a workout session
- **WHEN** I tap "Check My Form" and the app captures a photo of me performing a squat
- **THEN** the app should immediately show a message "Analyzing your form..."
- **AND** I should receive a unique reference number to check the analysis results later

**Scenario 2: Receiving Form Analysis Results**  
- **GIVEN** I uploaded an exercise image 30 seconds ago
- **WHEN** the AI completes processing the image
- **THEN** I should receive a notification "Your form analysis is ready"
- **AND** when I view the results, I should see:
    - A visual overlay on my image showing key body points (shoulders, hips, knees, ankles)
    - Specific comments like "Your knees are tracking well over your toes ✓"
    - Suggestions for improvement like "Try to keep your back straighter"
    - An overall form score (e.g., "Form Score: 85/100")

**Scenario 3: Using Form Analysis Without Active Workout**  
- **GIVEN** I want to check my form but don't have an active workout session
- **WHEN** I navigate to "Form Check" feature and upload a photo from my camera or gallery
- **THEN** the app should still process and analyze the image
- **AND** I should receive form feedback that is not linked to any specific workout session
- **AND** the analysis should still be saved in my history for future reference

**Scenario 4: Analysis Processing Delay**  
- **GIVEN** I uploaded an image for form analysis
- **WHEN** more than 2 minutes have passed and processing is still ongoing
- **THEN** I should see a status message "Still analyzing... This is taking longer than usual"
- **AND** I should receive the results via notification when completed, even if I've closed the app

---

### 7. Community Leaderboard & Rankings
As a competitive user,  
I want to see how my workout performance compares to other app users,  
So that I feel motivated to exercise more consistently and push myself harder.  

*Acceptance Criteria:*  

**Scenario 1: Viewing Global Leaderboard**  
- **GIVEN** I am logged into the app
- **WHEN** I navigate to the "Leaderboard" or "Rankings" section
- **THEN** I should see a list of top users ranked by:
    - Overall fitness level (e.g., "Level 12", "Level 15")
   - Total workout time (e.g., "45 hours", "67 hours")
   - Total experience points (e.g., "3,500 XP", "5,200 XP")
- **AND** each user entry should show their username (or anonymous ID), level, and key stats

**Scenario 2: Finding My Personal Ranking**  
- **GIVEN** I am viewing the leaderboard
- **WHEN** the leaderboard loads
- **THEN** my own profile should be highlighted or pinned to show my current position (e.g., "You are ranked #47 out of 500 users")
- **AND** I should see how many users are above and below me
- **AND** I should see what I need to achieve to move up in rank (e.g., "Complete 2 more workouts to reach Level 6 and move up")

**Scenario 3: Leaderboard Updates After Workout**  
- **GIVEN** I just completed a workout that earned me enough XP to level up
- **WHEN** I navigate to the leaderboard
- **THEN** my ranking should reflect the updated level and XP
- **AND** if my rank improved, I should see a notification like "🎉 You moved up to rank #45!"

---

### 8. Experience Points & Level Progression
As a user who loves gamification,  
I want to earn experience points and level up as I complete workouts,  
So that I feel a sense of achievement and have clear milestones to work toward.  

*Acceptance Criteria:*  

**Scenario 1: Earning XP After Workout Completion**  
- **GIVEN** I completed a scheduled workout with a target of 20 squats
- **WHEN** I finish the session and complete 20 squats (100% of target)
- **THEN** I should immediately see "+50 XP earned!" displayed on screen
- **AND** my total XP should increase from 450 to 500
- **AND** the XP gain should be shown with a visual animation or progress bar

**Scenario 2: Partial XP for Partial Completion**  
- **GIVEN** I completed a scheduled workout with a target of 20 squats
- **WHEN** I finish the session but only complete 15 squats (75% of target)
- **THEN** I should earn proportional XP (e.g., "+37 XP earned!")
- **AND** I should see a message "Complete your full target next time for maximum XP"

**Scenario 3: Leveling Up**  
- **GIVEN** I am currently Level 5 with 480 XP and need 500 XP to reach Level 6
- **WHEN** I complete a workout that earns me 30 XP (bringing my total to 510 XP)
- **THEN** I should see a special level-up celebration screen with "🎊 Level Up! You're now Level 6!"
- **AND** my profile should update to show "Level 6"
- **AND** I should see what benefits or milestones come with Level 6 (e.g., "Unlocked: Advanced Workout Plans")

**Scenario 4: Viewing XP and Level Progress**  
- **GIVEN** I am logged into the app
- **WHEN** I view my profile or dashboard
- **THEN** I should clearly see:
    - My current level (e.g., "Level 5")
    - My current XP (e.g., "480 XP")
    - XP needed for next level (e.g., "20 XP until Level 6")
    - A visual progress bar showing how close I am to leveling up

**Scenario 5: XP Calculation Transparency**  
- **GIVEN** I completed a workout
- **WHEN** I view the workout summary
- **THEN** I should see a breakdown of how XP was calculated:
    - "Base XP: 40 (for completing a scheduled workout)"
    - "Bonus XP: +10 (100% target completion)"
    - "Streak Bonus: +5 (3 consecutive days)"
    - "Total: 55 XP"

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

### Main wireframe
![My First Board2](https://github.com/user-attachments/assets/70d420ab-3345-4fb7-a1b9-93267f2f1ee2)

📧 **Login/Authentication Sequence**
![제목 없음 (1)](https://github.com/user-attachments/assets/bb32bfc8-a76f-4bf8-9682-f5c594967787)

| Screen | Description & Functionality | User Input & Actions | UI Transition (Arrow Direction) | Failure/Alternative Case Handling |
| ------ | --------------------------- | -------------------- | ------------------------------- | --------------------------------- |
| **Email Screen** | The entry point. Prompts the user to input their **email address**. | **Input:** Email address. **Action:** Press "Begin Quest" button. | $\rightarrow$ **Password Screen** (Registered) / $\rightarrow$ **Sign-Up Screen** (Non-registered) | **Unregistered Email:** The app checks the database. If the email is not found, it immediately navigates to the Sign-Up Screen. |
| **Password Screen** | (Only for **Registered Users**). Displays a "Welcome back, [User Email]!" message. Prompts the user for their password. | **Input:** Password (hidden). **Action 1:** Press "Enter the Quest" button. **Action 2:** Press "Back" icon (in the top left corner). | **Action 1:** $\rightarrow$ **Roadmap Screen.**  **Action 2:** $\rightarrow$ **Email Screen.** | **Incorrect Password:** An error message like "Incorrect password. Please try again." will be displayed. |
| **Sign-Up Screen** | (Only for **Non-registered Users**). The entered email is pre-filled/defaulted. Prompts for personal details to create a new account. | **Input:** Email (defaulted), Name, Password (must be **at least 6 characters**), Confirmation Password. **Action 1:** Press "**Continue**" button. **Action 2:** Press "**Back**" button. | **Action 1:** $\rightarrow$ **Baseline Workout Measurement Screen.** **Action 2:** $\rightarrow$ **Email Screen.** | **Password Mismatch:** If Password and Confirmation Password do not match, an error message "Passwords do not match" is displayed. **Insufficient Password Length:** If the password is less than 6 characters, an error message "Password must be at least 6 characters" is displayed. |
| **Baseline Workout Measurement Screen** | A brief transitional screen to prepare the user for an initial measurement. | **Action:** The screen waits for **10 seconds** automatically, then prompts the user to perform the required baseline exercise (e.g., squats). | $\rightarrow$ **Roadmap Screen** (after successful baseline measure) | **User Movement:** Users must stay in a proper starting position.


🏋️ **Main Workout Flow & Navigation**
![제목 없음 (3)](https://github.com/user-attachments/assets/5b8e250b-6875-4259-9bf5-b6cd8fd8ae8c)

| Screen | Description & Functionality | User Input & Actions | Notes on Functionality & Constraints |
| ------ | --------------------------- | -------------------- | ------------------------------------ |
| **Roadmap Screen** | The main landing page after login/signup. Displays a **list of scheduled workouts** organized by day/date (the user's personalized workout plan). | **Action:** Click a specific day's schedule entry. | Navigates to the **Schedule Details Screen** for that specific day.
| **Session Screen (Pre-Training)** | The screen before a workout begins. Displays the selected workout (either chosen manually or scheduled). | **Action 1 (Intent):** Press the "Begin Training" button. $\rightarrow$ This triggers the 10-second countdown. **Action 2 (During Countdown):** User can change workout or click "Cancel Training" button. | **1. Initial State:** The countdown does not start automatically upon screen entry. **2. Countdown State:** Once the countdown starts (after Action 1), the user is **blocked from moving to any other app tab/screen.** $\rightarrow$ **Session Screen (Training)** after the countdown completes. |
| **Session Screen(Traning)** | The active workout screen. Session data is saved and analyzed. AI Coach guidance, Pose visualization, Count/Duration and XP increase. | **Action 1 (Stop):** Click the "Stop Training" button (the same button used to begin). | **In-Training Constraint:** The user is blocked from moving to any other tab/screen for the duration of the session. $\rightarrow$ **Workout History/Summary Screen** (not detailed in flow, but expected). |
| **Pose selecting Screen** | The pose captured during session will pop up and this could be diretly connected to pose analysis session. If the user select the pose or picture this will leds to pose evaluation. | **Action 1 (later):** Click later button. **Action 2(Evaluate):** Click evaluate button. | **In-Training Constraint:** - |


📊 **Profile, Analysis, and History**
![제목 없음 (2)](https://github.com/user-attachments/assets/a2fbf40b-2421-4f41-84e9-6e1092a0853e)

| Screen | Description & Functionality | User Input & Actions | Notes on Functionality & Constraints |
| ------ | --------------------------- | -------------------- | ------------------------------------ |
| **Pose Screen** | A dedicated screen for users to analyze and improve their form. | **Action:** User uploads an image via an "Upload Image" button or takes a photo. | The app runs the image through the pose analysis engine and displays feedback/results. |
| **Profile & Stats Screen** | Displays the user's progress and achievements. Shows metrics like **Rank, Level, XP (Experience Points), and Total Time Exercised**. **Workout History** (Target Exercise, Count, Date, XP, etc.) is displayed directly below, requiring vertical scrolling. | **Action 1 (Ranking):** Click the "Full Rankings" button. | **Action 1:** $\rightarrow$ **Top Rankings Screen.** |
| **Top Rankings Screen** | Displays the overall user rankings (e.g., Top 100). | **Input:** Read-only viewing. | Provides a comparative view of user performance. |
