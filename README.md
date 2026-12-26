
# FlowPilot AI — AI Workflow Automation Advisor

### Discover Automation Opportunities. Quantify ROI. Build Your AI Roadmap.

[![Live Application](https://img.shields.io/badge/Live%20Application-FlowPilot%20AI-6366f1?style=for-the-badge)](https://flowpilot-ai-chi.vercel.app/dashboard)
[![Next.js](https://img.shields.io/badge/Frontend-Next.js-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![Python](https://img.shields.io/badge/Backend-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![AI](https://img.shields.io/badge/AI-OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)

## Overview

FlowPilot AI is an AI workflow automation advisory platform designed to help startups and growing businesses understand their operational processes, identify automation opportunities, estimate potential returns, and plan their AI adoption journey.

The platform brings together business process discovery, automation opportunity analysis, workflow visualization, financial projections, risk assessment, and implementation planning in one interface.

Instead of approaching AI adoption as a collection of disconnected tools, FlowPilot provides a structured approach to understanding where automation can create operational value.

**Core concept:**

Discover business processes → Identify automation opportunities → Evaluate feasibility and impact → Calculate ROI → Build an implementation roadmap.

## Live Application

Explore the deployed application:

**[FlowPilot AI Dashboard](https://flowpilot-ai-chi.vercel.app/dashboard)**

## The Problem

Businesses often perform repetitive operational tasks across sales, customer support, reporting, finance, and administration.

However, adopting AI and automation is not always straightforward.

Common challenges include:

- Limited visibility into time-consuming business processes.
- Difficulty identifying which workflows are suitable for automation.
- Uncertainty around implementation costs and expected ROI.
- A fragmented landscape of AI tools and automation platforms.
- Lack of a structured roadmap for introducing automation.
- Difficulty evaluating operational, privacy, and compliance risks.

FlowPilot AI aims to bring these considerations together into a single advisory workflow.

## Core Features

### 1. AI Founder Discovery Interview

A guided discovery experience designed to understand a company's operations.

The interview covers:
- Business departments and processes.
- Time spent on recurring activities.
- Existing software and tools.
- Operational bottlenecks and pain points.

The backend also includes OpenAI-powered conversation and structured data extraction endpoints.

### 2. Business Process Discovery

Organizes operational information into structured business processes.

Each process can include:
- Department.
- Frequency.
- Weekly time commitment.
- People involved.
- Description and pain points.
- Existing tools.
- Automation potential.
- Implementation complexity.

The backend includes rule-based automation-potential and complexity scoring.

### 3. Digital Twin Workflow Visualization

Visualizes existing manual workflows alongside proposed automated workflows.

The workflow engine represents:
- Manual reviews and data entry.
- Decision points.
- Automated processing stages.
- System integrations.
- Workflow outcomes.

The backend provides before-and-after workflow graph data, while the frontend uses React Flow for visualization.

### 4. Automation Opportunity Analysis

Presents automation opportunities with structured evaluation metrics:

- Feasibility score.
- Business impact score.
- ROI score.
- Estimated hours saved per week.
- Estimated annual cost savings.
- Implementation effort.
- Time to value.
- Recommended tools.
- Risk level.

The available backend includes curated opportunity datasets and API endpoints for returning these assessments.

### 5. Interactive ROI Calculator

Evaluates the potential financial impact of automation.

The calculation includes:
- Weekly hours saved.
- Annual hours recovered.
- Estimated annual savings.
- Implementation cost.
- ROI percentage.
- Payback period.
- Three-year estimated value.
- Monthly cumulative savings projections.

The frontend also supports dynamic ROI calculations using adjustable financial assumptions.

### 6. Risk & Compliance Analysis

Provides a structured assessment of automation-related risks, including:

- Data privacy.
- Model accuracy.
- Vendor dependency.
- Change management.
- Security.
- Compliance considerations.

The backend provides predefined risk assessments and mitigation recommendations.

### 7. AI Implementation Roadmap

Organizes automation initiatives into phased implementation plans.

The roadmap includes:
- Quick Wins.
- Core Automation.
- Advanced AI Agents.

Each phase can contain implementation tasks, priorities, estimated duration, ownership, recommended tools, and estimated value.

### 8. AI Tool Marketplace

A curated directory of AI and automation products.

The marketplace includes:
- Tool categories.
- Vendors.
- Descriptions.
- Pricing models.
- Integration complexity.
- Use cases.
- Ratings.
- Official product links.

The backend also includes an endpoint for recommending tools based on opportunity data.

### 9. Executive PDF Reports

Generates PDF advisory reports containing:
- Executive ROI summaries.
- Estimated financial benefits.
- Automation opportunities.
- Implementation recommendations.

PDF generation is handled by the Python backend using ReportLab.

### 10. Responsive Dashboard

The application includes a dark-themed dashboard with navigation across its advisory modules, interactive visualizations, and persistent client-side application state.

## How It Works

FlowPilot follows a structured automation advisory workflow:

1. **Business Discovery** — Understand the company's operations through a guided interview.
2. **Process Structuring** — Organize business activities, tools, time commitments, and operational bottlenecks.
3. **Opportunity Analysis** — Evaluate processes for automation potential and identify possible solutions.
4. **Workflow Visualization** — Compare existing manual workflows with proposed automated workflows.
5. **Financial Evaluation** — Estimate savings, implementation costs, ROI, and payback periods.
6. **Risk Assessment** — Review privacy, security, model accuracy, and organizational considerations.
7. **Implementation Planning** — Organize initiatives into a phased automation roadmap.
8. **Executive Reporting** — Generate a consolidated PDF advisory report.

## System Architecture

```mermaid
flowchart TD
    A["Business User"] --> B["Next.js Frontend"]
    B --> C["Discovery Interview"]
    C --> D["Python Quart API"]
    D --> E["OpenAI LLM Service"]
    D --> F["Process Analysis"]
    F --> G["Automation Opportunities"]
    G --> H["Workflow Visualization"]
    G --> I["ROI Calculation"]
    G --> J["Risk Analysis"]
    I --> K["Implementation Roadmap"]
    J --> K
    K --> L["Executive PDF Report"]
    D <--> M["Supabase Integration"]
    B --> N["Zustand State Management"]
```

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| Next.js 16 | Application framework |
| React 19 | Component-based UI |
| TypeScript | Type-safe application development |
| Tailwind CSS | Styling and responsive layouts |
| Framer Motion | UI animations |
| React Flow | Workflow graph visualization |
| Recharts | Data visualization |
| Zustand | Global application state |
| Supabase JS | Database client integration |
| Lucide React | Interface icons |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Quart | Asynchronous web framework |
| Hypercorn | ASGI server |
| OpenAI API | LLM conversation and structured extraction |
| Supabase Python Client | Database integration |
| ReportLab | PDF report generation |
| Pydantic | Data validation |

### Infrastructure

- Vercel — Frontend deployment target.
- Render — Backend deployment configuration.
- Supabase — Database integration.
- Environment-based configuration for external services.

## Project Structure

```text
FlowPilot-AI/
│
├── frontend/
│   ├── app/
│   │   ├── (dashboard)/
│   │   │   └── dashboard/
│   │   │       ├── interview/
│   │   │       ├── processes/
│   │   │       ├── workflow/
│   │   │       ├── opportunities/
│   │   │       ├── roi/
│   │   │       ├── roadmap/
│   │   │       ├── marketplace/
│   │   │       ├── risk/
│   │   │       └── report/
│   │   ├── onboarding/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   │
│   ├── components/
│   ├── lib/
│   ├── store/
│   ├── types/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── app/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   │   └── ai/
│   │   │       └── prompts/
│   │   ├── config.py
│   │   └── __init__.py
│   │
│   ├── .env.example
│   ├── requirements.txt
│   ├── run.py
│   └── render.yaml
│
├── docs/
│   ├── ai-pipeline.md
│   ├── api-reference.md
│   ├── architecture.md
│   ├── backend.md
│   ├── database-schema.md
│   ├── deployment.md
│   └── ...
│
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm.
- Python 3.
- OpenAI API key (for live LLM functionality).
- Supabase project credentials (when using the live database integration).

### 1. Clone the Repository

```bash
git clone https://github.com/akshat1509-web/FlowPilot-AI.git

cd FlowPilot-AI
```

### 2. Set Up the Frontend

```bash
cd frontend

npm install

npm run dev
```

The frontend will be available at:

```text
http://localhost:3000
```

### 3. Configure the Backend

Open a second terminal:

```bash
cd FlowPilot-AI/backend
```

Create and activate a virtual environment.

**Windows:**

```bash
python -m venv venv

venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv venv

source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file using the supplied example:

```bash
```

Copy `backend/.env.example` to `backend/.env` and configure the required values:

```env
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4o
OPENAI_EMBEDDING_MODEL=text-embedding-3-small

SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your_supabase_service_role_key
SUPABASE_ANON_KEY=your_supabase_anon_key

FLASK_ENV=development
CORS_ORIGINS=http://localhost:3000
SECRET_KEY=replace_with_a_secure_secret
PORT=8000
```

**Security:** Keep `.env` files and service-role keys private. Never expose the Supabase service-role key in frontend code or commit it to GitHub.

### 4. Run the Backend

From the `backend/` directory:

```bash
python run.py
```

The API will be available at:

```text
http://localhost:8000
```

### 5. Connect Frontend and Backend

The frontend API client uses:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

Create `frontend/.env.local` with this value for local development.

Restart the frontend after changing environment variables.

## Backend API Modules

The Quart backend registers the following API groups:

| API Prefix | Responsibility |
|---|---|
| `/api/health` | Health checks |
| `/api/interview` | Interview and structured extraction |
| `/api/processes` | Business process analysis |
| `/api/workflow` | Workflow graph generation |
| `/api/opportunities` | Automation opportunity analysis |
| `/api/roi` | ROI calculations |
| `/api/roadmap` | Implementation roadmap |
| `/api/marketplace` | AI tool catalogue and recommendations |
| `/api/risk` | Risk and compliance analysis |
| `/api/report` | PDF report generation |

Refer to the `docs/` directory for additional technical documentation.

## Implementation Notes

The repository contains the original frontend and backend application code, along with AI service integrations and supporting documentation.

Some advisory modules currently use predefined or mock datasets and rule-based calculations. The OpenAI service supports live LLM requests when configured with an API key and falls back to mock responses when no key is supplied.

The frontend also includes local mock fallback data when the backend API is unavailable. ROI figures, opportunity scores, risk assessments, and roadmap estimates should therefore be treated as illustrative outputs rather than guaranteed business results.

The availability of an API endpoint or integration wrapper does not by itself establish that a live production database, external automation, or third-party workflow has been configured.

## Project Vision

FlowPilot AI aims to make AI adoption more structured and measurable for growing businesses.

By combining process discovery, workflow visualization, financial evaluation, risk assessment, and implementation planning, the platform explores a practical way to help organizations move from identifying operational inefficiencies to planning meaningful automation initiatives.

**The goal is not simply to introduce more AI tools. It is to identify where AI can create measurable operational value.**

## License

Copyright © 2026 Akshat Kumar Taank. All rights reserved.

No permission is granted to copy, modify, redistribute, or commercially use this source code without prior written consent.

