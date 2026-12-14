# Generative AI Self-Consistency Research Engine

### A Multi-Sample Reasoning, Agreement Analysis, and Answer Validation Platform Powered by Google Gemini

<p align="center">

**An intelligent research engine that improves answer reliability by generating multiple AI responses, analyzing agreement patterns, and selecting the strongest answer through self-consistency-based voting.**

</p>

---

## Overview

The **Generative AI Self-Consistency Research Engine** is an AI-powered application designed to improve the reliability of Large Language Model (LLM) outputs using the Self-Consistency technique.

Traditional LLM applications typically generate a single response to a given question. However, a single response may contain reasoning errors, incorrect assumptions, or inconsistent conclusions.

This project addresses that limitation by generating multiple independent responses to the same question using Google Gemini, comparing their answers, identifying agreement and disagreement patterns, and selecting the strongest candidate through majority voting and validation.

Instead of relying on a single AI-generated response, the system evaluates multiple outputs before producing a final answer.

### Core Concept

The system follows four major steps:

1. **Multiple Generation:** Submit the same question to an AI model multiple times.
2. **Consistency Analysis:** Compare generated responses and identify agreement patterns.
3. **Majority Voting:** Identify the most frequently supported answer.
4. **Answer Validation:** Evaluate the selected answer and generate a final result with consistency and confidence metrics.

---

## Problem Statement

Large Language Models can produce different answers when responding to the same question.

Even when the input remains unchanged, generated outputs may vary because of probabilistic text generation.

This creates several challenges:

- A single generated response may be incorrect.
- Different reasoning paths may produce different conclusions.
- Users cannot easily determine whether an answer is reliable.
- Traditional chatbot interfaces rarely expose response agreement patterns.
- There is limited visibility into how consistently an AI model answers the same question.

### Proposed Solution

The Self-Consistency Research Engine introduces a multi-sample evaluation workflow.

It generates multiple responses, compares their conclusions, calculates agreement scores, and selects the answer receiving the strongest support.

The application also provides a dashboard to inspect individual samples, disagreements, consistency metrics, and the final selected answer.

---

## System Workflow

```text
                  USER QUESTION
                       |
                       v
              QUESTION PROCESSING
                       |
                       v
              GOOGLE GEMINI API
                       |
             Multiple AI Generations
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Sample 1     Sample 2     Sample 3
          |            |            |
          +------------+------------+
                       |
                       v
              CONSISTENCY ANALYZER
                       |
                       v
             ANSWER COMPARISON
                       |
                       v
                MAJORITY VOTING
                       |
                       v
              ANSWER VALIDATION
                       |
                       v
              FINAL RESULT
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Final       Agreement     Confidence
       Answer        Score         Metrics
                       |
                       v
                SQLITE DATABASE
                       |
                       v
                REACT DASHBOARD
```

---

## Key Features

### 1. Multi-Sample AI Generation

- Generate multiple responses for a single question.
- Configure the number of samples.
- Use Google Gemini through its cloud API.
- Evaluate different generated outputs.
- Display individual responses separately.

### 2. Self-Consistency Analysis

- Compare generated AI responses.
- Identify matching and conflicting answers.
- Calculate an agreement percentage.
- Detect response disagreements.
- Group similar answers using text similarity techniques.

### 3. Majority Voting Mechanism

- Identify the most frequently supported answer.
- Compare answer groups.
- Select the strongest-supported candidate.
- Handle cases where no clear majority exists.

### 4. Answer Validation

- Validate the selected candidate.
- Evaluate agreement between generated responses.
- Produce a final answer based on the available evidence.
- Display validation status and confidence-related metrics.

### 5. Interactive Research Dashboard

The React frontend provides:

- Question input interface.
- Configurable sample count.
- Individual AI response cards.
- Final answer highlighting.
- Consistency score visualization.
- Disagreement analysis.
- Confidence gauge.
- Research history.

### 6. Research History

- Store submitted questions.
- Save individual generated samples.
- Store final selected answers.
- Retrieve previous research results.
- Maintain historical consistency metrics.

### 7. REST API Architecture

The backend exposes REST API endpoints for:

- Research execution.
- Sample generation.
- Consistency analysis.
- Historical results.
- Application health monitoring.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Programming Language | Python 3.10+ |
| Backend Framework | FastAPI / Flask |
| AI Model | Google Gemini API |
| Frontend | React.js |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Database | SQLite |
| ORM | SQLAlchemy |
| API Communication | REST API |
| HTTP Client | Axios / Fetch |
| Data Visualization | Recharts / Chart.js |
| Text Comparison | Fuzzy Matching / Similarity Analysis |
| Testing | Pytest |
| Version Control | Git and GitHub |

---

## Project Architecture

The application follows a modular architecture that separates AI integration, reasoning analysis, validation, database operations, and frontend presentation.

### Backend

| Component | Responsibility |
|---|---|
| `app.py` | Main application entry point |
| `config.py` | Application configuration |
| `gemini_service.py` | Google Gemini API integration |
| `self_consistency_engine.py` | Multi-sample generation and orchestration |
| `consistency_analyzer.py` | Agreement and disagreement detection |
| `validator.py` | Final answer selection and validation |
| `research_query.py` | Research query database model |
| `sample.py` | Individual response database model |
| `result.py` | Final result database model |
| `text_similarity.py` | Text similarity calculations |
| `logger.py` | Application logging |
| `error_handler.py` | Error handling |

### Frontend

| Component | Responsibility |
|---|---|
| `App.jsx` | Main React application |
| `HomePage.jsx` | Main research interface |
| `QuestionInput.jsx` | Question submission |
| `SampleCountSelector.jsx` | Sample configuration |
| `SampleCard.jsx` | Individual AI responses |
| `FinalAnswerCard.jsx` | Selected final answer |
| `ConsistencyScore.jsx` | Agreement score visualization |
| `DisagreementList.jsx` | Response disagreement display |
| `AgreementChart.jsx` | Agreement visualization |
| `ConfidenceGauge.jsx` | Confidence-related metrics |
| `HistoryPage.jsx` | Previous research results |

---

## Complete Project Structure

```text
self-consistency-research-engine/
│
├── README.md
├── .gitignore
├── .env.example
│
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── requirements.txt
│   ├── .env
│   │
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── research_routes.py
│   │   ├── history_routes.py
│   │   └── health_routes.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── gemini_service.py
│   │   ├── self_consistency_engine.py
│   │   ├── consistency_analyzer.py
│   │   └── validator.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── research_query.py
│   │   ├── sample.py
│   │   └── result.py
│   │
│   ├── database/
│   │   ├── __init__.py
│   │   └── db.py
│   │
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── text_similarity.py
│   │   ├── logger.py
│   │   └── error_handler.py
│   │
│   └── tests/
│       ├── __init__.py
│       ├── test_engine.py
│       ├── test_analyzer.py
│       └── test_routes.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   └── apiClient.js
│       │
│       ├── components/
│       │   ├── Layout/
│       │   │   ├── Navbar.jsx
│       │   │   ├── Footer.jsx
│       │   │   └── PageWrapper.jsx
│       │   │
│       │   ├── Input/
│       │   │   ├── QuestionInput.jsx
│       │   │   ├── SampleCountSelector.jsx
│       │   │   └── SubmitButton.jsx
│       │   │
│       │   ├── Results/
│       │   │   ├── ResultsPanel.jsx
│       │   │   ├── SampleCard.jsx
│       │   │   ├── FinalAnswerCard.jsx
│       │   │   ├── ConsistencyScore.jsx
│       │   │   └── DisagreementList.jsx
│       │   │
│       │   ├── Charts/
│       │   │   ├── AgreementChart.jsx
│       │   │   └── ConfidenceGauge.jsx
│       │   │
│       │   └── History/
│       │       ├── HistoryList.jsx
│       │       └── HistoryItem.jsx
│       │
│       ├── pages/
│       │   ├── HomePage.jsx
│       │   ├── HistoryPage.jsx
│       │   └── AboutPage.jsx
│       │
│       ├── hooks/
│       │   ├── useResearch.js
│       │   └── useHistory.js
│       │
│       └── utils/
│           ├── formatters.js
│           └── constants.js
│
└── docs/
    ├── API_DOCS.md
    ├── SETUP_GUIDE.md
    └── ARCHITECTURE.md
```

---

## Self-Consistency Algorithm

The central component of this project is the Self-Consistency Engine.

### Step 1: Input Question

The user submits a question and chooses the number of AI samples.

Example:

```text
Question: What is 23 × 17?

Number of samples: 4
```

### Step 2: Generate Multiple Responses

The system sends the same question to Google Gemini multiple times.

Example outputs:

```text
Sample 1: 391
Sample 2: 391
Sample 3: 291
Sample 4: 391
```

### Step 3: Analyze Agreement

The generated responses are grouped according to their answers.

```text
391 → 3 responses
291 → 1 response
```

### Step 4: Calculate Consistency Score

The consistency score is calculated as:

```text
Consistency Score =
(Most Supported Answer Count / Total Samples) × 100
```

For the example:

```text
Consistency Score = (3 / 4) × 100

Consistency Score = 75%
```

### Step 5: Select the Final Answer

The majority-supported answer is:

```text
Final Answer: 391

Agreement: 75%

Total Samples: 4

Selected Group: 3 out of 4 responses
```

**Important:** Agreement does not guarantee correctness. A majority can still be wrong. The consistency score measures agreement among generated outputs, not factual accuracy.

---

## Database Design

The application uses SQLite for persistent storage.

### 1. research_queries

Stores submitted research questions.

| Column | Description |
|---|---|
| id | Primary key |
| question | Submitted question |
| sample_count | Number of generated samples |
| created_at | Query creation timestamp |

### 2. samples

Stores individual AI-generated responses.

| Column | Description |
|---|---|
| id | Primary key |
| query_id | Associated research query |
| sample_index | Sample sequence number |
| answer_text | Generated answer |
| reasoning | Available reasoning or explanation |
| tokens_used | Token usage, if available |

### 3. results

Stores final research results.

| Column | Description |
|---|---|
| id | Primary key |
| query_id | Associated research query |
| final_answer | Selected answer |
| consistency_score | Calculated agreement percentage |
| confidence | Confidence-related metric |
| validated_at | Validation timestamp |

---

## API Endpoints

The backend provides REST API endpoints for communication with the frontend.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check application health |
| POST | `/api/research` | Execute a new research query |
| GET | `/api/history` | Retrieve research history |
| GET | `/api/history/{id}` | Retrieve a specific research result |
| DELETE | `/api/history/{id}` | Delete a research record |

### Example Research Request

```json
{
  "question": "What is 23 multiplied by 17?",
  "sample_count": 4
}
```

### Example Response

```json
{
  "question": "What is 23 multiplied by 17?",
  "sample_count": 4,
  "samples": [
    {
      "sample_index": 1,
      "answer": "391"
    },
    {
      "sample_index": 2,
      "answer": "391"
    },
    {
      "sample_index": 3,
      "answer": "291"
    },
    {
      "sample_index": 4,
      "answer": "391"
    }
  ],
  "final_answer": "391",
  "consistency_score": 75.0
}
```

*These JSON examples illustrate the intended API contract; actual response fields depend on the implemented backend.*

---

## User Interface Design

The frontend is designed as a modern AI research dashboard.

### Design Principles

- Dark-mode interface.
- Purple and blue gradient accents.
- Glassmorphism-inspired cards.
- Responsive layouts.
- Interactive charts.
- Clear visual separation between AI samples.
- Highlighted final answer.
- Animated loading states.

### Dashboard Sections

1. Research Question Input
2. Sample Configuration
3. AI Generation Progress
4. Individual Response Analysis
5. Consistency Score
6. Agreement Visualization
7. Disagreement Analysis
8. Final Answer
9. Research History

---

## Installation and Setup

### Prerequisites

Install the following tools:

- Python 3.10 or later
- Node.js and npm
- Git
- Visual Studio Code
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/vishakha2121/self-consistency-research-engine.git

cd self-consistency-research-engine
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=sqlite:///./self_consistency.db
```

Get your Gemini API key:

https://aistudio.google.com/apikey

**Security:** Never upload your actual API key or `.env` file to GitHub.

### 4. Start Backend

For a FastAPI implementation:

```bash
uvicorn app:app --reload --host 127.0.0.1 --port 5000
```

Backend:

```text
http://127.0.0.1:5000
```

API documentation:

```text
http://127.0.0.1:5000/docs
```

### 5. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a frontend `.env` file:

```env
VITE_API_URL=http://127.0.0.1:5000
```

Start the development server:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

---

## Running Tests

Navigate to the backend directory:

```bash
cd backend
```

Run the test suite:

```bash
pytest
```

Recommended testing scenarios:

- Valid research questions.
- Different sample counts.
- Empty question submissions.
- Gemini API failures.
- Invalid API credentials.
- Duplicate responses.
- Completely different responses.
- Database persistence.
- History retrieval.
- No-majority scenarios.

---

## CPU-Only Compatibility

This project is designed to work on standard CPU-based laptops.

No dedicated GPU is required.

The application uses Google Gemini through a cloud API, meaning:

- AI inference runs on Google's infrastructure.
- No local LLM installation is necessary.
- No GPU-intensive model training is required.
- The local computer handles API requests, response processing, database operations, and frontend rendering.

This makes the project suitable for development on ordinary Windows laptops.

---

## Engineering Considerations

### Separation of Concerns

The project separates responsibilities into independent modules:

- Gemini Service: Handles model communication.
- Self-Consistency Engine: Coordinates multiple generations.
- Consistency Analyzer: Measures agreement.
- Validator: Evaluates the selected candidate.
- Database Layer: Handles persistent storage.
- API Layer: Exposes application functionality.
- React Frontend: Displays research results.

### Reliability

The system should account for:

- API timeouts.
- Rate limits.
- Invalid model responses.
- Partial generation failures.
- Duplicate or semantically similar answers.
- Insufficient agreement.
- Database errors.

### Cost Management

Multiple samples require multiple model generations.

The application should monitor API usage, token consumption, and request costs to avoid unnecessary API calls.

---

## Limitations

The Self-Consistency technique improves evaluation of answer agreement but does not guarantee factual correctness.

Important limitations include:

1. Multiple responses may repeat the same incorrect answer.
2. Similar wording does not always indicate equivalent meaning.
3. Majority voting may fail when answers are ambiguous.
4. API latency and cost increase with the number of samples.
5. Model-generated reasoning may not accurately represent the model's internal computation.
6. Confidence-related metrics must not be interpreted as calibrated probabilities unless separately evaluated.

---

## Future Enhancements

Potential improvements include:

- Semantic similarity using Sentence-BERT embeddings.
- Advanced clustering of generated answers.
- Adaptive sample generation.
- Multiple LLM provider support.
- Cross-model agreement analysis.
- External factual verification.
- RAG-based answer grounding.
- Detailed token and cost analytics.
- Exportable research reports.
- Advanced evaluation metrics.
- Benchmarking against single-response generation.
- Human-in-the-loop answer review.

---

## Learning Outcomes

This project provides practical experience with:

- Generative AI application development.
- Large Language Model API integration.
- Self-Consistency prompting techniques.
- Multi-sample response generation.
- Majority voting algorithms.
- Text similarity analysis.
- Answer validation.
- Python backend development.
- REST API design.
- React frontend development.
- SQL database integration.
- Software architecture.
- AI system reliability evaluation.

---

## Interview Explanation

**Project Name:** Generative AI Self-Consistency Research Engine

**Technical Explanation:**

"I developed a Generative AI Self-Consistency Research Engine that improves the reliability of LLM-generated answers through multi-sample generation and agreement analysis.

The application sends the same question to Google Gemini multiple times, collects independent responses, analyzes their agreement patterns, and selects the strongest-supported answer using majority voting and validation.

I implemented a modular backend architecture that separates model integration, consistency analysis, answer validation, and database operations. I also developed a React dashboard to visualize individual responses, disagreement patterns, consistency scores, and final results.

The objective was to explore how self-consistency techniques can improve the reliability and evaluation of generative AI systems beyond traditional single-response chatbot architectures."

---

## Author

**Vishakha Katmore**

AI/ML Engineer | Generative AI | LLMs | RAG | Agentic AI

GitHub: https://github.com/vishakha2121

---

## License

This project is intended for educational, research, and portfolio demonstration purposes.

A formal open-source license can be added to the repository if the project is released for public reuse.

---

## Acknowledgements

- Google Gemini for generative AI capabilities.
- FastAPI for backend API development.
- React for frontend development.
- Python and its open-source ecosystem.
- The research community working on LLM reasoning and self-consistency techniques.

---

**Built to explore more reliable AI reasoning through multiple perspectives, agreement analysis, and systematic answer evaluation.**