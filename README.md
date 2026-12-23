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
| **Reconciliation** | Review each medication, document differences, add missing medications and print or save a review summary as a PDF. |
| **Health Records** | Explore diagnoses, laboratory history, vaccinations, allergies and intolerances, vital signs and personal health notes. |

The patient information panel displays name, birth date, calculated age, gender, weight and height when available.

### Medication reconciliation

1. **Review the record.** Open **Reconciliation** to compare EHR prescriptions and medication statements with patient-reported entries. Prior prescriptions remain visible for context.
2. **Describe actual use.** Under **What I Take**, report whether the medication is taken as prescribed, taken at a different strength, dose or frequency, discontinued, unfamiliar or uncertain. Add review notes and save the response.
3. **Check the active list.** **Active Medications** combines eligible active EHR entries and the personal plan. An active order alone does not establish that the patient takes it. Saving **I no longer take this medication** removes that entry from the active list. When a personal schedule is linked, MedTrack asks before stopping its reminders.
4. **Prepare for a visit.** Use **Generate Review Summary** for a record of discrepancies and saved notes. Use the medication-only summary under **Medications** to show what the patient currently takes.

MedTrack uses saved associations and conservative name, strength and route comparisons. It flags potential duplicates and differences for review. Brand names, equivalent doses and different units may require manual review. A patient or clinician should verify the final list.

### Medication management and adherence

- Record medication name, strength, dose and route separately. Add optional diagnoses, dosage form, treatment dates, instructions and prescriber details.
- Choose dosing days and times, including weekday and weekend schedules. Log as-needed (PRN) doses separately. Only the personal plan creates reminders.
- Mark scheduled doses as taken or missed, undo a check-in or snooze a due reminder for ten minutes. Medication History shows up to 100 recent check-ins.
- Estimate refill timing from remaining doses or dispensing date and days of supply, or set a reminder date. Reminders appear in the open dashboard. The app does not deliver background notifications or order refills.

### How the seven-day percentage is calculated

MedTrack divides scheduled doses marked **taken** by all scheduled doses **due or already recorded** over the last seven local calendar days, then rounds to a whole percentage. The denominator includes missed and overdue unmarked doses. It excludes future pending doses, PRN doses and days without recorded schedule data.

The dashboard shows how many days contributed data. It displays a dash until at least one scheduled dose is marked taken or missed. The percentage reflects patient check-ins and available history, so it cannot establish that medication was ingested.

## Requirement 2 — FHIR data retrieval and use

### Requests and relationships

The authenticated client supplies the patient identifier through `client.patient.id`. In the examples below, `{id}` represents that value at runtime. All paths are relative to the authorized FHIR server.

| Read request | How MedTrack uses the response |
| --- | --- |
| `GET Patient/{id}` | Reads demographics and the birth date used to calculate age. |
| `GET MedicationRequest?patient={id}` | Shows current and historical prescriptions and dosage instructions in Medications and Reconciliation. |
| `GET MedicationStatement?patient={id}` | Adds recorded statements about medication use to the same review. |
| `GET Medication/{medicationId}` (conditional) | Resolves an authorized same-server reference for a medication name or strength when available. |
| `GET Condition?patient={id}` | Shows diagnoses in Health Records → My Diagnoses. Explicit medication `reasonReference` links associate conditions with medication records. |
| `GET Immunization?patient={id}` | Shows vaccine names and available dates in Health Records → Vaccination History. |
| `GET AllergyIntolerance?patient={id}` | Shows substances and reported reactions in Health Records → Allergies and Intolerances. |
| `GET Observation?patient={id}&code={LOINC-tokens}` | Requests weight (29463-7) and height (8302-2) for the patient panel. Vital Signs uses a broader set of LOINC codes. |
| `GET Observation?patient={id}&category=laboratory` | Populates Health Records → Laboratory Results across all test types. |

MedTrack checks returned patient references against the selected patient. Medication requests, statements, conditions and observations use `subject`. Immunizations and allergies use `patient`. Medication details can come from `medicationCodeableConcept`, a contained medication or a reference display. A separate same-server Medication read requires authorization. MedTrack does not request a dedicated Medication scope.

If the laboratory category search is unsupported or empty, the app searches the patient's observations and checks for an explicit laboratory category locally. It groups results by test and displays earlier results, components, units, reference ranges, interpretation, status and dates when supplied.

## Requirement 3 — SMART workflow and settings

MedTrack runs as static HTML, CSS and JavaScript. It uses the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/), the SMART JavaScript client (`fhirclient@3.0.1`) and `qrcode-generator@1.4.4`. Both libraries load from jsDelivr. There is no build step, application backend or application database.

### Public configuration

| Setting | Value |
| --- | --- |
| Launch mode | Patient Standalone, SMART Health IT R4 simulator |
| Client type and ID | Public browser client, `my_web_app` |
| Launch URL | [https://marwachatila94.github.io/MedTrack/launch.html](https://marwachatila94.github.io/MedTrack/launch.html) |
| Redirect URI | `https://marwachatila94.github.io/MedTrack/index.html` |
| Default FHIR issuer (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/WzMsIiIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir` |
| Authorization flow | OAuth 2.0 authorization code through SMART App Launch |

These values are supplied by the application. Reviewers can leave all simulator defaults unchanged.

### Authentication and data access

1. `launch.html` calls `FHIR.oauth2.authorize()` for a standalone patient launch. The SDK discovers the authorization and token endpoints from the issuer and requests an authorization code. The sandbox advertises S256 support, so the SDK uses Proof Key for Code Exchange (PKCE). It generates a random verifier and sends its S256 challenge with the authorization request.
2. The client resolves the relative redirect URI `index.html` against the deployed site. After approval, the sandbox redirects to that URI with a short-lived authorization code and state. During `FHIR.oauth2.ready()`, the SDK exchanges the code at the token endpoint with the original PKCE verifier and `grant_type=authorization_code`. The SDK uses the resulting access token for authorized FHIR requests, beginning with `client.patient.read()`.
3. Searches use `client.patient.id` and follow FHIR pagination. All EHR access is read-only. Personal entries, reviews and check-ins are never written back to the FHIR server.

**Requested SMART scopes**

```text
launch/patient openid fhirUser patient/Patient.read patient/Observation.read patient/MedicationRequest.read patient/MedicationStatement.read patient/Condition.read patient/Immunization.read patient/AllergyIntolerance.read
```

| Scope | Purpose |
| --- | --- |
| `launch/patient` | Requests the patient context selected during launch. |
| `openid` and `fhirUser` | Request OpenID Connect identity information and the signed-in user’s FHIR reference. |
| `patient/Patient.read` | Reads the selected patient’s demographics. |
| Remaining six resource-specific read scopes | Allow patient-scoped reads and searches for the six named clinical resource types in Requirement 2. The app requests each type individually. |

### Source walkthrough

- [Launch configuration and authorization](https://github.com/marwachatila94/MedTrack/blob/bce93ed35ac11962b481d3c0b2463c0ab14356c9/launch.html#L83-L110) shows the simulator settings, client ID, scopes, issuer and redirect URI.
- [Callback and patient read](https://github.com/marwachatila94/MedTrack/blob/bce93ed35ac11962b481d3c0b2463c0ab14356c9/index.html#L2141-L2177) shows how MedTrack resumes the session and retrieves the patient. The [pinned SDK](https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js) handles the token exchange internally.
- [Patient-scoped searches](https://github.com/marwachatila94/MedTrack/blob/bce93ed35ac11962b481d3c0b2463c0ab14356c9/index.html#L880-L914) show permission checks, pagination and patient filtering.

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

## Requirement 5 — Responsible development

- **Synthetic data.** MedTrack uses fictional patients from the SMART Health IT R4 sandbox. All manually entered medications, diagnoses, notes and demonstration examples must also be fictional. Free-text fields can contain sensitive details, so review them before sharing or recording.
- **Read-only access.** MedTrack requests records for the patient selected during SMART authorization. Saving a review, marking a dose as taken or reporting a discontinued medication changes the patient's local plan or history. None of these actions creates, updates or deletes a FHIR resource on the source server.
- **Secret protection.** MedTrack uses a public client ID and requires no client secret. The SMART JavaScript library manages the access token in the browser tab’s `sessionStorage`. **Sign Out** clears that storage. The app excludes the token from the saved plan, printable review and shared medication list. Keep passwords, authorization codes, tokens and callback URLs out of GitHub and screen recordings.
- **Browser storage.** By default, signing out clears patient-entered data. With **Settings → Remember on This Device** enabled, the plan, reviews, notes and dose history remain in unencrypted `localStorage` after sign-out. MedTrack separates entries by FHIR server and patient ID, but anyone with browser access may be able to read them. Use this option only on a private device. Turning it off and confirming removal deletes the persistent copy.
- **Sharing safeguards.** Previewing the medication list requires no upload. After the patient confirms the data is fictional, the browser encrypts the snapshot and uploads it to the public demo service `api.vaxx.link`. The decryption key travels in the URL fragment after `#`, which the browser omits from the page request. Anyone with the complete link or QR code can read the snapshot. The link has no configured expiry, and signing out does not revoke it.
- **Implementation limits.** Missing EHR records, incomplete check-ins and differences in medication names can affect reconciliation and adherence estimates. Reminders work only while the dashboard is open. A clinician must verify discrepancies. Real-world deployment would require an approved sharing service, protected storage, recipient authentication and controls for link expiry and revocation.

## Requirement 6 — “Kill the Clipboard” medication sharing

Patients can reuse EHR and personal-plan entries to prepare a current medication list instead of retyping it on a paper intake form. A provider can review the list on the patient's phone or scan the QR code to open a snapshot. The provider still needs to reconcile the list. MedTrack does not automatically import it into a provider's EHR.

At the bottom of **Medications**, open **SMART Health Link & QR Code** and choose **Review Current Medications**. Verify the selected entries, including PRN medicines, supplements and over-the-counter products. Confirm unreviewed EHR entries individually and correct any differences before sharing.

- **On-screen summary.** Show the preview directly to a provider without uploading it. The snapshot includes the patient's name, generation time and selected medication details. It excludes diagnoses, review notes, laboratory results and adherence history as separate fields. Check free-text instructions for sensitive details.
- **Optional demo QR code.** In the SMART Health IT sandbox, each upload requires explicit confirmation that the data is fictional. The browser builds a FHIR collection Bundle containing a Patient and MedicationStatements, encrypts it with AES-256-GCM and uploads the encrypted snapshot to the public [SMART Health Link demo service](https://api.vaxx.link). The green QR code opens MedTrack's viewer with the SMART Health Link in the URL fragment.
- **Access and lifetime.** Anyone with the link or QR code can read the snapshot without signing in. There is no configured expiry. Editing the plan, hiding the code or signing out does not update or revoke an existing link.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Patient login, OAuth redirect target, dashboard and shared medication viewer |
| `launch.html` | SMART standalone authorization and sandbox configuration |
| `health.html` | Direct static hosting check, independent of SMART authorization |
| `.nojekyll` | Keeps GitHub Pages from processing the static site with Jekyll |
| `README.md` | Project documentation and deployment guide |

## Publishing your own copy

1. Fork the repository or place the files above at the root of the `main` branch. Include `.nojekyll`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, choose **main** and **/(root)**, then save.
3. After deployment, open `https://<owner>.github.io/<repo>/health.html` to check static hosting. Open `https://<owner>.github.io/<repo>/` and select **Sign In**, or go directly to `launch.html`.
4. Select a fictional sandbox patient, approve the requested read permissions and verify that the browser returns to `index.html`.

For a repository named `<owner>.github.io`, use `https://<owner>.github.io/` as the site root. The demo uses a public client without a client secret. Never embed secrets in the published files.

### Verification checklist

- Confirm patient identity and open all four tabs. Check the behavior of a record with missing clinical data.
- Add a scheduled medication and a PRN medication. Mark a scheduled dose taken and verify that PRN use does not affect the adherence percentage.
- Save a discontinued medication review. Confirm that the active list and sharing preview exclude the entry while the original EHR history remains visible.
- Preview the medication list without uploading it. Test QR sharing only with fictional data and explicit consent.
- Sign out, select a different sandbox patient and verify that the previous patient's personal plan is absent.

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
