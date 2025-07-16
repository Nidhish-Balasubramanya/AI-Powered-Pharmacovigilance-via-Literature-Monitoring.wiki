# Architecture

## Folder Structure

```
pharmacovigilance/
├── aer_entity_extraction/
│   ├── __pycache__/
│   ├── __init__.py
│   ├── ner_pipeline.py
│   ├── rule_extractors.py
│   └── testrun.py
│
├── case_data_construction/
│   ├── __pycache__/
│   ├── __init__.py
│   ├── json_generator.py
│   └── testrun2.py
│
├── literature_ingestion/
│   ├── __pycache__/
│   ├── __init__.py
│   └── text_extraction.py
│
├── narrative_generation/
│   ├── __pycache__/
│   ├── __init__.py
│   ├── narrative_generator.py
│   └── prompt_builder.py
|
├── case_insights_analysis/
│   ├── __pycache__/
│   ├── __init__.py
│   ├── insights_api.py
│   └── sample_cases/
│
├── nginx/
│   ├── certs/
│   ├── Dockerfile
│   └── nginx.conf
│
├── rest_api/
│   ├── __pycache__/
│   ├── __init__.py
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── main.py
│   └── requirements.txt
│
├── streamlit/
│   ├── .dockerignore
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── docker-compose.yml
└── requirements.txt

```

---
## Workflow Pipeline

1. **Upload Literature** (PDF, image, text)
2. **Extract Text** using OCR or plain text parser
3. **Named Entity Recognition** (SciSpacy + BioBERT)
4. **Vault JSON Generation** (based on pre-defined schema)
5. **Narrative Generation** (via Claude v2 on AWS Bedrock)
6. **Insights Analysis** (via Claude v2 on AWS Bedrock)
7. **Serve API/Frontend** to interact with users and fetch/download outputs

---

## Deployment Stack

* **Dockerized Components**:

  * `streamlit` (frontend)
  * `rest_api` (FastAPI backend)
  * `nginx` (reverse proxy)
* **NGINX Routing**:

  * `/` → Streamlit
  * `/api/` → FastAPI
* **SSL + HTTPS** enabled via certs
* **S3** used for storage of uploaded files, generated JSONs, narratives

---

## External Services

* **Claude**: Model ID: `anthroporic.claude-v2`
* **AWS Bedrock**: Claude called via boto3 client
* **AWS S3**: Used for persistent object storage (inputs, outputs, feedback)
