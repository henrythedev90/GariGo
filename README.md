# GariGo 🌍📚

**GariGo** is a cross-platform language learning app designed to preserve and teach the Garifuna language.  
Inspired by Duolingo, it offers interactive lessons, quizzes, and conversational practice.

The app is built with **Flutter** and powered by **Firebase**, with **TensorFlow ML models** for adaptive learning.  
Users can choose to learn Garifuna in either **English or Spanish**, making it accessible for communities in the US and Central America.

## ✨ Features

- 📱 Cross-platform support (iOS & Android) with Flutter
- 🔑 Firebase authentication (multi-user accounts, progress tracking)
- 🌐 Bilingual UI (English + Spanish) for Garifuna lessons
- 🎯 Adaptive learning with TensorFlow ML
- 💬 Conversational practice & dynamic exercises (AI integration)
- 🔊 Planned: Speech recognition for pronunciation

## 🚀 Tech Stack

- **Frontend:** Flutter (Dart)
- **Backend:** Firebase (Auth, Firestore, Storage, Functions)
- **Machine Learning:** TensorFlow + TensorFlow Lite
- **Optional AI:** GPT-4 Turbo (dynamic quizzes, chatbot practice), Google Speech-to-Text

## 🌱 Goal

The goal of **GariGo** is to make learning Garifuna fun, interactive, and culturally relevant, helping preserve and share the language across generations.

---

## 🏗️ Backend Architecture

The backend is a **Firebase-centered service layer**. The Flutter app talks to Firebase for identity, data, and files. Any work that needs secrets, scoring rules, or third-party AI goes through **Cloud Functions**. TensorFlow Lite runs on the device for fast adaptive decisions. Heavier model updates and content jobs run in the cloud.

### Design principles

- The phone is the learning client. It never holds OpenAI or Speech-to-Text keys.
- Firebase Auth is the only identity source.
- Firestore is the source of truth for users, lessons, progress, and practice history.
- Firebase Storage holds audio, images, and model files.
- Cloud Functions own business rules: scoring, streaks, adaptive recommendations, AI prompts, and speech jobs.
- Learners can read published content. Only trusted admin paths can write it.
- Each learner can read and write only their own progress, recordings, and conversation history.

### High-level system map

```mermaid
flowchart TB
  subgraph Client["Flutter app · iOS and Android"]
    UI["Bilingual UI<br/>English or Spanish"]
    Cache["Local cache<br/>and offline queue"]
    TFLite["TensorFlow Lite<br/>on-device adaptive model"]
    UI --- Cache
    Cache --- TFLite
  end

  subgraph Firebase["Firebase backend"]
    Auth["Firebase Auth<br/>accounts and sessions"]
    FS["Cloud Firestore<br/>users, lessons, progress"]
    ST["Firebase Storage<br/>audio, images, models"]
    FN["Cloud Functions<br/>backend services"]
    FCM["Firebase Cloud Messaging<br/>reminders and streaks"]
    Rules["Security rules<br/>who can read and write"]
  end

  subgraph External["External services"]
    GPT["GPT-4 Turbo<br/>quizzes and conversation"]
    STT["Google Speech-to-Text<br/>pronunciation"]
    Admin["Content admin<br/>lessons and media"]
  end

  UI --> Auth
  UI --> FS
  UI --> ST
  UI --> FN
  TFLite --> FN
  Cache --> FS
  Cache --> ST

  FN --> FS
  FN --> ST
  FN --> FCM
  FN --> GPT
  FN --> STT
  Admin --> FN
  Rules -.-> FS
  Rules -.-> ST
  Auth -.-> Rules
```

### How the wires connect

Every request follows the same pattern: the app proves who the user is, then either reads allowed data directly or asks a Cloud Function to do protected work.

```mermaid
flowchart LR
  App["Flutter app"]

  subgraph Direct["Direct Firebase access"]
    A["Auth<br/>sign in, session token"]
    D["Firestore<br/>read lessons, write own progress"]
    S["Storage<br/>download lesson audio and images"]
  end

  subgraph Protected["Cloud Functions only"]
    P["Progress engine<br/>score, streak, unlock"]
    Q["Quiz engine<br/>static and AI quizzes"]
    C["Conversation engine<br/>practice turns"]
    R["Pronunciation engine<br/>speech scoring"]
    M["Adaptive engine<br/>next lesson and difficulty"]
    N["Notification engine<br/>reminders"]
    G["Content engine<br/>publish lessons"]
  end

  App -->|"session token"| A
  App -->|"authenticated read / own writes"| D
  App -->|"authenticated media"| S
  App -->|"callable request + token"| P
  App -->|"callable request + token"| Q
  App -->|"callable request + token"| C
  App -->|"recording + token"| R
  App -->|"performance snapshot + token"| M
  P --> D
  Q --> D
  C --> D
  R --> D
  M --> D
  N --> D
  G --> D
  G --> S
```

| Wire | From | To | What travels |
| --- | --- | --- | --- |
| Identity | Flutter app | Firebase Auth | Sign-up, sign-in, session token |
| Content read | Flutter app | Firestore | Published units, lessons, exercises, translations |
| Progress write | Flutter app | Firestore | Local lesson state that security rules allow |
| Media read | Flutter app | Firebase Storage | Lesson audio, images, TensorFlow Lite model files |
| Protected work | Flutter app | Cloud Functions | Scores, AI quizzes, chat turns, speech jobs, next-lesson decisions |
| AI practice | Cloud Functions | GPT-4 Turbo | Prompt, learner level, language pair, conversation context |
| Speech | Cloud Functions | Google Speech-to-Text | Audio recording and expected Garifuna phrase |
| Reminders | Cloud Functions | Cloud Messaging | Streak and daily practice notifications |
| Publishing | Content admin | Cloud Functions | New lessons, audio, translations, model versions |

### Backend service map

Cloud Functions are grouped by job. Each service owns one slice of the product and writes its results back to Firestore.

```mermaid
flowchart TB
  Gateway["Cloud Functions gateway<br/>verify token, rate limit, log"]

  Gateway --> Identity["Identity service<br/>profile, language preference"]
  Gateway --> Content["Content service<br/>units, lessons, bilingual copy"]
  Gateway --> Lesson["Lesson service<br/>start, complete, unlock"]
  Gateway --> Quiz["Quiz service<br/>grade answers, AI item generation"]
  Gateway --> Talk["Conversation service<br/>turn history, feedback"]
  Gateway --> Speech["Pronunciation service<br/>transcribe and score"]
  Gateway --> Adapt["Adaptive service<br/>skill state, next exercise"]
  Gateway --> Notify["Notification service<br/>streaks and reminders"]
  Gateway --> Publish["Publishing service<br/>admin content pipeline"]

  Identity --> Store["Firestore + Storage"]
  Content --> Store
  Lesson --> Store
  Quiz --> Store
  Talk --> Store
  Speech --> Store
  Adapt --> Store
  Notify --> Store
  Publish --> Store

  Quiz --> GPT["GPT-4 Turbo"]
  Talk --> GPT
  Speech --> STT["Google Speech-to-Text"]
  Adapt --> Model["TensorFlow model jobs"]
```

### Data layout

Firestore is organized around the learner, the course, and the practice history. Storage holds the heavy files those records point to.

```mermaid
flowchart TB
  subgraph Learners["Learner records"]
    User["User account"]
    Profile["Profile<br/>display name, English or Spanish"]
    Skill["Skill state<br/>strengths, weak topics, difficulty"]
    Streak["Streak and daily goal"]
    User --> Profile
    User --> Skill
    User --> Streak
  end

  subgraph Course["Course catalog"]
    CourseDoc["Garifuna course"]
    Unit["Units"]
    Lesson["Lessons"]
    Exercise["Exercises<br/>listen, match, translate, speak"]
    CourseDoc --> Unit --> Lesson --> Exercise
  end

  subgraph History["Practice history"]
    Attempt["Lesson and quiz attempts"]
    Chat["Conversation sessions"]
    Voice["Pronunciation attempts"]
  end

  subgraph Files["Firebase Storage"]
    Audio["Lesson audio"]
    Images["Lesson images"]
    Rec["Learner recordings"]
    Models["TensorFlow Lite models"]
  end

  Profile -->|"learns"| CourseDoc
  Skill -->|"chooses"| Lesson
  Lesson --> Attempt
  Exercise --> Attempt
  Profile --> Chat
  Profile --> Voice
  Exercise --> Audio
  Exercise --> Images
  Voice --> Rec
  Skill --> Models
```

| Collection or bucket | Owner | Readers | Writers |
| --- | --- | --- | --- |
| Users and profiles | The signed-in learner | That learner | That learner, through Auth and Functions |
| Skill state and streaks | The signed-in learner | That learner | Adaptive and progress Functions |
| Course, units, lessons, exercises | Content team | Any signed-in learner | Publishing Functions only |
| Attempts, chats, recordings | The signed-in learner | That learner | Lesson, quiz, conversation, and speech Functions |
| Lesson audio, images, models | Content team | Any signed-in learner | Publishing Functions only |
| Learner voice recordings | The signed-in learner | That learner and speech Functions | That learner, then speech Functions |

### Learning loop

This is the main backend cycle. The app records what the learner did. Functions score it, update skill state, and decide what comes next. The on-device model can suggest a next item immediately. The cloud model confirms and stores the lasting recommendation.

```mermaid
flowchart LR
  Start["Learner opens a lesson"] --> Do["Completes an exercise"]
  Do --> Send["App sends result<br/>with session token"]
  Send --> Score["Lesson or quiz Function<br/>grades the attempt"]
  Score --> Save["Write attempt and XP<br/>to Firestore"]
  Save --> Skill["Adaptive Function<br/>updates skill state"]
  Skill --> Next["Choose next exercise<br/>or unlock next lesson"]
  Next --> Device["TensorFlow Lite<br/>can refine the choice on device"]
  Device --> Start
```

### Conversation practice wire

Conversation never calls GPT-4 Turbo from the phone. The app sends the learner turn to a Function. The Function loads level, language, and recent turns, asks the model, stores the exchange, and returns the reply.

```mermaid
sequenceDiagram
  participant App as Flutter app
  participant Auth as Firebase Auth
  participant Fn as Conversation Function
  participant DB as Firestore
  participant AI as GPT-4 Turbo

  App->>Auth: Present session token
  Auth-->>App: Token accepted
  App->>Fn: Learner turn, language, session id
  Fn->>Auth: Verify token
  Fn->>DB: Load profile, skill state, recent turns
  Fn->>AI: Practice prompt with Garifuna target
  AI-->>Fn: Reply and correction notes
  Fn->>DB: Save turn, feedback, and skill hints
  Fn-->>App: Reply, corrections, next prompt
```

### Pronunciation wire

Pronunciation is planned as a protected speech job. The app uploads the recording, a Function sends it to Speech-to-Text, then the Function compares the transcript with the expected Garifuna phrase and stores the score.

```mermaid
sequenceDiagram
  participant App as Flutter app
  participant Store as Firebase Storage
  participant Fn as Pronunciation Function
  participant STT as Google Speech-to-Text
  participant DB as Firestore

  App->>Store: Upload recording for this learner
  App->>Fn: Recording path, expected phrase, token
  Fn->>Store: Read the recording
  Fn->>STT: Transcribe speech
  STT-->>Fn: Transcript and confidence
  Fn->>Fn: Compare with expected Garifuna
  Fn->>DB: Save score and weak sounds
  Fn-->>App: Score, transcript, retry hint
```

### Adaptive learning wire

Adaptive learning has two clocks. TensorFlow Lite on the phone reacts during a session. Cloud Functions keep the official skill state, retrain or refresh the model, and publish a new TensorFlow Lite file when the model changes.

```mermaid
flowchart TB
  Attempt["New attempt saved"] --> Cloud["Adaptive Function<br/>updates official skill state"]
  Cloud --> Rec["Recommend next topic<br/>and difficulty"]
  Rec --> Phone["App receives recommendation"]
  Phone --> Lite["TensorFlow Lite<br/>adjusts in-session difficulty"]
  Cloud --> Job["Scheduled model job"]
  Job --> NewModel["New TensorFlow Lite file<br/>in Storage"]
  NewModel --> Phone
```

### Security boundary

```mermaid
flowchart TB
  subgraph PublicClient["On the phone"]
    App["Flutter app"]
    Token["Session token"]
    Lite["TensorFlow Lite model"]
  end

  subgraph Trusted["Trusted backend"]
    Rules["Firestore and Storage rules"]
    Fn["Cloud Functions"]
    Secrets["Function secrets<br/>GPT-4 and Speech-to-Text keys"]
  end

  subgraph Outside["Outside services"]
    GPT["GPT-4 Turbo"]
    STT["Google Speech-to-Text"]
  end

  App --> Token
  Token --> Rules
  Token --> Fn
  Fn --> Secrets
  Secrets --> GPT
  Secrets --> STT
  Lite -.-> App
```

- The app may read published lessons and its own records.
- The app may write only records that belong to the signed-in learner and that the rules allow.
- Scoring, unlocks, AI generation, speech scoring, and content publishing happen in Cloud Functions.
- Third-party keys live only in Function secrets.
- Admin publishing uses a separate trusted path. Learner accounts cannot write the course catalog.

### Offline and sync

The app keeps the current unit, recent lessons, and the TensorFlow Lite model on the device. When the network drops, the learner can finish cached exercises. Completed attempts sit in a local queue. When the network returns, the queue is sent to Cloud Functions in order, then Firestore becomes the source of truth again.

```mermaid
flowchart LR
  Online["Online session"] --> Cache["Cache lesson pack<br/>and model"]
  Cache --> Offline["Offline practice"]
  Offline --> Queue["Local attempt queue"]
  Queue --> Sync["Reconnect"]
  Sync --> Fn["Functions accept queued attempts"]
  Fn --> DB["Firestore progress updated"]
  DB --> Online
```

### Environments

| Environment | Purpose | Backend shape |
| --- | --- | --- |
| Development | Local Flutter work and Function testing | Separate Firebase project, test Auth users, sample Garifuna content |
| Staging | Full wiring check before release | Same services as production, non-production AI keys, copy of lesson catalog |
| Production | Real learners | Production Firebase project, live secrets, published content only |

### Build order

1. Firebase project, Auth, Firestore, Storage, and security rules.
2. Course catalog and bilingual lesson records.
3. Cloud Functions for profile, lessons, quizzes, and progress.
4. Adaptive skill state and TensorFlow Lite model delivery.
5. Conversation Functions with GPT-4 Turbo.
6. Pronunciation Functions with Google Speech-to-Text.
7. Notifications, staging checks, and production release.
