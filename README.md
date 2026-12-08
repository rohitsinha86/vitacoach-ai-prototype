# 💚 VitaCoach AI — Android Health & Mentor Prototype

> **A personal health OS for Indian families** — powered by **Gemini 2.5 Flash** multimodal AI, built as a Capacitor Android app wrapping a React + Tailwind UI.

<div align="center">

![VitaCoach AI](https://img.shields.io/badge/Gemini-2.5%20Flash-4285F4?logo=google&logoColor=white)
![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Capacitor](https://img.shields.io/badge/Capacitor-7-119EFF?logo=capacitor&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-v4-06B6D4?logo=tailwindcss&logoColor=white)

</div>

---

## 📲 Install the Prototype (Reviewers — Start Here)

### Option A — Scan QR Code

Scan with your Android camera:

> **[⬇ Download APK directly](https://github.com/rohitsinha86/vitacoach-ai-prototype/releases/download/v1.0/VitaCoach-AI-demo.apk)**

### Option B — Direct Link

```
https://github.com/rohitsinha86/vitacoach-ai-prototype/releases/download/v1.0/VitaCoach-AI-demo.apk
```

### Step-by-Step Install Guide

| Step | Action |
|------|--------|
| **1** | Download `VitaCoach-AI-demo.apk` from the link above |
| **2** | On your Android phone, go to **Settings → Security → Install unknown apps** and enable it for your browser or Files app |
| **3** | Open the downloaded APK from your notifications or Downloads folder and tap **Install** |
| **4** | Open the app — you'll land on the **Log Today** tab |
| **5** | To enable live Gemini AI: tap the **AI Coach** tab → tap the **Smart Local** pill (top-right) → paste your `AIza...` key from [aistudio.google.com](https://aistudio.google.com) |

> **Requirements:** Android 7.0+ (API 24) · ~4 MB · No Play Store account needed  
> **Without an API key:** The app still works fully using the built-in Smart Local coaching engine.

---

## 🧭 What This Prototype Demonstrates

VitaCoach AI is a **4-tab mobile health OS** that shows how a consumer Android app can combine on-device logging, multimodal AI (food photo → macros, PDF lab report → structured biomarkers), longitudinal health document comparison, digital wellbeing tracking, and an always-available AI health mentor — all in a single cohesive Material 3 UI.

---

## 📱 Tab-by-Tab Feature Walkthrough

### Tab 1 — Log Today

The daily health logging hub. Everything a user does in a day flows through here.

#### 👨‍👩‍👧 Multi-Profile & Family Support
- Switch between **3 member profiles** at the top: *Me (Pro View)*, *Family Member*, *Senior / Elder*
- Switching profiles auto-enables **Easy Mode** for non-tech-savvy members (parents, elders)
- Each profile carries its own north-star health goal

#### 🟡 Easy / Simple Mode (Zero Typing)
Activated automatically for Family and Elder profiles — designed for people who have never used a health app:
- **Voice dictation** — tap *Speak*, say something like *"Had 2 rotis with moong dal and curd for lunch, walked 25 mins"* → Gemini parses it into a structured meal + workout entry automatically
- **WhatsApp-style text note** — same as voice but typed, for quiet environments
- **1-tap everyday preset buttons** — four zero-typing shortcuts: Home Breakfast, 2-Roti Thali Lunch, 20-Min Walk, 15-Min Pranayama & Yoga

#### 📸 CameraX + Gemini Meal Vision Scanner
The flagship feature for the primary user:
- Tap **Scan Meal Photo** to open the camera overlay
- **Upload your own photo** (any Indian home meal, restaurant dish, or snack) or pick one of the 4 built-in sample captures to test without a real photo
- Set a **portion multiplier** (0.75× small / 1.0× regular / 1.25× large) and an optional context note (e.g. *"homemade, 1 tsp ghee"*)
- Tap **Capture & Extract with Gemini** → Gemini 2.5 Flash analyses the image and returns structured macros: calories, protein, carbs, fats, fiber, detected ingredients with estimated gram weights, a confidence score, and a clarifying tip
- All fields are **editable inline** before confirming — adjust anything Gemini got wrong
- Tap **Confirm & Autofill Meal** → entry is added to the daily log instantly

> When no API key is set, the scanner uses the selected sample preset's pre-computed macro data as a graceful fallback.

#### ✍️ Manual Logging Forms (4 sub-tabs)
A compact segmented control switches between:

| Form | What You Log |
|------|-------------|
| **Meal** | Meal type, description, calories, protein, carbs, fats, fiber, tags (High Protein / Vegetarian / Home Cooked / Low GI / Light) |
| **Move** | Workout type (Strength, Zone-2 Walk/Run, HIIT, Yoga/Mobility, Pranayama, Sport, Other), title, duration, RPE 1–10 |
| **Vitals** | Sleep hours, energy score (1–5), stress level (1–5), day notes |
| **Screen** | Digital wellbeing — daily app usage by app, late-night screen minutes, phone pickups |

#### 📊 Daily Summary Strip
Live-updating 5-tile row showing: **kcal · Protein (g) · Active (mins) · Sleep (h) · Screen time** — derived from everything logged that day.

#### 📱 Digital Wellbeing — Screen Time Module
Modelled after Android's UsageStatsManager data:
- **Today view**: total screen time, late-night usage (after 10:30 PM), phone pickups, top 5 apps with per-app bar charts and category badges
- **30-Day Consolidated Report**: monthly total hours, daily average, night screen average, best light day, peak day, and top 5 apps for the full month with share percentages
- Log new app sessions manually to simulate live Android data flowing in
- An insight card correlates late-night screen time with sleep quality degradation

---

### Tab 2 — Lab Reports & Longitudinal Health

The health document intelligence centre.

#### 📄 Preloaded Health Journey (5 documents)
Ships with a full 6-month longitudinal health story — a realistic example of what a real user's document vault looks like:

| Date | Document | Key Finding |
|------|----------|-------------|
| Jun 2026 | Baseline Metabolic & Vitamin Panel | LDL 148, HbA1c 6.1%, Vit D 21 — 3 flags |
| Sep 2026 | 3-Month Follow-Up Panel | LDL ↓14, HbA1c 5.9%, Vit D 28 — Improving |
| Oct 2026 | Physician Lifestyle Note | BP 118/76, HR 66 bpm — Clinical Note |
| Nov 2026 | InBody / DEXA Body Comp Scan | Body fat ↓3.4%, Muscle +1.6 kg |
| Dec 2026 | Current Lipid, Glycemic & Vitamin Panel | LDL 118, HbA1c 5.7%, Vit D 34 — Strong Trajectory |

#### 📤 Upload Your Own Lab Report
- Tap **Upload PDF or Image** to add a real lab report (PDF or photo)
- Select the document category (Lab Report / Doctor Note / Body Comp Scan) and date
- Gemini 2.5 Flash reads the full document and extracts: document title, plain-language summary, structured biomarker table (parameter, numeric value, unit, reference range, status, plain meaning), preventive diet tips, and a movement protocol with curated YouTube search links for yoga/pranayama demonstrations
- Uploaded documents are added to the longitudinal timeline and become part of all comparative analyses

#### 📈 Single Document Deep-Dive View
For any selected document:
- **Biomarker table** with colour-coded status pills (Optimal / Borderline / Elevated / Low) and plain-language meaning for each marker
- **Preventive diet recommendations** specific to that panel's findings
- **Movement protocol cards** — each with category (Pranayama / Yoga Asana / Workout), name, duration, benefit description, and a direct YouTube search link for a verified demonstration video
- **Doctor referral notice** — a mandatory offline consultation reminder on every document

#### 🔄 Longitudinal Comparison Matrix (Multi-Document)
Switch to **Compare** mode to see all synced documents side by side:
- **Biomarker trajectory table** — every parameter that appears across multiple documents, with one column per time point, net delta (e.g. `−30 mg/dL`), and a trend label (Improved / Worsened / Stable)
- **Visual trend sparkline** — select any multi-point biomarker from a dropdown to see a simple visual progress curve
- **Toggle AI sync** per document — control which documents feed into the comparative analysis
- **Run Cross-Document AI Synthesis** — sends the full longitudinal matrix to Gemini 2.5 Flash for a structured narrative: key improvements, cross-document correlations (e.g. body comp gains → HbA1c drop), remaining focus areas, and an offline doctor follow-up reminder

> The same REST schema that the analysis uses is shown in Tab 4 and can be copied for backend integration.

---

### Tab 3 — AI Coach

The intelligent health mentor that synthesises everything logged across all tabs.

#### ⚡ Day Mode Classification
Tap **Analyze & Coach Me with Gemini** to send the full live JSON payload (vitals + meals + workouts + screen time + all health documents) to Gemini 2.5 Flash. The coach classifies your day into one of three modes:

| Mode | Trigger | Approach |
|------|---------|----------|
| **A-Day (Push & Progress)** | Sleep ≥ 7.5h + Energy ≥ 4/5 | Go hard — strength session, hit protein targets |
| **B-Day (Steady & Consistent)** | Moderate sleep + energy | Maintain — steady workout, clean meals |
| **C-Day (Recover & Minimum Viable Habit)** | Sleep < 6h or Energy ≤ 2/5 | Recover — gentle walk, protein-first, no stress |

The report covers four structured sections:
1. **Day Mode Verdict** — classification with sleep and energy rationale
2. **Nutrition & Protein Check** — evaluates today's logged macros vs. goal, gives one specific next-meal recommendation
3. **Training & Recovery Tweak** — evaluates logged workout RPE, advises on intensity for the rest of the day
4. **Mentor Mindset Cue** — one grounding sentence tied to the user's north-star goal

#### 🤖 Smart Local Fallback Engine
When no Gemini API key is set (or the network is unavailable), a deterministic on-device engine generates coaching using the same telemetry data — protein gap calculations, sleep/energy thresholds, active minutes — so the app is always useful, even offline.

#### 💬 1-on-1 Mentor Chat (Context-Aware)
A WhatsApp-style chat interface where every message carries the full health log as context:
- **Quick prompt chips**: *"What should I eat for dinner?"*, *"Should I lift heavy tonight?"*, *"How do I fix my afternoon slump?"*
- Gemini answers in 2–4 sentences, referencing actual logged data (e.g. *"You've logged 62g protein today — aim for 38g more at dinner..."*)
- Full chat history persists through the session
- **View JSON** toggle — exposes the exact API payload sent to Gemini, useful for developers reviewing the integration

#### 🔑 API Key Management
- Tap the **Smart Local / Live API pill** in the coach header to open the key input
- Key is saved to `localStorage` on the device — survives app restarts
- Switching from Smart Local → Live API mode is instant; no reload needed

---

### Tab 4 — API & Architecture + Business Blueprint

A transparency and business-model tab aimed at technical reviewers and stakeholders.

#### 🏗️ Technology Stack Diagram
A three-layer visual showing the full production architecture:
1. **Android CameraX + Health Connect** — on-device 1024×1024 JPEG resize for meal snaps, passive sleep/steps/HR sync
2. **FastAPI / Node Backend + PostgreSQL** — API key proxying, daily scan-cap enforcement, normalized macro storage
3. **Gemini 2.5 Flash + YouTube Data API v3** — structured macro extraction via `response_schema`, verified yoga/pranayama demo link resolution

#### 📋 Longitudinal Multi-Doc Comparison REST Schema
The exact JSON schema sent from the Android app to the backend → Gemini for cross-document analysis. Copyable with one tap — ready to drop into a Postman collection or backend integration spec.

#### 📊 Free Consumer + Scan Token Cost Simulator
An interactive unit economics calculator (all figures in INR):
- **MAU slider** (500 → 25,000)
- **B2B2C conversion %** input
- **Consumer subscription price** input
- Outputs: Net subscription revenue (after 15% Play Store fee), Gemini Vision API cost (~₹0.04/scan × 2.2 scans/user/day), and monthly infrastructure burn

> Assumption basis: Gemini 2.5 Flash pricing at ~₹0.04 per meal scan, ₹1,800/month fixed infra, free-first consumer strategy before B2B2C (corporate wellness / clinic) monetisation.

---

## 🏛️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                   Android Device                         │
│                                                          │
│  ┌──────────────┐    ┌──────────────┐                   │
│  │  CameraX     │    │   Health     │                   │
│  │  Meal Snap   │    │   Connect    │                   │
│  │  (1024×1024  │    │  Sleep/HR/   │                   │
│  │   JPEG ~180KB│    │   Steps      │                   │
│  └──────┬───────┘    └──────┬───────┘                   │
│         │                   │                            │
│  ┌──────▼───────────────────▼───────┐                   │
│  │       VitaCoach React UI         │                   │
│  │  (Capacitor WebView · Tailwind)  │                   │
│  └──────────────────┬───────────────┘                   │
└─────────────────────┼───────────────────────────────────┘
                       │  HTTPS
         ┌─────────────▼──────────────┐
         │   FastAPI / Node Backend   │
         │   + PostgreSQL             │
         │   (API key proxy, caps,    │
         │    macro storage)          │
         └─────────────┬──────────────┘
                        │
         ┌──────────────▼──────────────────┐
         │      Google AI Platform          │
         │                                  │
         │  Gemini 2.5 Flash                │
         │  ├─ Meal Vision (response_schema)│
         │  ├─ Lab Report PDF Parsing       │
         │  ├─ Daily Coaching Synthesis     │
         │  └─ Longitudinal Comparison      │
         │                                  │
         │  YouTube Data API v3             │
         │  └─ Yoga/Pranayama demo links    │
         └──────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| UI Framework | React 18 + Tailwind CSS v4 |
| Build Tool | Vite 8 |
| Mobile Runtime | Capacitor 7 (Android WebView) |
| AI Model | Gemini 2.5 Flash (`gemini-2.5-flash`) |
| Icons | Lucide React |
| Android Min SDK | API 24 (Android 7.0) |
| Java | OpenJDK 21 |
| Build System | Gradle 8 |

---

## 🏗️ Build From Source

### Prerequisites
- Node.js 18+
- Android Studio (with Android SDK, API 24+ platform)
- Java 17+ (JDK)

### Steps

```bash
# 1. Clone the repo
git clone https://github.com/rohitsinha86/vitacoach-ai-prototype.git
cd vitacoach-ai-prototype

# 2. Install dependencies
npm install

# 3. Build & sync
npm run build
npx cap sync android

# 4. Build APK
cd android
./gradlew assembleDebug     # macOS / Linux
gradlew.bat assembleDebug   # Windows

# APK output:
# android/app/build/outputs/apk/debug/VitaCoach-AI-demo-debug.apk
```

Or use the convenience script:

```bash
bash build_apk.sh
```

### Install on a connected device via ADB

```bash
adb install -r android/app/build/outputs/apk/debug/VitaCoach-AI-demo-debug.apk
```

---

## 🔑 Getting a Gemini API Key

1. Go to **[aistudio.google.com](https://aistudio.google.com)**
2. Sign in with any Google account
3. Click **Get API Key** → **Create API key**
4. Copy the `AIza...` key
5. In the app: **AI Coach tab → Smart Local pill → paste key**

The key is stored only in the app's local storage on your device and is never sent to any server other than `generativelanguage.googleapis.com`.

---

## 📋 Reviewer Feedback Focus Areas

If you're reviewing this prototype, here are the specific areas we'd love feedback on:

| Area | Questions |
|------|-----------|
| **Easy Mode UX** | Is the voice + 1-tap logging intuitive enough for a 60-year-old parent? |
| **Camera Meal Scanner** | How accurate is the macro extraction on real Indian home food photos? |
| **Lab Report Parsing** | Does the longitudinal biomarker comparison surface useful insights? |
| **Day Mode Classification** | Does A/B/C-Day framing feel motivating or clinical? |
| **Chat Mentor** | Does the context-aware Q&A feel personalised or generic? |
| **Digital Wellbeing** | Is screen time correlation with sleep quality a meaningful addition? |
| **Business Tab** | Is the INR unit economics simulator useful for stakeholder conversations? |

---

## ⚠️ Disclaimers

- This is a **prototype / proof-of-concept** — not a medical device or clinical tool
- All health document analysis is for **preliminary educational understanding only** — never a substitute for in-person physician consultation
- Lab report parsing by Gemini is **illustrative, not diagnostic**
- Sample health data (HbA1c, LDL, body comp figures) is **fictional and for demo purposes only**

---

## 📄 License

MIT — free to fork, adapt, and build upon for non-commercial and commercial health tech projects.

---

<div align="center">
Built with 💚 using React · Capacitor · Gemini 2.5 Flash · Tailwind CSS v4
</div>
