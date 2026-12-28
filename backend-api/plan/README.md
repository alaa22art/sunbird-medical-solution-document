# Sunbird backend — plan, status, decisions and questions for Alaa

28 Dec 2026 · Backend team (Zaina Itriq)

> Live, commentable version: https://claude.ai/artifact/2wtPt8F3aFEDRNaB7iziib. Answer the questions in section 6 there, in a comment on this file, or by editing it in a PR.

## Purpose and how to validate

The backend for Core, EMR and PMR sprints 1–3 is live on Render, and PMR sprint 4 starts now. This document lets Alaa check that what we built matches the business, and answer the questions that only she can decide.

- **Sections 2 to 4** describe where we are, the plan, and how the APIs work. Read them to check the behaviour matches the hospital’s needs.
- **Section 5** lists the technical decisions the backend team made. They are ours to make, but if one conflicts with a business rule, say so.
- **Section 6** holds 9 business questions. Each one explains what happens today, the options, and what we suggest.
- **Section 7** is a checklist: tick what you have validated, and comment on anything that is wrong.

You can comment on any line of this document, and we will answer in the comment.

## Where we are now

The Core cutover, three EMR sprints and three PMR sprints are live and documented for the frontend (API docs v1.6), plus two frontend gaps closed on 28 Dec.

| Delivered | Live since | What it gives the hospital |
| --- | --- | --- |
| GAP-026 and GAP-027 | 28 Dec 2026 | Board remembers Cards or List view; “All patients” folder in the list |
| PMR sprint 3 | 27 Dec 2026 | Vitals, diagnoses and appointments history; allergies and “no known allergies”; medications; patient edits; ID verification; manual alerts; the six action-bar writes (order, vitals, diagnosis, appointment, transfer, discharge) |
| PMR sprint 2 | 23 Dec 2026 | List view with folders, quick find, record tabs (summary, visits, results, orders), NEWS2, readmission and ED-return flags, practitioners, saved preferences |
| PMR sprint 1 | 22 Dec 2026 | Context after sign-in, patient board, patient banner, deceased status, branch plate codes |
| EMR sprints 1, 2A, 2B | After the cutover | Patients, encounters, ADT (admit, transfer, discharge), lab and radiology orders and results, critical-result acknowledgement, vitals, diagnoses, appointments, HL7 v2 and FHIR R4 ingest |
| Core cutover (NestJS to Spring) | 26 Oct 2026 | Users, roles, permissions, tenants, branches, sessions: 72 endpoints, unchanged for the frontend |

**Environments.**

- Backend: `https://sunbird-core-backend.onrender.com` (Swagger at `/swagger-ui.html`). Database on Neon.
- Frontend: `https://sunbird-frontend.onrender.com`. It calls the backend through `/api` on its own address, so login cookies work in every browser.
- Both are on Render’s free plan: after about 15 minutes idle the backend sleeps and takes about 90 seconds to wake.

**Test data.** Five test patients exist on Render (tenant AR-MED-001, branch MAIN) so every PMR feature can be checked live:

| MRN | What it shows |
| --- | --- |
| MRN-CRIT-12281150 | Open critical result, acknowledged critical result with action taken, NEWS2 score, high-risk penicillin allergy, medication, fall-risk alert, verified ID |
| MRN-DC-12281150 | Day case, “no known drug allergies”, VIP and isolation alerts |
| MRN-READM-12281150 | Discharged yesterday, readmitted today: readmission flag, two stays |
| MRN-EDRET-12281150 | Emergency return within 72 hours |
| MRN-DEAD-12281150 | Discharged as expired: deceased, actions blocked |

**Frontend status.** Khalifeh has built against these APIs using test data. He is now verifying live against the test patients. ID verification and manual alerts wait for Alaa’s screen decisions (question Q1). Medications are deferred on the frontend.

## The plan

PMR sprint 4 is the next delivery; the catalogue and location work after it cannot start until Alaa answers Q4, Q5 and Q6.

![Sprint 4 starts now; catalogues wait on answers from Alaa](roadmap.png)

Done and live\
Core cutover · 72 endpoints, NestJS to Spring · Live 26 Oct\
EMR sprints 1, 2A, 2B · ADT, orders, results, vitals · HL7 v2 and FHIR R4 ingest\
PMR sprint 1 · Context, board, banner · Deceased, plate codes\
PMR sprint 2 · List view, quick find · Record tabs, NEWS2, flags\
PMR sprint 3 · History tabs, allergies, meds · Patient edits, action bar\
GAP-026 and GAP-027 · Board view saved · All patients folder\
Now\
PMR sprint 4: safety and quality · Part A: acknowledge critical results from the PMR, late entry (GAP-014), audit tab (GAP-024) · Part B: similar-name alerts, permission and tenant tests, board speed target, contract v1.0\
Next\
Catalogues and locations · Waits on Alaa: Q4, Q5, Q6 · Order list, wards, beds\
EMR sprint 3 · SMART on FHIR for /fhir · Labs connect system-to-system\
NPHIES phase · Coverage, pre-authorisation · GAP-023\
Go-live

Green boxes are live on Render. The blue box is the current sprint. The amber box waits on business input; the grey boxes follow in order. Each sprint ships with updated frontend API docs and an answer in the frontend gaps list.

## How the APIs work

Every screen calls one REST API under `/api/v1`; the same rules apply to every call, so the business behaviour is predictable and checkable.

### Rules that apply to every call

| Rule | How it works | Why it matters for the business |
| --- | --- | --- |
| Three API areas | Core (`/users`, `/roles`, `/tenants`, `/branches`), EMR (`/emr/...`), PMR (`/pmr/...`). External systems (labs, NPHIES) will use `/fhir` only. | Screens and external systems are kept apart. |
| Sign-in | Login sets two secure cookies; the session refreshes itself. No token is ever visible to the page. | Stolen-token risk is minimal. |
| Who may do what | Each call needs a permission such as `VITALS_CREATE`. Missing it = refused (403). The banner lists the actions the user may take now (`availableActions`), so the screen shows only allowed buttons. | Role rules live in one place, the role-permission table, which admins manage. |
| Hospital and branch | A user sees only their hospital’s (tenant’s) patients; another hospital’s record answers “not found”. Screens can narrow to one branch. | No data leaks between hospitals. |
| No lost updates | Every change sends the version it read. If someone else changed the record meanwhile, the change is refused (409) and the screen reloads. | Two users editing the same patient cannot overwrite each other. |
| Nothing is deleted | Records are marked deleted or “entered in error”, never erased. | Full medical-legal history. |
| Everything is logged | Every change writes the record’s change log and the audit log (who, what, when). Viewing a record is logged too. | Feeds the audit tab (sprint 4) and investigations. |
| Standard codes | FHIR, HL7 v2, SNOMED CT (allergies), LOINC (lab, vitals), ICD-10 (diagnoses), ATC (drugs), UCUM (units), ISO country codes. | Ready for NPHIES and lab integration; no local codes to map later. |
| Two languages | Every label meant for the screen comes as `{ en, ar }`. Dates are ISO-8601 in UTC. | The screen never translates codes itself. |
| Computed by the backend | NEWS2, critical flags, readmission and ED-return flags, “unread results” are calculated by the server. | One clinical rule, the same on every screen. |

### PMR API by screen

| Screen | Calls | Permission |
| --- | --- | --- |
| Start of the PMR | `GET /pmr/context`: hospital, branches, roles, permissions, saved preferences | `PMR_READ` |
| Patient board | `GET /pmr/board`: one plate per open visit (and visits closed in the last 24 h) with filter counts | `PMR_READ` |
| Patient list | `GET /pmr/folders`, `GET /pmr/list`: folders All patients, My patients, one per ward, Pre-admissions, Closed 24 h, New results | `PMR_READ` |
| Quick find | `GET /pmr/search`: MRN, name (English or Arabic) or national id | `PMR_READ` |
| Patient banner | `GET /pmr/patients/{id}/banner`: identity, allergies, alerts, deceased, attending, allowed actions | `PMR_READ` |
| Summary tab | `GET .../summary`: current visit, safety list, NEWS2, active diagnoses, recent results | `PMR_READ` |
| Visits tab | `GET .../visits` | `PMR_READ` |
| Results tab | `GET .../results`, `POST .../results/seen` (marks results reviewed for this user) | `LABORATORY_READ` or `RADIOLOGY_READ` |
| Orders tab | `GET .../orders` | `LABORATORY_READ` or `RADIOLOGY_READ` |
| Vitals tab | `GET .../vitals`: latest values, trend, NEWS2 per time point | `VITALS_READ` |
| Diagnoses tab | `GET .../diagnoses` | `PMR_READ` |
| Appointments tab | `GET .../appointments`: upcoming or past | `APPOINTMENT_MGMT_READ` |
| Allergies tab | `GET`, `POST .../allergies` (an allergy, or “no known allergies”), `PATCH /pmr/allergies/{id}` | read `ALLERGY_READ`, write `ALLERGY_CREATE` |
| Medications tab | `GET`, `POST .../medications`, `PATCH /pmr/medications/{id}` | read `MEDICATION_READ`, write `MEDICATION_CREATE` |
| Patient details | `PATCH /pmr/patients/{id}` (names, birth date, sex, mobile, nationality) | `PATIENT_MGMT_UPDATE` |
| ID verification | `POST`, `DELETE .../identity-verification` | `PATIENT_MGMT_UPDATE` |
| Alerts | `POST .../flags`, `PATCH /pmr/flags/{id}`: V VIP, I isolation, F fall risk, D do not resuscitate | `PATIENT_MGMT_UPDATE` |
| Action bar | `POST /pmr/encounters/{id}/orders`, `.../vitals`, `.../diagnoses`, `.../transfer`, `.../discharge`; `POST /pmr/patients/{id}/appointments` | `LABORATORY_CREATE` / `RADIOLOGY_CREATE`, `VITALS_CREATE`, `DIAGNOSIS_CREATE`, `ADT_MGMT_UPDATE`, `APPOINTMENT_MGMT_CREATE` |
| Pickers | `GET /pmr/practitioners`: doctors and nurses for attending and provider | `PMR_READ` |
| Preferences | `PUT /pmr/me/preferences`: last tab, density, grouping, sort, layout, board view | any signed-in user |

### Business rules built into the action bar

- **Deceased patient:** no new order, vitals, appointment or transfer (“patient deceased”).
- **Closed visit:** read-only; only a late entry may add to it (sprint 4).
- **Discharge:** uses the HL7 discharge dispositions (home, transfer, against advice, expired, other). “Expired” marks the patient deceased. “Other” requires a note.
- **Transfer:** to another ward, room or bed in the same branch. Typed as free text until the location list exists (Q4, Q5).
- **Orders and diagnoses:** the name is typed until the catalogues exist (Q3, Q6). Diagnoses use ICD-10 codes; one primary diagnosis per visit.
- **Appointments:** the provider is chosen from the practitioners list; a taken slot is refused. Booking is refused when the latest visit is closed (Q2).
- **Allergies:** either a list of allergies or a “no known allergies” / “no known drug allergies” statement, never both. “Not recorded” is never shown as “no known allergies”.
- **Critical results:** acknowledged per result, with who, when and the action taken.

## Technical decisions

The backend team agreed 20 technical decisions (22 to 28 Dec 2026); they apply where the EMR and PMR documents differ. Alaa owns the business rules: if a decision below conflicts with one, comment on it.

### Decisions 1–16 (in force since 22 Dec)

| # | Decision | What it means in practice |
| --- | --- | --- |
| 1 | International standards for every clinical code | FHIR, HL7 v2, SNOMED CT, LOINC, ICD-10, UCUM, ISO. No local codes where a standard exists. “No known allergies” uses the SNOMED codes; alerts are FHIR Flags shown as letters. |
| 2 | Numeric record ids | PMR uses the same `rid` numbers as EMR for patients, visits, orders, results. |
| 3 | One permission style | `MODULE_ACTION` codes (for example `VITALS_CREATE`). New PMR codes: `PMR_READ`, `PMR_VIEW_NATIONALITY`, `ALLERGY_CREATE`, `ALLERGY_READ`, `MEDICATION_READ`, `MEDICATION_CREATE`, `ENCOUNTER_LATE_ENTRY`. The blueprint’s “Registration” role is `RECEPTIONIST`. |
| 4 | One response format, cookie sign-in | EMR and PMR answer `{ success, code, message, data }`; Core keeps its own format. |
| 5 | The backend team owns the database schema | Built from the blueprint with standard value sets, hospital id, soft delete and audit columns. |
| 6 | Deceased | Recorded on the patient by a discharge with disposition “expired”; blocks new clinical actions. |
| 7 | Critical results acknowledged per result | Who, when, action taken; the same for EMR and PMR. |
| 8 | Branch plate code | 3 letters per branch on the board plates; defaults that admins can change (Q7). |
| 9 | Contract ownership | The backend team updates the PMR API contract for technical points; Alaa reviews the business content; then it is tagged v1.0. |
| 10 | External systems | Labs and NPHIES connect through `/fhir` with SMART on FHIR (system-to-system OAuth). Screens never use it. |
| 11 | Coverage and pre-authorisation | Wait for the NPHIES phase. |
| 12 | One application | Screens call REST; transfer and discharge reuse the EMR logic, never a copy. |
| 13 | PMR follows EMR conventions | Versions in the request, existing error codes, no new libraries without asking. |
| 14 | Attending doctor | A user of the hospital with a clinical role, picked from the practitioners list; the screen shows their name. Older free-text values are kept. |
| 15 | Day case | HL7 patient type `DC`; shown as class DC on the board. |
| 16 | Items with Alaa | Plate codes per branch and screen choices O3, O5, O6, O8 (Q7, Q8). |

### Decision 17: nurses can acknowledge critical results

**The problem.** Acknowledging today needs `LABORATORY_APPROVE` (approving lab results) or `RADIOLOGY_UPDATE`. Nurses have neither, so the nurse who takes the lab’s phone call cannot acknowledge, although blueprint §12.3 says nurses should.

**The decision.** A new permission `RESULT_ACKNOWLEDGE` for doctors, nurses and tenant admins. It allows the acknowledge only, not approving results. Nobody loses access. In the PMR, “action taken” is required (a few words, up to 500 characters). After it, the critical alert clears from the banner, summary and board.

### Decision 18: the patient audit tab

**The problem.** The existing `AUDIT:READ` opens the whole system’s audit log in the admin console (users, roles, logins). The log also does not record which patient a row is about, so a patient’s tab would scan everything.

**The decision.**

- New permission `PMR_AUDIT_READ` for tenant admins: this patient’s history only. Platform admins with `AUDIT:READ` see it too.
- Every audit row stores the patient id; old rows are filled in once.
- The tab shows short readable lines (“Allergy recorded: Penicillin”), never raw stored values, which can include national id or nationality.
- Filters: date range (default 90 days), action, area, user. No export in this version.

### Decision 19: late entry on a finished visit (GAP-014)

| Rule | Reason |
| --- | --- |
| Only on a finished visit; an open visit uses the normal buttons; a cancelled visit (registered by mistake) accepts nothing | A cancelled visit never took place. |
| What can be added: an order, vitals, a diagnosis, an allergy (blueprint) | As specified. |
| A reason of 10 to 500 characters is required | Clinical safety and audit. |
| Needs `ENCOUNTER_LATE_ENTRY` and the normal permission of that action | A late entry never allows what the user cannot normally do. |
| Late vitals and late orders carry a time inside the visit | They document what happened during it. |
| Deceased patient: no late order; vitals, diagnosis and allergy dated before death are allowed | Documenting care before death is legitimate. |
| Late items show “late entry” with the reason, who and when | Readers know it was added afterwards. |

### Decision 20: similar-name alerts (flag N)

- **Where:** patients in the same ward of the same branch; all emergency patients of a branch count as one group.
- **Similar:** first name and family name each about 85% alike or more (Jaro-Winkler), in English or in Arabic, after normalising Arabic (diacritics, أ إ آ to ا, ة to ه, ى to ي).
- **Automatic:** both patients get N; it clears when one leaves the ward. Nobody can set or clear N by hand.
- **When:** after every board refresh, and every 10 minutes as a safety check.

## Questions for Alaa

Nine business questions are open; Q1 blocks the frontend today, the others shape sprints 4 to 6. Answer under each one, or comment on it.

| # | Question | Blocks | Our suggestion |
| --- | --- | --- | --- |
| Q1 | ID verification and alert screens | Frontend now | Reception and nurses verify; alerts by role (see below) |
| Q2 | Follow-up booking after discharge | Appointments | Allow it |
| Q3 | Typed order and diagnosis names until catalogues exist | Orders, diagnoses | Accept for now |
| Q4 | Ward, room and bed list | Transfers, board labels | Alaa provides the list or the owner |
| Q5 | Transfer to another branch | Transfers | Close the visit in branch 1, open one in branch 2 |
| Q6 | Lab and radiology order catalogue | Orders | Alaa provides the list or the source |
| Q7 | Branch plate codes | Board plates | Keep the defaults unless she has codes |
| Q8 | Screen choices O3, O5, O6, O8 | Screens | Keep the blueprint’s assumptions |
| Q9 | Who acknowledges critical results | Sprint 4 | Doctors and nurses (decision 17) |

### Q1. How should ID verification and manual alerts work on screen?

**Today.** Both APIs are live. ID verification records that the patient’s document was checked (method = the document type, an HL7 identifier type such as national id or passport, which the patient must have on file) and the banner shows “ID verified”; it can be cleared. Alerts V (VIP), I (isolation), F (fall risk) and D (do not resuscitate) can be raised and ended; one active alert per letter; N is system-only. The frontend shows both read-only until Alaa decides.

**What Khalifeh needs to know.**

1. Who may verify an ID: reception only, or nurses too? (Today: anyone with `PATIENT_MGMT_UPDATE`.)
2. Does the user choose which document was checked, or does the system use the main one?
3. Where are the buttons: on the banner, or on the patient-details page?
4. Who may raise which alert? For example, reception raises VIP; only a doctor raises do-not-resuscitate. Today all four need the same permission, so a split needs her rule.
5. Is a detail text required for an alert, and does an alert need an end date?

### Q2. May a follow-up be booked after the patient is discharged?

**Today.** Booking from the patient record is refused when the patient’s latest visit is closed.

**Why it matters.** “Come back in two weeks” is usually booked at or after discharge.

**Options.** A: allow it, because an appointment is a future plan, not part of the closed visit (our suggestion). B: keep it blocked, and book follow-ups only from the scheduling screen.

### Q3. Is a typed order name and diagnosis name acceptable until the catalogues exist?

**Today.** There is no test catalogue and no ICD-10 search list, so the doctor types the order name (“CBC”) and the diagnosis name (“Pneumonia”); both are required.

**Risk.** Spelling differences in reports until the catalogues replace typing. **Our suggestion:** accept it for now.

### Q4. Can we get the ward, room and bed list per branch?

**Today.** Ward, room and bed are free text (“WARD-A”, “BED-12”). The board shows ward codes instead of names, and a typing mistake is not caught.

**What we need.** For each branch: wards (code, English and Arabic name, type such as inpatient or ICU), their rooms and beds. Or the name of the system or person that owns this data.

### Q5. Is transfer to another branch needed, and how should it work?

**Today.** A transfer stays within the visit’s branch; another branch is refused.

**If needed, please decide.**

1. Option A: close the visit in the first branch and open a new one in the second (our suggestion: each branch keeps its own visit and billing). Option B: the same visit moves.
2. Who approves an inter-branch transfer?

### Q6. Can we get the lab and radiology order catalogue?

**What we need.** The tests and examinations the hospital orders: code (LOINC for lab where possible), English and Arabic name, lab or radiology department, specimen type for lab. Or the source system.

### Q7. Which plate codes should each branch use?

**Today.** Each branch shows a 3-letter code on the board plates, derived from the branch code (MAI, EAS, NOR for Al Rajhi). Admins can change them in the admin console. **Our suggestion:** keep these unless the hospital uses other codes.

### Q8. Do you confirm the blueprint’s assumptions for O3, O5, O6, O8?

**Today.** The PMR blueprint lists these screen choices as open and gives an assumption for each. We follow the assumptions. Please answer each in one line: confirmed, or the change you want. (O7, React web now and mobile later, is Khalifeh’s.)

### Q9. Who should acknowledge critical results?

**Our plan (decision 17).** Doctors and nurses, as the blueprint says, plus tenant admins. **Please confirm**, and say whether any other role should too, for example the lab technician who phones the ward.

### The questions in Arabic

1. **التحقق من الهوية والتنبيهات:** من يؤكد الهوية؟ هل يختار المستخدم نوع الوثيقة؟ أين الأزرار؟ من يضيف كل تنبيه (VIP، عزل، خطر سقوط، عدم الإنعاش)؟ هل التفاصيل وتاريخ الانتهاء إلزامية؟
2. **موعد متابعة بعد الخروج:** حالياً ممنوع. هل نسمح به؟ نقترح السماح.
3. **إدخال اسم الطلب والتشخيص يدوياً** حتى تتوفر القوائم: هل هذا مقبول مؤقتاً؟
4. **قائمة الأقسام والغرف والأسرّة** لكل فرع بالعربي والإنجليزي: من يزودنا بها؟
5. **النقل بين الفروع:** هل هو مطلوب؟ هل تُغلق الزيارة وتُفتح زيارة جديدة؟ من يوافق؟
6. **قائمة الفحوصات المخبرية والأشعة** مع الرموز والأسماء: هل يمكن توفيرها؟
7. **رموز الفروع ذات الثلاثة أحرف:** نبقي الافتراضية أم لديك رموز محددة؟
8. **خيارات الشاشات O3 و O5 و O6 و O8:** هل توافقين على افتراضات الوثيقة؟
9. **تأكيد النتائج الحرجة:** الأطباء والممرضون كما في الوثيقة. هل يوجد دور آخر؟

## Validation checklist and next steps

Alaa ticks each item once she agrees, or comments where the business needs something different.

**Business validation (Alaa)**

- [ ] The delivered features in “Where we are now” match what the hospital expects
- [ ] The business rules built into the action bar are correct (deceased, closed visit, discharge dispositions, transfer, appointments, allergies)
- [ ] Permissions per screen fit the roles (doctor, nurse, reception, lab, pharmacy, admin)
- [ ] Decisions 17 to 20 do not conflict with a business rule
- [ ] Q1 answered: ID verification and alert screens (blocks the frontend)
- [ ] Q2 answered: follow-up booking after discharge
- [ ] Q3 answered: typed order and diagnosis names for now
- [ ] Q4 answered: ward, room and bed list
- [ ] Q5 answered: transfer between branches
- [ ] Q6 answered: order catalogue
- [ ] Q7 answered: branch plate codes
- [ ] Q8 answered: O3, O5, O6, O8
- [ ] Q9 answered: who acknowledges critical results
- [ ] PMR API contract reviewed for business content, so it can be tagged v1.0

**Try it live.** Open `https://sunbird-frontend.onrender.com`, sign in, and search `MRN-CRIT-12281150`: one patient shows the critical results, NEWS2, high-risk allergy, alerts and verified ID. The first call after a quiet period takes about 90 seconds while the backend wakes.

**Next steps.**

1. Backend: PMR sprint 4 part A (acknowledge from the PMR, late entry, audit tab), then part B (similar-name alerts, permission and tenant tests, board speed target, contract sync).
2. Frontend: live verification against the test patients; build ID verification and alerts after Q1.
3. Alaa: answers to Q1 to Q9; then the catalogue and location sprint can be planned.
