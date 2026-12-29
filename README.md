#  LearnInsight — Learning Analytics Platform

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-REST%20API-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Analytics-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Linear%20Regression-F7931E?logo=scikitlearn&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-Visualisation-FF6384?logo=chartdotjs&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-Optional-8E75B2?logo=googlegemini&logoColor=white)

LearnInsight is a full-stack web application for competitive-exam practice. Students take timed, mixed-subject mock tests, see where they are strong or weak, get a study plan, and review their mistakes with a chat tutor that works in English and Telugu.

---

##  Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture--workflow)
- [Folder Structure](#-project-folder-structure)
- [Installation](#-installation-and-setup)
- [Configuration](#-environment-variables-and-api-configuration)
- [Database](#-database-configuration)
- [Running the Project](#-how-to-run-the-project)
- [Application Modules](#-application-modules)
- [API Reference](#-api-reference)
- [Testing](#-testing)
- [Known Limitations](#-known-limitations)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author-and-contact)

---

##  Project Overview

A practice score alone does not tell a student what to study next. LearnInsight records every answer and the time spent on it, then uses that history to:

1. **Adapt** the difficulty of the next test.
2. **Analyse** accuracy and response time per subject.
3. **Forecast** the next score and accuracy with linear regression.
4. **Recommend** study resources for weak subjects.
5. **Explain** wrong answers through a chat assistant.

It is a single-page application served by a Flask backend, with SQLite for storage. There is no frontend build step.

**Subjects covered:** Aptitude · Reasoning · English · General Knowledge · Computer Basics

---

##  Key Features

| Area | What it does |
|---|---|
|  **Accounts** | Register, log in with username or email, log out, change email, reset password |
|  **Mock tests** | 10–30 questions, 0.5–3 minutes per question, countdown timer with auto-submit |
|  **Test navigation** | Question grid, previous / next / skip, visual answered / skipped / unvisited states |
|  **Adaptive difficulty** | Easy, Medium or Hard, chosen from your latest accuracy |
|  **Instant evaluation** | Score, accuracy, total and per-question time, correct answers and explanations |
|  **Analytics** | Trend, subject, response-time and strength charts with a selectable chart type |
|  **Prediction** | Linear regression forecast of the next score and accuracy |
|  **Recommendations** | Embedded YouTube lessons, study-plan timeline and revision checklist |
|  **Study assistant** | Mistake-by-mistake review, weak/strong topics, 3-day plan, Telugu replies |
|  **History** | Every attempt is stored and can be reviewed again |
|  **Theme** | Dark (default) and light mode |

---

##  Technology Stack

| Layer | Technology | Role |
|---|---|---|
| **Frontend** | HTML5, CSS3 | Single-page layout, theming with CSS variables, responsive rules |
| | Vanilla JavaScript | View routing, quiz engine, timer, `fetch` API calls |
| | [Chart.js](https://www.chartjs.org/) (CDN) | Line, radar, bar and doughnut charts |
| | Google Fonts (Inter, Outfit) | Typography |
| **Backend** | Python, [Flask](https://flask.palletsprojects.com/) | Page serving, JSON API, cookie-based sessions |
| | Flask-CORS | Cross-origin requests with credentials |
| **Database** | SQLite (`sqlite3`) | Users, questions, attempts, responses, resources |
| **Data analysis** | pandas, NumPy | Aggregation and metrics |
| **Machine learning** | scikit-learn | `LinearRegression`, R², MAE, MSE |
| **Generative AI** | `google-generativeai` (Gemini) | Optional tutor replies, with rule-based fallback |
| **Security** | PBKDF2-HMAC-SHA256 | Salted password hashing, 100,000 iterations |
| **Testing** | `unittest` | API and database integration tests |

---

##  System Architecture / Workflow

```mermaid
flowchart LR
    U([Student]) --> FE

    subgraph FE["Frontend (browser)"]
        UI[index.html + styles.css]
        JS[app.js]
        CH[Chart.js]
    end

    subgraph BE["Backend (Flask, app.py)"]
        AU[Authentication]
        QZ[Quiz engine]
        AN[Analytics + ML]
        RC[Recommendations]
        AI[Study assistant]
    end

    FE <-- JSON over HTTP --> BE
    BE <--> DB[(SQLite: learninsight.db)]
    AI -. optional .-> GM[Google Gemini API]
    AI -- fallback --> RB[Rule-based replies]
```

### Responsibilities

| Frontend | Backend |
|---|---|
| Renders all screens and switches between them | Authenticates users and manages sessions |
| Runs the countdown and tracks time per question | Selects questions and sets difficulty |
| Collects answers and submits them | Grades answers and stores attempts |
| Draws charts from API data | Computes analytics and predictions |
| Displays the chat | Parses chat intent and builds replies |

Correct answers are **not** sent with the quiz questions. Grading happens on the server.

### End-to-end flow

```text
Register / Log in
      │
      ▼
Choose question count and time per question
      │
      ▼
Server builds a balanced paper at the adaptive difficulty
      │
      ▼
Student answers  ──►  Submit (or auto-submit on timeout)
      │
      ▼
Server grades and saves attempt + responses
      │
      ▼
Dashboard / Analytics / Recommendations / Study assistant
```

### Adaptive difficulty

| Latest accuracy | Next test |
|---|---|
| No previous attempt | Medium |
| Above 75% | Hard |
| 50% – 75% | Medium |
| Below 50% | Easy |

Questions are split evenly across the five subjects. If a subject does not have enough questions at the chosen level, other levels fill the gap.

---

##  Project Folder Structure

```text
LearnInSight/
├── app.py                  # Flask app: routes, analytics, ML, study assistant
├── database.py             # Schema creation and seed data (45 questions)
├── verify_tessy.py         # Integration tests (unittest)
├── requirements.txt        # Python dependencies
├── .env                    # Local API key (do not commit)
├── learninsight.db         # SQLite database used by the app
├── tessy.db                # Older database file, not used by the app
├── templates/
│   └── index.html          # Single-page UI
└── static/
    ├── css/
    │   └── styles.css      # Dark and light themes, layout
    └── js/
        ├── app.js          # Client-side logic
        └── video library.py  # Standalone helper, not imported by the app
```

---

## ⚙ Installation and Setup

### Prerequisites

- Python 3 (dependency install and tests were checked on Python 3.13)
- `pip` and Git
- An internet connection for Chart.js, fonts, YouTube embeds and Gemini

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
```

```bash
# Windows (PowerShell)
venv\Scripts\Activate.ps1

# macOS / Linux
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Keep local files out of Git**

Create a `.gitignore` before your first commit:

```gitignore
.env
*.db
__pycache__/
venv/
```

The database files can contain user accounts and password hashes. A fresh database is created automatically on first run.

---

##  Environment Variables and API Configuration

| Variable | Required | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | No | Enables Gemini replies in the study assistant |

Set it in a `.env` file in the project root:

```env
GEMINI_API_KEY=your_api_key_here
```

Or set it in the shell:

```bash
# Windows (PowerShell)
$env:GEMINI_API_KEY="your_api_key_here"

# macOS / Linux
export GEMINI_API_KEY="your_api_key_here"
```

- The system environment variable takes priority over `.env`.
- Without a key, the app still runs and the assistant uses its built-in replies.
- The key is application-wide, not per user.

>  **Gemini model update needed.** The code requests `gemini-1.5-flash`, which is [reported as shut down](https://manifest.build/models/gemini-api/gemini-1.5-flash/) in the Gemini API. Failed calls are caught silently and the rule-based replies are used instead. To restore AI replies, update the model name in `app.py` (it appears twice). The `google-generativeai` package is also deprecated in favour of [`google-genai`](https://ai.google.dev/gemini-api/docs/migrate).

---

##  Database Configuration

SQLite needs no server or credentials. The app uses `learninsight.db` in the project root.

```mermaid
erDiagram
    users ||--o{ quiz_attempts : takes
    quiz_attempts ||--o{ quiz_responses : contains
    questions ||--o{ quiz_responses : answered_in

    users {
        int id PK
        text username UK
        text email UK
        text password_hash
    }
    questions {
        int id PK
        text category
        text difficulty
        text question_text
        text correct_option
        text explanation
    }
    quiz_attempts {
        int id PK
        int user_id FK
        real score
        real accuracy
        int total_time_seconds
        text difficulty
    }
    quiz_responses {
        int id PK
        int attempt_id FK
        int question_id FK
        text selected_option
        int is_correct
        int time_taken_seconds
    }
    recommendation_resources {
        int id PK
        text topic UK
        text pdf_link
        text youtube_link
    }
```

**Automatic setup:** if `learninsight.db` does not exist, `python app.py` creates and seeds it.

**Manual setup:**

```bash
python database.py
```

> ⚠️ Running `database.py` on an existing database deletes and re-inserts all questions and resources. The new question IDs no longer match saved responses, so old attempt reviews break. Back up the file first.

---

##  How to Run the Project

```bash
python app.py
```

Open **http://127.0.0.1:5000**. Flask serves both the frontend and the API, so no separate frontend server is needed.

**First use**

1. Sign up for an account.
2. Open **Take Mock Test**, choose your settings and start.
3. Submit and review the explanations.
4. Take a **second test** before opening the Dashboard (see [Known Limitations](#-known-limitations)).
5. Explore **Performance Analysis**, **Recommendations** and **AI Assistant**.

> The app starts in Flask debug mode, which is for local development only.

---

##  Application Modules

### 1. Authentication and profile
Registration enforces unique usernames and emails. Passwords are stored as `salt:hash`. Login state is kept in a signed session cookie. The Profile screen updates the email address and can reset quiz history.

### 2. Mock test engine
The server picks random questions for each subject. The browser runs the timer, records time per question and auto-submits when time ends. Each correct answer is worth one point, with no negative marking.

### 3. Dashboard
Shows best score, average score, average accuracy, tests taken, strong topics (≥ 70%), weak topics (< 70%), change since the previous test, the prediction and an accuracy trend.

### 4. Performance analysis
| Chart | Shows |
|---|---|
| Score and accuracy trend | Last 10 attempts |
| Subject performance | Accuracy per subject |
| Response time | Average seconds per subject |
| Topic strength | Count of strong and weak subjects |

A table also lists the five most frequently missed questions.

### 5. Machine learning: performance prediction
Two `LinearRegression` models are fitted per user on each analytics request:

- **Input:** attempt number (1, 2, 3, …)
- **Targets:** score (model 1) and accuracy (model 2)
- **Output:** the values for the next attempt, limited to valid ranges

| Derived value | Rule |
|---|---|
| Trend | *Improving* if the accuracy slope is ≥ 3 points per attempt, *Needs Attention* if ≤ −3, otherwise *Stable* |
| Suggested difficulty | Hard if predicted accuracy ≥ 75%, Easy if < 50%, otherwise Medium |
| Readiness | *Exam ready* ≥ 80%, *Practice focused* ≥ 60%, otherwise *Foundation rebuild* |
| Confidence | Heuristic: `min(90, 45 + 8 × attempts)`, not a statistical confidence interval |

R², MAE, MSE and RMSE are returned by the API and printed to the server console. They are measured on the training data, so they describe fit rather than accuracy on future tests.

### 6. Study recommendations
Selects resources for subjects below 70% accuracy, or all five subjects if there are no weak ones. It builds a one-subject-per-day plan and embeds a YouTube lesson for each. The PDF links are placeholders (`example.com`).

### 7. Study assistant
A hybrid of rules and optional generative AI.

| You type | Behaviour |
|---|---|
| `Explain my last quiz mistakes` | Reviews a wrong answer from the selected test |
| `next`, `previous`, `first`, `last` | Moves between questions |
| `mock test 2`, `question 4`, `second mistake` | Jumps to a specific item |
| `explain in telugu`, `simple`, `shortcut` | Changes the style of explanation (richer with Gemini) |
| `What is my weakest topic?` | Answers from your statistics |
| `Suggest a study plan` | Returns a 3-day plan for the weakest subject |

For new, unattempted questions, the assistant is designed to give hints rather than final answers.

---

##  API Reference

All request and response bodies are JSON.  means login is required.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create an account and log in |
| POST | `/api/auth/login` | Log in |
| POST | `/api/auth/logout` | Log out |
| GET | `/api/auth/session` | Current session status |
| POST | `/api/auth/profile/update`  | Update email or Gemini key |
| POST | `/api/auth/reset_password` | Set a new password by email |
| GET | `/api/quiz/generate`  | New test (`question_count`, `minutes_per_question`) |
| POST | `/api/quiz/submit`  | Grade and save a test |
| GET | `/api/quiz/history` | All attempts |
| GET | `/api/quiz/attempt/<id>`  | One attempt in detail |
| GET | `/api/analytics/summary`  | Statistics, trends and prediction |
| POST | `/api/analytics/reset`  | Delete your quiz history |
| GET | `/api/recommendations`  | Resources and study plan |
| POST | `/api/ai/chat`  | Message the study assistant |

---

##  Testing

`verify_tessy.py` contains five integration tests covering the database schema, authentication, quiz generation, grading with analytics, and recommendations with the assistant.

>  **Run the tests on a copy of the project.** They use the real `learninsight.db`, and the profile test **overwrites `GEMINI_API_KEY` in `.env`** with a dummy value.

```bash
python -m unittest verify_tessy -v
```

**Current result: 4 pass, 1 error.** `test_quiz_evaluation_and_pandas_analytics` hits the single-attempt bug described below.

**Manual check:** register, complete two tests, then confirm that the Dashboard, analytics charts, history, recommendations and chat all load.

---

##  Known Limitations

This is a learning project and is **not ready for public deployment**.

| Area | Limitation |
|---|---|
|  Analytics | With exactly one attempt, `/api/analytics/summary` returns HTTP 500 because the evaluation metrics are never assigned. It works from the second attempt. |
|  Password reset | Anyone who knows an email address can set a new password. No verification is performed. |
|  Web security | No CSRF protection or rate limiting, CORS allows all origins with credentials, and some text is inserted with `innerHTML`. |
|  Sessions | The secret key is regenerated on each restart, which logs everyone out. |
|  Data integrity | Foreign keys are not enabled on app connections, so resetting history leaves orphaned response rows. |
|  Question bank | Only 45 questions, so repeats are common. The `RECREATION` reasoning question has a faulty explanation. |
|  Resources | PDF links are placeholders. |

---

##  Future Enhancements

*Proposed improvements. None of these are implemented yet.*

- [ ] Fix the single-attempt analytics error
- [ ] Add email-verified password reset, CSRF protection and rate limiting
- [ ] Move to the `google-genai` SDK and a supported Gemini model
- [ ] Enable foreign keys and load the secret key from the environment
- [ ] Expand and review the question bank; add an admin screen
- [ ] Replace placeholder PDFs with real study material
- [ ] Use an isolated test database
- [ ] Evaluate predictions on held-out data with richer features
- [ ] Add production deployment configuration

---

##  Author and Contact

| | |
|---|---|
| **Name** | `<koushik>` |
| **Email** | `<vkoushik2006@gmail.com>` |
| **GitHub** | `https://github.com/<koushik-0716>` |
| **LinkedIn** | `https://linkedin.com/in/<koushik-vandana-67799629b/>` |
