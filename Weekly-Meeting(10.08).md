# Weekly Meeting
## 2025.10.08

### Proposal
1️⃣ Build / Setup Proposal  

**Context:**  
Initial setup issues encountered due to Gradle/AGP/Kotlin version mismatch and non-ASCII project path.

**Recommendations:**  
- Avoid non-ASCII characters in project path.  
- Use **Android Studio Electric Eel (2022.1.1) or higher**.  
- Standardize versions for compatibility:
  - Gradle: `8.1.1`  
  - Android Gradle Plugin (AGP): `8.1.2`  
  - Kotlin: `1.9.10`  

**Examples:**  
1. gradle/wrapper/gradle-wrapper.properties
```
distributionUrl=https\://services.gradle.org/distributions/gradle-9.0-milestone-1-bin.zip
-> distributionUrl=https\://services.gradle.org/distributions/gradle-8.1.1-all.zip
```

2. 최상위 build.gradle.kts
```
plugins {
    id("com.android.application") version "8.13.0" apply false
    id("com.android.library") version "8.13.0" apply false
    id("org.jetbrains.kotlin.android") version "2.2.0" apply false
}
->
plugins {
    id("com.android.application") version "8.1.2" apply false
    id("com.android.library") version "8.1.2" apply false
    id("org.jetbrains.kotlin.android") version "1.9.10" apply false
}
```
**Reason:** To avoid plugin incompatibilities and path issues on Windows.  
**Note:** This is a proposal; please review before applying.

2️⃣ UI Issues / Suggestions  

- Incorrect logo displayed. `Spotify -> Sportify`
- Cards do not expand properly on tablets. Adjust card layout to be responsive for tablet screens.
<img width="400" alt="start_screen_2025-10-06" src="https://github.com/user-attachments/assets/ce932b8a-fbb6-420a-ba9f-e15776855d62"/>
<img height="400" alt="equipment_card_display_2025-10-06" src="https://github.com/user-attachments/assets/e78a3075-850a-456a-b8b1-f4dd710c1799"/>

### Progress
#### 엄준호
- 스케쥴 관리 및 저장 계획

#### 이선재
- UI 구현  

#### 임종빈
- UI에 pose model 통합  

#### 최민서
- 상품 정보 json에서 벡터화 및 추천 로직 계획

### TODO
#### 엄준호
- Plan을 짜고 DB에 저장하는 코드를 구현  

#### 이선재
- sql로 db 구현  
- 민서님 쇼핑몰 db 연결 도울 예정  

#### 임종빈
- 앱에서 pose model 구현 진행  

#### 최민서
- SentenceTransformer 활용 로직 구체화  