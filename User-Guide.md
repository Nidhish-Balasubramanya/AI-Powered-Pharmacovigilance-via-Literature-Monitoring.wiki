# Usage Guide

This guide describes how users interact with the deployed platform to extract structured AER cases and generate narratives.

---

## 1 Case Upload and Extraction

### 1.1 Upload Literature

1. Go to [https://pharmacovigilence.com/](https://pharmacovigilence.com)
2. Upload a `.pdf`, `.txt`, or `.png/.jpg` file using the upload interface on the sidebar
3. The platform processes the document using text extraction and entity recognition
4. The extracted Vault JSON will be shown in the center panel
5. A unique `case_id` is assigned and retained for follow-up operations

---

### 1.2 View Case Data

* After upload, the JSON preview will be automatically shown
* Alternatively, call the API:

```http
GET /api/case/{case_id}
```

---

### 1.3 Generate Narrative

* Click the "Generate Narrative" button below the JSON preview
* Or use the API:

```http
POST /api/narrative?case_id={case_id}
```

* Claude Sonnet generates a summary and shows it in the right panel

---

### 1.4 Download Outputs

* Click the "Download Case JSON" or "Download Narrative" buttons
* Or use the APIs:

```http
GET /api/download/case/{case_id}
GET /api/download/narrative/{case_id}
```

---

## 2 Narrative by Case ID

* Use the narrative section to input any valid `case_id`
* System fetches the narrative if already generated
* If not, it will prompt to generate it

---

## 3 Retrieve Case JSON

* Use the **Retrieve Case JSON** section on the sidebar
* Enter a valid `case_id` to load the corresponding case file
* Alternatively, call the API endpoint manually:

```http
GET /api/case/{case_id}
```

* Helps in reviewing previously extracted data for known `case_id`

---

## 4 Submit Feedback

* In the Narrative Viewer tab, submit your feedback using the form provided
* Or use the API:

```http
POST /api/validate
```

**Form fields:** `case_id`, `feedback`

* Feedback is stored in S3 and used for narrative QA and model improvement