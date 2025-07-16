# AI-Powered Pharmacovigilance

## Project Overview

This project automates the extraction of **Adverse Event Reports (AERs)** from unstructured pharmaceutical literature and generates human-readable case narratives.

It is built to support pharmacovigilance operations by reducing manual processing and improving the speed and consistency of safety reporting.

---

## Key Features

* **Literature Upload**: Accepts pharmaceutical documents (PDFs, images, text)
* **NER Pipeline**: Extracts key medical entities using SciSpacy, BioBERT, and rules
* **Vault-Compliant JSON**: Outputs structured AER case files in a standard format
* **Narrative Generator**: Uses Claude Sonnet via AWS Bedrock to generate case summaries
* **Insights Analyzer**: Provides visual and textual important insights on combines cases uploaded.
* **REST API**: Full API backend using FastAPI
* **Frontend**: Interactive Streamlit UI to manage upload, view, and download
* **Deployment**: HTTPS-secured deployment using NGINX and Docker on AWS

---

## Live App

You can try the deployed app here:
[https://pharmacovigilence.com/](https://pharmacovigilence.com)

---

## Tech Stack

* **Backend**: FastAPI, Python 3.10
* **Frontend**: Streamlit
* **Model**: Claude via AWS Bedrock
* **NLP**: SciSpacy, BioBERT
* **Infrastructure**: Docker, NGINX, AWS EC2/S3
