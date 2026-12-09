# MediScan AI

> An AI-powered clinical decision support platform for preliminary malaria and typhoid risk assessment in Lagos State, Nigeria.

**Project status:** Initial development  
**Working product name:** MediScan AI (subject to naming and trademark checks)  
**Database:** Neon PostgreSQL  
**Primary intelligence:** Machine learning  
**Conversational assistant:** Google Gemini API

---

## 1. Project overview

MediScan AI is a proposed healthcare technology platform that connects patient-reported symptoms, preliminary machine-learning risk assessment, laboratory evidence and healthcare professional review.

The platform is being developed as an academic software engineering project. Its primary research contribution is an explainable machine-learning pipeline for preliminary risk assessment of malaria and typhoid, including possible co-infection where the available clinical data supports that outcome.

**MediScan AI is not a diagnostic device and must not claim to confirm malaria or typhoid from symptoms alone.** All risk outputs must be clearly labelled as preliminary and must encourage appropriate testing and professional evaluation.

## 2. Problem statement

Malaria and typhoid can present with overlapping, non-specific symptoms such as fever, headache, weakness, chills, nausea and abdominal discomfort. Symptoms alone cannot reliably distinguish these illnesses.

Patients need clearer guidance about appropriate next steps, while healthcare professionals need structured information that brings together reported symptoms, preliminary risk estimates and laboratory evidence.

This project explores whether a locally relevant, explainable decision-support workflow can make that information easier to organise and review.

## 3. Product vision

Build a human-centred, mobile-first and clinically responsible platform that supports the journey:

**Patient assessment → Safety screening → ML risk assessment → Explanation → Laboratory evidence → Professional review → Follow-up**

### Product principles

- Clinical safety before prediction.
- Evidence and uncertainty over false certainty.
- Healthcare professionals remain responsible for clinical decisions.
- Patient privacy and data minimisation by design.
- Accessible experiences for mobile and low-bandwidth use.
- No fabricated datasets, model metrics or clinical claims.

## 4. Target users and roles

### Patients
- Register and sign in.
- Complete a guided symptom assessment.
- View preliminary risk assessment results and explanations.
- Record available laboratory results.
- Ask general health education questions.
- Review assessment history and professional follow-up status.

### Healthcare professionals
- Access only authorised patient records.
- Review submitted assessments and risk explanations.
- Review laboratory evidence and its verification status.
- Add clinical notes and professional decisions.
- Update review and follow-up status.

### Administrators
- Manage user and professional accounts.
- Monitor platform activity and system health.
- Review audit records.
- Manage approved application configuration.

Use role-based access control throughout the application. A patient must never be able to access another patient's records.

## 5. End-to-end application workflow

1. A visitor opens the public landing page and learns what the platform does and does not do.
2. A patient creates an account and signs in.
3. The patient completes a guided questionnaire containing only relevant, clinically reviewed questions.
4. The backend validates the submission and checks for urgent warning signs.
5. Urgent warning signs trigger clear escalation guidance. The application must not delay urgent care while generating a prediction.
6. If appropriate, the ML service processes the validated features and returns preliminary risk estimates.
7. The explainability layer identifies relevant contributing factors and communicates uncertainty.
8. The assessment and prediction metadata are stored in Neon PostgreSQL.
9. The Gemini assistant may explain general concepts and the displayed result in plain language.
10. The patient or an authorised professional can record laboratory evidence.
11. An authorised healthcare professional can review the case and document a decision.
12. The patient can view permitted history and follow-up information.

## 6. Functional requirements

### 6.1 Public landing page
Build a complete responsive landing page containing:
- Navigation and clear calls to action.
- A meaningful healthcare-focused hero section.
- The problem and product purpose.
- How the platform works.
- Patient and professional features.
- A clear explanation of machine learning and its limitations.
- Privacy, safety and trust information.
- Frequently asked questions.
- Footer and contact/help information.

Visual direction: premium clinical SaaS, human, calm and trustworthy. Use authentic healthcare imagery only where it adds meaning and can be used lawfully. Use official technology logos and a consistent icon set only where useful. Avoid generic AI illustrations, robots, random decorative graphics, unrelated stock photos and excessive gradients. Keep the product name and brand assets configurable until naming checks are complete.

### 6.2 Authentication and account management
- Patient registration and login.
- Secure professional onboarding or invitation.
- Logout and session handling.
- Protected routes and APIs.
- Password hashing and secure credential handling.
- Role and permission checks on the backend.

### 6.3 Patient dashboard
- Overview and recent activity.
- Start a new assessment.
- Assessment history.
- Result details and explanations.
- Laboratory records.
- Professional review status.
- Health assistant.
- Profile and account settings.

### 6.4 Assessment questionnaire
Collect relevant information such as:
- Age or age range, as clinically appropriate.
- Reported symptoms and duration.
- Symptom severity, where clinically justified.
- Relevant medical history and risk factors.
- Available vital signs.
- Previous treatment information, where relevant.
- Existing laboratory results.

Requirements:
- Guided, accessible and mobile-friendly flow.
- Input validation and helpful error messages.
- Progress indication.
- Conditional questions only when clinically justified.
- Clear emergency warning-sign messaging.
- Do not collect unnecessary personal information.

The final questionnaire and feature definitions must be reviewed by a qualified healthcare professional before clinical use.

### 6.5 Machine-learning risk assessment
This is the primary research contribution.

Use Python, Pandas, NumPy and Scikit-learn. Investigate appropriate baseline and candidate models such as Logistic Regression, Random Forest and Gradient Boosting. Consider XGBoost only if justified by the data and evaluation.

Potential outcomes may include:
- Malaria risk estimate.
- Typhoid risk estimate.
- Possible co-infection.
- Other or uncertain presentation.

Only implement classes supported by the dataset's labels and clinical review. Do not force every case into a disease category.

The pipeline must:
1. Validate input features.
2. Apply documented preprocessing.
3. Handle missing values appropriately.
4. Load a versioned, trained model.
5. Generate risk estimates.
6. Return uncertainty and explanation metadata where supported.
7. Record model version and prediction timestamp.
8. Fail safely when required inputs are missing or invalid.

Evaluation must address:
- Dataset provenance, permissions and label quality.
- Missingness and class imbalance.
- Data leakage.
- Patient-level separation between training and test data where applicable.
- Cross-validation and independent test evaluation.
- Precision, recall, F1-score and confusion matrix.
- Calibration and threshold selection.
- Performance across relevant demographic groups.
- Limitations and external validity.

Never invent model accuracy or present an unvalidated model as clinically ready.

**Demonstration mode:** If suitable clinical data is not available, use clearly labelled synthetic or demonstration data only to test software plumbing. Synthetic data must not be used to claim clinical performance or diagnostic validity. The UI must visibly identify demonstration results.

### 6.6 Explainability
Investigate suitable approaches such as model feature importance, SHAP or LIME where appropriate.

Explain:
- Which available inputs contributed to the estimate.
- Which information was missing.
- What the model cannot determine.
- Why the output is uncertain.
- What appropriate next steps may be.

Feature contribution is not proof of causation or diagnosis.

### 6.7 Gemini health education assistant
Integrate Gemini through the backend only.

Allowed responsibilities:
- Explain general health information in plain language.
- Explain what the platform's preliminary risk output means.
- Explain common laboratory testing concepts.
- Encourage appropriate professional evaluation.
- Recognise questions that require a clinician or urgent care.

Prohibited behaviour:
- Definitive diagnosis.
- Medication prescribing or dosage recommendations.
- Unsupported treatment instructions.
- Overriding emergency escalation rules.
- Claiming to replace a healthcare professional.

Do not send identifiable patient information to an external AI service without an approved privacy and data-processing arrangement. Keep API keys in server-side environment variables and never expose them in frontend code.

### 6.8 Laboratory records
Allow authorised users to record relevant test details, including test type, date, result, source and verification status.

Examples include malaria microscopy, malaria rapid diagnostic tests and blood culture.

Clinical guardrails:
- Malaria assessment should encourage appropriate parasite-based testing, such as microscopy or a suitable rapid diagnostic test.
- Blood culture is the preferred confirmatory method for typhoid.
- A single Widal test must not be presented as definitive confirmation of typhoid.
- Clearly distinguish patient-reported results from verified laboratory records.

### 6.9 Healthcare professional dashboard
- Assessment review queue.
- Authorised patient information.
- Assessment and prediction details.
- Model explanation and limitations.
- Laboratory evidence.
- Clinical notes.
- Review status and follow-up records.

### 6.10 Administration
- User and professional account management.
- Platform activity and health monitoring.
- Audit log access for authorised administrators.
- Configuration management.

## 7. Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js and TypeScript |
| Styling | Tailwind CSS |
| UI components | shadcn/ui |
| Icons | Lucide |
| Backend | Python and FastAPI |
| Database | Neon PostgreSQL |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| Data processing | Pandas and NumPy |
| Machine learning | Scikit-learn |
| Conversational AI | Google Gemini API |
| API style | REST |
| Version control | Git and GitHub |
| Frontend hosting | Vercel |
| Backend hosting | Python-compatible hosting |

Use modular, maintainable architecture. Keep the frontend, backend, ML pipeline and documentation logically separated.

## 8. Proposed repository structure

```text
mediscan/
├── frontend/
│   ├── app/
│   ├── components/
│   ├── features/
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── types/
│   └── public/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── database/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── ml/
│   │   └── main.py
│   ├── tests/
│   └── requirements.txt
├── research/
│   ├── competitor-analysis.md
│   ├── dataset-assessment.md
│   ├── model-evaluation.md
│   └── clinical-safety.md
├── docs/
│   ├── architecture.md
│   ├── database-schema.md
│   ├── api-documentation.md
│   └── implementation-plan.md
├── .env.example
├── .gitignore
└── README.md
```

The AI development agent may refine this structure when there is a clear technical reason. Do not create unnecessary abstractions or put the entire application into one file.

## 9. Database design

Neon PostgreSQL is the primary relational database.

Proposed entities:
- `users`: identity, authentication reference and role.
- `patient_profiles`: minimum necessary patient profile data.
- `assessments`: assessment session and submitted information.
- `symptoms`: structured symptom entries linked to assessments.
- `predictions`: model outputs, model version and timestamps.
- `laboratory_results`: test details, result source and verification status.
- `clinical_reviews`: professional review and clinical notes.
- `follow_up_records`: follow-up status and actions.
- `chat_sessions`: assistant conversation metadata.
- `chat_messages`: messages, with strict privacy controls.
- `audit_logs`: security-sensitive activity records.

Define appropriate primary keys, foreign keys, constraints, indexes, timestamps and relationships. Use SQLAlchemy models and Alembic migrations. Document the schema before implementing feature endpoints.

## 10. Backend API outline

Use versioned REST endpoints. Proposed groups:

```text
/api/v1/auth
/api/v1/users
/api/v1/patients
/api/v1/assessments
/api/v1/predictions
/api/v1/laboratory-results
/api/v1/clinical-reviews
/api/v1/follow-ups
/api/v1/chat
/api/v1/admin
```

Example operations:

```text
POST   /api/v1/auth/register
POST   /api/v1/auth/login
GET    /api/v1/patients/me
GET    /api/v1/assessments
POST   /api/v1/assessments
GET    /api/v1/assessments/{assessment_id}
POST   /api/v1/predictions/assess
GET    /api/v1/predictions/{prediction_id}
POST   /api/v1/laboratory-results
GET    /api/v1/laboratory-results
POST   /api/v1/clinical-reviews
GET    /api/v1/clinical-reviews
POST   /api/v1/chat/message
```

These are proposed contracts. Refine them during architecture planning and document the final API using FastAPI's OpenAPI support. Enforce authorisation on every protected endpoint.

## 11. Environment configuration

Create a safe `.env.example` file with placeholders:

```env
# Database
DATABASE_URL=

# Authentication
SECRET_KEY=

# Gemini
GEMINI_API_KEY=

# Application URLs
BACKEND_URL=
FRONTEND_URL=

# Runtime
ENVIRONMENT=development
```

Never commit real secrets. Do not put database credentials, signing keys or Gemini API keys in client-side variables. Configure production secrets through the hosting provider.

## 12. Security, privacy and safety

Implement:
- Secure authentication and password hashing.
- Backend-enforced role-based access.
- Input validation and safe error handling.
- HTTPS in deployed environments.
- Server-side secret management.
- Audit logging for sensitive actions.
- Data minimisation and retention rules.
- Backups and recovery planning.
- Protection against common web vulnerabilities.
- Clear emergency escalation messaging.
- Appropriate access controls for patient and chat records.

Review the Nigeria Data Protection Act 2023 and applicable healthcare data protection requirements. Obtain appropriate institutional, ethical and clinical approvals before using real patient data or conducting clinical evaluation.

## 13. Design direction

The product should feel like a premium, trustworthy clinical SaaS platform.

Suggested palette:
- Deep navy.
- White.
- Medical blue.
- Teal.
- Light grey.
- Charcoal.

Use a consistent typography system such as Inter. Prioritise readable text, accessible contrast, clear hierarchy, useful whitespace, predictable navigation and responsive layouts.

Build real interface states: loading, empty, error, success, validation and permission-denied states. Avoid decorative elements that do not improve understanding or usability.

## 14. Development roadmap

1. **Research and planning:** competitor review, clinical workflow, dataset investigation, architecture, database schema and UI planning.
2. **Foundation:** repository setup, Next.js, FastAPI, Neon connection, authentication and migrations.
3. **Frontend:** landing page, patient dashboard, questionnaire, result views and professional dashboard.
4. **Backend:** patient management, assessment APIs, database persistence, laboratory records and professional review.
5. **Machine learning:** data preparation, baseline models, evaluation, explainability and prediction API.
6. **Gemini:** safe backend integration and health education interface.
7. **Testing and deployment:** unit, API and integration tests, security review, deployment and documentation.

### Aggressive seven-day MVP target

| Day | Target |
| --- | --- |
| 1 | Research, architecture, dataset assessment, schema and UI plan |
| 2 | Landing page, authentication and frontend foundation |
| 3 | Backend, Neon integration and assessment workflow |
| 4 | ML pipeline and prediction API |
| 5 | Professional dashboard, laboratory records and Gemini |
| 6 | Integration, testing and security |
| 7 | Deployment, documentation and final review |

This is a demanding MVP schedule. Dataset access, clinical review and validation may require more time. Do not claim clinical validation merely because the software runs.

## 15. Acceptance criteria

The functional MVP should:
- Provide a responsive public landing page.
- Support secure patient and professional authentication.
- Enforce role-based access.
- Save and retrieve records from Neon PostgreSQL.
- Support a guided assessment workflow.
- Validate inputs on the backend.
- Run a documented ML pipeline or clearly labelled demonstration mode.
- Display risk estimates, explanations and uncertainty.
- Store laboratory records and verification status.
- Allow authorised professional review.
- Integrate Gemini through the backend with safety controls.
- Include loading, error, empty and success states.
- Include meaningful automated tests.
- Include setup and technical documentation.

Clinical readiness is not an MVP acceptance criterion. It requires separate clinical, ethical, regulatory and performance validation.

## 16. Clinical and research constraints

These requirements are mandatory:

1. Symptoms alone cannot confirm malaria or typhoid.
2. The platform must not present preliminary risk estimates as diagnoses.
3. Follow appropriate parasite-based malaria testing guidance.
4. Blood culture is preferred for confirming typhoid.
5. A single Widal test must not be treated as definitive proof of typhoid.
6. Consider co-infection only where the data and clinical review support it.
7. Communicate uncertainty and missing information.
8. Escalate urgent warning signs without waiting for a model result.
9. Never represent synthetic data as real clinical evidence.
10. Support every model performance claim with reproducible evaluation.
11. Healthcare professionals retain responsibility for clinical decisions.
12. Gemini must not prescribe or override safety rules.

## 17. Instructions to the AI development agent

You are the lead software engineer for this project. Read this entire README before writing code.

### Step 1: Understand
- Identify all product modules and user roles.
- Understand the technology stack and constraints.
- Identify dependencies and unresolved decisions.

### Step 2: Research
- Review existing malaria and typhoid decision-support research and relevant products.
- Investigate suitable, legally accessible and clinically labelled datasets.
- Review relevant clinical guidance.
- Document sources, findings, limitations and open questions.
- Do not fabricate findings or claim a dataset is available without verifying access and permissions.

### Step 3: Plan before building
Create and populate:
- `research/competitor-analysis.md`
- `research/dataset-assessment.md`
- `research/model-evaluation.md`
- `research/clinical-safety.md`
- `docs/architecture.md`
- `docs/database-schema.md`
- `docs/implementation-plan.md`

Present the proposed architecture, database design, data strategy and implementation sequence for review before building the complete application.

### Step 4: Establish the foundation
Set up the monorepo, frontend, backend, environment configuration, Neon connection strategy and initial migrations. Include clear local development instructions.

### Step 5: Build incrementally
Implement manageable modules in priority order. Connect features to real backend services where required. Clearly label any temporary mock or demonstration data.

### Step 6: Test continuously
Test authentication, permissions, database persistence, API validation, ML input handling, error states and responsive behaviour after each major feature.

### Step 7: Maintain documentation
Update this README when the actual architecture, setup instructions or implemented functionality changes. Do not document planned features as completed features.

### Final instruction

Build a secure, maintainable and functional application. Prioritise correctness, clinical responsibility and working functionality over superficial visual polish.

The goal is not simply to build an AI healthcare website. The goal is to build a responsible clinical decision-support platform with a credible and reproducible machine-learning research contribution.
