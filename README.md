# SMART Patient App

A patient-facing SMART on FHIR R4 web application hosted on GitHub Pages. Patients sign in against the SMART Health IT R4 sandbox to view their information, inspect recent test results with unit conversions and reference ranges, review an International Patient Summary (IPS), and generate a SMART Health Link.

- App: https://kristopher-wagner.github.io/Smart-App/
- Repository: https://github.com/kristopher-wagner/Smart-App

## Launch Instructions

| File | Purpose |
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
  * Sign in securely via SMART on FHIR standalone launch to view their identity and most recent test results.
  * Switch seamlessly between **Metric** (`cm`, `kg`, `mmol/L`) and **Imperial** (`in`, `lb`, `mg/dL`) units.
  * Compare results against FHIR-provided or standard adult reference ranges with text-and-icon status indicators.
  * Generate an encrypted **SMART Health Link** and QR code to share an International Patient Summary without manual data entry.
* **Changes From the Starter App:**
  * Added targeted `Observation` retrieval for **Height** (`8302-2`), **Weight** (`29463-7` / `3141-9`), **BMI** (`39156-5`).
  * Added reference ranges, BMI calculation, and Metric/Imperial unit conversion.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
