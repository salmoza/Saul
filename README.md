<div align="center">

<img src="mobile/assets/images/logo.svg" alt="Saul logo" width="84" height="84" />

# Saul

**Smart Study Advisor**

Course recommendation app built with Django, SWI-Prolog, Google Gemini, and Expo.

<p>
  <img src="https://img.shields.io/badge/Django-4.2-092E20?style=flat-square&logo=django&logoColor=white" alt="Django 4.2" />
  <img src="https://img.shields.io/badge/SWI--Prolog-9.0-E65100?style=flat-square" alt="SWI-Prolog 9.0" />
  <img src="https://img.shields.io/badge/Gemini-3.5%20Flash--Lite-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini 3.5 Flash-Lite" />
  <img src="https://img.shields.io/badge/Expo-54-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo 54" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
</p>

<p>
  <a href="#architecture-and-stack">Architecture</a> ·
  <a href="#paradigm-usage">Paradigms</a> ·
  <a href="#prolog-knowledge-base">Knowledge base</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#api-overview">API</a>
</p>

</div>

Students pick a major, mark the topics they enjoy and the courses they have already passed, and optionally set a preferred difficulty. The app recommends unlocked next courses through two separate backends: a deterministic SWI-Prolog inference engine and a Google Gemini (`gemini-3.5-flash-lite`) pipeline that reads the prerequisite graph from SQLite.

## Demo

https://github.com/user-attachments/assets/058ef57e-0dfa-432e-80fc-efe5a81e0f0b


## Architecture and stack

The Expo app (iOS, Android, and Web) talks to a single Django REST server over HTTP. Django serves catalog queries from SQLite (`25` majors, `550` courses, `62` topics) and routes recommendation requests either to SWI-Prolog via `pyswip` or to the Gemini API via `google-genai`.

| Layer | Technology |
| :--- | :--- |
| Mobile and web client | React Native `0.81.5`, Expo `54`, `expo-router`, TypeScript `5.9` |
| Backend API | Python `3.12`, Django `4.2`, Django REST Framework, `django-cors-headers`, `django-environ` |
| Logic engine | SWI-Prolog via `pyswip` (`backend/api/prolog/rules.pl`, 1,207 lines) |
| AI pipeline | Google Gemini API (`models/gemini-3.5-flash-lite`) via `google-genai` |
| Database | SQLite (`backend/db.sqlite3`) |

<details>
<summary>Repository layout</summary>

```text
Saul/
├── mobile/
│   ├── app/
│   │   ├── _layout.tsx         Root navigation stack
│   │   └── (tabs)/
│   │       ├── index.tsx       Major picker screen
│   │       ├── advisor.tsx     Topic, completed course, difficulty form and results
│   │       ├── index.styles.ts Styles for the major picker
│   │       ├── advisor.styles.ts Styles for the advisor screen
│   │       └── theme.ts        Shared dark and gold palette tokens
│   ├── assets/                 App icons and splash assets
│   ├── components/             Shared Expo UI components
│   ├── constants/              Shared theme constants
│   ├── hooks/                  Color scheme and theme hooks
│   └── package.json            Expo and React Native dependencies
├── backend/
│   ├── api/
│   │   ├── models.py           Major and Course ORM models
│   │   ├── views.py            REST endpoints
│   │   ├── urls.py             Route definitions
│   │   ├── prolog_engine.py    Dynamic fact assertion, fallback queries, cleanup
│   │   ├── ai_is_calling.py    Prompt builder, Gemini call, JSON parser
│   │   ├── prolog/rules.pl     Course facts, prerequisites, recommendation rules
│   │   └── management/commands/load_prolog.py  Syncs rules.pl into SQLite
│   ├── backend/settings.py     Django config and GEMINI_API_KEY loader
│   ├── db.sqlite3              Seeded SQLite database
│   └── requirements.txt        Python dependencies
└── scripts/                    Helper scripts (query_db.py, update_colors.py, reset-project.js)
```

</details>

## Paradigm usage

This project combines four programming paradigms across the backend:

| Paradigm | Location | How it is used |
| :--- | :--- | :--- |
| Logic | `backend/api/prolog/rules.pl` | Declares course facts, prerequisite edges, transitive completion rules, and fallback recommendation queries. |
| Object-oriented | `backend/api/models.py` | Models `Major` and `Course` with many-to-many major and self-referential prerequisite relationships. |
| Functional | `backend/api/ai_is_calling.py` | Normalizes topics with `map` and `lambda`, and isolates prompt building (`build_prompt`) and response parsing (`parse`) as pure functions. |
| Imperative | `backend/api/prolog_engine.py`, `backend/api/views.py` | Asserts request facts in order, runs fallback queries sequentially, collects unique results, and retracts dynamic facts afterward. |

## Prolog knowledge base

`backend/api/prolog/rules.pl` defines the academic ruleset:

- Course facts use `course(Name, Difficulty, Topic, Major)` across 25 majors and 550 courses.
- Prerequisite facts use `prerequisite(Course, PrerequisiteCourse)`.
- Per-request dynamic predicates (`completed/1`, `student_preference/1`, `prefers_difficulty/1`, `student_major/1`) are asserted before querying and retracted afterward.
- `major_matches/1` accepts any major when no `student_major/1` fact is asserted.
- `effectively_completed/1` infers prerequisite completion transitively (completing `math2` marks `math1` as completed).

### Fallback chain

When strict filters return no courses, `get_recommendations` relaxes constraints in order and returns a `filter_message` describing what was dropped:

1. Strict: topic, difficulty, and major (`recommend/2`).
2. Drop topic: difficulty and major (`recommend_any_topic/2`).
3. Drop difficulty: topic and major (`recommend_any_difficulty/2`).
4. Drop both: major only (`recommend_any_difficulty_topic/2`).

Each level handles both courses with prerequisites and courses with none.

## Quick start

### Prerequisites

- Python `3.12+`
- Node.js `20+` and npm
- SWI-Prolog (`sudo apt install swi-prolog` on Debian/Ubuntu)
- A Google Gemini API key (only required for `/api/recommend/ai/`)

### 1. Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create `backend/.env` with your Gemini key:

```env
GEMINI_API_KEY=your_key_here
```

Apply migrations if needed and start the Django server:

```bash
python manage.py migrate
python manage.py runserver
```

To reload SQLite from `backend/api/prolog/rules.pl`:

```bash
python manage.py load_prolog
```

### 2. Mobile and web app

```bash
cd mobile
npm install
npx expo start
```

Press `w` to open the web build, or scan the QR code with Expo Go on a phone. On Android emulators the client calls `http://10.0.2.2:8000`; on web and iOS simulators it calls `http://127.0.0.1:8000`.

## API overview

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/majors/` | List all majors |
| `GET` | `/api/courses/?major=<name>` | List course names for a major |
| `GET` | `/api/topics/?major=<name>` | List distinct topics for a major |
| `POST` | `/api/recommend/prolog/` | Recommend courses with SWI-Prolog |
| `POST` | `/api/recommend/ai/` | Recommend courses with Gemini `3.5 Flash-Lite` |

Both recommendation endpoints accept the same JSON payload:

```json
{
  "liked_topics": ["mathematics", "algorithms"],
  "completed_courses": ["math1", "math2"],
  "preferred_difficulty": "hard",
  "major": "computer_and_systems"
}
```

Example response shape:

```json
{
  "recommendations": [
    { "course_name": "data_structures", "difficulty": "hard" }
  ],
  "filter_message": "Applied filters: topic, difficulty, major"
}
```

`/api/recommend/ai/` returns the `recommendations` array without `filter_message`.

## Configuration notes

- `backend/.env` is ignored by `.gitignore` (`*.env`). Never commit API keys.
- `CORS_ALLOW_ALL_ORIGINS = True` and `DEBUG = True` are enabled in `backend/backend/settings.py` for local development.
