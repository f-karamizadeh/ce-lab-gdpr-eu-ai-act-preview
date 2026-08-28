# ce-lab-gdpr-eu-ai-act-preview
Author: Faramarz Karamizadeh

# GDPR Data Protection in AWS S3 Lab

**Module:** Lab M8.07 - GDPR Data Protection in AWS  
**Repository:** `ce-lab-gdpr-eu-ai-act-preview`  
**Region:** `eu-west-1` (Ireland)  

---

## Overview

This repository contains the infrastructure configuration, simulated compliance data, and audit documentation for implementing a GDPR-compliant storage architecture in Amazon S3. The solution enforces data residency, strict access controls, server-side encryption, automated retention lifecycles, and a fully documented Right to Erasure (Article 17) workflow.

---

## Repository Structure

```text
├── README.md               # Project documentation and compliance overview
├── personal-data.csv       # Original simulated dataset (pre-erasure audit trail)
├── personal-data-cleaned.csv # Cleaned dataset post-erasure (U003 removed)
├── clara-rossi-export.csv  # Data portability export package for user U003
├── gdpr-evidence.md        # Official DPO compliance and verification report
└── screenshots/            # Visual verification of technical controls
    ├── bucket-encryption.png
    ├── public-access-block.png
    ├── lifecycle-rule.png
    └── erasure-verification.png