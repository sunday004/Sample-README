<!-- Back to Top Navigation Anchor -->

<a name="readme-top"></a>

![HealthPlan Compass Screenshot](./screenshot.jpeg)

<!-- About the Application -->

# HealthPlan Compass
This repository contains the codebase for the Team AAMU NextGen for the BeSmart 2025 Hackathon.


## Table of contents
- [HealthPlan Compass](#healthplan-compass)
  - [Table of contents](#table-of-contents)
  - [Challenge Statement(s) Addressed 🎯](#challenge-statements-addressed-)
  - [Project Description 🤯](#project-description-)
  - [Project Value 💰](#project-value-)
  - [How It Works](#how-it-works)
  - [Technologies Used](#technologies-used)
    - [Frontend](#frontend)
    - [Backend](#backend)
    - [AI Integration](#ai-integration)
    - [Deployment](#deployment)
    - [Database](#database)
    - [Collaboration \& Version Control](#collaboration--version-control)
  - [Installation \& Setup](#installation--setup)
    - [Prerequisites](#prerequisites)
    - [1. Clone Repository](#1-clone-repository)
    - [2. Backend Setup](#2-backend-setup)
    - [3. Frontend Setup](#3-frontend-setup)
    - [4. Environmental Variables Setup](#4-environmental-variables-setup)
    - [5. Run Docker Compose (Optional)](#5-run-docker-compose-optional)
  - [📁 Project Structure \& Main Items](#-project-structure--main-items)
    - [System Overview](#system-overview)
    - [Core Data Flow](#core-data-flow)
    - [Link to Demo Presentation 📽](#link-to-demo-presentation-)
    - [Team Checklist ✅](#team-checklist-)
    - [Project Checklist 🏁](#project-checklist-)
    - [School Name 🏫](#school-name-)
    - [Team Name 🏷](#team-name-)
  - [✨ Contributors ✨](#-contributors-)
  - [Team Photo](#team-photo)

## Challenge Statement(s) Addressed 🎯
According to the Kaiser Family Foundation (KFF) in 2023, 965,200 North Carolina residents do not have health insurance. These disparities are more pronounced across racial and ethnic groups as 28.7% of Hispanic residents and 10.8% of Black residents remain uninsured.
Although many qualify for free or low-cost coverage through the Affordable Care Act (ACA), Medicaid, or the Health Insurance Marketplace, large numbers remain uninsured.

HealthPlan Compass addresses this by asking:
- How might we empower underserved communities to navigate the confusing and intimidating health insurance system?
- How can we simplify health insurance eligibility and literacy, ensuring equitable access to affordable care for Black, Hispanic, and low-income populations?

## Project Description 🤯
HealthPlan Compass leverages AI to empower underserved communities to navigate the health insurance landscape. Our solution provides a comprehensive platform to streamline health insurance eligibility, improve health insurance literacy, and provide personalized recommendations.

**Key Features**
- AI Medical Insurance Eligibility Navigator
- AI Health Insurance Document Scanner & Explanation
- Insurance Consultant Buddy
- AI Medical Bill Analyzer

## Project Value 💰
Our target customer includes underserved individuals who are uninsured or underinsured, particularly in Black, Hispanic, and low-income communities. 
The community we currently focused on was North Carolina. 
By improving health insurance access and literacy, HealthPlan Compass helps reduce the ambiguity of health insurance, medical bills, and promotes equity in health coverage. It also serves as a tool for community organizations and insurers to engage with these groups, offering valuable insights and API access.

## How It Works
- **Upload Your Paystub**: Securely upload your latest paystub. We'll extract your income information automatically.
- **Quick Questions**: Answer a few simple questions about your household and health needs.
- **See Your Options**: Get 3 personalized plan recommendations with real costs after subsidies.  
- **Compare & Choose**: Compare plans side-by-side and download a summary to share or save.

## Technologies Used
<div align="center">

![Next JS][Next JS]
![TypeScript][TypeScript]
![Mantine][Mantine]
![TailwindCSS][TailwindCSS]
![FastAPI][fastapi]
![Supabase][Supabase]
![Vercel][Vercel]
![Render][Render]
![Docker][Docker]
![Supabase][Supabase]
![git][git]

</div>

### Frontend
  - **Next.js** - React framework for building user interfaces
  - **TypeScript** - Superset of JavaScript for type safety
  - **Mantine** - React component library for UI elements
  - **Tailwind CSS** - Utility-first CSS framework for styling

### Backend
  - **FastAPI** - Modern web framework for building APIs
  - **Supabase** - Backend as a Service (BaaS) for database and authentication
  - **Python** - Programming language for backend logic

### AI Integration
  - **OpenAI** - Language model for natural language processing tasks, optical character recognition (OCR), image recognition, data extraction, and embedding generation
  - **Strands Agent** - Framework for building AI agents

### Deployment
  - **Vercel** - Platform for frontend deployment
  - **Render** - Platform for backend deployment
  - **Docker** - Containerization platform for consistent deployment

### Database
  - **Supabase** - Backend as a Service (BaaS) for database and authentication
  - **Pinecone** - Vector database for storing and retrieving embeddings

### Collaboration & Version Control
  - **Git** - Version control system for tracking changes in source code

<p align="right"><a href="#readme-top">back to top</a></p>

## Installation & Setup

### Prerequisites
- **Node.js** (v16+)
- **Python** (v3.8+)
- **Git**

### 1. Clone Repository
```bash
git clone https://github.com/BE-Hackathon-2025/aamu-nextgen.git
cd aamu-nextgen
```

### 2. Backend Setup
```bash
cd backend

# Create a virtual environment
python -m venv venv
source venv/bin/activate # On macOS/Linux
venv\Scripts\activate  # On Windows (cmd/powershell). Use `source venv\Scripts\activate` if using bash terminal on Windows

# Install Python dependencies
pip install -r requirements.txt

# NB: If any additional packages are installed, update requirements.txt using
pip freeze > requirements.txt

# Create environmental variables file
cp .sample.env .env # update .env with your configurations

# Run backend server
fastapi dev main.py
```

### 3. Frontend Setup
```bash
cd frontend

# Install Node dependencies
npm install

# Create environmental variables file
cp .sample.env .env.local # update .env.local with your configurations

# Start development server
npm run dev
```

### 4. Environmental Variables Setup
Ensure to set up the necessary environmental variables for both frontend and backend as per the `.sample.env` files located in their respective directories.

### 5. Run Docker Compose (Optional)
If you prefer to run both frontend and backend using Docker Compose, use the following command from the project root:
```bash
# From project root
docker-compose up --build

NB: Ensure Docker is installed and running on your machine.
NB: Ensure environmental variables are set in the docker-compose.yml or use a .env file.
```

<p align="right"><a href="#readme-top">back to top</a></p>


## 📁 Project Structure & Main Items
```
aamu-nextgen-besmart-2025-/
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── api/              #  API routes
│   │   │   ├── auth/             #  Authentication routes
│   │   │   ├── [...pages]/       #  All other dynamic pages
│   │   │   ├── dashboard/        #  Dashboard page
│   │   │   ├── page.tsx          #  Home page
│   │   ├── components/           #  All components
│   │   ├── lib/                  #  Library files (API clients, helpers)
│   │   └── hooks/                #  Custom React hooks
│   │   └── context/              #  Context providers
│   │   └── types/                #  Type definitions
│   │   └── utils/                #  Utility functions
│   └── package.json
├── backend/
│   ├── app/                      
│   │   └── routers/              #  API routers
│   │   └── agents/               #  AI agent implementations
│   │   └── services/             #  Business logic and services
│   │   ├── config.py             #  Configuration settings
│   │   └── deps.py               #  Dependency injection and configuration
│   │   └── schemas.py            #  Pydantic schemas for request/response validation
│   │   └── supa.py               #  Supabase client and configuration
│   ├── static/                   #  Static files (CSS, JS, images)
│   ├── main.py                   #  FastAPI main application
│   └── requirements.txt          #  Python dependencies
├── docker-compose.yml            #  Docker Compose configuration
```

<p align="right"><a href="#readme-top">back to top</a></p>

### System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                   USER                                       │
│                            (Web Browser)                                     │
└──────────────────────────────┬──────────────────────────────────────────────┘
                               │
                               │ HTTPS
                               │
┌──────────────────────────────▼──────────────────────────────────────────────┐
│                          FRONTEND LAYER                                      │
│                    Next.js 16 + TypeScript                                   │
│                                                                              │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐  ┌──────────────┐     │
│  │   Auth UI   │  │  Dashboard   │  │  AI Agent   │  │   Profile    │     │
│  │  (Mantine)  │  │    (Todos)   │  │  Interface  │  │   Manager    │     │
│  └─────────────┘  └──────────────┘  └─────────────┘  └──────────────┘     │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │         State Management: TanStack Query + Mantine Hooks             │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────┬──────────────────────────────────────────────┘
                               │
                               │ REST API + JWT Auth
                               │
┌──────────────────────────────▼──────────────────────────────────────────────┐
│                          BACKEND LAYER                                       │
│                      FastAPI + Python 3.11+                                  │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                    API ROUTERS                                       │  │
│  │  • /api/todos          • /api/agents       • /api/ai/chat           │  │
│  │  • /api/profile        • /api/eligibility  • /api/plans             │  │
│  │  • /api/healthplan     • /api/paystub      • /api/rag               │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                    SERVICE LAYER                                     │  │
│  │  • Agent Orchestrator  • RAG Service       • Plan Recommender        │  │
│  │  • Eligibility Service • OCR Service       • FPL Data Service        │  │
│  │  • MCP Service         • OpenAI Client     • PDF Service             │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
└─────┬──────────────┬──────────────┬──────────────┬─────────────────────────┘
      │              │              │              │
      │              │              │              │
┌─────▼─────┐  ┌─────▼─────┐  ┌────▼──────┐  ┌───▼───────┐
│ Supabase  │  │  OpenAI   │  │ Pinecone  │  │   AWS     │
│ PostgreSQL│  │  GPT-4o   │  │  Vector   │  │ Textract  │
│           │  │           │  │   Store   │  │           │
│  • Auth   │  │ • Chat    │  │           │  │ • OCR     │
│  • RLS    │  │ • Embed   │  │ • RAG KB  │  │ • Parse   │
└───────────┘  └───────────┘  └───────────┘  └───────────┘


External Data Sources:
┌────────────────────────────────────────────────────────────────┐
│  • HHS Federal Poverty Level API (FPL data)                    │
│  • MCP Servers (Model Context Protocol for external tools)     │
└────────────────────────────────────────────────────────────────┘
```

<p align="right"><a href="#readme-top">back to top</a></p>

### Core Data Flow

```
1. User Authentication
   User → Frontend (Supabase Auth) → JWT Token → Backend (JWT Validation)

2. Plan Recommendation Flow
   User Profile → Eligibility Check → FPL Verification → 
   AI Agent Analysis → Plan Recommendations → Save to DB

3. AI Chat Flow
   User Query → Frontend → Backend Agent Orchestrator → 
   Router Agent (selects specialist) → RAG Retrieval (optional) → 
   OpenAI GPT-4o → Streaming Response

4. OCR Processing
   Upload Paystub → AWS Textract → Text Extraction → 
   OpenAI Parsing → Structured Data → Save to Profile
```

<p align="right"><a href="#readme-top">back to top</a></p>


### Link to Demo Presentation 📽
- [HealthPlan Compass Demo Presentation](https://www.canva.com/design/DAG3r9OfWQQ/7txVFHu55eZ_94fwRjk34A/edit?utm_content=DAG3r9OfWQQ&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
- [HealthPlan Compass Demo Video](https://drive.google.com/file/d/1eXErLW84scNihjhHIxQKjrECmU1PXXVi/view?usp=sharing)

### Team Checklist ✅
- [x] Team photo
- [x] Team Slack channel
- [x] Communication established with mentor
- [x] Repo creation from this template
- [x] Flight Deck registration

### Project Checklist 🏁
- [x] Presentation complete and linked
- [x] Code merged to main branch

### School Name 🏫
Alabama A&M University

### Team Name 🏷
AAMU NextGen

<p align="right"><a href="#readme-top">back to top</a></p>

## ✨ Contributors ✨
  - **Moyinoluwa Adelowo** - [Moyinoluwa-10](https://github.com/Moyinoluwa-10)
  - **Sunday Ochigbo** - [sunday004](https://github.com/sunday004)
  - **Mauyon Wusu** - [W-mauyon](https://github.com/W-mauyon)
  - **Ogheneobukome Ejaife** - [ejaifeobuks](https://github.com/ejaifeobuks)
  - **Ruvarashe Nyabando** - [nyabando116](https://github.com/nyabando116)

## Team Photo
![Team Photo](./team.jpeg)


<!-- MARKDOWN LINKS & IMAGES -->

[git]: https://img.shields.io/badge/Git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=**white**
[Vercel]: https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white
[fastapi]: https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi
[Supabase]: https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white
[Next JS]: https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white
[TypeScript]: https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white
[Render]: https://img.shields.io/badge/Render-%46E3B7.svg?style=for-the-badge&logo=render&logoColor=white
[Docker]: https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white
[Mantine]: https://img.shields.io/badge/Mantine-ffffff?style=for-the-badge&logo=Mantine&logoColor=339af0
[TailwindCSS]: https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white
[Python]: https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54
