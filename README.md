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

---

### Requirement 3: SMART on FHIR Workflow and Settings
| Component | Implementation Details |
| :--- | :--- |
| **Launch Type** | **Patient Standalone Launch.** The user opens `launch.html` directly in their browser rather than launching from inside an EHR frame. `launch.html` constructs a simulated R4 sandbox issuer URL (`launchOptions[0] = 3` for patient-standalone) and requests `launch/patient` so the sandbox prompts the user to select a patient context. |
| **FHIR Server Base URL (`iss`)** | Uses `https://smarthealthit.org` (or any `iss` query parameter passed to `launch.html`). `fhirclient` automatically queries `<iss>/.well-known/smart-configuration` (with fallback to `<iss>/metadata`) to discover the server's `authorization_endpoint`, `token_endpoint`, and PKCE (`S256`) capabilities. |
| **Client ID** | `my_web_app`. This public identifier tells the authorization server which application is requesting access. Unlike a **client secret** (which must remain confidential on a backend server and is never used in static browser apps) or an **access token** (a short-lived credential issued after user login to authorize FHIR API calls), a public `clientId` is safe to include in client-side code. |
| **Scopes** | `launch/patient` (requests patient context picker), `openid` & `fhirUser` (identifies the signed-in user), `patient/Patient.read` (reads patient demographics), `patient/Observation.read` (reads vital signs and lab results), and `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read` (reads IPS summary sections). During authorization, a user or server may grant a subset of requested scopes; the app handles missing resource access gracefully without crashing. |
| **Redirect URI** | `index.html` (resolved by `fhirclient` to `https://github.io`). After the user logs in, the authorization server redirects the browser to this exact URL with `code` and `state` parameters. It must match the registered redirect URI to prevent open-redirect token interception attacks. |
| **Starting Authorization (`FHIR.oauth2.authorize()`)** | Called in `launch.html` with `clientId`, `scope`, `redirectUri`, and `iss`. It generates a random `state` key and PKCE `code_verifier`/`code_challenge`, saves session state in `sessionStorage`, and redirects the browser to the sandbox's authorization endpoint. |
| **Completing Authorization (`FHIR.oauth2.ready()`)** | Called on load in `index.html`. It validates the returning `state` parameter against `sessionStorage`, exchanges the one-time authorization `code` and `code_verifier` via `POST` to the token endpoint for an `access_token` and `patient` ID, and returns an authorized `Client` instance (`client.patient.read()`, `client.request()`). |

---

### Requirement 4: Accurate and Understandable Information
* **Patient-Friendly Presentation:** Technical LOINC codes are mapped to clear labels (**Height**, **Weight**, **BMI**, **Blood pressure**, **HDL**, **LDL**). Numeric values and units are displayed together and rounded consistently to one decimal place, with a toggle between **Metric** and **Imperial** units and formatted measurement dates.
* **Defensive Parsing & Missing Data Handling:**
  * **Patient Name:** `formatName()` checks whether `patient.name` is a non-empty array, prefers `use === "official"` when available, and safely checks `name.text`, `Array.isArray(name.given)`, and `name.family` before falling back to `"Name not recorded"`.
  * **Missing Observations:** If an individual vital or lab has no recorded `valueQuantity`, that specific row displays `"Not recorded"` and `"—"` for date/range rather than `NaN` or `undefined`. If a patient has zero matching observations across all queried codes, the banner `"The sandbox patient has no matching observations."` appears while keeping patient identity intact.
  * **Empty IPS Sections:** Empty clinical lists display `"None recorded"` (matching the IPS `emptyReason` `"No information available"`) rather than asserting clinical absence such as `"No known allergies"`.
* **Data Limitations:** Reference ranges provided by the FHIR resource (`Observation.referenceRange`) are labeled `"Lab range"`. When the sandbox observation omits `referenceRange`, the app displays general adult screening targets labeled `"Adult reference"` (e.g., `18.5 – 24.9 kg/m²` for BMI, `< 120.0 / < 80.0 mmHg` for blood pressure, `≥ 40.0 mg/dL` for HDL, `< 100.0 mg/dL` for LDL), which do not account for individualized clinical targets, pregnancy, or pediatric norms.

---

### Requirement 5: Responsible Development
* **Synthetic Data:** This application connects exclusively to the SMART Health IT R4 sandbox, which serves synthetic patient records (generated via Synthea). No real Protected Health Information (PHI) is accessed, stored, or transmitted.
* **Secret Protection:** Because GitHub Pages hosts static client-side files publicly, this app operates as a public OAuth 2.0 client using PKCE (`S256`) with no client secret, API keys, or hardcoded credentials in the repository. Access tokens are stored only in browser `sessionStorage` for the active tab and are cleared immediately when the user clicks **Sign out** or **Cancel**.
* **Implementation Limitations:**
  * **Read-Only Scope:** The app performs `GET` reads only and cannot write new observations or update patient records.
  * **Pagination Cap:** Observation queries request `_count=50`; patients with more than 50 matching observations across those codes would require following `Bundle.link[relation="next"]` to guarantee all historical entries are inspected.
  * **Client-Side Encryption Lifecycle:** Generated SMART Health Links host encrypted payloads on a public demo server (`api.vaxx.link`) without user accounts or revocation controls, making them suitable for demonstration rather than production clinical exchange.

---
