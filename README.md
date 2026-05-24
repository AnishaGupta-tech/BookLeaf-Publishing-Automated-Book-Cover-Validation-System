# BookLeaf-Publishing-Automated-Book-Cover-Validation-System

# Automated Book Cover Validation System

### Technical Assignment Submission – BookLeaf Publishing

---

# Overview

This project is an AI-powered automated book cover validation system developed for BookLeaf Publishing as part of the Technical Assignment Round 2.

The workflow automates the validation and review process for uploaded book covers by detecting layout violations, unsafe text placements, spacing issues, and other publishing-related design inconsistencies using GPT-4o Vision.

The system is designed to significantly reduce manual review effort while maintaining high validation accuracy through AI-powered image analysis and automated workflow orchestration.

---

# Objective

The goal of this system is to automate the validation of book cover layouts for BookLeaf Publishing’s Bestseller Breakthrough Package.

The workflow specifically focuses on identifying critical issues such as:

* Text overlapping the reserved award badge zone
* Unsafe author name placement
* Text positioned too close to borders
* Layout imbalance
* Low-quality or pixelated cover uploads
* Alignment inconsistencies

The system automatically classifies each submission as either:

* PASS
* REVIEW NEEDED

based on AI confidence scoring and layout validation rules.

---

# Key Features

## 1. Automated Google Drive Monitoring

The workflow continuously monitors a designated Google Drive folder for newly uploaded book cover files.

Supported upload formats:

* PNG
* PDF (expandable support)

Naming convention:

* ISBN_text.extension

Example:
1234567890123_text.png

Once a file is uploaded, the workflow is triggered automatically without manual intervention.

---

# 2. AI-Powered Book Cover Validation

The uploaded cover is analyzed using GPT-4o Vision.

The AI validates the cover against BookLeaf Publishing rules including:

* Bottom 9mm badge reserved zone protection
* Safe margin compliance
* Author name positioning validation
* Border spacing checks
* Image quality assessment
* Layout clarity and balance

The AI model returns structured JSON containing:

* Validation status
* Confidence score
* Detected issues
* Suggested correction instructions

---

# 3. Confidence-Based Decision System

The workflow uses confidence scoring to determine whether a cover should pass automatically or be escalated for manual review.

## Validation Logic

### PASS

Assigned when:

* No critical issues are detected
* AI confidence score is high
* Layout appears compliant with publishing requirements

### REVIEW NEEDED

Assigned when:

* Possible overlap is detected
* Unsafe spacing exists
* Confidence score falls below threshold
* Borderline layout concerns are identified

---

# Confidence Threshold

The workflow currently uses:

## Confidence Score ≥ 95

→ PASS

## Confidence Score < 95

→ REVIEW NEEDED

This ensures conservative and safe validation behavior while minimizing false approvals.

---

# 4. Airtable Integration

The workflow integrates with Airtable for centralized review logging and revision tracking.

## Airtable Tables

### Authors

Stores:

* ISBN
* Author Name
* Email Address

Used for:

* Dynamic email personalization
* ISBN-based author lookup

### Cover Reviews

Stores:

* Validation status
* Confidence score
* Issues detected
* Correction instructions
* AI response logs
* Upload metadata
* Timestamps
* File references

This creates a scalable validation database for future review management and analytics.

---

# 5. Automated Email Notification System

Once validation is completed, the system automatically sends personalized emails to authors.

## PASS Email

Includes:

* Validation success confirmation
* Confidence score
* Submission acknowledgment

## REVIEW NEEDED Email

Includes:

* Detailed issues detected
* Correction instructions
* Revision guidance
* Resubmission request

The email system is fully automated using Gmail integration inside n8n.

---

# Workflow Architecture

## Complete Processing Flow

Google Drive Upload
↓
File Download
↓
ISBN Extraction
↓
Author Lookup (Airtable)
↓
GPT-4o Vision Analysis
↓
Structured JSON Parsing
↓
PASS / REVIEW Decision Routing
↓
Airtable Logging
↓
Automated Email Notification

---

# Technologies Used

| Technology           | Purpose                                |
| -------------------- | -------------------------------------- |
| n8n                  | Workflow orchestration                 |
| OpenAI GPT-4o Vision | AI-powered image analysis              |
| Airtable             | Validation database and author mapping |
| Google Drive         | File upload trigger system             |
| Gmail                | Automated notifications                |

---

# Detection Capabilities

The system currently validates:

## Critical Detection

* Badge overlap detection
* Unsafe author placement
* Border spacing violations

## Additional Detection

* Layout imbalance
* Low image quality
* Text readability issues
* Alignment inconsistencies

---

# Error Handling & Reliability

The workflow is designed with resilient JSON parsing and structured AI output handling to minimize failures caused by inconsistent model formatting.

Additional reliability features include:

* Safe fallback defaults
* JSON extraction safeguards
* Dynamic response parsing
* Confidence-based review escalation

---

# Scalability

The architecture is lightweight and scalable enough to handle the required monthly processing volume specified in the assignment.

The system can be extended further with:

* PDF rendering pipelines
* Visual annotation overlays
* Multi-page validation
* Advanced OCR
* Human review dashboard
* Slack/Discord alerts

---

# Included Files

This repository includes:

## 1. Complete n8n Workflow JSON

The exported production workflow has been uploaded and can be directly imported into n8n.

File:
book-cover-validation-workflow.json

## 2. Documentation

Detailed project explanation and architecture overview.

## 3. Demo Assets

Screenshots and sample execution references.

---

# Workflow Import Instructions

To run the system:

1. Open n8n
2. Import the provided workflow JSON
3. Configure credentials:

   * Google Drive
   * OpenAI
   * Airtable
   * Gmail
4. Update Google Drive folder ID
5. Activate workflow

The system will begin processing uploads automatically.

---

# Sample Output Structure

```json
{
  "status": "REVIEW NEEDED",
  "confidence_score": 85,
  "issues_found": [
    "Text overlapping with bottom badge zone",
    "Unsafe author name placement"
  ],
  "correction_instructions": [
    "Move subtitle upward",
    "Increase bottom spacing"
  ]
}
```

---

# Demonstration

A complete Loom walkthrough demonstrating:

* File upload
* Automated validation
* Airtable logging
* PASS / REVIEW routing
* Email automation

has been included in the submission email.

---

# Conclusion

This project demonstrates a practical production-style AI automation workflow capable of significantly reducing manual validation effort while maintaining structured review quality and scalable automation architecture.

The system combines:

* AI Vision
* Workflow orchestration
* Structured data handling
* Automated communication
* Cloud integrations

to create a complete end-to-end publishing validation solution.

---
