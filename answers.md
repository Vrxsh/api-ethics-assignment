# API Ethics Assignment

## Task 1 — Classify and Handle PII Fields

| Field            | Classification | Handling Method | Justification |
|------------------|----------------|-----------------|---------------|
| full_name        | Direct PII     | Drop            | Identifies an individual directly; not needed for analysis. |
| email            | Direct PII     | Mask            | Needed for communication but must be partially hidden (e.g., `j***@domain.com`). |
| date_of_birth    | Direct PII     | Pseudonymize    | Replace with age group or year of birth to retain analytical value without exposing exact DOB. |
| zip_code         | Indirect PII   | Pseudonymize    | Generalize to broader region (e.g., first 3 digits) to reduce re-identification risk. |
| job_title        | Indirect PII   | Retain (no change) | Not uniquely identifying; useful for analysis. |
| diagnosis_notes  | Indirect PII   | Mask/Pseudonymize | Contains sensitive health info; anonymize or replace with coded categories. |

---

## Task 2 — Audit the API Script for Ethical Compliance

### Violation 1: Using a Free Tier API Key for Bulk Data Collection
- **Problem:** The script uses a free-tier API key (`free_tier_key_abc123`) to scrape 100 pages of records, which likely violates the API’s Terms of Service (TOS) regarding fair use and rate limits.
- **Correction:** Use a properly licensed API key with explicit permission for bulk data collection.

```python
API_KEY = "enterprise_key_xyz789"  # Licensed key with bulk access permissions