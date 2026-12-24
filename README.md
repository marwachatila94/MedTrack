# MedTrack

MedTrack helps patients compare prescriptions with what they take at home, track doses and refills, and prepare a medication list for a clinical visit. This patient-facing SMART on FHIR prototype uses **synthetic data only**.

- **App** · [Launch MedTrack](https://marwachatila94.github.io/MedTrack/launch.html)
- **Repository** · [marwachatila94/MedTrack](https://github.com/marwachatila94/MedTrack)

## Launch instructions

| Item | Reviewer instructions |
| --- | --- |
| First URL to open | [https://marwachatila94.github.io/MedTrack/launch.html](https://marwachatila94.github.io/MedTrack/launch.html) |
| Sandbox | SMART Health IT R4 at `launch.smarthealthit.org` |
| Launch mode | Patient standalone (simulator launch type `3`) |
| Settings to enter | None. The app supplies the settings in Requirement 3. Use a browser with JavaScript and session storage enabled. |
| Test account | Keep the preselected fictional patient and demo password. No personal account or real password is needed. |

1. Open the launch URL above. **Starting Patient Sign-In** briefly appears before the simulator opens.
2. On **Patient Login**, keep the demo patient selected and click **Login**.
3. On **Authorize App Launch**, review the read permissions and click **Approve**.
4. **Check for success.** The browser returns to `index.html`. Look for **My Health Dashboard**, **Patient Information**, the selected **Overview** tab and **Sign Out**.
5. **Try one action.** Click **Active Medications** on Overview. The **Medications** tab opens with the active list first. Check the source labels under each medicine. If the list is empty, look for **No active medications recorded.** A separate warning indicates incomplete EHR access.
6. Select **Sign Out** to return to MedTrack’s login page.

The [home page](https://marwachatila94.github.io/MedTrack/) also works. Select **Sign In** to reach the same launch URL. If you deny access, restart from the launch URL rather than reopening the callback.

> **Troubleshooting.** If the SMART Health IT sandbox returns an authorization error, reopen the original launch URL in a new browser tab and repeat the sign-in process.

## Requirement 1 — Working app and clear purpose

A prescription in an electronic health record (EHR) may differ from what a patient takes at home. MedTrack brings both accounts into one dashboard so patients can identify differences, document their routine and prepare a medication list for a clinical visit.

The application distinguishes three sources of information. The EHR supplies clinical records, the patient reports medication use and check-ins, and MedTrack calculates summaries from the available data. All changes to the personal plan stay separate from the source record.

### Changes from the starter

The [original SMART patient application](https://github.com/samoanGuy7/Smart-App) focused on viewing and sharing an International Patient Summary. MedTrack keeps the standalone launch and static deployment model. It adds a medication-centered dashboard, patient-entered schedules, reconciliation, dose tracking and clinical history. Its shared snapshot contains the medications the patient selects for review.

### My Health Dashboard

| Tab | What patients can do |
| --- | --- |
| **Overview** | Check active medication and dose counts, unresolved discrepancies, the next scheduled dose, upcoming refills and seven-day adherence. |
| **Medications** | Review active and historical EHR entries, maintain a personal plan, check dose history and prepare a medication summary for a provider. |
| **Reconciliation** | Review each medication, document differences, add missing medications and save review notes. |
| **Health Records** | Explore diagnoses, laboratory history, vaccinations, allergies and intolerances, vital signs and personal health notes. |

The patient information panel displays name, birth date, calculated age, gender, weight and height when available.

### Medication reconciliation

1. **Review the record.** Open **Reconciliation** to compare EHR prescriptions and medication statements with patient-reported entries. Prior prescriptions remain visible for context.
2. **Describe actual use.** Under **What I Take**, report whether the medication is taken as prescribed, taken at a different strength, dose or frequency, discontinued, unfamiliar or uncertain. Add review notes and save the response.
3. **Check the active list.** **Active Medications** combines eligible active EHR entries and the personal plan. An active order alone does not establish that the patient takes it. Saving **I no longer take this medication** removes that entry from the active list. When a personal schedule is linked, MedTrack asks before stopping its reminders.
4. **Prepare for a visit.** Check saved responses in **Reconciliation**. To share selected medications, open **Medications → SMART Health Link & QR Code**.

MedTrack uses saved associations and conservative name, strength and route comparisons. It flags potential duplicates and differences for review. Brand names, equivalent doses and different units may require manual review. A patient or clinician should verify the final list.

### Medication management and adherence

- Select the **Add Medication** heading in **Medications** to expand the entry form. Record medication name, strength, dose and route separately. Add optional diagnoses, dosage form, treatment dates, instructions and prescriber details.
- Choose dosing days and times, including weekday and weekend schedules. Log as-needed (PRN) doses separately. Only the personal plan creates reminders.
- Mark scheduled doses as taken or missed, undo a check-in or snooze a due reminder for ten minutes. Medication History shows up to 100 recent check-ins.
- Estimate refill timing from remaining doses or dispensing date and days of supply, or set a reminder date. Reminders appear in the open dashboard. The app does not deliver background notifications or order refills.

### How the seven-day percentage is calculated

MedTrack divides scheduled doses marked **taken** by all scheduled doses **due or already recorded** over the last seven local calendar days, then rounds to a whole percentage. The denominator includes missed and overdue unmarked doses. It excludes future pending doses, PRN doses and days without recorded schedule data.

The dashboard shows how many days contributed data. It displays a dash until at least one scheduled dose is marked taken or missed. The percentage reflects patient check-ins and available history, so it cannot establish that medication was ingested.

## Requirement 2 — FHIR data retrieval and use

**Sandbox** · [SMART Health IT R4 Sandbox](https://launch.smarthealthit.org/) · Synthetic patient data only.

### Requests and relationships

The authenticated client supplies the patient identifier through `client.patient.id`. In the examples below, `{id}` represents that value at runtime. All paths are relative to the authorized FHIR server.

| FHIR Resource | Example GET Request | Application Use |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Reads demographics and the birth date used to calculate age. |
| MedicationRequest | `GET MedicationRequest?patient={id}` | Shows current and historical prescriptions and dosage instructions in Medications and Reconciliation. |
| MedicationStatement | `GET MedicationStatement?patient={id}` | Adds recorded statements about medication use to the same review. |
| Medication | `GET Medication/{medicationId}` (conditional) | Resolves an authorized same-server reference for a medication name or strength when available. |
| Condition | `GET Condition?patient={id}` | Shows diagnoses in Health Records → My Diagnoses. Explicit medication `reasonReference` links associate conditions with medication records. |
| Immunization | `GET Immunization?patient={id}` | Shows vaccine names and available dates in Health Records → Vaccination History. |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}` | Shows substances and reported reactions in Health Records → Allergies and Intolerances. |
| Observation | `GET Observation?patient={id}&code={LOINC-tokens}` | Requests weight (29463-7) and height (8302-2) for the patient panel. Vital Signs uses a broader set of LOINC codes. |
| Observation | `GET Observation?patient={id}&category=laboratory` | Populates Health Records → Laboratory Results across all test types. |

MedTrack checks returned patient references against the selected patient. Medication requests, statements, conditions and observations use `subject`. Immunizations and allergies use `patient`. Medication details can come from `medicationCodeableConcept`, a contained medication or a reference display. A separate same-server Medication read requires authorization. MedTrack does not request a dedicated Medication scope.

If the laboratory category search is unsupported or empty, the app searches the patient's observations and checks for an explicit laboratory category locally. It groups results by test and displays earlier results, components, units, reference ranges, interpretation, status and dates when supplied.

## Requirement 3 — SMART Workflow and Settings

MedTrack uses SMART App Launch with OAuth 2.0 for authorization and OpenID Connect for user identity. The [SMART JavaScript Client Library](https://docs.smarthealthit.org/client-js/) (`fhirclient@3.0.1`) manages the authorization flow and authenticated FHIR requests in the browser.

### SMART Application Configuration

| Component | MedTrack implementation |
| --- | --- |
| Launch type | Patient standalone (simulator type `3`). Patients open MedTrack independently of an EHR interface. The `launch/patient` scope requests the selected patient’s context. |
| FHIR server | [SMART Health IT R4 Sandbox](https://launch.smarthealthit.org/). MedTrack encodes `launchOptions` to construct `sandboxIss` using `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. |
| Default FHIR issuer (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/WzMsIiIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir` |
| Client ID | `my_web_app` identifies MedTrack to the authorization server. This public browser client uses no client secret. |
| Launch URL | [https://marwachatila94.github.io/MedTrack/launch.html](https://marwachatila94.github.io/MedTrack/launch.html) |
| Redirect URI | The SDK resolves `index.html` to `https://marwachatila94.github.io/MedTrack/index.html`. The authorization server returns the browser to this address after approval. |
| Authorization method | OAuth 2.0 authorization code flow with Proof Key for Code Exchange (PKCE) using S256. |
| Resource access | Patient-specific, read-only access. MedTrack does not create, update or delete FHIR resources on the source server. |

The application supplies these settings automatically. Reviewers can leave the simulator defaults unchanged.

### Requested SMART Scopes

| Scope | Purpose |
| --- | --- |
| `launch/patient` | Requests the selected patient’s context during standalone launch. |
| `openid` | Requests an ID token through OpenID Connect. |
| `fhirUser` | Requests the signed-in user’s FHIR resource reference in the ID token. |
| `patient/Patient.read` | Retrieves patient demographics. |
| `patient/Observation.read` | Retrieves laboratory results, vital signs and clinical measurements. |
| `patient/MedicationRequest.read` | Retrieves prescriptions and available dosage instructions. |
| `patient/MedicationStatement.read` | Retrieves documented medication use for reconciliation. |
| `patient/Condition.read` | Retrieves diagnoses and medical conditions. |
| `patient/Immunization.read` | Retrieves vaccination history. |
| `patient/AllergyIntolerance.read` | Retrieves allergies, intolerances and recorded reactions. |

The server may grant fewer permissions than requested. If a clinical resource is unavailable or access is denied, MedTrack displays a message in the affected section. The dashboard requires access to the selected patient’s record.

### Authentication and Authorization Workflow

**1. Initiating authorization**

In `launch.html`, MedTrack starts the standalone launch with the following settings.

```javascript
FHIR.oauth2.authorize({
    clientId: "my_web_app",
    scope: "launch/patient openid fhirUser patient/Patient.read patient/Observation.read patient/MedicationRequest.read patient/MedicationStatement.read patient/Condition.read patient/Immunization.read patient/AllergyIntolerance.read",
    redirectUri: "index.html",
    iss: sandboxIss
});
```

The SDK discovers the authorization and token endpoints through `{iss}/.well-known/smart-configuration`. It generates a random `state` value to associate the response with the initiating browser session. For PKCE, it creates a random `code_verifier`, retains it in the browser and sends the derived S256 `code_challenge` with the authorization request.

**2. Patient authentication and authorization**

The patient selects a synthetic account in the SMART Health IT sandbox, signs in and approves the requested access. The authorization server redirects the browser to `index.html` with a short-lived authorization code and the corresponding `state` value.

**3. Authorization-code exchange**

In `index.html`, MedTrack resumes the launch.

```javascript
client = await FHIR.oauth2.ready();
```

The SDK retrieves the session associated with `state` and sends the authorization code and original PKCE verifier to the token endpoint using `grant_type=authorization_code`. The server checks the verifier against the earlier challenge. This helps prevent someone who intercepts the code from redeeming it. The resulting access token is a temporary credential for requests within the granted permissions.

**4. Authenticated FHIR data retrieval**

MedTrack reads the selected patient’s demographics.

```javascript
const patient = await client.patient.read();
```

MedTrack reuses the authenticated client throughout the dashboard. Searches use `client.patient.id` to identify the selected patient and `client.request()` to retrieve clinical records across result pages. The SDK supplies the access token in the HTTP authorization header. The example below uses a placeholder.

```http
Authorization: Bearer {access_token}
```

### SMART Authorization Sequence

`launch.html` → Endpoint discovery → Patient login and approval → Authorization code returned to `index.html` → PKCE token exchange → Authenticated FHIR requests → **My Health Dashboard**

See the [workflow diagram](#workflow-diagram) for the sequence of interactions.

### Relevant Source Code

- [SMART launch configuration and authorization](https://github.com/marwachatila94/MedTrack/blob/main/launch.html#L83-L110)
- [Authorization callback and patient retrieval](https://github.com/marwachatila94/MedTrack/blob/main/index.html#L2154-L2193)
- [Patient-specific FHIR requests and permission handling](https://github.com/marwachatila94/MedTrack/blob/main/index.html#L900-L926)
- [SMART JavaScript SDK 3.0.1](https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js)

MedTrack runs as static HTML, CSS and JavaScript without a build step, application backend or database. The SMART SDK and `qrcode-generator@1.4.4` load from jsDelivr.

## Requirement 4 — Accurate and understandable information

Source labels distinguish EHR records, patient reports and calculated summaries. Dates, units and reference ranges give clinical results context. Laboratory results group the latest observation with earlier values and show component results when supplied. Cancelled results and those entered in error are withheld. Missing height or weight appears as **Not available**.

| Situation | What the patient sees |
| --- | --- |
| No allergy records returned | “No allergy records available. This does not confirm the absence of allergies.” |
| Access refused | “Permission denied. Sign in again to review access.” |
| Unsupported resource | “Resource not supported by this server.” |
| Other retrieval failure | “Unable to retrieve information. Try again later.” |

Available data varies by patient, server and granted permissions. Medication names or strengths may be incomplete when a separate referenced `Medication` resource is unavailable or unauthorized.

The seven-day adherence calculation above reports the number of days with eligible doses. A day with no data is different from a recorded missed dose. Reconciliation flags are prompts for discussion and cannot establish whether a prescription is clinically appropriate.

### Medication Reconciliation Statuses

Each medication has a text label and a color. **Requires Clinical Review** takes priority when more than one status applies.

| Status | Color | What triggers it |
| --- | --- | --- |
| **Not Yet Reviewed** | 🟠 Orange | The patient has not saved an answer for the current EHR entry, and MedTrack has found no issue to flag. |
| **Patient-Reported Only** | 🔵 Blue | The medication is in the personal plan without a linked EHR entry, and no other flag applies. |
| **Matched** | 🟢 Green | The patient confirms taking an active, named EHR medication as prescribed, and MedTrack finds no discrepancy or possible duplicate. |
| **Discrepancy Identified** | 🔴 Red | The patient reports a different strength, dose or frequency, says they stopped taking the medication, or explicitly reports it missing from the EHR. MedTrack also flags differences in wording or values for strength, dose, frequency, route or status, and links where the medication names or identifiers need confirmation. |
| **Requires Clinical Review** | 🟠 Orange | The patient does not recognize the medication or is unsure, MedTrack detects a possible duplicate, or the patient confirms taking a medication as prescribed when its EHR name is missing or its status is not active. |

A possible duplicate can occur when two active records have similar names or share an identifier, or when multiple EHR entries link to one personal medication. A flag alone does not establish a medication error.

The **Reconciliation** summary counts use the same colors for different purposes. **Reviewed** (green) counts saved answers, including those that flag a problem. **Matched** (green) counts matches. **Unresolved** (orange) includes Discrepancy Identified, Requires Clinical Review and Patient-Reported Only. **Patient-reported** (blue) counts all personal-plan entries, including those linked to the EHR.

## Requirement 5 — Responsible development

- **Synthetic data.** MedTrack uses fictional patients from the SMART Health IT R4 sandbox. All manually entered medications, diagnoses, notes and demonstration examples must also be fictional. Free-text fields can contain sensitive details, so review them before sharing or recording.
- **Read-only access.** MedTrack requests records for the patient selected during SMART authorization. Saving a review, marking a dose as taken or reporting a discontinued medication changes the patient's local plan or history. None of these actions creates, updates or deletes a FHIR resource on the source server.
- **Secret protection.** MedTrack uses a public client ID and requires no client secret. The SMART JavaScript library manages the access token in the browser tab’s `sessionStorage`. **Sign Out** clears that storage. The app excludes the token from the saved plan and shared medication list. Keep passwords, authorization codes, tokens and callback URLs out of GitHub and screen recordings.
- **Browser storage.** By default, signing out clears patient-entered data. With **Settings → Remember on This Device** enabled, the plan, reviews, notes and dose history remain in unencrypted `localStorage` after sign-out. MedTrack separates entries by FHIR server and patient ID, but anyone with browser access may be able to read them. Use this option only on a private device. Turning it off and confirming removal deletes the persistent copy.
- **Sharing safeguards.** Previewing the medication list requires no upload. After the patient confirms the data is fictional, the browser encrypts the snapshot and uploads it to the public demo service `api.vaxx.link`. The decryption key travels in the URL fragment after `#`, which the browser omits from the page request. Anyone with the complete link or QR code can read the snapshot. The link has no configured expiry, and signing out does not revoke it.
- **Implementation limits.** Missing EHR records, incomplete check-ins and differences in medication names can affect reconciliation and adherence estimates. Reminders work only while the dashboard is open. A clinician must verify discrepancies. Real-world deployment would require an approved sharing service, protected storage, recipient authentication and controls for link expiry and revocation.

## Requirement 6 — “Kill the Clipboard” medication sharing

Patients can reuse EHR and personal-plan entries to prepare a current medication list instead of retyping it on a paper intake form. A provider can review the list on the patient's phone or scan the QR code to open a snapshot. The provider still needs to reconcile the list. MedTrack does not automatically import it into a provider's EHR.

At the bottom of **Medications**, open **SMART Health Link & QR Code** and choose **Review Current Medications**. Verify the selected entries, including PRN medicines, supplements and over-the-counter products. Confirm unreviewed EHR entries individually and correct any differences before sharing.

- **On-screen summary.** Show the preview directly to a provider without uploading it. The snapshot includes the patient's name, generation time and selected medication details. It excludes diagnoses, review notes, laboratory results and adherence history as separate fields. Check free-text instructions for sensitive details.
- **Optional demo QR code.** In the SMART Health IT sandbox, each upload requires explicit confirmation that the data is fictional. The browser builds a FHIR collection Bundle containing a Patient and MedicationStatements, encrypts it with AES-256-GCM and uploads the encrypted snapshot to the public [SMART Health Link demo service](https://api.vaxx.link). The green QR code opens MedTrack's viewer with the SMART Health Link in the URL fragment.
- **Access and lifetime.** Anyone with the link or QR code can read the snapshot without signing in. There is no configured expiry. Editing the plan, hiding the code or signing out does not update or revoke an existing link.

### Recipient View

1. In **Medications**, select the fictional patient’s current medications and click **Show Medication Summary**. Review the preview, confirm that the data is fictional and select **Create QR Code and SMART Health Link**.
2. Click **Open Summary** to see the same page a provider opens by scanning the QR code or following the link. The read-only **Medication Summary** opens in a new tab without requiring a MedTrack sign-in.
3. Check the patient’s name, the date and time the snapshot was created, and the selected medications. Each entry shows the available strength, dose, route, frequency and administration instructions. Scheduled times use the sender’s local time.

The viewer identifies the list as patient-reported and explains that it is not a verified prescription. The link gives the recipient access only to this snapshot. It does not open the patient’s dashboard or full EHR. The provider can use the list to discuss changes without asking the patient to fill out another medication history form.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Patient login, OAuth redirect target, dashboard and shared medication viewer |
| `launch.html` | SMART standalone authorization and sandbox configuration |
| `health.html` | Direct static hosting check, independent of SMART authorization |
| `.nojekyll` | Keeps GitHub Pages from processing the static site with Jekyll |
| `README.md` | Project documentation and reviewer launch instructions |

## Workflow diagram

```mermaid
sequenceDiagram
    participant P as Patient
    participant A as MedTrack
    participant S as SMART sandbox
    participant F as FHIR R4 server
    P->>A: Open launch.html
    A->>S: Request authorization with PKCE challenge
    P->>S: Log in and approve
    S-->>A: Redirect to index.html with code and state
    A->>S: Exchange code and PKCE verifier
    S-->>A: Access token and patient context
    A->>F: Read Patient and search patient records
    F-->>A: Patient data and search results
    P->>A: Review medications and save local changes
    A-->>P: Display the selected medication summary
```

## Technical references

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [HL7 FHIR R4 resource index](https://hl7.org/fhir/R4/resourcelist.html)
- [HL7 SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [GitHub Pages publishing source configuration](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
