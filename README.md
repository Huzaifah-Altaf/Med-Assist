# Med-Assist

**An AI-based clinical decision support system for disease prediction and drug-interaction checking.**
 
> **Disclaimer:** MedAssist is a student prototype. It is not a medical device, has not been clinically validated, and must not be used to diagnose or treat real patients.

**Live demo:** https://med-assist-eight.vercel.app

## Overview

MedAssist is a clinical decision-support system designed to help doctors make safer, more informed decisions by evaluating multiple aspects of a patient's health simultaneously. By considering symptoms, existing medical conditions, and current medications, it identifies potential risks and interactions that might otherwise be overlooked.

The clinician enters or selects the patient's information, and MedAssist independently executes multiple assessment modules, consolidating their findings into a clear, structured report with concise explanations.

MedAssist is designed to support doctors in their decision making, not replace them. 

## How it works

| Check | What it does | Tool |
|-------|--------------|------|
| Prediction | Predicts the most likely disease from the symptoms | Random Forest (scikit-learn) |
| Safety rules | Flags known unsafe condition and medicine combinations | Python rules |
| Drug interactions | Finds interactions among the patient's medicines and conditions | Neo4j graph (DrugBank data) |
| Background reading | Finds related health information by meaning | Pinecone vector search (NIH text) |

Gemini then reads all four results and writes a short explanation for the doctor.

**Example:** symptoms *itching, skin rash, nodal skin eruptions*, condition *CKD*, medicine *Metformin* gives:
- Predicted condition: Fungal infection
- Safety warning: Metformin is not recommended with CKD because of the risk of lactic acidosis
- Interaction found: Metformin and CKD
- Three related NIH passages, each with its source
- A short written summary for the doctor

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | React, CSS |
| Backend | Python, Flask, Flask-CORS |
| Machine learning | scikit-learn, pandas|
| Databases | Neo4j (graph), Pinecone (vector) |
| LLM | Google Gemini API |
| Hosting | Render (backend), Vercel (frontend) |

## Datasets

| Dataset | Used for | Size |
|---------|----------|------|
| Disease-symptom data (Kaggle) | Training the Random Forest | 4,920 rows, 132 symptoms, 41 diseases |
| Drug-drug interactions, from DrugBank (via Kaggle) | Neo4j graph | 1,458 relevant rows imported from 191,541 |
| MedQuAD, compiled from NIH websites by Ben Abacha and Demner-Fushman (2019) | Pinecone | 450 passages on kidney disease, diabetes, blood pressure and skin infections |

## Setup and Installation

### Requirements

Before starting, make sure you have:

- Python 3.10 or later
- Node.js
- Neo4j Aura account (free)
- Pinecone account
- Gemini API key

### 1. Download the project

Open your terminal and run:

```bash
git clone https://github.com/Huzaifah-Altaf/Med-Assist.git
cd Med-Assist
```

### 2. Set up Python

Create and activate a virtual environment, then install the required packages.

```bash
python -m venv venv
venv\Scripts\activate

# Mac/Linux: source venv/bin/activate

pip install flask flask-cors python-dotenv pandas scikit-learn joblib neo4j pinecone google-genai
```

### 3. Add API keys

Create a `.env` file in the main project folder and add your credentials:

```env
NEO4J_URI=...
NEO4J_USERNAME=...
NEO4J_PASSWORD=...
PINECONE_API_KEY=...
PINECONE_INDEX_NAME=medassist-guidelines
GEMINI_API_KEY=...
```

**Note:** Never upload your `.env` file to GitHub.

### 4. Set up the database

Create a Pinecone index with integrated embedding using:

- Model: `llama-text-embed-v2`
- Field map: `text`

Run these commands to load the required data:

```bash
python neo4j_client.py
python import_interactions.py
python import_medquad.py
python train_model.py
```

Before running `import_medquad.py`, set `DRY_RUN = False`.

Run `train_model.py` only if `model/medassist_model.pkl` is missing.

### 5. Run the project

Start the backend:

```bash
python app.py
```

Open a second terminal and start the frontend:

```bash
cd frontend
npm install
npm run dev
```

### 6. Open the application

Open the local URL shown in your terminal after running `npm run dev`.

Example: `http://localhost:5173`

The backend URL is configured through `API_BASE` in `frontend/src/App.jsx`.


## **Future Work**

- Improve the prediction model by testing it with larger and more realistic medical datasets.
- Add support for more diseases, medicines, symptoms, and drug interactions.
- Add user authentication to provide secure access to the system.
- Add an audit log to keep track of system activities and clinical decisions.
- Test the system with healthcare professionals to improve its accuracy, safety, and usability.

