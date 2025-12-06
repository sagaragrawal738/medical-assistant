# Intelligent Medical Front-Desk Assistant

A production-ready medical assistant chatbot with **AI-powered guardrails**, **multi-agent conversation system**, and **intelligent appointment booking**. Built with React 19, Next.js 15, FastAPI, LangGraph, and Guardrails AI.

## 🚀 Key Features

- **🛡️ Guardrails AI Integration** - Strict medical-only validation, blocks non-medical queries
- **🤖 Multi-Agent System** - Specialized agents for triage, intake, routing, and appointments
- **💬 Intelligent Chat** - Context-aware conversations with Groq LLM (Llama 3.1 8B)
- **📅 Smart Appointment Booking** - Symptom-based department routing with real-time scheduling
- **📄 Document Upload** - PDF/image upload with text extraction and analysis
- **👨‍⚕️ Doctor Portal** - Secure login, appointment management, patient summaries
- **🔐 Security First** - Row-level security, medical keyword validation, crisis detection

---

## 🏗️ Backend Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        FE[React Frontend<br/>Next.js 15]
    end
    
    subgraph "API Layer - FastAPI"
        MAIN[main.py<br/>FastAPI App]
        CHAT[routes/chat.py<br/>Chat Endpoints]
        AUTH[routes/auth.py<br/>Authentication]
        UPLOAD[routes/upload.py<br/>File Upload]
        DOCTOR[routes/doctor.py<br/>Doctor Portal]
    end
    
    subgraph "Guardrails Layer"
        GR[medical_guardrails.py<br/>Guardrails AI]
        GR_CHECK{Validation Check}
        GR_CRISIS[Crisis Detection]
        GR_MED[Medical Keywords]
        GR_PRESC[Prescription Block]
    end
    
    subgraph "Agent Layer"
        TRIAGE[agents/triage_agent.py<br/>Emergency Detection]
        INTAKE[agents/patient_intake_agent.py<br/>Info Collection]
        ROUTING[agents/routing_agent.py<br/>Department Routing]
        APPT[agents/appointment_agent.py<br/>Booking]
        PDF[agents/pdf_agent.py<br/>Document Analysis]
    end
    
    subgraph "Tools Layer - MCP"
        SCHED[tools/schedule_tool.py<br/>Availability Check]
        DEPT[tools/department_tool.py<br/>Department Info]
        SYMP[tools/symptom_classifier_tool.py<br/>Symptom Matching]
        PDF_TOOL[tools/pdf_reader_tool.py<br/>PDF Extraction]
        TRIAGE_TOOL[tools/triage_tool.py<br/>Emergency Check]
    end
    
    subgraph "Services Layer"
        LLM[llm.py<br/>Groq LLM Client]
        SUPA[supabase_client.py<br/>Database Client]
        PINE[pinecone_client.py<br/>Vector DB]
        RAG[rag/retriever.py<br/>RAG System]
    end
    
    subgraph "External Services"
        GROQ[Groq API<br/>Llama 3.1 8B]
        SUPABASE[(Supabase<br/>PostgreSQL + Storage)]
        PINECONE[(Pinecone<br/>Vector Search)]
    end
    
    %% Client to API
    FE -->|HTTP Requests| MAIN
    MAIN --> CHAT
    MAIN --> AUTH
    MAIN --> UPLOAD
    MAIN --> DOCTOR
    
    %% Guardrails Flow
    CHAT -->|User Message| GR
    GR --> GR_CHECK
    GR_CHECK -->|Check 1| GR_CRISIS
    GR_CHECK -->|Check 2| GR_PRESC
    GR_CHECK -->|Check 3| GR_MED
    GR_MED -->|Pass| TRIAGE
    GR_CHECK -->|Block| FE
    
    %% Agent Flow
    TRIAGE -->|Emergency?| INTAKE
    INTAKE -->|Collect Info| ROUTING
    ROUTING -->|Match Dept| APPT
    UPLOAD --> PDF
    
    %% Tools Usage
    TRIAGE -.->|Use| TRIAGE_TOOL
    ROUTING -.->|Use| SYMP
    ROUTING -.->|Use| DEPT
    APPT -.->|Use| SCHED
    PDF -.->|Use| PDF_TOOL
    
    %% Services
    CHAT --> LLM
    TRIAGE --> LLM
    INTAKE --> LLM
    ROUTING --> LLM
    ROUTING --> RAG
    
    CHAT --> SUPA
    AUTH --> SUPA
    UPLOAD --> SUPA
    DOCTOR --> SUPA
    
    RAG --> PINE
    
    %% External
    LLM --> GROQ
    SUPA --> SUPABASE
    PINE --> PINECONE
    
    style GR fill:#ff6b6b
    style GR_CHECK fill:#ff6b6b
    style GROQ fill:#4ecdc4
    style SUPABASE fill:#95e1d3
    style PINECONE fill:#f38181
```

---

## 📊 System Architecture Details

### **Routes Layer** (`/api/*`)

| Route | Method | Description |
|-------|--------|-------------|
| `/api/auth/register` | POST | Register new patient, get 6-digit ID |
| `/api/auth/login` | POST | Login with 6-digit patient ID |
| `/api/chat` | POST | Send message to AI assistant |
| `/api/upload` | POST | Upload medical documents (PDF/images) |
| `/api/appointments` | POST | Book appointment |
| `/api/doctor/login` | POST | Doctor login with 6-digit code |
| `/api/doctor/appointments` | GET | Get doctor's appointments |
| `/api/doctor/patient-summary` | POST | Generate patient summary |
| `/api/faq` | GET | FAQ |

### **Guardrails Layer** (Guardrails AI)

**Priority-based validation:**

1. **Length Check** - Validates message is 1-1000 characters
2. **Crisis Detection** - Blocks suicide/self-harm keywords → Emergency helpline message
3. **Prescription Blocking** - Blocks medication requests → Refer to doctor
4. **Medical Keywords Required** - **Blocks ALL non-medical queries**

**Medical Keywords (50+):** health, symptom, pain, doctor, fever, cough, headache, injury, hospital, clinic, disease, treatment, diagnosis, medicine, therapy, surgery, sick, hurt, ache, infection, allergy, nausea, dizzy, fatigue, bleeding, rash, anxiety, depression, stress, blood, heart, lung, stomach, chest, throat, ear, eye, nose, back, neck, shoulder, knee, diabetes, asthma, cancer, covid, flu, cold, vaccine, etc.

### **Agent Layer** (Multi-Agent System)

| Agent | File | Purpose |
|-------|------|---------|
| **Triage Agent** | `agents/triage_agent.py` | Detects emergency symptoms, provides immediate instructions |
| **Patient Intake Agent** | `agents/patient_intake_agent.py` | Collects name, age, symptoms, duration, severity |
| **Routing Agent** | `agents/routing_agent.py` | Matches symptoms to departments using database + RAG |
| **Appointment Agent** | `agents/appointment_agent.py` | Schedules appointments, checks availability |
| **PDF Agent** | `agents/pdf_agent.py` | Analyzes medical reports, extracts findings |

### **Tools Layer** (MCP Tools)

| Tool | File | Function |
|------|------|----------|
| **Schedule Tool** | `tools/schedule_tool.py` | Check doctor availability, find open slots |
| **Department Tool** | `tools/department_tool.py` | Fetch department info, doctor details |
| **Symptom Classifier** | `tools/symptom_classifier_tool.py` | Match symptoms to departments |
| **PDF Reader** | `tools/pdf_reader_tool.py` | Extract text from PDF documents |
| **Triage Tool** | `tools/triage_tool.py` | Emergency symptom detection |

### **Services Layer**

| Service | File | Description |
|---------|------|-------------|
| **LLM Client** | `llm.py` | Groq API client (Llama 3.1 8B Instant) |
| **Supabase Client** | `supabase_client.py` | Database + Storage operations |
| **Pinecone Client** | `pinecone_client.py` | Vector database for RAG |
| **RAG Retriever** | `rag/retriever.py` | Medical handbook retrieval |

---

## 🗄️ Database Schema

### **Tables**

**`patients`**
```sql
- id (uuid, primary key)
- patient_id_6digit (text, unique) -- 6-digit login ID
- name (text)
- age (integer)
- contact (text)
- medical_history (text) -- Conversation summaries
- created_at (timestamp)
```

**`departments`**
```sql
- id (uuid, primary key)
- name (text) -- e.g., "Cardiology"
- doctor (text) -- Doctor name
- doctor_code (text, unique) -- 6-digit doctor login
- room_number (text)
- fee (numeric)
- hours (text)
- description (text)
```

**`appointments`**
```sql
- id (uuid, primary key)
- patient_id (uuid, FK → patients)
- department_id (uuid, FK → departments)
- doctor_name (text)
- patient_name (text)
- slot (timestamp) -- Appointment time
- status (text) -- "scheduled", "completed", "cancelled"
- notes (text) -- Symptoms
- consultation_fee (numeric)
- created_at (timestamp)
```

**`documents`**
```sql
- id (uuid, primary key)
- patient_id (uuid, FK → patients)
- filename (text)
- file_type (text) -- .pdf, .txt, .jpg, .png
- storage_path (text)
- storage_url (text)
- extracted_text (text) -- Extracted content
- summary (text)
- upload_date (timestamp)
```

**`symptom_mapping`**
```sql
- id (uuid, primary key)
- symptom (text) -- e.g., "chest pain"
- department_id (uuid, FK → departments)
- priority (integer) -- Urgency level
```

### **Storage Buckets**

- `medical-documents/` - Patient uploaded files (PDF, images)

---

## 🚀 Setup Instructions

### Prerequisites

- **Python 3.10+**
- **Node.js 18+**
- **Supabase Account** (free tier)
- **Pinecone Account** (free tier)
- **Groq API Key** (free tier)

### 1. Clone Repository

```bash
cd "C:\Users\User\Desktop\Capstone 2 Project"
```

### 2. Backend Setup

#### Install Dependencies

```bash
cd backend
pip install -r requirements.txt
```

#### Configure Environment Variables

Create `.env` in project root:

```env
# Supabase
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_anon_key
SUPABASE_SERVICE_KEY=your_supabase_service_role_key

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_ENVIRONMENT=your_pinecone_environment
PINECONE_INDEX_NAME=medical-assistant

# Groq
GROQ_API_KEY=your_groq_api_key

# Optional
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
CHUNK_SIZE=800
CHUNK_OVERLAP=100
```

### 3. Database Setup (Supabase)

1. Create project at [supabase.com](https://supabase.com)
2. Run SQL scripts in SQL Editor:
   - `supabase/schema.sql`
   - `supabase/rls_policies.sql`
   - `supabase/storage_buckets.sql`
3. Create storage bucket: `medical-documents`

### 4. Pinecone Setup

1. Create account at [pinecone.io](https://www.pinecone.io)
2. Create index:
   - **Name**: `medical-assistant`
   - **Dimensions**: `384`
   - **Metric**: `cosine`

### 5. Frontend Setup

```bash
cd frontend
npm install
```

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### 6. Run Application

**Backend:**
```bash
cd backend
python main.py
# Backend: http://localhost:8000
# API Docs: http://localhost:8000/docs
```

**Frontend:**
```bash
cd frontend
npm run dev
# Frontend: http://localhost:3000
```

---

## 📱 Usage Guide

### Patient Flow

1. **Register** → Get 6-digit patient ID
2. **Login** → Enter 6-digit ID
3. **Chat** → Describe symptoms (medical keywords required)
4. **Guardrails** → Non-medical queries blocked
5. **Appointment** → AI suggests department, shows available slots
6. **Book** → Click time slot to confirm
7. **Upload** → Upload medical documents (optional)

### Doctor Flow

1. **Login** → Enter 6-digit doctor code
2. **View Appointments** → See scheduled patients
3. **Patient Summary** → Generate AI summary of patient history
4. **Manage** → Update appointment status

---

## 🧪 Testing Guardrails

```bash
cd backend
python test_guardrails.py
```

**Test Results:**
- ✅ Medical queries (with keywords) → **ALLOWED**
- ❌ Non-medical queries → **BLOCKED**
- ❌ Crisis keywords → **Emergency message**
- ❌ Prescription requests → **Refer to doctor**

---

## 🛠️ Technology Stack

### Frontend
- React 19, Next.js 15, TypeScript
- shadcn/ui, TailwindCSS
- React Query

### Backend
- FastAPI, Python 3.11
- LangGraph, LangChain
- Guardrails AI
- Groq (Llama 3.1 8B Instant)

### Database & Storage
- Supabase (PostgreSQL + Storage)
- Pinecone (Vector DB)

---

## 📁 Project Structure

```
/
├── frontend/              # React 19 + Next.js 15
│   ├── app/              # Pages (chat, dashboard, appointments)
│   ├── components/       # UI components (shadcn/ui)
│   └── lib/              # API client
│
├── backend/              # FastAPI + LangGraph
│   ├── routes/           # API endpoints
│   │   ├── chat.py      # Chat system
│   │   ├── doctor.py    # Doctor portal
│   │   └── ...
│   ├── agents/           # Multi-agent system
│   ├── tools/            # MCP tools
│   ├── medical_guardrails.py  # Guardrails AI
│   ├── llm.py           # Groq client
│   ├── supabase_client.py
│   ├── pinecone_client.py
│   └── main.py          # FastAPI app
│
├── supabase/             # Database schema
└── rag/                  # RAG ingestion
```

---

## 🔐 Security Features

- **Row-Level Security (RLS)** on all Supabase tables
- **Guardrails AI** validation on all user inputs
- **Medical-only** conversations enforced
- **Crisis detection** with emergency helpline
- **Prescription blocking** - no medication advice
- **Doctor authentication** with unique codes
- **Encrypted file storage** in Supabase

---

## 🚀 Deployment

### Backend (Railway/Render/Fly.io)

```bash
# Set environment variables in platform
# Deploy using Git integration or CLI
```

### Frontend (Vercel/Netlify)

```bash
cd frontend
npm run build
vercel deploy  # or netlify deploy
```

---

## 📄 License

Educational project for capstone demonstration.

---

## 🙏 Acknowledgments

- **Guardrails AI** for content validation
- **LangChain** & **LangGraph** for agent framework
- **Supabase** for backend infrastructure
- **Groq** for fast LLM inference
- **shadcn/ui** for beautiful components

---

**Built with ❤️ using React 19, Next.js 15, FastAPI, LangGraph, and Guardrails AI**

