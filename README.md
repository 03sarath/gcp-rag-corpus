# GCP Vertex AI RAG Engine — Learning Guide & Notebooks

Hands-on notebooks and synthetic multi-format sample documents for learning **Retrieval-Augmented Generation (RAG)** on Google Cloud using **Vertex AI RAG Engine** (`google-cloud-aiplatform`) and the unified **Google Gen AI SDK** (`google-genai`).

---

## Notebooks

| Track | Notebook | Colab Link | What You'll Learn |
|---|---|---|---|
| **1. Beginner Quickstart** | [`gcp_rag_engine.ipynb`](./gcp_rag_engine.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/03sarath/gcp-rag-corpus/blob/main/gcp_rag_engine.ipynb) | Setup & auth, loading external documents (or Colab upload), creating a RAG corpus (`text-embedding-005`), local upload vs optional GCS ingestion with `ChunkingConfig`, direct retrieval, grounded generation with `gemini-2.5-flash`, and cleanup. |
| **2. Advanced Best Practices** | [`gcp_rag_engine_advanced.ipynb`](./gcp_rag_engine_advanced.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/03sarath/gcp-rag-corpus/blob/main/gcp_rag_engine_advanced.ipynb) | GCS-backed ingestion & IAM setup, side-by-side **chunking strategy experiments** (`256/50` vs `512/100`), Document AI `LayoutParserConfig` option, distance threshold sweeps, **two-stage semantic reranking** (`RankService`), file-scoped retrieval, strict anti-hallucination prompting, `grounding_metadata` citation extraction, and lifecycle cleanup. |

---

## Sample Documents (`sample_docs/`)

All sample documents are **100% synthetic and anonymized** (no real PII) and span three file formats to demonstrate multi-format, cross-document RAG:

- `sample_docs/patient_health_checkup.md` — Synthetic annual preventive health checkup and lab panel report (Markdown)
- `sample_docs/clinical_reference_guidelines.txt` — Diagnostic thresholds for HbA1c, blood pressure, lipids, BMI, Vitamin D, and Vitamin B12 (Plain Text)
- `sample_docs/preventive_care_and_nutrition_plan.pdf` — 12-week DASH + low-glycemic nutrition, exercise, and micronutrient repletion plan (PDF)

Both notebooks automatically fetch these files from GitHub when run in Google Colab (or use your local `sample_docs/` folder), and also include an optional `files.upload()` snippet for testing your own documents.

---

## Prerequisites

1. A Google Cloud project with billing enabled.
2. **Vertex AI API** enabled (`aiplatform.googleapis.com`).
3. *(For GCS ingestion / Advanced notebook)* A Google Cloud Storage bucket with **Storage Object Viewer** (`roles/storage.objectViewer`) granted to the Vertex RAG Data Service Agent:
   ```text
   service-<PROJECT_NUMBER>@gcp-sa-vertex-rag.iam.gserviceaccount.com
   ```
   The advanced notebook includes a ready-to-run `gcloud` cell to configure this permission automatically.
