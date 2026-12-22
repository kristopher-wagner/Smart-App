# SMART Patient App

A patient-facing SMART on FHIR R4 web application hosted on GitHub Pages. Patients sign in against the SMART Health IT R4 sandbox to view their information, inspect recent test results with unit conversions and reference ranges, review an International Patient Summary (IPS), and generate a SMART Health Link.

- App: https://kristopher-wagner.github.io/Smart-App/
- Repository: https://github.com/kristopher-wagner/Smart-App

## Launch Instructions

| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows an International Patient Summary and can create a SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

---

### Requirement 1: Working App and Clear Purpose

* **Intended User:** Patients managing their own health records and sharing clinical summaries during clinic visits
* **Problem Addressed:** Clinical data in EHR portals is often fragmented, locked behind raw medical codes, or displayed in unfamiliar units, forcing patients to repeatedly fill out paper intake forms ("clipboard fatigue") or transcribe lab values manually.
* **What Users Can Do:**
  * Sign in securely via SMART on FHIR standalone launch to view their information and most recent test results.
  * Switch seamlessly between **Metric** (`cm`, `kg`, `mmol/L`) and **Imperial** (`in`, `lb`, `mg/dL`) units.
  * Compare results against FHIR-provided or standard adult reference ranges with text-and-icon status indicators.
  * Generate an encrypted **SMART Health Link** and QR code to share an International Patient Summary without manual data entry.
* **Changes From the Starter App:**
  * Added targeted `Observation` retrieval for **Height** (`8302-2`), **Weight** (`29463-7` / `3141-9`), **BMI** (`39156-5`).
  * Added reference ranges, BMI calculation, and Metric/Imperial unit conversion.

---

### Requirement 2: FHIR Data Retrieval and Use
