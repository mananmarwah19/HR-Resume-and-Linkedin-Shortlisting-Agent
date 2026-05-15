# 🎯 TalentScout AI — HR Resume & LinkedIn Shortlisting Agent

> **AI-powered, enterprise-grade candidate evaluation system.**  
> Screens resumes, scores candidates on a transparent rubric, generates ranked shortlists, and keeps HR in the loop.

---

## 📋 Project Overview

TalentScout AI is an end-to-end HR shortlisting agent built for **Task 1** of the AI Enablement Internship (Travel Corporation India Ltd.). It automates the most time-consuming part of recruitment — initial resume screening — while remaining fully explainable and human-controllable.

### What It Does

| Step | Description |
|------|-------------|
| 📄 **JD Parsing** | Extracts structured requirements (skills, experience, education) from any JD format |
| 📂 **Resume Ingestion** | Processes PDF/DOCX/TXT resumes and LinkedIn JSON exports in batch |
| 🧠 **Semantic Scoring** | Scores each candidate across 5 weighted dimensions using Claude claude-sonnet-4-20250514 |
| 📊 **Shortlist Report** | Generates ranked PDF/HTML/JSON report with justifications per dimension |
| ✏️ **HR Override** | HR can adjust any score with a reason — fully logged for audit |
| 🚨 **Red Flag Detection** | Flags job-hopping, gaps, missing achievements automatically |
| 🔬 **Skill Gap Analysis** | Shows exactly which required skills each candidate lacks |
| 🖥️ **HR Dashboard** | Streamlit UI with candidate comparison, override panel, and report download |

---

## ⚡ Quick Start (5 Minutes)

### Prerequisites
- Python 3.10+
- Anthropic API key ([get one here](https://console.anthropic.com/))

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/your-username/talentscout-ai.git
cd talentscout-ai

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate     # Linux/macOS
# venv\Scripts\activate      # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY

# 5. Run dashboard
streamlit run dashboard.py

# OR run CLI
python main.py --jd data/sample_jd/senior_python_developer.txt \
               --resumes data/sample_resumes/ \
               --output outputs/ --format all
```

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    TalentScout AI Pipeline                      │
│                                                                 │
│  ┌──────────┐    ┌──────────────┐    ┌────────────────────┐   │
│  │ JD File  │───▶│  JD Parser   │───▶│  JDRequirements    │   │
│  └──────────┘    │  (Claude LLM)│    │  (Pydantic Schema) │   │
│                  └──────────────┘    └────────────────────┘   │
│                                               │                 │
│  ┌──────────┐    ┌──────────────┐            │                 │
│  │ Resumes  │───▶│Resume Parser │    ┌────────▼───────────┐   │
│  │ PDF/DOCX │    │  (PII Mask + │───▶│  Scoring Engine    │   │
│  └──────────┘    │  Claude LLM) │    │  (5 Dimensions +   │   │
│                  └──────────────┘    │   Skill Gap +       │   │
│                                      │   Red Flags)        │   │
│  ┌──────────┐                        └────────┬───────────┘   │
│  │LinkedIn  │───▶  (same parser)              │                 │
│  │   JSON   │                        ┌────────▼───────────┐   │
│  └──────────┘                        │  Ranked Shortlist  │   │
│                                      │  + Override Hook   │   │
│                                      └────────┬───────────┘   │
│                                               │                 │
│                               ┌───────────────┼─────────────┐  │
│                               ▼               ▼             ▼  │
│                            PDF Report    HTML Report   JSON API │
└─────────────────────────────────────────────────────────────────┘
```

### Agent Flow

```
1. INPUT     → HR uploads JD file + batch of resumes (PDF/DOCX)
2. PARSE JD  → Claude extracts: skills, experience, education, domain
3. PARSE CV  → Claude extracts: profile, skills, history, projects
               (PII masked before cloud API call)
4. SCORE     → Claude evaluates 5 rubric dimensions per candidate
               Local skill overlap provides anchor score to prevent drift
5. RANK      → Sort by total weighted score (desc)
6. REPORT    → PDF + HTML + JSON output with full rubric breakdown
7. OVERRIDE  → HR adjusts scores → logged with reason → re-ranked
```

---

## 📐 Scoring Rubric

| Dimension | Weight | 0–3 (Poor) | 4–6 (Average) | 7–10 (Excellent) |
|-----------|--------|------------|----------------|------------------|
| **Skills Match** | 30% | <30% match | 50–70% match | >85% match |
| **Experience Relevance** | 25% | Unrelated domain | Adjacent domain | Exact domain & seniority |
| **Education & Certs** | 15% | Below minimum | Meets minimum | Exceeds + extra certs |
| **Project / Portfolio** | 20% | No evidence | 1–2 generic projects | Strong relevant portfolio |
| **Communication Quality** | 10% | Poor structure | Adequate clarity | Crisp, structured, quantified |

**Hire Decision Thresholds:**
- 🟢 **Strong Hire**: ≥ 8.0
- 🔵 **Hire**: 6.5 – 7.9
- 🟡 **Maybe**: 4.5 – 6.4
- 🔴 **No Hire**: < 4.5

---

## 🛡️ Security Implementation

See [`SECURITY.md`](docs/SECURITY.md) for full documentation.

| Risk | Mitigation |
|------|-----------|
| Prompt Injection | XML fence around all untrusted content; injection pattern detection |
| PII / Data Privacy | PII masked (email, phone, PAN) before cloud API; restored locally |
| API Key Exposure | `.env` + python-dotenv; `.gitignore` enforced; `.env.example` provided |
| Hallucination | Pydantic validation; score clamping; local anchor score; confidence threshold |
| Unauthorised Access | API key auth required; rate limiting recommended for production |

---

## 📁 Project Structure

```
talentscout-ai/
├── main.py                   # CLI entry point
├── dashboard.py              # Streamlit HR dashboard
├── requirements.txt
├── .env.example              # Safe config template
├── .gitignore                # Protects .env and PII data
│
├── src/
│   ├── schemas.py            # Pydantic models (all data contracts)
│   ├── agents/
│   │   └── orchestrator.py  # Master pipeline coordinator
│   ├── parsers/
│   │   ├── jd_parser.py     # JD → JDRequirements
│   │   └── resume_parser.py # PDF/DOCX → CandidateProfile
│   ├── scoring/
│   │   └── engine.py        # 5-dimension rubric scoring
│   ├── reports/
│   │   └── generator.py     # PDF/HTML/JSON report generation
│   ├── security/
│   │   └── guards.py        # PII masking, injection detection
│   └── utils/
│       ├── logger.py        # Centralized logging
│       └── override_log.py  # HR override audit trail
│
├── data/
│   ├── sample_jd/           # Sample job descriptions
│   └── sample_resumes/      # 5 test resumes (good/partial/no match)
│
├── tests/
│   └── test_pipeline.py     # Unit and integration tests
│
├── docs/
│   ├── SECURITY.md          # Security risk mitigation
│   ├── TECH_STACK.md        # LLM & framework decisions
│   ├── PROMPTS.md           # System prompt documentation
│   └── architecture.md      # Architecture deep-dive
│
├── outputs/                  # Generated reports (gitignored)
└── logs/                     # Application + override logs
```

---

## 🔧 Tech Stack

| Layer | Choice | Reason |
|-------|--------|--------|
| **LLM** | Claude claude-sonnet-4-20250514 | Best structured JSON output; 200K context window; tool-calling support; cost-effective vs Opus |
| **Framework** | Direct Anthropic SDK (no LangChain) | Lower latency; full control; no abstraction overhead |
| **Schema Validation** | Pydantic v2 | Prevents hallucinated scores propagating; type-safe |
| **Resume Parsing** | pdfplumber + python-docx | Best text extraction accuracy for resumes |
| **Dashboard** | Streamlit | Rapid enterprise UI; Python-native |
| **Report PDF** | WeasyPrint (HTML→PDF) | No binary dependencies; CSS-styled output |

---

## 🧪 Running Tests

```bash
pytest tests/ -v
pytest tests/ -v --tb=short -x  # Stop on first failure
```

---

## 📊 Sample Output

After running on 5 test resumes against the Senior Python Developer JD:

| Rank | Candidate | Score | Decision |
|------|-----------|-------|----------|
| 1 | Kavya Reddy | 8.9/10 | 🟢 Strong Hire |
| 2 | Arjun Sharma | 8.4/10 | 🟢 Strong Hire |
| 3 | Priya Nair | 5.2/10 | 🟡 Maybe |
| 4 | Vikram Bose | 3.1/10 | 🔴 No Hire |
| 5 | Rohit Verma | 1.2/10 | 🔴 No Hire |

---

## 📤 Deliverables

- [x] Full source code (GitHub)
- [x] `requirements.txt` + `.env.example`
- [x] Streamlit dashboard
- [x] Sample PDF/HTML/JSON reports (in `outputs/`)
- [x] 5 test resumes + 1 sample JD
- [x] README with architecture diagram
- [x] `docs/SECURITY.md` — security mitigations
- [x] `docs/TECH_STACK.md` — LLM & framework decisions
- [x] `docs/PROMPTS.md` — prompt design documentation
- [x] `tests/test_pipeline.py` — unit tests
- [x] Presentation deck (see `docs/presentation/`)

---

## ⚠️ Important Notes

1. **Human-in-the-loop**: This tool assists HR; all final hiring decisions rest with human reviewers.
2. **Bias awareness**: AI scoring can reflect training data biases. HR override is specifically designed to catch AI errors.
3. **Data privacy**: Resumes contain PII. Never commit real resume data to Git.
4. **API costs**: Each resume evaluation uses ~2,000–4,000 tokens. Budget ~$0.01–0.03 per candidate at Sonnet pricing.

---

## 👨‍💻 Author

Built for the **AI Enablement Internship — Travel Corporation India Ltd.**  
Stack: Python · Anthropic Claude · Pydantic · Streamlit · pdfplumber  
License: MIT (internship educational use)
