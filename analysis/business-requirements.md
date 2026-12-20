# Business Requirements

TITLE: Development of an Android and Web-based offline-first community health record and referral-support tool using Flutter, React, and Supabase/PostgreSQL for Barangay Health Workers serving geographically isolated and disadvantaged areas in the Philippines.
TEAM: Fructose

## Requirements

```
# Requirements Determination

## User Requirements
1. The users can obtain an administrator-provisioned account, sign in and out securely with Google, while Guests can view approved public content without an account.
2. The app will let partner RHU/NGO Administrators manage subscribed BHW accounts, roles, and barangay assignments, while System Administrators manage service configuration and recovery.
3. Contributors will be able to obtain consent and create or find a minimal resident record for the single pilot-approved health encounter, and health data will not be sold or commercially reused.
4. The app will let Contributors capture and sync approved encounter records from Android when connectivity is unavailable or restored.
5. Contributors will be able to assign follow-up or referral tasks and see whether the receiving Moderator has acknowledged them.
6. Contributors will be able to submit structured environmental hazard reports for Moderator review.
7. Moderators will be able to review assigned referrals and hazard reports, record a disposition, and approve health information.
8. The app will provide approved health education and public advisories on the Web and in the offline Android app.
9. Administrators will be able to view agreed barangay-level summaries without exposing resident-level records.
10. The app will allow System Administrators to manage data retention, correction or deletion, backups, and recovery procedures before real resident data is used.
---
-1. The system will encrypt health information in transit, in server and device storage, and in backups, and protect access and security audit records.
-2. The app will support Filipino, English, and a pilot-selected local language, with terminology and content reviewed for cultural accessibility.
-3. The app will be usable on supported low-resource Android devices and maintain a small data footprint; device baselines and performance targets remain to be set.
-4. The app will apply agreed small-group suppression across dashboard filters and any approved exports to reduce re-identification risk.
-5. The app will support additional clinical workflows such as pregnancy, immunization, child growth, and glucose visits after the pilot workflow is validated.
-6. The app may support hazard photo attachments and SMS fallback after privacy, community, and operational review.
-7. The app may provide audio education, additional local languages, and a self-service content-management workflow after the pilot.
-8. The app may support resident-level exports, medicine inventory, or school-health workflows only if separately justified and approved.

## Functional Requirements
1. Authentication: The system shall allow the users to access administrator-provisioned accounts with Google Sign-In, securely end app sessions, and let Guests read approved public content without authentication.
2. Account and Subscriber Administration: The system shall allow the users to create, update, and deactivate named accounts, assign roles and barangay scopes, and manage access for subscribed BHW accounts.
2. System Administration: The system shall allow the users to configure service access and operate retention, backup, and recovery procedures as authorized System Administrators.
3. Consent Capture: The system shall allow the users to record the approved consent version, language, decision, time, and responsible Contributor before health information is saved, and to refuse without saving an encounter.
3. Resident Record: The system shall allow the users to find or create a resident record using only the minimum RHU-approved identifying information and a non-meaningful app identifier, without GPS or unnecessary profile fields.
3. Pilot Encounter: The system shall allow the users to record only fields selected for the pilot workflow and show clinician-approved referral prompts without diagnosing or prescribing.
4. Offline Capture and Sync: The system shall allow the users to save encounters on Android, see pending, synced, or error status, retry sync without creating duplicates, handle conflicts without silently discarding records, and recover saved records after an app restart.
5. Follow-up and Referral: The system shall allow the users to assign a due date and approved destination, show the task to assigned workers and Moderators after sync, and distinguish pending from acknowledged or closed referrals.
6. Hazard Reporting: The system shall allow the users to submit a structured hazard category and purok/sitio-level location for disposition by an assigned Moderator.
7. Moderator Review: The system shall allow the users to review assigned referrals and hazards in a Web queue, record comments and RHU-configured dispositions, and approve or revise health information.
8. Public Health Information: The system shall allow the users to publish approved short text and icon-based education or advisories for public Web access and offline Android viewing, with expiry or revision handled by a Moderator.
9. Suppressed Summary: The system shall allow the users to view agreed barangay-level counts and trends only after suppression rules are applied to every filter, without resident-level dashboards or row-level health-data exports.
10. Data Lifecycle: The system shall allow the users to apply approved retention, correction, and deletion procedures, expire backups as scheduled, prohibit sale or commercial reuse of health data, and exercise recovery and lost-device response using synthetic data before real-data use.
10. Pilot Readiness: The system shall allow the users to test approved workflows, access controls, offline sync, recovery, and privacy safeguards with synthetic data before real resident data is used.
```
