# দৈনিক হিসাব (Dainik Hisab)

![Dainik Hisab](app/src/main/res/mipmap-xxxhdpi/ic_launcher_round.webp)

**Offline-First Personal Finance Manager, Smart Bazar Studio & Permission-Gated AI Assistant for Android**

Built with Kotlin, Jetpack Compose, Material 3, Room SQLite, Zero-Knowledge AES-256-GCM Firestore Sync, and Gemini API.

![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-BOM%202024.09.00-4285F4?logo=jetpackcompose&logoColor=white)
![Material 3](https://img.shields.io/badge/Material%203-Dynamic%20UI-0D6E4A)
![Room](https://img.shields.io/badge/Room%20SQLite-v14-green)
![Firebase](https://img.shields.io/badge/Firebase-Firestore%20%7C%20Auth%20%7C%20AI-FFCA28?logo=firebase&logoColor=black)
![Min SDK](https://img.shields.io/badge/Min%20SDK-24-blue)
![Target SDK](https://img.shields.io/badge/Target%20SDK-36-blue)

---

## Overview

**দৈনিক হিসাব (Dainik Hisab)** is a bilingual (**Bengali & English**) Android personal finance application designed for everyday household and individual money management. It combines daily income/expense bookkeeping, multi-wallet tracking, Khat (envelope) budgeting, debt & installment tracking, savings goals, an advanced **Smart Bazar Studio**, a complete financial calculator suite (including Zakat, EMI, and Cash Notes counter), and **AI Bondhu** — an interactive assistant with explicit user permission gates for executing in-app actions.

---

## Screenshots

| Daily Dashboard | Smart Bazar Studio | AI Bondhu Assistant | Monthly Overview |
| :---: | :---: | :---: | :---: |
| ![Daily Dashboard](docs/screenshots/01_dashboard.png) | ![Smart Bazar Studio](docs/screenshots/02_smart_bazar_studio.png) | ![AI Bondhu Assistant](docs/screenshots/03_ai_bondhu_agent.png) | ![Monthly Overview](docs/screenshots/04_monthly_overview.png) |

| Debts & Receivables | Savings Goals | Financial Calculator Suite | Sign In & Cloud Sync |
| :---: | :---: | :---: | :---: |
| ![Debts & Receivables](docs/screenshots/05_debts_tracker.png) | ![Savings Goals](docs/screenshots/06_savings_goals.png) | ![Financial Calculator Suite](docs/screenshots/07_calculator_suite.png) | ![Sign In & Cloud Sync](docs/screenshots/08_sign_in.png) |

---

## Key Features

### 1. Daily Dashboard, Wallets & Khat Allocations
- **Real-Time Balance & Targets**: Track net balance, daily income/expense summaries, monthly budget limits, and daily spending targets with overrun alerts.
- **Multi-Account Wallets**: Manage Cash, bKash, Nagad, Rocket, DBBL, BRAC, or custom accounts with inter-account transfers and transaction fee support.
- **Khat (Envelope) Budgeting**: Allocate funds into custom budget envelopes (*Khats*) and monitor remaining unallocated balance (`অবশিষ্ট ব্যালেন্স`).
- **Digital Money Receipts**: Generate and share itemized digital receipts and vouchers for recorded transactions.

### 2. Smart Bazar Studio (Grocery Planner & Budget Controller)
- **Multi-List & Per-List Budget Caps**: Create, rename, and delete custom shopping lists (`সাপ্তাহিক বাজার`, `মাসিক মুদি`, etc.) with live budget progress, estimated vs. actual paid variance, and savings calculation.
- **Granular Item Controls**: Numeric quantity steppers (`-` / `+`), unit selector (`কেজি`, `গ্রাম`, `লিটার`, `মিলি`, `পিস`, `ডজন`, `হালি`, `প্যাকেট`, `বোতল`, `বস্তা`), unit-rate × quantity auto-calculation, actual paid price entry, priority levels (`Normal`, `High`, `Urgent`), pin/favorite flags, shop/brand tags, and notes.
- **Search, Filters, Sorting & In-Store Mode**: Live search across item names/shops/notes, category filter chips, 7 sort modes, 3 view modes (`List`, `Grouped by Category`, `Pinned Only`), and a distraction-free **In-Store Shopping Mode**.
- **Power Tools**:
  - **Bulk Multi-Select**: Select multiple items to mark purchased, move or duplicate across lists, delete, or log directly into expenses.
  - **Undo Recovery**: Instant undo banner for accidental item or list deletions.
  - **Smart Templates & Custom Presets**: Built-in Bangladeshi grocery packs plus user-saved templates and customizable quick-add presets.
  - **WhatsApp / Text Bulk Importer**: Paste multi-line Bengali or English shopping lists (e.g., `• আলু ২ কেজি ৯০ টাকা`) with automatic digit normalization, unit parsing, and category detection.
  - **Spending Analytics & Memo Sharing**: Category-wise cost breakdown and 3 shareable memo formats (checklist, priced summary, compact).

### 3. AI Bondhu (Permission-Gated Assistant)
- **Context-Aware Financial Q&A**: Answers questions in Bengali, English, or Banglish using live database snapshots (`FinancialContextBuilder`), streaming Gemini responses over SSE with offline fallback via `LocalFinancialAnswerEngine`.
- **Strict Permission Gate**: Every state-changing action (adding/editing/deleting transactions, debts, savings goals, accounts, Khats, bazar items, or resetting records) shows an explicit confirmation card before modifying local storage.
- **Dynamic Workspace & UI Customization**: With user confirmation, the assistant can customize theme colors, dark mode, language, dashboard card layout, and custom tracker/checklist widgets (`AgentWorkspaceConfig`).
- **Voice & Image Support**: Supports voice-to-voice interaction and image generation inside chat.

### 4. Debts & Receivables (`ধার-দেনা খাতা`)
- Track **To Receive (`পাব`)** and **To Pay (`দেব`)** balances with due dates, wallet deduction toggles, partial installment payments, payment histories, and shareable debt receipts.

### 5. Savings Goals (`সঞ্চয় ও আর্থিক লক্ষ্য`)
- Set savings targets with animated progress tracking, deposits/withdrawals, and full per-goal transaction histories.

### 6. Monthly Overview & Financial Health Score (`মাসিক পর্যালোচনা`)
- Monthly cash-flow summary, net savings rate, daily average spend, month-over-month comparison bars, projected month-end spend, highest-spend day highlight, and a 0–100 **Financial Discipline & Health Score**.

### 7. Smart Financial Calculator Suite
- **Standard Calculator**: Quick financial presets (`50/30/20` budget split, rounding, `+15% VAT`, `+5% Tax`) and one-tap logging as Expense or Income.
- **Persistent History**: Searchable calculation history stored locally in Room.
- **Zakat Calculator**: Guided Zakat calculation tool.
- **Loan / EMI Calculator**: Monthly installment, interest, and total repayment calculator.
- **Cash Notes Counter**: Count physical BDT denominations (`৳1000` down to `৳1`) and reconcile cash on hand.

### 8. Security, App Lock & Zero-Knowledge Cloud Sync
- **Zero-Knowledge Encryption (`CryptoEngine`)**: Client-side `AES/GCM/NoPadding` (256-bit AES key derived via SHA-256 + per-user salt) encrypts user vaults before syncing to Firestore.
- **Offline-First Cloud Sync (`CloudSyncManager`)**: Single-document encrypted vault per user in Firebase Firestore with deterministic `syncId` and timestamp reconciliation.
- **Biometric & PIN App Lock (`AppLockManager`)**: Per-user isolated lock state powered by `androidx.biometric:biometric` and a custom PIN keypad (`MainActivity.onStop()` auto-lock).
- **Phone Auth & SMS OTP Retriever**: Firebase Auth integrated with Google Play Services Phone SMS Retriever API (`SmsBroadcastReceiver`).

---

## Tech Stack

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Language & Build** | Kotlin `2.2.10`, Gradle Kotlin DSL, Android Gradle Plugin (AGP) `9.1.1`, KSP `2.3.5`, Java 11 bytecode |
| **UI & Design** | Jetpack Compose (BOM `2024.09.00`), Material Design 3, Material Icons Extended, Edge-to-Edge (`enableEdgeToEdge`), Coil Compose `2.7.0` |
| **Architecture & Async** | MVVM (`AndroidViewModel`), `StateFlow` / `collectAsStateWithLifecycle`, Kotlin Coroutines `1.10.2`, Kotlin Flow |
| **Local Persistence** | Room Runtime & KTX `2.7.0` (9 entities, Schema **v14** with incremental migrations 4→14), SharedPreferences |
| **Cloud & Auth** | Firebase BOM `34.17.0` (`firebase-firestore`, `firebase-auth`, `firebase-ai`, `firebase-appcheck-recaptcha`, `firebase-appcheck-debug`), Google Identity / Credentials (`1.5.0`), Play Services Auth Phone (`18.1.0`) |
| **AI & Networking** | Firebase AI Logic, Gemini REST SSE Streaming (`gemini-3.5-flash` / `gemini-flash-latest` / `gemini-3.1-pro-preview`), OkHttp `4.10.0`, Retrofit `2.12.0`, Moshi `1.15.2`, `org.json` |
| **Security** | Client-side `AES-256-GCM` (`CryptoEngine`), `androidx.biometric:biometric:1.2.0-alpha05`, Secrets Gradle Plugin `2.0.1` |
| **Testing** | JUnit `4.13.2`, Robolectric `4.16.1`, Compose UI Test (`ui-test-junit4`), `kotlinx-coroutines-test` |

---

## Project Architecture

```text
app/src/main/java/com/example/
├── MainActivity.kt                        # Edge-to-edge host, bottom nav, splash, toast HUD & app lock
├── data/
│   ├── ai/
│   │   ├── AgentWorkspaceConfig.kt        # Dynamic UI/theme/custom widget configuration
│   │   ├── AppActionModel.kt              # Sealed actions, Banglish/Bengali parser & permission cards
│   │   ├── FinancialContextBuilder.kt     # Live financial snapshot builder
│   │   ├── GeminiChatService.kt           # Gemini SSE streaming + fallback engine
│   │   ├── ImageGenerationService.kt      # In-chat image generation service
│   │   └── LocalFinancialAnswerEngine.kt  # Deterministic offline financial Q&A engine
│   ├── database/
│   │   ├── AppDatabase.kt                 # Room DB v14 & incremental schema migrations
│   │   └── *Dao.kt                        # TransactionDao, BazarItemDao, AccountDao, DebtDao, KhatDao, etc.
│   ├── model/
│   │   ├── BazarItemEntity.kt             # v14 grocery entity, units & digit normalization helpers
│   │   ├── BazarWorkspaceConfig.kt        # Lists, budgets, templates, presets & BazarTextImporter
│   │   ├── TransactionEntity.kt           # Indexed transaction entity with Khat & encryption fields
│   │   ├── ExtraEntities.kt               # DebtEntity & SavingsGoalEntity with JSON histories
│   │   └── AccountEntity.kt, KhatEntity.kt, UserEntity.kt, ChatMessageEntity.kt, CalculatorHistoryEntity.kt
│   ├── repository/
│   │   └── ExpenseRepository.kt           # Atomic transaction + account balance updates
│   └── sync/
│       ├── CloudSyncManager.kt            # Offline-first Firestore vault sync & reconciliation
│       └── CryptoEngine.kt                # AES-256-GCM encryption & SHA-256 key derivation
├── ui/
│   ├── components/                        # Toast HUD & shared UI components
│   ├── screens/                           # Dashboard, Smart Bazar Studio, AI Bondhu, Debts, Savings, Monthly, Calculator, Auth & AppLock
│   ├── theme/                             # Material 3 ColorScheme, Typography & dynamic theme overrides
│   └── viewmodel/
│       └── ExpenseViewModel.kt            # Central reactive state, CRUD, action execution & sync orchestration
└── util/
    ├── AppLockManager.kt                  # Per-user PIN/Biometric lock controller
    ├── BiometricHelper.kt                 # BiometricPrompt wrapper
    ├── PhoneAuthHelper.kt                 # Firebase Phone Auth helper
    └── SmsBroadcastReceiver.kt            # Play Services SMS Retriever broadcast receiver
```

---

## Setup & Running Locally

### Prerequisites
- **Android Studio** (Ladybug / Meerkat or newer with JDK 11+)
- **Android SDK 36** (`minSdk = 24`, `targetSdk = 36`)
- Optional for Cloud & AI features: Firebase project + Gemini API key

### Configuration
1. **Clone the repository** and open it in Android Studio.
2. **Environment Secrets**: Copy `.env.example` to `.env` in the project root and set any optional keys used via `BuildConfig`:
   ```properties
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
   *(If `GEMINI_API_KEY` is omitted, AI Bondhu falls back to the offline `LocalFinancialAnswerEngine`.)*
3. **Firebase**: Place your own `google-services.json` in `app/` to enable Firestore vault sync and Phone Authentication.

### Build & Test Commands
```bash
# Build Debug APK
./gradlew :app:assembleDebug

# Run unit & Robolectric tests
./gradlew :app:testDebugUnitTest
```

---

## Author

- **Md. Yousuf** — B.Sc. in CSE, North South University
- **Email**: `md.yousuf01@northsouth.edu`
