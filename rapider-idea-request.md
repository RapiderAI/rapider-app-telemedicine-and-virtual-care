<!-- Rapider Official App SOW & Specification | App #153: Telemedicine & Virtual Care (telemedicine-and-virtual-care) | Domain: HLT -->
# #153 Telemedicine & Virtual Care (`telemedicine-and-virtual-care`) — Scope of Work (SOW)

- **App Number:** `#153`
- **App Key:** `telemedicine-and-virtual-care`
- **Suite / Domain:** Healthcare & Wellness (`HLT` — `Hlt*`)
- **Representative Benchmark (`P1`):** Doxy.me
- **Combined Feature Set Reference:** [../combined-features/153-telemedicine-and-virtual-care-features.md](../combined-features/153-telemedicine-and-virtual-care-features.md)
- **Status:** Official Architecture & Implementation Specification

---

## 1. Executive Outcome & Target Audience

**Rapider Telemedicine & Virtual Care (`telemedicine-and-virtual-care`)** eliminates clunky patient app-download drop-offs, unencrypted consumer video workarounds, cross-state licensure compliance risks, unbilled telehealth/RPM care minutes, and disconnected home biometric monitoring. Serving as the virtual care delivery and Remote Patient Monitoring (RPM) hub of the `HLT` suite, it combines zero-download browser WebRTC waiting rooms, warm MA-to-provider room transfers, 270+ language interpreter bridging, asynchronous e-Visits/eConsults, connected chronic RPM pathways, and side-by-side EHR charting with clinician-reviewed AI scribing.

### SME Fast-Path vs. Enterprise Progressive Disclosure
- **SME Fast-Path Defaults (Solo Behavioral Therapists, Primary Care & Outpatient Clinics):** Launch a HIPAA-compliant branded Virtual Waiting Room (`HltVirtualWaitingRoom`), admit scheduled `#152` patients via zero-download browser links (`HltTelehealthSession`), capture mandatory Teleconsent + E911 physical location (`HltTelehealthConsentLog`), seamlessly fall back to audio dial-out on weak rural connections, review consented SOAP/DAP AI scribe drafts side-by-side with `#151`, and auto-pass exact duration + `POS 10` / `Modifier 95` to `#154`.
- **Enterprise Progressive Disclosure (Multi-State Virtual Urgent Care, Hospital Health Systems & Chronic RPM Hubs):** Progressively unlock cross-state licensure auto-matching across 50 states, warm MA-to-clinician virtual rooming, 270+ language live certified interpreter injection, asynchronous store-and-forward patient e-Visits & specialist eConsults (`HltAsyncEVisitConsult`), and 10,000+ patient cellular RPM biometric threshold queues (`HltRemotePatientDevice`, `HltRpmReadingAlert`, `HltRpmMonthlyTimeLog`).

### Measurable Business & Clinical Outcomes
1. **>= 94% First-Attempt Virtual Visit Completion Rate** through zero-download browser WebRTC join, pre-call hardware readiness checks, and automatic audio-only fallback.
2. **Zero Unlicensed Cross-State Telehealth Encounters** via deterministic verification of the patient's physical state at session start against `HltProviderProfile.licensedStates`.
3. **<= 15-Minute Median Response Time to Critical RPM Biometric Alerts** via automated threshold evaluation and high-priority Rapider Home `WorkItem` escalations.
4. **>= 98% Accurate Telehealth & RPM (`CPT 99453–99458` / `99421–99423`) Charge Capture** through automated interactive session timers and 16-day device transmission counters handed off to `#154`.

### Top 6 Global Benchmark Summary (`P1`–`P6`)
Synthesizes **Doxy.me (`P1`)** zero-download browser waiting rooms, warm room transfers, 270-language interpreter join, Teleconsent, and SOAP/DAP Scribe; **Teladoc Health (`P2`)** 24/7 cross-state urgent care routing and whole-person cardiometabolic RPM; **Amwell Converge (`P3`)** FHIR-native hybrid video, group behavioral cohorts, and store-and-forward e-visits; **Epic Telehealth (`P4`)** split-pane EHR charting, provider eConsults, and CPT RPM timers; **Microsoft Cloud for Healthcare (`P5`)** virtual lobby diagnostics; and **Salesforce Health Cloud (`P6`)** care-coordinator RPM triage queues.

---

## 2. In-Scope, Out-of-Scope & Suite Ownership Boundaries

### In-Scope (`telemedicine-and-virtual-care`)
- Branded provider and specialty Virtual Waiting Rooms (`HltVirtualWaitingRoom`), pre-call hardware/bandwidth checks, lobby status updates, and warm MA-to-provider transfers.
- End-to-end DTLS-SRTP encrypted WebRTC video consults, adaptive audio-only/PSTN fallback, multi-party interpreter/caregiver guest join, and group therapy cohorts (`HltTelehealthSession`).
- Mandatory pre-session Teleconsent, identity verification, physical state licensure validation, and E911 emergency street address capture (`HltTelehealthConsentLog`).
- Structured store-and-forward asynchronous patient e-Visits and provider-to-provider specialty eConsults (`HltAsyncEVisitConsult`).
- Remote Patient Monitoring (RPM) device enrollment (`HltRemotePatientDevice`), discrete home biometric alert triage (`HltRpmReadingAlert`), and monthly CPT billing time ledgers (`HltRpmMonthlyTimeLog`).

### Out-of-Scope (Delegated to Peer Rapider Apps)
- Owning canonical `HltPatient` MPI, signing legal `HltEncounterNote` records, e-Prescribing (`eRx/EPCS`), or CPOE lab orders (owned by `#151 electronic-health-records-ehr`; `#153` embeds/links `#151` side-by-side).
- Master clinic appointment templates, insurance COB policies, `270/271` eligibility checks, and `HltProviderProfile` state license registries (owned by `#152 medical-practice-management`).
- Payer fee schedules, `837P` claim scrubbing, clearinghouse submission, and patient billing statements (owned by `#154 medical-billing-and-claims-management`).
- Multi-channel appointment reminder cadences, general portal inbox threads, and population outreach campaigns (owned by `#155 patient-engagement-and-communication`).

### Cross-Suite Ownership Contract

| Domain / App | Owns Canonical Models | Integration Contract with `telemedicine-and-virtual-care` |
| :--- | :--- | :--- |
| **`telemedicine-and-virtual-care` (`#153` — This App)** | `HltVirtualWaitingRoom`, `HltTelehealthSession`, `HltTelehealthConsentLog`, `HltAsyncEVisitConsult`, `HltRemotePatientDevice`, `HltRpmReadingAlert`, `HltRpmMonthlyTimeLog` | Publishes completed telehealth session telemetry (`POS 02`/`10`, modifiers `95`/`93`), escalated RPM alerts, and monthly RPM CPT billing events. |
| **`electronic-health-records-ehr` (`#151`)** | `HltPatient`, `HltEncounterNote`, `HltProblemCondition`, `HltMedicationPrescription` | `#153` embeds `#151` Chart 360 & `HltEncounterNote` in split-pane consult mode, stages `AI_DRAFT_UNVERIFIED` SOAP/DAP notes for clinician sign-off, and promotes verified RPM vitals summaries. |
| **`medical-practice-management` (`#152`)** | `HltProviderProfile`, `HltAppointment`, `HltEligibilityVerification`, `HltReferralOrder` | `#152` telehealth `HltAppointment`s provision `HltTelehealthSession`s; `#153` reads `HltProviderProfile.licensedStates` for cross-state licensure enforcement and closes specialty `HltReferralOrder`s via eConsults. |
| **`medical-billing-and-claims-management` (`#154`)** | `HltChargeSuperbill`, `HltClaim837` | `#154` consumes `hlt.telehealth.session.completed` (interactive duration, `POS 02`/`10`, modifier `95`/`93`) and `hlt.telehealth.rpmCycle.billable` (`CPT 99453`, `99454`, `99457`, `99458`). |
| **`patient-engagement-and-communication` (`#155`)** | `HltAppointmentCadenceReminder`, `HltPatientPortalAccess` | `#155` delivers ephemeral 1-click waiting-room join links to patients and sends RPM device adherence nudges when `< 16` transmission days are at risk. |
| **Rapider Platform** | Identity/RBAC, `DriveFile`, Home `WorkItem`, `projectChannelMessage`, `requiredWorkflows` | Critical RPM alerts and red-flag e-Visits emit Home `WorkItem`s; e-Visit clinical photos store encrypted in `DriveFile`; RPM huddles use `projectChannelMessage`. |

---

## 3. Primary Web Pages & Sidebar Navigation Architecture (12 Pages)

All visible sidebar groups strictly satisfy the **Minimum 3 Items per Section Rule** (`Virtual Clinic`: 3 items, `Remote Care & Async`: 3 items, `Programs & Governance`: 3 items = 9 visible items; 3 detail/drawer routes hidden with `displayOnMenu: false`).

| # | Route | Page Title | Sidebar Section | Menu Visible | Key Components & UX |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `virtual-command` | Virtual Care Command Center | `Virtual Clinic` | `true` (Order 1) | Live waiting patients KPI, Median Lobby Wait (mins), Active Video/Audio Consults, Unacknowledged `CRITICAL` RPM Alerts badge, Pending Async e-Visits, WebRTC health gauge. |
| 2 | `waiting-room-queue` | Live Virtual Waiting Room | `Virtual Clinic` | `true` (Order 2) | `<rapider-kanban>` + table of `HltTelehealthSession` queue (`PRE_CHECK` -> `IN_LOBBY` -> `MA_ROOMING` -> `READY_FOR_MD` -> `IN_SESSION` -> `COMPLETED`), 1-click lobby message, warm transfer & Admit actions. |
| 3 | `telehealth-sessions` | Scheduled & Urgent Sessions | `Virtual Clinic` | `true` (Order 3) | Filterable log of today's & historical `HltTelehealthSession`s, video vs. audio-only modality pill, state-licensure verified badge, duration & `POS 02/10` indicators, `#activeFilterTagsBar`. |
| 4 | `async-evisits` | Async e-Visits & eConsults | `Remote Care & Async` | `true` (Order 4) | `HltAsyncEVisitConsult` inbox (Patient Store-and-Forward e-Visits + PCP-to-Specialist eConsults), 24h SLA countdown badges, red-flag acuity filter, encrypted photo preview indicator. |
| 5 | `rpm-triage-alerts` | RPM Biometric Alert Queue | `Remote Care & Async` | `true` (Order 5) | Prioritized `HltRpmReadingAlert` queue (`CRITICAL`, `WARNING`, `NORMAL`), `Decimal128` home BP/glucose/weight/SpO2 deltas, 1-click call/video launch, nurse sign-off & EHR promote button. |
| 6 | `rpm-devices-cohorts` | RPM Devices & Monthly Timers | `Remote Care & Async` | `true` (Order 6) | `HltRemotePatientDevice` & `HltRpmMonthlyTimeLog` registry: cellular transmission days (`X / 16 days` for `99454`), logged clinical review minutes (`X / 20 mins` for `99457`), adherence risk filter. |
| 7 | `virtual-rooms-config` | Waiting Rooms & Interpreter Setup | `Programs & Governance` | `true` (Order 7) | `HltVirtualWaitingRoom` configuration, custom lobby welcome/prep instructions, shared specialty pool settings, 270-language interpreter vendor hook, `<rapider-phone-input>` fallback dialer caller ID. |
| 8 | `consent-licensure-log` | Teleconsent & Licensure Audit | `Programs & Governance` | `true` (Order 8) | `HltTelehealthConsentLog` audit registry: verified patient physical state vs. provider license state, E911 emergency location verification, zero-recording compliance & dual-consent logs. |
| 9 | `virtual-care-analytics` | Telehealth & RPM Analytics | `Programs & Governance` | `true` (Order 9) | Video-to-audio fallback %, lobby abandonment rate, average consult minutes by specialty, RPM cohort blood-pressure/HbA1c control trends, and monthly CPT `99454/99457` eligibility capture. |
| 10 | `live-consult-console` | Split-Pane Video & EHR Console | *(None)* | `false` | Active WebRTC video/audio stage + Interpreter/Caregiver invite + E911 banner on left; embedded `#151` Chart 360, SOAP/DAP `AI_DRAFT_UNVERIFIED` review pane, and timer on right. |
| 11 | `rpm-patient-detail` | Patient RPM 30-Day Flowsheet | *(None)* | `false` | Deep-dive 30-day biometric `Decimal128` charts, connected device IMEI/battery status, interactive minute logger (`HltRpmMonthlyTimeLog`), and anchored `projectChannelMessage` care-team thread. |
| 12 | `enroll-rpm-drawer` | Enroll RPM Device / New eConsult | *(None)* | `false` | Sliding drawer to enroll a patient in an RPM device pathway (custom alert thresholds, `<rapider-phone-input>` emergency caregiver contact) or submit a specialist eConsult; `finally` reset & auto-close. |

### Rapider UI & QA Standards Enforced Across All 12 Pages
- **SWR Read Standard:** Initial page queries use `window.rapiderApi.findSWR(entityName, filter)` and `countSWR(entityName, where)` with zero manual `isDeleted` filter clauses and defensive client-side filtering (`items = raw.filter(i => i && i.isDeleted !== true)`).
- **Table Actions & Navigation:** Primary identifiers (Session Ref, e-Visit/eConsult Ref, Alert Ref, Device Enrollment Ref, Consent Ref) render as `font-semibold text-primary hover:underline cursor-pointer` navigating to `#/live-consult-console` or `#/rpm-patient-detail`. Zero standalone "View" buttons in `Actions`; Edit uses icon + text (`<i class="fas fa-edit mr-1"></i><span>Edit</span>`); Delete (restricted strictly to unstarted configurations/drafts) uses icon-only (`<i class="fas fa-trash-alt"></i>` with `title="Delete" aria-label="Delete"`).
- **Search & `#activeFilterTagsBar`:** Synchronous client-side filtering on live queues and debounced `skip: 0` API queries on paginated session/biometric archives, rendering HTML-escaped active chips and `[Clear all]`.
- **Contrast & Dialog Ban:** All primary and danger buttons (Admit Patient, Escalate Critical Alert, End Consult) enforce `!text-white text-white` and `style="color: #ffffff !important;"`. Zero `window.alert`, `window.confirm`, or `window.prompt` calls.

---

## 4. Canonical Data Models (`Hlt*` — 7 Models)

All models omit `projectId`, use platform UUID `id` (`00000000-xxxx-xxxx-xxxx-xxxxxxxxxxxx` reserved strictly for synthetic non-PHI sample seeds), use `Decimal128` for biometric values and billable durations, and enforce optimistic concurrency via `version: Integer`.

| Model Name | Key Fields & Types | Relationships & External Refs | Invariants & Lifecycle |
| :--- | :--- | :--- | :--- |
| **`HltVirtualWaitingRoom`** | `roomSlug: String`, `roomName: String`, `roomType: Enum(INDIVIDUAL_PROVIDER, SHARED_SPECIALTY, URGENT_ON_DEMAND, GROUP_COHORT)`, `welcomeBannerText: String`, `enableInterpreterBridge: Boolean`, `enableAudioDialerFallback: Boolean`, `fallbackCallerPhone: String`, `maxGroupParticipants: Int`, `status: Enum(OPEN, PAUSED_HIGH_VOLUME, CLOSED)`, `version: Int` | `ownerProviderId -> HltProviderProfile?` (`#152`), `facilityId -> HltClinicFacilityRoom` (`#152`) | Unique `roomSlug` per workspace; `maxGroupParticipants == 1` (plus guest/interpreter) for `INDIVIDUAL_PROVIDER` rooms to prevent accidental multi-patient privacy breaches. |
| **`HltTelehealthSession`** | `sessionRef: String`, `sessionMode: Enum(HD_VIDEO, AUDIO_ONLY_FALLBACK, GROUP_VIDEO)`, `patientPhysicalStateCode: String(2)`, `placeOfServiceCode: Enum(POS_10_PATIENT_HOME, POS_02_OTHER_FACILITY)`, `billingModifier: Enum(MOD_95_VIDEO, MOD_93_AUDIO_ONLY, MOD_FQ_BEHAVIORAL_AUDIO)`, `enteredLobbyAt: DateTime?`, `startedAt: DateTime?`, `endedAt: DateTime?`, `interactiveMinutes: Decimal128`, `interpreterLanguageUsed: String?`, `interpreterIdRef: String?`, `scribeNoteFormat: Enum(NONE, SOAP, DAP, PIE)`, `status: Enum(SCHEDULED_LINK_READY, PRE_CHECK, IN_LOBBY, MA_ROOMING, READY_FOR_MD, IN_SESSION, COMPLETED, NO_SHOW_DROPPED, CANCELLED)`, `version: Int` | `waitingRoomId -> HltVirtualWaitingRoom`, `patientId -> HltPatient` (`#151`), `appointmentId -> HltAppointment?` (`#152`), `providerId -> HltProviderProfile` (`#152`), `encounterNoteId -> HltEncounterNote?` (`#151`), `consentLogId -> HltTelehealthConsentLog?` | **Licensure & Consent Gate:** Cannot transition to `IN_SESSION` unless `consentLogId != null` and `patientPhysicalStateCode` matches an active license on `HltProviderProfile.licensedStates`; raw media recording is disabled by default. |
| **`HltTelehealthConsentLog`** | `consentRef: String`, `consentedAt: DateTime`, `consentMethod: Enum(DIGITAL_SIGNATURE, VERBAL_ATTESTED_EMERGENCY)`, `verifiedPatientStateCode: String(2)`, `e911StreetAddress: String`, `e911CallbackPhone: String`, `providerLicenseNumberVerified: String`, `mediaSnapshotDualConsent: Boolean`, `ambientScribeConsented: Boolean`, `version: Int` | `patientId -> HltPatient`, `sessionId -> HltTelehealthSession?`, `asyncConsultId -> HltAsyncEVisitConsult?` | **Append-Only Legal Record:** Immutable once persisted; `ambientScribeConsented == true` is mandatory before generating any AI scribe transcript/draft. |
| **`HltAsyncEVisitConsult`** | `consultRef: String`, `consultKind: Enum(PATIENT_STORE_FORWARD_EVISIT, PROVIDER_TO_PROVIDER_ECONSULT)`, `chiefQuestion: String`, `structuredIntakeJson: Object`, `hasRedFlagSymptoms: Boolean`, `clinicalResponsePlan: String?`, `specialistReviewMinutes: Decimal128`, `slaDueAt: DateTime`, `respondedAt: DateTime?`, `status: Enum(SUBMITTED, RED_FLAG_ESCALATED, IN_CLINICIAN_REVIEW, RESPONDED_CLOSED, CONVERTED_TO_LIVE_VISIT)`, `version: Int` | `patientId -> HltPatient`, `requestingProviderId -> HltProviderProfile?`, `reviewingProviderId -> HltProviderProfile`, `attachmentFileIds -> DriveFile[]`, `referralOrderId -> HltReferralOrder?` (`#152`), `escalationWorkItemId -> WorkItem?` | If `hasRedFlagSymptoms == true`, status immediately transitions to `RED_FLAG_ESCALATED` and generates an urgent triage Home `WorkItem`; `RESPONDED_CLOSED` requires licensed clinician role. |
| **`HltRemotePatientDevice`** | `enrollmentRef: String`, `pathwayType: Enum(HYPERTENSION, HEART_FAILURE, DIABETES, COPD, HIGH_RISK_OB)`, `deviceCategory: Enum(CELLULAR_BP_CUFF, GLUCOMETER, CELLULAR_WEIGHT_SCALE, PULSE_OXIMETER)`, `deviceSerialImei: String`, `alertThresholds: {minNormal: Decimal128, maxNormal: Decimal128, criticalHigh: Decimal128, criticalLow: Decimal128}`, `emergencyCaregiverPhone: String`, `setupEducatedAt: DateTime?`, `currentCycleTransmissionDays: Int`, `status: Enum(PENDING_SETUP, ACTIVE_MONITORING, ADHERENCE_RISK, PAUSED, DISENROLLED)`, `version: Int` | `patientId -> HltPatient`, `orderingProviderId -> HltProviderProfile` | `setupEducatedAt != null` unlocks one-time `CPT 99453` onboarding billing event; `currentCycleTransmissionDays >= 16` unlocks monthly `CPT 99454` device supply event. |
| **`HltRpmReadingAlert`** | `readingRef: String`, `measuredAt: DateTime`, `loincCode: String`, `metricName: String`, `primaryValue: Decimal128`, `secondaryValue: Decimal128?`, `unit: String`, `deltaFromBaseline: Decimal128?`, `severity: Enum(NORMAL, WARNING, CRITICAL)`, `triageResolutionNote: String?`, `promotedToEhrAt: DateTime?`, `status: Enum(INGESTED, TRIAGE_OPEN, ESCALATED_MD, RESOLVED_SIGNED)`, `version: Int` | `deviceId -> HltRemotePatientDevice`, `patientId -> HltPatient`, `reviewedByUserId -> User?`, `alertWorkItemId -> WorkItem?`, `promotedEncounterId -> HltEncounterNote?` (`#151`) | Readings are append-only immutable; `severity == CRITICAL` auto-creates a high-priority Home `WorkItem` and forbids closing without `triageResolutionNote` and `reviewedByUserId`. |
| **`HltRpmMonthlyTimeLog`** | `cycleMonth: String(7)`, `transmissionDaysCount: Int`, `clinicalReviewMinutes: Decimal128`, `synchronousPatientCallMinutes: Decimal128`, `totalBillableMinutes: Decimal128`, `eligibleCptCodes: Array<String>`, `timeEntries: Array<{loggedAt, staffUserId, minutes: Decimal128, isInteractiveCall: Boolean, summary}>`, `billingHandedOffAt: DateTime?`, `status: Enum(ACCUMULATING, READY_FOR_MD_SIGN, BILLED_LOCKED)`, `version: Int` | `patientId -> HltPatient`, `deviceId -> HltRemotePatientDevice`, `supervisingProviderId -> HltProviderProfile` | `CPT 99457` requires `totalBillableMinutes >= 20` AND at least one interactive synchronous call (`synchronousPatientCallMinutes > 0`); immutable once `BILLED_LOCKED`. |

---

## 5. Core End-to-End User Journeys

### Journey 1: Zero-Download Virtual Visit with Warm MA Rooming, Interpreter Join & Side-by-Side AI Scribe
1. Patient clicks the tokenized link delivered by `#155` 10 minutes prior to their `#152` telehealth appointment, completes the browser camera/mic readiness check (`PRE_CHECK`), signs `HltTelehealthConsentLog` confirming physical presence in `TX`, E911 street address, and `ambientScribeConsented: true`, and enters `#/waiting-room-queue` (`IN_LOBBY`).
2. Medical Assistant clicks **Room Patient** (`MA_ROOMING`), verifies chief complaint and home medications in split-pane `#151`, notes Spanish interpretation is needed, and places the card in `READY_FOR_MD` on `<rapider-kanban>`.
3. Attending Physician (verified active `TX` license on `HltProviderProfile`) clicks **Admit & Join** (`#/live-consult-console`), injects a certified Spanish video interpreter with 1 click (`interpreterLanguageUsed: "es"`), conducts a 22-minute encrypted consult, and reviews the `AI_DRAFT_UNVERIFIED` SOAP note side-by-side.
4. Physician edits the Assessment/Plan, clicks **Review & Sign Chart** (locking `#151` `HltEncounterNote`), and ends the session (`COMPLETED`, `interactiveMinutes: 22.0`, `POS_10_PATIENT_HOME`, `MOD_95_VIDEO`), emitting `hlt.telehealth.session.completed` to `#154`.

### Journey 2: Cross-State Licensure Guardrail Block & On-Call Re-Routing
1. An established college student normally residing in `CA` logs into a telehealth visit while physically visiting `CO` (`verifiedPatientStateCode: "CO"`).
2. When Dr. Brooks (licensed only in `CA` and `NV`) attempts `hlt.telehealth.session.start`, the guardrail deterministically blocks session start (`422 CROSS_STATE_LICENSE_MISSING`) and offers a 1-click warm transfer to clinic partner Dr. Alvarez (active `CO` license) or rescheduling.

### Journey 3: Rural Bandwidth Drop & Seamless Audio-Only (`Modifier 93`) Fallback
1. Midway through a behavioral health video session, the patient's mobile LTE connection drops below WebRTC video thresholds.
2. Clinician clicks **Switch to Audio Dialer Fallback** in `#/live-consult-console`, bridging the patient's mobile phone via encrypted PSTN without dropping the clinical chart, automatically tagging `sessionMode: AUDIO_ONLY_FALLBACK` and `billingModifier: MOD_93_AUDIO_ONLY` (or `MOD_FQ_BEHAVIORAL_AUDIO`) for accurate `#154` claim coding.

### Journey 4: Critical CHF Remote Patient Monitoring Alert & Monthly `CPT 99457` Billing Handoff
1. Cellular weight scale transmits a morning reading for CHF patient `Robert Vance` showing `+2.3 kg` weight gain in 48 hours and BP `178/104` (`HltRpmReadingAlert` `severity: CRITICAL`).
2. `telemedicine-and-virtual-care` creates an urgent Rapider Home `WorkItem` for the Care Management Nurse and highlights the alert at the top of `#/rpm-triage-alerts`.
3. Nurse clicks the alert, launches an instant 12-minute synchronous video check-in with the patient, escalates to the cardiologist who adjusts loop diuretic dose in `#151`, logs the 12 interactive minutes into `HltRpmMonthlyTimeLog` (bringing monthly total to `24.5` minutes across `19` transmission days), and signs off `RESOLVED_SIGNED`. At month-end, supervising MD signs `HltRpmMonthlyTimeLog` (`BILLED_LOCKED`), emitting `CPT 99454` + `CPT 99457` to `#154`.

### Journey 5: Provider-to-Provider Dermatology eConsult Closing a Specialty Referral
1. PCP opens `#/enroll-rpm-drawer` (eConsult tab), attaches two encrypted dermoscopy photos (`DriveFile`) and `#151` medication history for a benign-appearing lesion (`PROVIDER_TO_PROVIDER_ECONSULT`).
2. Dermatologist reviews `#/async-evisits` within 6 hours, documents a structured diagnostic & topical management response (`specialistReviewMinutes: 10.0`), closes the linked `#152` `HltReferralOrder`, and triggers `CPT 99451/99452` billing readiness.

### Journey 6: List-to-Detail Click-Through & Filter State Restoration
1. RPM Nurse Coordinator filters `#/rpm-devices-cohorts` by `Pathway: "HEART_FAILURE"` and `Status: "ADHERENCE_RISK"`, rendering chips in `#activeFilterTagsBar`.
2. Nurse clicks enrollment ref `RPM-2026-0118` -> navigates cleanly to `#/rpm-patient-detail?id=...` to review 30-day transmission gaps, triggers an adherence check-in via `#155`, and clicks `#btnGoBack` returning to `#/rpm-devices-cohorts` with both filter chips intact.

---

## 6. Consolidated Feature Priorities & Work Packages

### `P0` Foundation (MVP Release — Mandatory)
- **WP-P0-1: Virtual Waiting Rooms, Pre-Check & Warm Rooming (`TELE-001`, `TELE-002`, `TELE-003`, `TELE-021`):** `HltVirtualWaitingRoom`, zero-download ephemeral browser join, hardware diagnostics, `<rapider-kanban>` virtual lobby, MA-to-MD warm transfer, and SME vs. Enterprise mode.
- **WP-P0-2: Encrypted WebRTC Video, Audio Fallback, Teleconsent & Split-Pane EHR (`TELE-005`, `TELE-006`, `TELE-007`, `TELE-017`):** `HltTelehealthSession` DTLS-SRTP media controls, PSTN audio fallback, `HltTelehealthConsentLog` E911/consent capture, split-pane `#151` charting, and `POS 02/10` + `95/93` billing handoff to `#154`.
- **WP-P0-3: Store-and-Forward Patient e-Visits (`TELE-010`):** `HltAsyncEVisitConsult` structured questionnaires, encrypted `DriveFile` clinical photo attachments, and 24h clinician response workflow.
- **WP-P0-4: RPM Device Enrollment, Biometric Alerts & Escalation (`TELE-013`, `TELE-014`, `TELE-015`):** `HltRemotePatientDevice`, `HltRpmReadingAlert` `Decimal128` threshold evaluation, critical Home `WorkItem` escalation, and `#151` chart promotion.

### `P1` Scale & Enterprise Virtual Governance
- **WP-P1-1: Cross-State Licensure Engine, 270-Language Interpreters & Group Cohorts (`TELE-004`, `TELE-008`, `TELE-009`, `TELE-027`):** Real-time patient state vs. `HltProviderProfile.licensedStates` enforcement, certified interpreter/caregiver guest join, and privacy-masked group therapy cohorts.
- **WP-P1-2: Specialty eConsults & Red-Flag Acuity Gate (`TELE-011`, `TELE-012`):** PCP-to-specialist `CPT 99451/99452` eConsults and automatic red-flag symptom emergency blocks.
- **WP-P1-3: RPM Monthly Billing Timers, Zero-Recording Controls & SLA Analytics (`TELE-016`, `TELE-018`, `TELE-019`, `TELE-020`):** `HltRpmMonthlyTimeLog` (`99453/99454/99457/99458`), `< 16 day` adherence triggers to `#155`, default zero-recording guardrails, and WebRTC quality analytics.

### `P2` Grounded Virtual Care & RPM AI (Clinician-in-the-Loop Mandatory)
- **WP-P2-1: Virtual Visit AI Scribe & Live Captions (`TELE-022`, `TELE-024`, `TELE-028`):** Consented SOAP/DAP/PIE `AI_DRAFT_UNVERIFIED` note generation requiring clinician review & sign-off, live deaf/HoH accessibility captions, and clinician-approved post-visit instruction drafts.
- **WP-P2-2: 30-Day RPM Synthesis, e-Visit Prep & Virtual Care Copilot (`TELE-023`, `TELE-025`, `TELE-026`):** Cited 30-day biometric + medication correlation briefs, e-Visit intake summaries, and `projectChannelMessage` Virtual Care Copilot.

---

## 7. Roles, Permissions & Field-Level Governance

| Role | Permitted Actions | Restricted / Field-Level Boundaries |
| :--- | :--- | :--- |
| **Telehealth Clinician / Attending (`hlt.telehealth.clinician`)** | Admit patients to `HltTelehealthSession` (in licensed states); inject interpreters; review/sign SOAP/DAP notes via `#151`; respond to `HltAsyncEVisitConsult`; sign monthly `HltRpmMonthlyTimeLog`. | **Cannot** start live consults in unlicensed states without documented statutory emergency/reciprocity override; cannot finalize AI scribe drafts without explicit review; raw video recording blocked by default. |
| **RPM Care Management Nurse / Virtual MA (`hlt.telehealth.care_nurse`)** | Perform virtual MA rooming & warm transfers; enroll `HltRemotePatientDevice`s; triage `HltRpmReadingAlert`s; log interactive review minutes in `HltRpmMonthlyTimeLog`. | **Cannot** sign legal encounter notes, respond independently to medical diagnosis e-Visits/eConsults, or lock monthly `CPT 99457` physician attestation without supervising provider sign-off. |
| **Certified Medical Interpreter (`hlt.telehealth.interpreter_guest`)** | Ephemeral token-scoped audio/video access strictly to the single active `HltTelehealthSession` they were invited into. | **Zero** access to `#151` Chart 360, patient directories, lobby queues, RPM flowsheets, or post-session clinical records. |
| **Virtual Care Operations Manager (`hlt.telehealth.ops_manager`)** | Configure `HltVirtualWaitingRoom`s, interpreter vendor hooks, SLA thresholds; view lobby wait times and WebRTC packet-loss telemetry. | Minimum-necessary operational view; **cannot** view encrypted `DriveFile` e-Visit photos or clinical SOAP notes. |

---

## 8. Technical APIs, Guarded Commands, Events & `requiredWorkflows`

### Guarded Idempotent Commands
Every mutating command enforces `idempotencyKey`, `correlationId`, and `expectedVersion`:
- `hlt.telehealth.consent.record` — Captures immutable `HltTelehealthConsentLog` with E911 address, `verifiedPatientStateCode`, and scribe consent flag.
- `hlt.telehealth.session.start` / `hlt.telehealth.session.transfer` / `hlt.telehealth.session.complete` — Enforces consent presence + active provider licensure in `patientPhysicalStateCode`, tracks exact `Decimal128` interactive minutes, and emits `#154` billing event.
- `hlt.telehealth.evisit.submit` / `hlt.telehealth.evisit.respond` — Evaluates red-flag symptom rules on submit and requires licensed clinician role on response.
- `hlt.telehealth.rpm.ingestReading` / `hlt.telehealth.rpm.acknowledgeAlert` — Evaluates `Decimal128` patient thresholds, emits critical Home `WorkItem`s, and promotes verified vitals to `#151`.
- `hlt.telehealth.rpm.signMonthlyCycle` — Verifies `>= 16` transmission days (`99454`) and/or `>= 20` interactive minutes (`99457`) before locking `BILLED_LOCKED`.

### Domain Events (Kafka)
- **Published:** `hlt.telehealth.patient.enteredLobby`, `hlt.telehealth.session.started`, `hlt.telehealth.session.completed`, `hlt.telehealth.evisit.redFlagEscalated`, `hlt.telehealth.evisit.completed`, `hlt.telehealth.rpmAlert.escalated`, `hlt.telehealth.rpmAdherence.atRisk`, `hlt.telehealth.rpmCycle.billable`.
- **Consumed:** `hlt.pm.appointment.booked` (`#152` telehealth modality), `hlt.pm.appointment.cancelled` (`#152`), `hlt.ehr.encounter.signed` (`#151`).

### `requiredWorkflows` in `app.manifest.json`
1. `telehealth-webrtc-turn-interpreter-broker` (Issues short-lived WebRTC TURN/STUN credentials and bridges certified 270-language interpreter/PSTN fallback sessions via vault-managed secrets).
2. `telehealth-rpm-cellular-hub-ingest` (Receives webhook FHIR `Observation` readings from cellular BP/glucose/scale/SpO2 hubs, updates 16-day counters, and triggers critical `WorkItem` escalations).
3. `telehealth-rpm-adherence-monthly-evaluator` (Daily scan flagging mid-month `< 16 day` transmission risk to `#155` and closing end-of-month `HltRpmMonthlyTimeLog` cycles for MD sign-off).
4. `telehealth-evisit-24h-sla-monitor` (Escalates unreviewed `HltAsyncEVisitConsult` items approaching 24-hour SLA via Home `WorkItem`s).

### Grounded Clinical AI Safety Contract
Virtual Visit AI Scribe (`SOAP`/`DAP`/`PIE`), 30-day RPM summaries, e-Visit triage briefs, and the `projectChannelMessage` Virtual Care Copilot operate strictly when `ambientScribeConsented == true` (for live audio) and under caller HIPAA RBAC, cite exact `HltRpmReadingAlert.id` and `HltTelehealthSession.id` records, and **never finalize clinical notes, auto-respond to patient e-Visits, adjust medication regimens, or submit CPT claims without licensed clinician review and co-signature**.

---

## 9. Security, Privacy, Compliance & Non-Functional Requirements

- **HIPAA, HITECH & Zero-Recording Privacy Default:** All WebRTC video/audio streams use mandatory end-to-end DTLS-SRTP encryption; ephemeral patient/guest join tokens expire immediately upon session completion; raw session video/audio is **never recorded or persisted** by default, and any consented clinical photo (`DriveFile`) is AES-256 encrypted at rest under Business Associate Agreement (BAA) governance.
- **Cross-State Medical Licensure & E911 Safety:** Enforces state-by-state practice-of-medicine boundaries (`IMLC` / state medical board rules) at consult start and keeps verified `e911StreetAddress` visible in the clinician's console header throughout the call for immediate emergency dispatch if needed.
- **CMS Telehealth & RPM Coding Integrity:** Enforces statutory thresholds (`16 days` per 30-day period for `CPT 99454`; `>= 20 minutes` including live interactive communication for `CPT 99457`; audio-only `Modifier 93`/`FQ` tracking) with append-only time logs.
- **Accessibility & Multi-Device Responsiveness:** WCAG 2.2 AA compliance (including live captions for deaf/hard-of-hearing patients and ASL interpreter pinning), `#ffffff !important` contrast on primary/danger actions, zero hardcoded WebRTC/vendor keys, and responsive UX across `390px` (mobile browser patient/on-call view), `768px` (tablet bedside virtual nursing), and `1440px` (desktop split-pane video + EHR console) in Light and Dark themes.

---

## 10. Deterministic Acceptance Criteria

1. **Sidebar Section Threshold:** `app.manifest.json` defines 3 visible sidebar sections (`Virtual Clinic`: 3 items, `Remote Care & Async`: 3 items, `Programs & Governance`: 3 items) with zero 1-item or 2-item micro-headers; `#/live-consult-console`, `#/rpm-patient-detail`, and `#/enroll-rpm-drawer` set `displayOnMenu: false`.
2. **SWR & Clean Query Standard:** All 12 pages fetch initial records via `findSWR` / `countSWR` with zero manual `isDeleted` filter clauses in network requests and defensive client filtering (`item.isDeleted !== true`).
3. **Cross-State Licensure & Teleconsent Gate:** Calling `hlt.telehealth.session.start` without a linked `HltTelehealthConsentLog` or when `patientPhysicalStateCode` is absent from the clinician's active `HltProviderProfile.licensedStates` fails deterministically with `422 CONSENT_OR_LICENSE_INVALID`.
4. **Ambient Scribe Consent & Clinician Review Gate:** AI Scribe generation is blocked unless `HltTelehealthConsentLog.ambientScribeConsented == true`, and generated notes stage strictly as `AI_DRAFT_UNVERIFIED` requiring licensed clinician review & signature.
5. **Critical RPM Biometric Home `WorkItem` Loop:** Ingesting an `HltRpmReadingAlert` breaching `criticalHigh` or `criticalLow` (`Decimal128`) immediately generates a high-priority Rapider Home `WorkItem` and blocks resolution without `triageResolutionNote`.
6. **CMS RPM `CPT 99454` & `99457` Threshold Invariants:** Attempting `hlt.telehealth.rpm.signMonthlyCycle` for `CPT 99457` when `totalBillableMinutes < 20` or `synchronousPatientCallMinutes == 0` is rejected with `422 RPM_THRESHOLD_NOT_MET`.
7. **Red-Flag Async e-Visit Safety Block:** Submitting an `HltAsyncEVisitConsult` containing red-flag acute chest-pain/neurologic answers sets `RED_FLAG_ESCALATED`, displays immediate emergency instructions, and creates an urgent triage `WorkItem`.
8. **Interpreter Guest Zero-PHI Scope:** An `interpreter_guest` token grants media access solely to the single invited `HltTelehealthSession` and receives `403 FORBIDDEN` on any `HltPatient` or `#151` clinical chart API call.
9. **Optimistic Queue Updates & Cache Invalidation:** Admitting or transferring a session on `#/waiting-room-queue` (`<rapider-kanban>`) or resolving an RPM alert updates UI views optimistically, clears `swr_find_` / `swr_count_` keys, and rolls back on API failure.
10. **Drawer Lifecycle & `finally` Reset:** Saving or cancelling `#/enroll-rpm-drawer` resets submit button state in a `finally` block and closes the drawer automatically.
11. **Search, `#activeFilterTagsBar` & Clear All:** Filtering sessions, e-Visits, or RPM devices renders HTML-escaped chips in `#activeFilterTagsBar`; clicking `✕` removes individual chips and `[Clear all]` restores full lists synchronously.
12. **Table Actions, Custom Elements & Dialog Ban:** Tables omit standalone "View" buttons, navigate via clickable primary identifiers, render icon+text `Edit` and icon-only `Delete`, use `<rapider-kanban>` and `<rapider-phone-input>`, enforce `#ffffff !important` on primary/danger buttons, and contain zero `alert()`/`confirm()`/`prompt()` calls.
13. **Click-Through & Back State Restoration:** Clicking an RPM enrollment or session ref transitions cleanly to `#/rpm-patient-detail?id=...` or `#/live-consult-console?id=...` without `<base href>` URL hijacking, and `#btnGoBack` restores prior filter chips across Light and Dark themes.
