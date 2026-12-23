# SMART Patient App

A patient-facing SMART on FHIR R4 web application hosted on GitHub Pages. Patients sign in against the SMART Health IT R4 sandbox to view their information, inspect recent test results with unit conversions and reference ranges, review an International Patient Summary (IPS), and generate a SMART Health Link.

- App: https://kristopher-wagner.github.io/Smart-App/
- Repository: https://github.com/kristopher-wagner/Smart-App

## Launch Instructions

| First URL to open | https://kristopher-wagner.github.io/Smart-App/ |
| :--- | :--- |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No launcher setup is needed: `launch.html` already contains the sandbox settings. |
| Launch mode | Patient standalone launch (sandbox launch type `3`) |
| Settings to enter | None. All configuration is public and already in `launch.html` (see Requirement 3). |

Steps:

1. Open the first URL above. The page shows "Starting patient sign-in…" and redirects to the sandbox.
2. On **Patient Login**, choose any synthetic patient from the list and select **Login**. The sandbox accepts any password for its demo users.
3. On **Authorize App Launch**, review the requested permissions (`patient/Patient.read`, `patient/Observation.read`, and the IPS read scopes) and select **Approve**.
4. The browser returns to `index.html`. **Success:** the page titled **&lt;Patient Name&gt;'s Record** shows a **Patient Identity** card, a **Recent results** table, an **International Patient Summary** section, and **Sign out** at the top right.
5. In **Recent results**, switch between **Metric** and **Imperial** at the top right of the card to verify that Height, Weight, HDL, and LDL convert cleanly alongside their reference ranges and dates.
6. At the bottom of the record, select **Create health link** and scan the QR code with a phone (or copy the generated viewer link) to view the decrypted International Patient Summary.

`health.html` confirms the site is being served. If sign-in shows an error, close the tab or select **Sign out** and start again from step 1.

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
* **Sandbox Connected:** SMART Health IT R4 Sandbox (`https://launch.smarthealthit.org/v/r4/sim/…/fhir`).
* **FHIR Resources Requested (Read-Only):**
  * `Patient` (`client.patient.read()`): Retrieves `name`, `gender`, and `birthDate` for the authorized patient ID.
  * `Observation` (`Observation?patient=<id>&code=...&_count=50`): Queries specific LOINC codes for Height (`8302-2`), Weight (`29463-7`, `3141-9`), BMI (`39156-5`), Blood Pressure (`85354-9`, `8480-6`, `8462-4`), HDL (`2085-9`), and LDL (`13457-7`, `18262-6`).
  * `Condition`, `AllergyIntolerance`, `MedicationRequest`, and `Immunization` (`<ResourceType>?patient=<id>&_count=20`): Populates the International Patient Summary sections.
* **How the resources relate:** Every clinical resource (`Observation`, `Condition`, `AllergyIntolerance`, `MedicationRequest`, `Immunization`) links back to the central `Patient` resource via `subject` / `patient` reference (`Patient/<id>`). When generating a SMART Health Link, `ipsBundle()` packages the `Patient` and all retrieved clinical resources into a FHIR `Bundle` (`type: "document"`) anchored by a `Composition` resource (`LOINC 60591-5`).
* **Code:** all requests are in `index.html`: `loadSummary()` coordinates the parallel reads; `fetchObservations()` retrieves the targeted LOINC codes and filters out `entered-in-error` statuses; `pickLatestObservation()`, `extractBloodPressure()`, and `resolveBmiObservation()` select the newest readings and compute fallback BMI; `search()` loads each IPS list; and `showSummary()` renders the page.

---

### Requirement 3: SMART on FHIR Workflow and Settings
**Library / SDK:** `fhirclient.js` (version 3.0.1), loaded from jsDelivr (`https://jsdelivr.net`).
| Component | In this app |
| :--- | :--- |
| **Launch Type** | **Patient Standalone Launch.** The user opens `launch.html` directly in their browser.`launch.html` constructs a simulated R4 sandbox issuer URL (`launchOptions[0] = 3` for patient-standalone) and requests `launch/patient` so the sandbox prompts the user to select a patient context. |
| **FHIR server base URL** (`iss`) | `sandboxIss`, constructed as `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. During launch, `authorize()` queries `{iss}/.well-known/smart-configuration` to locate the sandbox's authorization and token endpoints. |
| **Client ID** | `my_web_app` — a public label that tells the authorization server which app is requesting access. Because this is a browser-only public client, it uses PKCE (`S256`) rather than a confidential **client secret**, and differs from an **access token**, which is a short-lived credential granted after login to authorize FHIR API calls. |
| **Scopes** | `launch/patient` prompts the sandbox to select a patient at login, while `openid` and `fhirUser` return an ID token identifying the signed-in user. The read-only resource scopes (`patient/Patient.read`, `patient/Observation.read`, `patient/Condition.read`, `patient/AllergyIntolerance.read`, `patient/MedicationRequest.read`, and `patient/Immunization.read`) restrict data access strictly to the authorized patient's demographics, vitals/labs, and IPS sections. If the server or user grants only a subset of scopes, blocked queries fall back cleanly without crashing the app. |
| **Redirect URI** | `index.html`, resolved by the library to https://kristopher-wagner.github.io/Smart-App/index.html. The authorization server sends the browser here with the authorization code; it must match the registered redirect so codes are only delivered to this app. |
| **Starting Authorization (`FHIR.oauth2.authorize()`)** | `launch.html` calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`. It generates a random `state` key and PKCE `code_verifier`/`code_challenge`, saves session state in `sessionStorage`, and redirects the browser to the sandbox's authorization endpoint. |
| **Completing Authorization (`FHIR.oauth2.ready()`)** | `index.html` calls `FHIR.oauth2.ready()`. It validates the returning `state` parameter against `sessionStorage`, exchanges the one-time authorization `code` and `code_verifier` via `POST` to the token endpoint for an `access_token` and `patient` ID, and returns an authorized `Client` instance (`client.patient.read()`, `client.request()`). |

---

### Requirement 4: Accurate and Understandable Information
* Technical LOINC codes are mapped to clear labels (**Height**, **Weight**, **BMI**, **Blood pressure**, **HDL**, **LDL**). Numeric values and units are displayed together and rounded consistently to one decimal place, with a toggle between **Metric** and **Imperial** units.
* `formatName()` checks whether `patient.name` is a non-empty array, prefers `use === "official"` when available, and safely checks `name.text`, `Array.isArray(name.given)`, and `name.family` before falling back to `"Name not recorded"`.
* If an individual vital or lab has no recorded `valueQuantity`, that specific row displays `"Not recorded"` and `"—"` for date/range rather than `NaN` or `undefined`. If a patient has zero matching observations across all queried codes, the banner `"The sandbox patient has no matching observations."` appears while keeping patient identity intact.
* Empty clinical lists display `"None recorded"` (matching the IPS `emptyReason` `"No information available"`) rather than `"No known allergies"`.
* **Limitations:** Reference ranges provided by the FHIR resource (`Observation.referenceRange`) are labeled `"Lab range"`. When the sandbox observation omits `referenceRange`, the app displays general adult screening targets labeled `"Adult reference"` (e.g., `18.5 – 24.9 kg/m²` for BMI, `< 120.0 / < 80.0 mmHg` for blood pressure, `≥ 40.0 mg/dL` for HDL, `< 100.0 mg/dL` for LDL), which do not account for individualized clinical targets, pregnancy, or pediatric standards.

---

### Requirement 5: Responsible Development
* **Synthetic Data:** This application connects exclusively to the SMART Health IT R4 sandbox, uses synthetic patient records. No real Protected Health Information (PHI) is accessed, stored, or transmitted.
* **Secret Protection:** Because GitHub Pages hosts static client-side files publicly, this app operates as a public OAuth 2.0 client using PKCE (`S256`) with no client secret, API keys, passwords, or tokens in the repository. Access tokens are stored only in browser `sessionStorage` for the active tab and are cleared immediately when the user clicks **Sign out** or **Cancel**.
* **Limitations:**
  * The app can only read patient observations and cannot create, delete or update patient records.
  * The Recent Results table tracks six specific measurements (Height, Weight, BMI, Blood pressure, HDL, LDL) and does not display other lab panels (such as A1C, metabolic panels, or CBCs) in the main comparison table.
  * When a patient has multiple readings for the same LOINC code, the app displays only the most recent entry rather than all historical data or trends over time.

---

### Requirement 6: "Kill the Clipboard" Feature (edit)
* This is a patient-facing application that includes an **International Patient Summary (IPS)** and **SMART Health Link (SHL)** sharing workflow.
* **What Information It Uses & Shares:** Packages the signed-in patient's demographics (`Patient`) and retrieved clinical resources (`Condition`, `AllergyIntolerance`, `MedicationRequest`, `Immunization`, and `Observation`) into a structured HL7 FHIR IPS Document `Bundle` (`LOINC 60591-5`).
* **How It Works:**
  1. When the patient clicks **Create health link**, `createHealthLink()` generates a cryptographically random 256-bit symmetric key (`crypto.getRandomValues(new Uint8Array(32))`) in the browser.
  2. Using the `jose` WebCrypto library, it encrypts the JSON IPS bundle as a compact JWE (`alg: "dir"`, `enc: "A256GCM"`, `cty: "application/fhir+json"`).
  3. It uploads the encrypted ciphertext to the public SHL demo host (`https://vaxx.link`) and constructs a `shlink:/` payload containing the manifest URL and decryption key inside the URL fragment (`#`), ensuring the decryption key is never sent in HTTP server requests.
  4. It renders a **QR Code** (Error Correction Level M) and a copyable URL pointing to the SHL viewer (`https://tcpdev.org...`).
* **How It Reduces Manual Entry:** Instead of filling out paper clipboard forms at a new clinic or pharmacy, the patient lets the provider scan the QR code (or opens the link) to view a structured, machine-readable summary of their conditions, allergies, medications, immunizations, and recent vitals.
* **What Works vs. Planned Improvements:**
  * **Currently Working:** Client-side AES-256-GCM encryption, encrypted file upload to the SHL demo server, QR code generation, and viewing the decrypted IPS bundle in `viewer.tcpdev.org`.
  * **Planned Improvements:** Adding optional patient-configured **passcode protection (`P` flag)** and **expiration timestamps (`exp`)** before generating the link, plus resolving external `Medication` references so medication names always appear in the exported IPS bundle.
