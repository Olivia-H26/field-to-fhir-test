# Field to FHIR

**Field Impression → Hospital Discharge Disposition**

Field to FHIR shows EMS providers what happened to the patients they transported. It compares their field impressions with the hospital discharge diagnoses. EMS providers can also scan a patient's SMART Health Link, open an unidentified patient's transport by triage tag, and share the handoff with the receiving hospital as a SMART Health Link.

- **App:** https://olivia-h26.github.io/field-to-fhir-test/launch.html
- **Data Loader:** https://olivia-h26.github.io/field-to-fhir-test/admin-load.html
- **Patient Page:** https://olivia-h26.github.io/field-to-fhir-test/patient-qr.html

**Standards Used:** HL7 FHIR R4 (4.0.1), HL7 US Core 6.1.0, HL7 SMART App Launch 2.2.0, HL7 International Patient Summary (IPS) 2.0.1, HL7 SMART Health Cards and Links IG 1.0.0 (SMART Health Links only)

## Launch Instructions

**First URL to Open:** https://olivia-h26.github.io/field-to-fhir-test/admin-load.html

**Sandbox:** The SMART Health IT R4 sandbox (launch.smarthealthit.org), a public test server for SMART on FHIR apps. It provides a practice sign-in and a FHIR R4 server, so the app can be demonstrated without any real patient system. The sandbox clears uploaded data on a regular basis, so the synthetic data has to be loaded again before each use.

**Launch Mode:** SMART standalone provider launch. The app starts the launch itself when you select **Sign in**.

**Settings to Enter:** None. The client ID (`my_web_app`), the scopes and the sandbox address are already in the app. The sandbox's practice sign-in page accepts any password.

**Step 1: Load the Synthetic Data**

In a real EMS organization, its own systems would supply this data. In this demonstration the EMS Organization Medical Director, Dr. Albertine Orn, acts as the administrator. She is one of the sandbox's own sample practitioners, so she is still there after the sandbox is cleared, while the app's EMS providers exist only after the data is loaded. She is the closest example the sandbox allows of an EMS organization managing its data.

1. Open https://olivia-h26.github.io/field-to-fhir-test/admin-load.html and select **Sign in (admin)**.
2. On the sandbox sign-in page choose **Dr. Albertine Orn**. Anyone else is turned away.
3. Select **Load demo data**. The page sends both synthetic data files to the HL7 FHIR Validator first, one request for each file. If the validator reports any error, nothing is loaded. If it reports no errors, the page creates the records that are missing and updates any that are out of date. Running it again does not create duplicates.

**Success Looks Like:** The page reports 0 validator errors, lists the records it created or updated, and shows **Next: EMS Provider Sign-In →**.

**Step 2: Sign In as an EMS Provider**

Each EMS provider sees only the transports they worked. The table shows each provider's transports, with the transports they led in bold.

1. Select **Next: EMS Provider Sign-In →**, or open https://olivia-h26.github.io/field-to-fhir-test/launch.html.
2. Select **Sign in**.
3. On the sandbox sign-in page choose one of these EMS providers.

| EMS Provider | Transports |
| --- | --- |
| Abby Kowalski | **01**, 03, **09**, 10, **11** |
| Aaron Hale | 01, **03**, 09, **10**, 11 |
| Ada Natarajan | **02**, **05**, 07 |
| Abel Castillo | 02, 05, **07** |
| Adele Whitfield | **04**, 06, **08** |
| Adam Bell | 04, **06**, 08 |

**Success Looks Like:** The top of the dashboard says "Signed in as" with the provider's licensure level and name, and **My EMS patients** lists only that provider's transports.

**Step 3: Review the Transports**

Each transport shows the patient, the EMS providers on the transport, the receiving hospital, the EMS field impression, the hospital discharge diagnosis and disposition, the vital signs on scene, before handover and on hospital arrival, the medications and procedures EMS gave with the patient's response, and the allergies and home medications EMS documented.

1. Under **My EMS patients**, select a transport.
2. Compare the **EMS field impression** with the **Hospital discharge diagnosis**.

**Success Looks Like:** A banner labeled Same, More specific, Related or Different says how the hospital diagnosis compares with the EMS field impression.

**Step 4: Try the Triage Tag**

Case 11 is a patient who arrived unidentified. The transport shows triage tag MI-0107 as a QR code.

1. Sign in as Abby Kowalski or Aaron Hale and open case 11.
2. Scan the QR code with a phone camera, or select **Scan QR code** in the dashboard and point the camera at it. In that same window you can also type MI-0107 and select **Look up**.

**Success Looks Like:** The case 11 patient opens. Signed in as any other EMS provider, the dashboard says "Triage tag MI-0107 is not on any of your transports."

**Step 5: Make a Patient's SMART Health Link**

Cases 05, 07 and 10 have the patient's own health summary. The patient page plays the patient's health app. It needs no sign-in.

1. Open https://olivia-h26.github.io/field-to-fhir-test/patient-qr.html.
2. Under **I am**, choose **Taylor Morgan (F2F-07)**. Her problems, allergies and medications appear.
3. Choose a passcode of at least 4 characters and remember it. Only case 07 asks for one.
4. Select **Show my QR code**. The page checks the summary with the HL7 FHIR Validator first, which can take a minute.
5. Select **Save QR image**.

**Success Looks Like:** The QR code appears with the validator result (0 errors) and the time it expires.

**Expiration:** Each SMART Health Link expires 24 hours after it is made. The SMART Health Links demo server (api.vaxx.link) stops serving it after that, and after 5 wrong passcodes, according to its published source code. Make new SMART Health Links on the day of a demo. Cases 05 and 10 work the same way without a passcode.

**Step 6: Scan the Patient's SMART Health Link**

The same **Scan QR code** button used for the triage tag in Step 4 also reads a patient's SMART Health Link. The dashboard tells the two kinds of QR code apart.

1. In the dashboard, signed in as Abel Castillo or Ada Natarajan, select **Scan QR code**, then **Take or choose photo of QR code** and choose the saved image. A camera can also scan the QR code from another screen.
2. Enter the passcode.

**Success Looks Like:** The dashboard opens Taylor Morgan's transport, the one whose patient matches the summary's name and birth date. Under **Allergies and home medications (documented by EMS)**, a panel labeled "Patient-provided summary, shared by the patient through a SMART Health Link. Confirm it with the patient." shows asthma, a peanut allergy, an albuterol inhaler and an epinephrine auto-injector. If another patient's transport is open, the dashboard asks before switching. For a patient who is not on any of the provider's transports yet, such as a new patient in the field, the summary opens on its own with the patient's name and birth date to confirm with the patient.

**Step 7: Share the Handoff with the Receiving Hospital**

At transfer of care, the EMS provider shares the transport with the receiving nurse as a SMART Health Link.

1. Signed in as any EMS provider, open a transport. Case 08 shows a restricted handoff.
2. Under **Handoff to the receiving hospital**, choose how long the link lasts (10, 30 or 60 minutes) and select **Share handoff**. The dashboard builds the handoff as an IPS 2.0.1 document and checks it with the HL7 FHIR Validator first, which can take a minute.
3. Select **Save QR image** if you want to keep it.

**Success Looks Like:** The QR code appears with a six digit passcode, the time it expires, its confidentiality label (N, or R for case 08) and the validator result (0 errors).

**To See What the Nurse Receives:** Scan the QR code with a phone camera. It opens in the app's handoff viewer (`handoff-viewer.html`), which asks for the passcode, decrypts the handoff in the browser and shows it with its confidentiality labels. This is what the provider accepting the handoff would see, but a hospital system that receives the handoff and records that it was accepted is not part of this app.

## Purpose

**Who It Is For and the Problem It Addresses:** EMS providers rarely learn the hospital outcome for the patients they bring in. This app gives EMS providers in the field a read only view of their own transports, with the hospital discharge diagnosis next to their field impression.

**What the User Can Do**

- See only their own transports
- Compare their field impression with the hospital discharge diagnosis and disposition
- Compare vital signs on scene, before handover and on hospital arrival
- See the medications EMS gave, the procedures EMS performed, and how the patient responded
- See the EMS provider they worked with on each transport
- See the allergies and home medications documented on each transport
- Open an unidentified patient's transport by triage tag
- Scan a patient's SMART Health Link and review the summary with the patient
- Share the transport with the receiving nurse as a SMART Health Link

**Features**

- A SMART standalone provider launch with user level scopes
- Two sign-in doors with different permissions, one for loading data and one for EMS providers
- A data loader that checks every record with the HL7 FHIR Validator before anything is saved
- Eleven synthetic EMS to hospital cases built on US Core 6.1.0 profiles
- A comparison of the EMS and hospital diagnosis codes using the SNOMED CT hierarchy
- US Core Provenance for the clinical records
- EMS medications given as US Core MedicationRequest orders with structured doses and the patient's response, and EMS procedures as US Core Procedure records
- Restricted diagnoses that are never requested or shown
- An unidentified patient case matched by triage tag, with a QR code
- Patient SMART Health Links: the patient's International Patient Summary (IPS 2.0.1), with an optional passcode and a 24 hour expiration, read by the EMS dashboard
- Handoff SMART Health Link: the transport as an IPS 2.0.1 document with a confidentiality label, a passcode provided by the EMS provider giving the handoff and an expiration of 10, 30 or 60 minutes

**Changes from the Starter App:** The class starter app (samoanGuy7/Smart-App) is a patient facing app. A patient signs in with a patient standalone launch, sees a summary of their own sandbox record, and can share it as a SMART Health Link. Field to FHIR is provider facing and changes it in these ways.

- A provider standalone launch instead of a patient launch, with SMART 2.2.0 user level scopes instead of patient scopes
- PKCE required, and only trusted sign-in servers accepted
- Two sign-in doors, a data loader and an EMS provider dashboard
- Its own synthetic EMS and hospital data, checked by the HL7 FHIR Validator before it is loaded
- A patient page that checks the patient's summary against IPS 2.0.1 with the HL7 FHIR Validator before sharing it, and an EMS dashboard that reads the patient's SMART Health Link
- A handoff SMART Health Link from the EMS dashboard to the receiving hospital
- Everything listed under Features

## FHIR Data Retrieval and Use

**Sandbox:** The SMART Health IT R4 sandbox, reached through its SMART sign-in.

**Requests and the Scopes They Use** (EMS provider door, all in `index.html`)

| What the Dashboard Does | Request | Scope Used |
| --- | --- | --- |
| Finds who signed in | The `fhirUser` Practitioner | `openid fhirUser`, `user/Practitioner.rs` |
| Shows each provider's role and agency | `PractitionerRole`, `Organization` | `user/PractitionerRole.rs`, `user/Organization.rs` |
| Lists only this provider's transports | `Encounter?participant=Practitioner/…` | `user/Encounter.rs` |
| Reads only those patients | `Patient` read | `user/Patient.rs` |
| Shows the EMS field impression and the hospital discharge diagnosis | `Condition?identifier=…` | `user/Condition.rs` |
| Shows vital signs, exam findings, cardiac rhythm, stroke scale and response to medication | `Observation?patient=…&code=…` (only the codes shown) | `user/Observation.rs` |
| Opens a transport from a triage tag | `Encounter?identifier=…&participant=…` | `user/Encounter.rs` |
| Shows the allergies and home medications EMS documented and the medications EMS gave | `AllergyIntolerance?patient=…` and `MedicationRequest?patient=…`, keeping only the records on this transport | `user/AllergyIntolerance.rs`, `user/MedicationRequest.rs` |
| Shows the procedures EMS performed | `Procedure?patient=…`, keeping only the records on this transport | `user/Procedure.rs` |
| Builds the handoff from this transport's observations | `Observation?encounter=Encounter/…` | `user/Observation.rs` |

The diagnosis comparison asks the HL7 terminology server (tx.fhir.org) whether one SNOMED CT code includes the other (`CodeSystem/$subsumes`). No patient information is sent, only the two codes.

**Reading a Patient's SMART Health Link:** This is not a request to the sandbox and sends no access token. The dashboard reads the SHLink Payload in the QR code and sends the SHLink Manifest Request (recipient, and the passcode when the payload has flag P) to the Manifest URL. It downloads each encrypted file listed in the SHLink Manifest File, decrypts it in the browser with the key from the SHLink Payload, and checks that it is an IPS document (a document Bundle whose first entry is a Composition of type LOINC 60591-5). When exactly one of this provider's transports has a patient with the summary's name and birth date, the two patient identifiers The Joint Commission's National Patient Safety Goal NPSG.01.01.01 calls for, it shows the summary on that transport. Otherwise it shows the summary on its own, so a new patient's summary can still be read, and asks the provider to confirm the name and birth date with the patient. Nothing from it is saved.

**How the Resources Relate and How the App Uses Them**

- `Encounter` (the EMS transport and the hospital visit) points to the `Patient`, the EMS providers (`Practitioner`) and the `Organization`.
- `Condition` (field impression or discharge diagnosis) and `Observation` (vital signs, exam findings and labs) point to the `Patient` and the `Encounter`.
- `PractitionerRole` links each EMS provider to the EMS agency and records their licensure level. NUCC has no separate code for the Advanced EMT (AEMT) level, so AEMT providers are coded with NUCC 146M00000X Intermediate Emergency Medical Technician and the app shows them as AEMT. When the HL7 FHIR Validator checks the data with US Core 6.1.0, it checks the EMS provider specialty codes against NUCC version 22.1, and the newer version 26.1 makes it report errors. US Core 6.1.0 does not name a NUCC version, so every NUCC code in the data, including the EMS agency type, uses version 22.1. The three hospital doctors who order the hospital procedures also have a `PractitionerRole` that links each one to their hospital, as an emergency medicine physician or an orthopaedic surgeon.
- `AllergyIntolerance` and `MedicationRequest` (allergies, home medications and medications EMS gave) and `Procedure` (procedures EMS performed) point to the `Patient` and the EMS `Encounter`. A response to medication `Observation` points to the medication it follows with `Observation.focus`.
- `ServiceRequest` is the hospital's order for each hospital procedure. It points to the `Patient`, the hospital `Encounter` and the ordering doctor's `PractitionerRole`, and gives the reason as the diagnosis code (`reasonCode`). Each hospital `Procedure` points back to its order with `Procedure.basedOn`, which US Core 6.1.0 lists as a USCDI element for Procedure. The dashboard does not read these orders.
- `Provenance` points to the clinical records it covers.

The app starts from the signed-in provider, finds that provider's EMS transports, then reads only the patients, diagnoses, vital signs, interventions, and allergies and home medications connected to those transports.

**EMS Providers and the Cases:** Each transport has two EMS providers of the same licensure level, paired on purpose to show each level and the partner on the transport. The lead on the transport is recorded as the primary performer (PPRF) and the partner as the secondary performer (SPRF). In this data the lead completes the patient care report, so the lead is also the author in that transport's Provenance. Licensure levels follow the 2019 National EMS Scope of Practice Model (NHTSA, NASEMSO). Each state licenses EMS providers within its borders.

| Case | Scenario | EMS Providers | What It Shows |
| --- | --- | --- | --- |
| F2F-01 | Chest discomfort | Abby Kowalski, Paramedic (PPRF); Aaron Hale, Paramedic (SPRF) | A suspected STEMI confirmed by the hospital |
| F2F-02 | Shortness of breath and fever | Ada Natarajan, AEMT (PPRF); Abel Castillo, AEMT (SPRF) | A suspected respiratory infection found to be pneumonia |
| F2F-03 | Sudden facial droop and weakness | Aaron Hale, Paramedic (PPRF); Abby Kowalski, Paramedic (SPRF) | A suspected stroke confirmed as an ischemic stroke |
| F2F-04 | Fall with severe hip pain | Adele Whitfield, EMT (PPRF); Adam Bell, EMT (SPRF) | A suspected hip fracture confirmed, discharged to a skilled nursing facility |
| F2F-05 | Confusion | Ada Natarajan, AEMT (PPRF); Abel Castillo, AEMT (SPRF) | Low blood sugar confirmed |
| F2F-06 | Right lower abdominal pain | Adam Bell, EMT (PPRF); Adele Whitfield, EMT (SPRF) | Suspected appendicitis confirmed |
| F2F-07 | Wheezing and respiratory distress | Abel Castillo, AEMT (PPRF); Ada Natarajan, AEMT (SPRF) | An asthma attack confirmed |
| F2F-08 | Car crash with head impact | Adele Whitfield, EMT (PPRF); Adam Bell, EMT (SPRF) | A concussion, two restricted hospital diagnoses that are never shown, and a restricted handoff |
| F2F-09 | Fever, weakness and confusion | Abby Kowalski, Paramedic (PPRF); Aaron Hale, Paramedic (SPRF) | Suspected sepsis confirmed |
| F2F-10 | Sudden slurred speech and weakness | Aaron Hale, Paramedic (PPRF); Abby Kowalski, Paramedic (SPRF) | A suspected stroke that the hospital found was low blood sugar |
| F2F-11 | Unresponsive with no ID after a multi vehicle crash | Abby Kowalski, Paramedic (PPRF); Aaron Hale, Paramedic (SPRF) | An unidentified patient matched by triage tag and later identified |

The full scenarios are in `synthetic-patient-cases.json`. The records are in `field-to-fhir-data-1.json` (cases 01 to 06) and `field-to-fhir-data-2.json` (cases 07 to 11). The agency, hospital, EMS provider and hospital doctor records are in both files.

**Provenance:** The data includes US Core 6.1.0 Provenance for the clinical records, one Provenance per documentation activity, 57 in all.

- **EMS (One per Transport):** The transport, field impressions and symptoms, both sets of vital signs and the exam findings, the medications EMS gave and the patient's response, the procedures EMS performed, the allergies and home medications the patient reported, and the handoff summary. The author is the EMS provider completing the ePCR, on behalf of the EMS agency. The transmitter is the EMS agency. Recorded at transfer of care.
- **Hospital (One per Activity):** Arrival measurements, procedures, diagnoses, and the visit at discharge, with the hospital as the author. The procedure orders, with the ordering doctor as the author on behalf of the hospital. Recorded when each was documented.

Patients, practitioners, roles and organizations have no Provenance. FHIR R4 Provenance has no identifier, so the data loader finds an existing Provenance by its first target (`Provenance?target=`).

**Vital Signs:** Each EMS transport has two sets of vital signs, one on scene and one just before handover. Each set has blood pressure, heart rate, breathing rate, breathing effort, breath sounds and SpO2, with glucose when the patient is unresponsive or has an altered mental status. Case 10 has no EMS glucose on purpose, because the missed glucose check is what led to the wrong field impression. Breathing effort (LOINC 80341-1) and breath sounds (LOINC 80319-7, with their location in LOINC 80342-9) are US Core Observation Clinical Result exam findings. Every SpO2 reading records the inhaled oxygen flow rate (LOINC 3151-8), because the US Core 6.1.0 Pulse Oximetry Profile says room air should be recorded as 0 L/min. The oxygen flows are 4 L/min by nasal cannula for case 02, 6 L/min through a non rebreather mask with nebulized albuterol for case 07, and 15 L/min by non rebreather mask for case 11. Cases 08 and 11 have a Glasgow Coma Score in each set, as NEMSIS records it with the vital signs. The Paramedic crews (cases 01, 03, 09, 10 and 11) record a cardiac rhythm in each set (LOINC 67519-9, with LOINC 71577-1 manual interpretation), and cases 03 and 10 have a positive Cincinnati prehospital stroke scale (LOINC 67520-7, with LOINC 67521-5).

**EMS Interventions:** The medications EMS gave are US Core MedicationRequest records with `intent: order` and `status: completed` on the EMS transport. US Core 6.1.0 has no MedicationAdministration profile, and its Medication List guidance says a search by encounter returns the medications ordered during that encounter, including those administered. Each dose is structured in `dosageInstruction.doseAndRate` with UCUM units, and each medication is an RxNorm clinical drug. EMS gives these medications under standing order protocols, so no physician writes an order for the patient, and NEMSIS records an authorizing physician only when a medication is not given by protocol. US Core 6.1.0 requires a requester on every order (us-core-21), so the requester is the EMS agency, ClearSync EMS Organization. Dr. Albertine Orn is not named as the requester, because her sandbox NPI (93370) does not meet the US Core 6.1.0 rule that an NPI has 10 digits (us-core-16), and the app cannot change the sandbox's records. The patient's response to each medication is a US Core Observation Clinical Result (category therapy) coded LOINC 67540-5 Response to medication. Procedures are US Core Procedure records with SNOMED CT codes, performed by the lead EMS provider on behalf of the agency: peripheral IV access, 12 lead ECG, cardiac monitoring, a long board splint, a cervical collar, a long backboard for spinal motion restriction, position of comfort, and nothing by mouth. Each intervention fits the licensure level of its crew under the 2019 National EMS Scope of Practice Model.

**Handoff Summary:** Each EMS transport also records what the receiving nurse needs to hear at handoff. Every item is a US Core 6.1.0 Simple Observation on the EMS transport, except the call priority, which is the transport's `Encounter.priority` in the agency's own wording (Priority 1, 2 or 3), because NEMSIS defines acuity levels but not an agency's priority numbers. Codes are LOINC, checked on the HL7 terminology server.

| What the Nurse Needs | Code |
| --- | --- |
| Who called and why, the scene, family and whether they are on the way, safety concerns, and the patient's baseline | 10164-2 History of Present illness Narrative |
| Lights and sirens to the scene | 67482-0 Response mode to scene NEMSIS and 77157-6 EMS Response mode descriptors NEMSIS |
| Lights and sirens to the hospital | 67550-4 Transport mode from scene NEMSIS and 77153-5 EMS Transport mode descriptors NEMSIS |
| Whether the hospital was alerted, and for what | 69462-0 Activation of the destination healthcare facility team |
| Acuity on arrival and at handover | 67493-7 Initial patient acuity NEMSIS and 77941-3 Final patient acuity NEMSIS |
| Living situation | 71802-3 Housing status (US Core SDOH category) |
| Walker, wheelchair or cane | 69491-9 Mobility aids (US Core functional status category) |
| Home oxygen | 88658-0 Use of supplemental oxygen (US Core functional status category) |
| Drugs or alcohol | 69757-3 Indications of drug or alcohol use by the patient NEMSIS |
| Blood thinners | 69749-0 Is the patient on anticoagulants NEMSIS |

NEMSIS has no element for an estimated time of arrival, so the handoff shows the arrival and transfer of care times. For the unidentified patient in case 11, items that cannot be known are recorded as unknown (`dataAbsentReason`), never guessed.

**Handoff Report:** The handoff is an International Patient Summary (IPS 2.0.1) document built in the browser from the transport's EMS records: the field impression (Problems), allergies (Allergies and Intolerances), home medications and the medications EMS gave (Medication Summary), procedures (History of Procedures), mobility aid and home oxygen (Medical Devices), both sets of vital signs (Vital Signs), exam findings, cardiac rhythm, stroke scale and response to medication (Results), living situation and drugs or alcohol (Social History), the narrative (History of Present Illness), lights and sirens to the scene (EMS Response), acuity on arrival (EMS Situation), lights and sirens to the hospital, the hospital alert and acuity at handover (EMS Disposition), blood thinners (EMS Current Medications), and the call priority (EMS Dispatch). It passes the HL7 FHIR Validator before the link is made. The Medical Devices section is built in the handoff from the US Core mobility aid and home oxygen records, only for a device the patient uses. Each one becomes an IPS DeviceUseStatement and Device, because US Core 6.1.0 has no profile for them, and points back to the EMS record it came from (`DeviceUseStatement.derivedFrom`). A walker is SNOMED CT 1255320005 Wheeled walker. When the patient uses no device, the section is left out, which IPS 2.0.1 allows for a section that is not required. When the devices are unknown, as for the unidentified patient in case 11, the section says why it is empty (`emptyReason: unavailable`), as IPS 2.0.1 recommends when there is no information. IPS 2.0.1 has no social determinants of health section, so living situation, a US Core SDOH observation, is in Social History, the closest IPS section. IPS 2.0.1 has no EMS sections, so the EMS sections use the NEMSIS section codes from LOINC (67664-3 EMS response, 67666-8 EMS situation, 67661-9 EMS disposition, 67844-1 EMS current medications and 67660-1 EMS dispatch), and the narrative uses 10164-2 History of Present illness Narrative. IPS 2.0.1 allows sections beyond its own list, each with its own code. In the SHL Protocol Specification roles, the EMS dashboard is the SHL Sharing Application and the EMS provider is the Sharing User. The handoff viewer is the SHL Receiving Application and the receiving nurse is the Receiving User. The viewer shows the items IPS 2.0.1 marks for display, including each section's narrative, the author and custodian, and the confidentiality labels R and ETH. The N and HTEST labels stay in the handoff but are not shown on screen. A room air reading shows as 0 L/min (room air). The handoff narratives write times as they were recorded, and each medication EMS gave names the EMS provider who gave it.

**Sensitive Information:** Every handoff carries a confidentiality label. HL7 defines normal (`N`) as the protection level for health information such as HIPAA protected health information, and restricted (`R`) for potentially stigmatizing information such as substance abuse. FHIR R4 says a Bundle is as confidential as its most confidential record, so a handoff is labeled `N`, or `R` with the sensitivity label `ETH` when it holds a restricted record. In case 08, the odor of alcohol EMS noted is labeled `R` and `ETH`, so that handoff is restricted. The EMS provider giving the handoff provides the passcode to the nurse. The SHL Design Overview describes this as the Data Sharer giving the Data Recipient a PIN out of band. Restricted hospital diagnoses are never requested, and the dashboard does not show whether any exist, following FHIR R4's security guidance that withheld data should look the same as no data.

**Allergies and Home Medications:** On every transport except case 11, the EMS provider documents allergies and home medications (US Core AllergyIntolerance and MedicationRequest). Records of what the patient reported name the patient as the source (`AllergyIntolerance.asserter` and `MedicationRequest.reportedReference`). The verification status of each reported allergy is the EMS provider's judgment: confirmed for cases 04, 06 and 07 and unconfirmed for cases 03 and 09. A patient who reports no allergies has a No known allergy record (SNOMED CT 716186003, `verificationStatus: Confirmed`). Reported home medications use `intent: plan`, as the US Core 6.1.0 Medication List guidance specifies for reported medications, and no prescriber is recorded because the prescriber is not known. A patient who reports no home medications has a No known medications record (SNOMED CT 787481004). The case 11 patient is unresponsive and cannot be asked, so case 11 has no allergy or medication records. A missing record does not mean the patient has no known allergies or takes no medications.

**Patient SMART Health Links:** Cases 05, 07 and 10 each have the patient's own International Patient Summary (IPS 2.0.1) in `patient-qr-summaries.json`, with the patient as author. These are the patients' own records, separate from the EMS transport data, and they are not loaded into the sandbox. Each summary has the three sections IPS requires: Problems, Allergies and Intolerances, and Medication Summary, and is dated when EMS arrived on scene for that patient's transport. The patient page checks the summary with the HL7 FHIR Validator (FHIR 4.0.1 + IPS 2.0.1, with US Core 6.1.0 loaded because the patients carry US Core race and ethnicity extensions) before it makes the link.

**Unidentified Patients:** When a patient is unresponsive with no ID and cannot be identified, the record uses a temporary alias name (`name.use: temp`) instead of "John Doe," and gender is recorded as unknown rather than assumed. This works for any patient who arrives unidentified, whether in a mass casualty incident like case 11 or on a single transport.

At the scene, the EMS provider places a triage tag on the patient and records its number (for example MI-0107) as an identifier on the alias patient record and on the EMS transport. The number begins with a state prefix, as the Virginia Office of EMS triage tag requirements say per NASEMSO recommendations, and those requirements also call for the patient number on the tag as a barcode or QR code.

The dashboard shows the tag number as a QR code, standing in for the code on the physical tag. It holds only the app's sign-in address and the triage tag number, with no name and no health information. Scanning it, with the phone camera or the dashboard's Scan QR code button, asks the server only for the signed-in EMT's own transports with that triage tag identifier (`Encounter?identifier=…&participant=…`) and opens the patient if there is one. Anyone else sees that the tag is not on any of their transports, without learning whether it exists.

At transfer of care, the handoff provides the triage tag number in the patient and EMS transport records it includes, for the hospital to store on its own visit record. That is how the hospital visit and the EMS transport match without a name. In the synthetic data, the hospital visit already carries the tag number, as it would once the hospital stored it. The handoff viewer also shows the triage tag number as a QR code drawn from that identifier. The receiving hospital provider, signed in to their hospital user account on a hospital-issued device, scans it to store the tag number on the hospital visit without typing it. That hospital system is not part of this app.

Once the hospital identifies the patient, the alias record points to the identified record with a FHIR `Patient.link` of type `replaced-by`, which in FHIR means the alias record must no longer be used and the identified record is used in its place. The identified record keeps the triage tag number too, so it can be traced back to the tag. The dashboard follows that link and shows the identified name.

## SMART Workflow and Settings

**Library:** The app uses the fhirclient JavaScript library, version 3.0.1.

| Setting | EMS Provider Door | Data Loader Door |
| --- | --- | --- |
| Launch type | Standalone provider launch, started by Sign in | Standalone provider launch, started by Sign in (admin) |
| FHIR server (iss) | The SMART Health IT R4 sandbox, from `js/smart-config.js` | The same sandbox, with a sign-in list of Dr. Albertine Orn only |
| Client ID | `my_web_app` | `my_web_app` |
| Redirect URI | `index.html` | `admin-load.html` |
| PKCE | Required | Required |

**How the App Finds the Sign-In Server:** fhirclient reads the server's `.well-known/smart-configuration` to find its authorization and token addresses.

**Client ID, Client Secret and Access Token:** The client ID names the app and is public. A client secret would be a password for the app, and this app has none because it is a public client that runs in the browser. The access token is the temporary key the sandbox gives the app after sign-in, and it is what lets the app request FHIR data.

**Scopes**

```text
EMS provider door
openid fhirUser
user/Organization.rs user/Practitioner.rs user/PractitionerRole.rs
user/Patient.rs user/Encounter.rs user/Condition.rs user/Observation.rs
user/AllergyIntolerance.rs user/MedicationRequest.rs user/Procedure.rs

Data loader door
openid fhirUser
user/Organization.crus user/Practitioner.crus user/PractitionerRole.crus user/Patient.crus
user/Encounter.crus user/Condition.crus user/Observation.crus user/Procedure.crus
user/ServiceRequest.crus user/AllergyIntolerance.crus user/MedicationRequest.crus user/Provenance.crus
```

- `openid` and `fhirUser` tell the app who signed in, as a FHIR Practitioner.
- `user/[Type].rs` allows reading and searching that resource type, as the signed-in user. The EMS provider door needs each type listed for the requests listed under FHIR Data Retrieval and Use.
- `user/[Type].crus` allows creating, reading, updating and searching, with no delete. The data loader needs these to load and refresh the synthetic data.
- The server can grant fewer scopes than the app asks for. Each door's sandbox sign-in address sets the most the sandbox will grant, so the EMS provider door can never get more than read and search.

**Redirect URI:** After sign-in, the sandbox sends the browser back only to the exact redirect URI the app sent. That is how the authorization code reaches this app and no other page.

**The Sign-In, Step by Step**

1. The sign-in page calls `FHIR.oauth2.authorize()` with the client ID, scopes, redirect URI, iss and PKCE.
2. The sandbox shows its sign-in page and the permissions being asked for. The app never sees a password.
3. The sandbox sends the browser back to the redirect URI with an authorization code.
4. The page calls `FHIR.oauth2.ready()`, which trades the authorization code and the PKCE code verifier for an access token.
5. The app reads who signed in, then sends every FHIR request with the access token, and the sandbox answers only what the granted scopes allow.

There is no patient launch context, because an EMS provider is not tied to one patient. The app finds the provider's own transports instead.

The EMS provider door accepts only two sign-in servers. One is the sandbox. The other is Inferno's SMART App Launch STU2.2 test server, used only to test this app.

**Patient Page:** The patient page is not a SMART sign-in door. It has no SMART launch and no access token, because it is a demo stand-in for the patient's own health app (see Kill the Clipboard).

## How the App Handles Missing Information

- A missing value is shown as missing, never as normal. A vital sign that was not recorded shows a blank mark, and a missing birth date shows "Birth date unknown."
- A diagnosis record that cannot be found shows "Not found," not "none."
- If the terminology server cannot be reached, the dashboard says the codes could not be checked and asks the reader to compare the two diagnoses, instead of guessing.
- Diagnoses the hospital labeled restricted are never requested, and the dashboard does not show whether any exist.
- US Core 6.1.0 requires a gender on every patient. When it is not known, as for the unidentified patient in case 11, it is recorded as unknown rather than left out or guessed.
- When something cannot be loaded, the dashboard says what failed instead of showing a blank page.
- Each allergy shows whether it is confirmed or unconfirmed, as the EMS provider documented it.
- When a transport has no allergy or home medication record, the dashboard says so and that this does not mean the patient has no known allergies or takes no medications. No known allergy and No known medications are shown only when the patient said so.
- In a scanned patient summary, a section with no entries shows its IPS empty reason. An expired SMART Health Link, a wrong passcode, or a file that is not an IPS document is shown as an error, never as an empty summary.
- If none or more than one of the provider's transports match a scanned summary's name and birth date, the summary opens on its own and the dashboard asks the provider to confirm the name and birth date with the patient.
- In the handoff, anything that could not be known for the unidentified patient is marked unknown, and a missing birth date is marked unknown rather than left blank.
- If the HL7 FHIR Validator reports an error in a handoff or cannot be reached, no handoff link is made, and the dashboard says why.
- On the patient page, if the HL7 FHIR Validator reports an error or cannot be reached, no SMART Health Link is made, and the page says why.

## Development

**Synthetic Data:** Every patient, provider and organization in this app is synthetic. Never put real patient information into this app or the sandbox.

I created all eleven cases, the patients, the EMS providers, the hospital doctors and the organizations myself. The case scenarios are in `synthetic-patient-cases.json`, and `field-to-fhir-data-1.json` and `field-to-fhir-data-2.json` are built from them. Every record uses a US Core 6.1.0 profile on FHIR R4 4.0.1 and passes the HL7 FHIR Validator before it is loaded. The patient summaries use IPS 2.0.1 profiles and pass the validator before a link is made.

**How the Data Was Built:** I built this data by hand instead of generating it with a tool such as Synthea, so each case could show a specific EMS to hospital situation. I first developed the patients, the EMS agency, the three receiving hospitals and the EMS providers on the public HAPI FHIR test server, following the implementation guides this use case requires, FHIR R4 4.0.1 and US Core 6.1.0. When the sandbox reset, the app could no longer find the providers, because their server IDs had changed. Following my instructor's fix steps, I revised the data so the app finds every record by its own identifier, coded the diagnoses with an encoder, set separate permissions for each sign-in door, and added records for specific cases to demonstrate the use case. The full dataset is in two FHIR transaction Bundles, `field-to-fhir-data-1.json` and `field-to-fhir-data-2.json`. Those files are the master copy. The data loader sends them to the sandbox, and they can be loaded again at any time.

Each server gives a record its own ID when the record is saved, and that ID changes whenever the record is saved again after a reset. The app never depends on those IDs. Every record carries its own identifier from the data file, such as F2F-01-EMS, and the app always looks records up by that identifier. Inside the file, records point to each other with temporary `urn:uuid` addresses, and the server connects those links to its own IDs when the file is loaded. The loader goes through the file twice, so a hospital visit can link to a diagnosis that comes later in the file.

Every record also carries a short human readable narrative built only from that record's own data, so its narrative status is generated. FHIR R4 requires a generated narrative to show the record's modifier elements, such as status, active, clinicalStatus or verificationStatus, because they can change what the record means. Each narrative ends with those values. For example, an EMS field impression reads verificationStatus: Provisional and the hospital diagnosis reads verificationStatus: Confirmed.

**Sources Used**

| What | Source |
| --- | --- |
| Hospital diagnoses and procedures | ICD-10-CM and ICD-10-PCS, coded in an encoder and checked against the official coding guidelines |
| EMS field impressions and provider roles | SNOMED CT, checked on the HL7 terminology server (tx.fhir.org) |
| Vital signs and lab results | LOINC, with units in UCUM |
| Vital signs and exam findings collected by EMS | NEMSIS v3.5.1 (eVitals, eExam.22 and eExam.23) |
| Cardiac rhythm, stroke scale and response to medication | LOINC codes for NEMSIS, checked on the HL7 terminology server (tx.fhir.org) |
| Oxygen flow on SpO2 readings | US Core 6.1.0 Pulse Oximetry Profile |
| Medications given | RxNorm clinical drugs, checked on NLM RxNav |
| EMS procedures | SNOMED CT procedures, each checked as a kind of procedure (SNOMED CT 71388002) on the HL7 terminology server |
| Interventions within each licensure level | 2019 National EMS Scope of Practice Model |
| EMS licensure levels and the ambulance agency | NUCC Health Care Provider Taxonomy |
| Hospital discharge disposition | NUBC patient discharge status codes, checked against the CMS Blue Button code list (https://bluebutton.cms.gov/fhir/CodeSystem/BENE-PTNT-STUS-CD/) |
| Race, ethnicity and language | CDC Race and Ethnicity codes and BCP 47 language codes, as US Core requires |
| Allergies, reactions and home medications | RxNorm and SNOMED CT, checked on the HL7 terminology server (tx.fhir.org) and NLM RxNav, with dose units in UCUM |
| Insulin lispro pen maximum dose per injection | FDA prescribing information (DailyMed) |
| Restricted diagnoses | HL7 confidentiality code R |
| Unidentified patient naming | AHIMA 2026 Patient Naming Framework, which discourages generic names like "Doe" for unidentified patients and calls for structured placeholder names |
| Triage tag number | Virginia Office of EMS triage tag requirements, which call for a patient number with a barcode or QR code that begins with a state prefix per NASEMSO recommendations (https://www.vdh.virginia.gov/emergency-medical-services/emergency-operations/oems-approved-triage-tag/) |
| Patient identification for patient SMART Health Links | The Joint Commission National Patient Safety Goal NPSG.01.01.01 |
| Handoff summary codes | LOINC codes for NEMSIS and LOINC, checked on the HL7 terminology server (tx.fhir.org), with NEMSIS v3.5.1 eDispatch.05 for patient acuity levels |
| Handoff confidentiality labels | HL7 confidentiality codes N and R and HL7 ActCode ETH, with FHIR R4 security labels |
| Not revealing restricted data | FHIR R4 security, Access Denied Response Handling |

**Secret Protection**

- The app is a public client, so there is no client secret, password or key in this repository or its history.
- The access token is kept only in the browser tab while the user is signed in. Sign-out erases it, it is never saved to the repository, and the app never displays it.
- The data loader, the patient page and the handoff send only synthetic data to the public HL7 FHIR Validator.
- The patient page makes a new encryption key for each SMART Health Link on the device. Only the encrypted summary is stored on the SMART Health Links demo server, and the key is only in the SHLink Payload inside the QR code, so anyone with the QR code, and for case 07 the passcode, can read it before it expires. The summaries are synthetic.
- The handoff works the same way, with a new key for each link, a six digit passcode that the EMS provider giving the handoff provides and that is never written into the QR code, and an expiration the EMS provider chooses.

**Privacy, Confidentiality and Security**

- The dashboard requests only the EMS transports the signed-in provider worked, then reads only those patients. Users who are not this agency's EMS providers see no patients.
- Measurements are requested only for the codes the dashboard shows.
- Diagnoses the hospital labeled restricted (HL7 confidentiality code R) are never requested, and the dashboard does not show whether any exist.
- The triage tag QR code holds only the sign-in address and the tag number, with no name and no health information. It opens a patient only after sign-in, and only for the EMS providers on that transport.
- Each sign-in door's permissions are limited by the sandbox itself, and the EMS provider door is read and search only.
- A scanned patient summary is never saved, and reading it sends no access token to the SMART Health Links server.
- The dashboard counts a user as an EMS provider only when their PractitionerRole belongs to the EMS agency, so the hospital doctors in the data cannot open transports, triage tags or patients' SMART Health Links.

**Limitations**

- The sandbox clears uploaded data, so the data must be loaded again before each use.
- The sandbox sign-in list shows only some of its practitioners, so on some days an EMS provider may not appear in the list.
- The check that only Dr. Albertine Orn can load data runs in the browser. In a real system the authorization server would enforce it.
- The HL7 FHIR Validator cannot find the NUBC code system, so it gives a warning and cannot check the discharge disposition codes. These codes were checked against the CMS Blue Button code list instead.
- The HL7 FHIR Validator gives a warning for each RxNorm code because US Core 6.1.0 ties its medication value set to RxNorm version 06052023, and the validator's terminology server has only a newer RxNorm release. The codes keep version 06052023, because the newer version makes the validator report an error.
- The outcome comparison uses SNOMED CT codes only. A diagnosis coded only in ICD-10-CM is not compared, because the ICD-10-CM hierarchy does not describe subsumption. Comparing it would need an official, licensed SNOMED CT map from a terminology server that hosts one.
- In a real system each EMS provider would sign in with their own account instead of choosing from a list.
- The medication orders name the EMS agency as the requester, and the time each medication was given is the order time (`authoredOn`), because US Core 6.1.0 has no MedicationAdministration profile.
- The patient page has no sign-in, so anyone with its address can make SMART Health Links for the three synthetic patients. In real use, the patient's own health app would require the patient to sign in.
- The patient page reads the summaries from `patient-qr-summaries.json`, not from a FHIR server. In real use, the patient's health app would build the summary from the patient's records after a SMART patient sign-in.
- Patient SMART Health Links and the handoff use the SMART Health Links demo server (api.vaxx.link), a test server, so new links are made before each demo.
- The app shows each part of the handoff working. The EMS provider makes a valid IPS 2.0.1 handoff and shares it as a SMART Health Link. The EMS provider giving the handoff provides the passcode for the handoff link and confirms whether the nurse completing the handoff has any further questions or needs clarification. The receiving nurse can then open the handoff in the app's handoff viewer with that passcode. This project has no hospital system, receiving nurse or hospital practitioner to bring the handoff into a hospital record, store the triage tag number on the hospital visit, or record that the nurse accepted it. The hospital storing the triage tag number is shown in the synthetic data instead, and the rest of the receiving side is planned as future work. The intended recipient of the handoff is the receiving hospital provider, signed in to their hospital user account on a hospital-issued device. A SMART Health Link has no recipient sign-in, which is why the EMS provider giving the handoff provides the passcode to the receiving provider at the time of handoff. Anyone with both the QR code and the passcode can open the handoff until it expires.
- The sandbox does not enforce security labels, so restricted records are kept from view by the app's own requests, not by the server.
- The app needs an internet connection. Sign-in and all patient data come from the sandbox, the app's code libraries load from a public content delivery network (jsDelivr), the diagnosis comparison uses the HL7 terminology server, and SMART Health Links use the SMART Health Links demo server. With no signal, the app cannot sign in or show data.

**Planned Improvements**

- A hospital system that receives the handoff, stores the triage tag number on the hospital visit, and records that the nurse accepted it.
- A transfer SMART Health Link from a hospital to EMS for interfacility transfers.
- Working with no signal by keeping the provider's own transports on the device until the connection returns.
- A single-use handoff link that the EMS dashboard turns off as soon as the receiving hospital opens it.

## Kill the Clipboard

Field to FHIR is provider facing. Its Kill the Clipboard feature is on the receiving side, where the EMS provider reads the patient's own health summary from their SMART Health Link instead of asking the patient to recall and repeat it. In the SHL Protocol Specification roles, the patient page is the SHL Sharing Application and the patient is the Sharing User, and the EMS dashboard is the SHL Receiving Application and the EMS provider is the Receiving User.

**What Information It Uses or Shares:** The patient's International Patient Summary (IPS 2.0.1) with problems, allergies and intolerances, and medications, plus the patient's name and birth date. It is shared as a SMART Health Link, using only the SMART Health Links part of the SMART Health Cards and Links IG 1.0.0. No SMART Health Cards are made or read.

**How It Works**

1. On the patient page, the patient chooses who they are and selects **Show my QR code**. The page checks the summary with the HL7 FHIR Validator, encrypts it on the device, and stores only the encrypted file on the SMART Health Links demo server. The SMART Health Link expires after 24 hours. The case 07 patient also chooses a passcode.
2. The EMS provider selects **Scan QR code**. The dashboard asks for the passcode if the link needs one, downloads the encrypted file, decrypts it in the browser, and checks that it is an IPS document.
3. The dashboard opens the transport whose patient matches the summary's name and birth date and shows the summary labeled "Patient-provided summary, shared by the patient through a SMART Health Link. Confirm it with the patient." below the allergies and home medications EMS documented.

**How It Reduces Repeated Information Collection:** The patient does not have to recall their conditions, allergies and medications with exact names and doses, and the EMS provider does not have to write them down again. This matters most when the patient cannot answer well, such as case 05 (confused from low blood sugar) and case 10 (slurred speech). The EMS provider still confirms the information with the patient whenever possible.

**What Currently Works:** Patient SMART Health Links for cases 05, 07 and 10, a passcode on case 07, a 24 hour expiration, and reading them in the EMS dashboard.

**Planned Improvements**

- The patient's own health app making the SMART Health Link after a SMART patient sign-in, instead of the demo patient page.
- Saving what the EMS provider confirms to the transport directly from the scanned summary.

**What the Recipient Can Open:** The EMS provider opens the summary in the dashboard. Scanned with a phone camera, the SHLink's viewer URL also opens it in the public SMART Health Links viewer (viewer.tcpdev.org), as the class starter app does, which shows the same summary.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | EMS provider sign-in page. Starts a SMART standalone provider launch with PKCE and accepts only trusted sign-in servers. |
| `index.html` | Dashboard after sign-in. Shows only the signed-in EMS provider's own transports, reads triage tag QR codes and patients' SMART Health Links, and shares the handoff as a SMART Health Link. |
| `patient-qr.html` | Patient page, a demo stand-in for the patient's own health app. Makes the patient's SMART Health Link QR code. |
| `handoff-viewer.html` | Handoff viewer for the receiving nurse. Opens the handoff SMART Health Link with the passcode, decrypts it in the browser and shows the handoff with its confidentiality labels. |
| `admin-load.html` | Data loader. Signs in Dr. Albertine Orn only and loads the synthetic data after it passes the HL7 FHIR Validator. |
| `health.html` | Hosting check. |
| `js/smart-config.js` | The sandbox sign-in address for the EMS provider door, with its scope limit. |
| `field-to-fhir-data-1.json` | The synthetic data for cases 01 to 06, as a FHIR transaction Bundle. |
| `field-to-fhir-data-2.json` | The synthetic data for cases 07 to 11, as a FHIR transaction Bundle. |
| `synthetic-patient-cases.json` | The synthetic case scenarios the data is built from. |
| `patient-qr-summaries.json` | The synthetic patient summaries (IPS 2.0.1) for the patients' SMART Health Links. |
