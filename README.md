# MedTrack

**A patient-facing SMART on FHIR application for medication reconciliation and self-management.**

[Open the live demo](https://marwachatila94.github.io/MedTrack/) · [Start sandbox sign-in](https://marwachatila94.github.io/MedTrack/launch.html)

> **Academic prototype.** Use fictional sandbox data only, including in free-text fields. MedTrack supports conversations with a healthcare professional. It does not recommend treatment or change prescriptions.

## Reviewer launch instructions

**Start here — [Open MedTrack](https://marwachatila94.github.io/MedTrack/)** · [Public source repository](https://github.com/marwachatila94/MedTrack)

Use the **SMART Health IT R4 sandbox** in **Patient Standalone** mode. MedTrack opens the simulator automatically. No separate launcher setup, EHR session, account, app registration or configuration entry is required. Use a current browser with JavaScript and session storage enabled.

1. Open the MedTrack link above in a new tab. On **Patient Login**, select **Sign In**.
2. On the SMART simulator's **Patient Login** screen, leave the preselected synthetic patient and demo password unchanged. Select **Login**. Do not enter a real password.
3. On **Authorize App Launch**, review the requested read access and select **Approve**.
4. Wait for the automatic return to MedTrack. A successful launch shows **My Health Dashboard**, **Patient Information** and **Overview** selected. **Medications**, **Reconciliation** and **Health Records** should also be available.
5. Open **Medications** to inspect EHR entries and **Reconciliation** to see review options. Under **Health Records**, expand **Laboratory Results** to request the patient's history. The available records vary by patient.
6. Choose **Sign Out** to return to **Patient Login**.

**Launch verification.** Tested from the public start page in a fresh Chrome tab with the default synthetic patient. The simulator returned to the dashboard, patient information and a medication count loaded, and sign-out returned to the login screen. No QR upload is needed for this test.

If a previous session opens the dashboard directly, sign out first. If authorization is denied, restart from the public start page and approve the sandbox request. Avoid opening a saved OAuth callback URL. The public configuration is listed under Requirement 3.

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
| `GET MedicationRequest?patient={id}` and `GET MedicationStatement?patient={id}` | Loads prescriptions and recorded statements for reconciliation. These searches include historical entries. |
| `GET Condition?patient={id}` | Loads diagnoses. Explicit medication `reasonReference` links associate conditions with medication records. |
| `GET Immunization?patient={id}` and `GET AllergyIntolerance?patient={id}` | Loads vaccination and allergy history when the corresponding sections open. |
| `GET Observation?patient={id}&code={LOINC-tokens}` | Requests weight (29463-7) and height (8302-2) for the patient panel. Vital Signs uses a broader set of LOINC codes. |
| `GET Observation?patient={id}&category=laboratory` | Requests laboratory history across all test types. |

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
| Default FHIR issuer | `https://launch.smarthealthit.org/v/r4/sim/WzMsIiIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir` |
| Authorization flow | OAuth 2.0 authorization code through SMART App Launch |

These values are supplied by the application. Reviewers can leave all simulator defaults unchanged.

### Authentication and data access

1. `launch.html` calls `FHIR.oauth2.authorize()` for a standalone patient launch. The SDK discovers the authorization and token endpoints from the issuer and requests an authorization code.
2. The client resolves the relative redirect URI `index.html` against the deployed site. After approval, the sandbox redirects to that URI with a short-lived authorization code and state. During `FHIR.oauth2.ready()`, the SDK exchanges the code at the token endpoint using `grant_type=authorization_code`. The SDK uses the resulting access token for authorized FHIR requests, beginning with `client.patient.read()`.
3. Searches use `client.patient.id` and follow FHIR pagination. All EHR access is read-only. Personal entries, reviews and check-ins are never written back to the FHIR server.

**Requested SMART scopes**

```text
launch/patient openid fhirUser patient/Patient.read patient/Observation.read patient/MedicationRequest.read patient/MedicationStatement.read patient/Condition.read patient/Immunization.read patient/AllergyIntolerance.read
```

### Source walkthrough

- [Launch configuration and authorization](https://github.com/marwachatila94/MedTrack/blob/bce93ed35ac11962b481d3c0b2463c0ab14356c9/launch.html#L83-L110) shows the simulator settings, client ID, scopes, issuer and redirect URI.
- [Callback and patient read](https://github.com/marwachatila94/MedTrack/blob/bce93ed35ac11962b481d3c0b2463c0ab14356c9/index.html#L2141-L2177) shows how MedTrack resumes the session and retrieves the patient. The [pinned SDK](https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js) handles the token exchange internally.
- [Patient-scoped searches](https://github.com/marwachatila94/MedTrack/blob/bce93ed35ac11962b481d3c0b2463c0ab14356c9/index.html#L880-L914) show permission checks, pagination and patient filtering.

## Requirement 4 — Accurate and understandable information

Source labels distinguish EHR records, patient reports and calculated summaries. Dates, units and reference ranges give clinical results context. Laboratory results group the latest observation with earlier values and show component results when supplied. Cancelled results and those entered in error are withheld. Missing measurements are labelled unavailable rather than assigned a zero.

Available data varies by patient, server and granted permissions. The interface distinguishes empty results from denied access, unsupported resources and retrieval errors. An empty allergy list does not establish the absence of allergies. Medication names or strengths may be incomplete when a separate referenced `Medication` resource is unavailable or unauthorized.

The seven-day adherence calculation above reports the number of days with eligible doses. A day with no data is different from a recorded missed dose. Reconciliation flags are prompts for discussion and cannot establish whether a prescription is clinically appropriate.

## Requirement 5 — Responsible development

Use synthetic records and fictional manual entries only. The static site contains a public client ID and no client secret. The SDK manages authorization credentials. Keep callback URLs, authorization codes, tokens, passwords, browser storage and network request headers out of screenshots, recordings and commits. Demonstrate the workflow using the linked source code.

This academic prototype has no background reminders, EHR write-back, provider messaging or clinical decision support. Data availability depends on sandbox uptime, granted scopes and record completeness. Browser storage and public demo sharing limit the application to educational use.

### Browser storage

Session storage is the default. **Sign Out** clears session data. **Settings → Remember on This Device** optionally retains the personal plan, reviews, diagnoses, notes and dose history in unencrypted browser storage after sign-out. Entries are keyed by FHIR server and patient ID. They do not sync across devices.

Use persistence only on a private device. Turn it off and confirm removal to delete the saved copy while keeping the current session. The application-managed persistent plan does not include SMART authentication tokens.

## Requirement 6 — “Kill the Clipboard” medication sharing

Patients can reuse EHR and personal-plan entries to prepare a current medication list instead of retyping it on a paper intake form. A provider can review the list on the patient's phone or scan the QR code to open a snapshot. The provider still needs to reconcile the list. MedTrack does not automatically import it into a provider's EHR.

At the bottom of **Medications**, open **SMART Health Link & QR Code** and choose **Review Current Medications**. Verify the selected entries, including PRN medicines, supplements and over-the-counter products. Confirm unreviewed EHR entries individually and correct any differences before sharing.

- **On-screen summary.** Show the preview directly to a provider without uploading it. The snapshot includes the patient's name, generation time and selected medication details. It excludes diagnoses, review notes, laboratory results and adherence history as separate fields. Check free-text instructions for sensitive details.
- **Optional demo QR code.** In the SMART Health IT sandbox, each upload requires explicit confirmation that the data is fictional. The browser builds a FHIR collection Bundle containing a Patient and MedicationStatements, encrypts it with AES-256-GCM and uploads the encrypted snapshot to the public [SMART Health Link demo service](https://api.vaxx.link). The green QR code opens MedTrack's viewer with the SMART Health Link in the URL fragment.
- **Access and lifetime.** Anyone with the link or QR code can read the snapshot without signing in. There is no configured expiry. Editing the plan, hiding the code or signing out does not update or revoke an existing link.

## Deployment on GitHub Pages

| File | Purpose |
| --- | --- |
| `index.html` | Patient login, OAuth redirect target, dashboard and shared medication viewer |
| `launch.html` | SMART standalone authorization and sandbox configuration |
| `health.html` | Direct static hosting check, independent of SMART authorization |
| `.nojekyll` | Keeps GitHub Pages from processing the static site with Jekyll |
| `README.md` | Project documentation and deployment guide |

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

## Technical references

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [HL7 FHIR R4 resource index](https://hl7.org/fhir/R4/resourcelist.html)
- [HL7 SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [GitHub Pages publishing source configuration](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
