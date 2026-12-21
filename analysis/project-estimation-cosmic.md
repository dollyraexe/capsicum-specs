# Project Estimation (COSMIC)

TITLE: Development of an Android and Web-based offline-first community health record and referral-support tool using Flutter, React, and Supabase/PostgreSQL for Barangay Health Workers serving geographically isolated and disadvantaged areas in the Philippines.
TEAM: Fructose

## Estimate

```
# Project Estimation (Target)
Capsicum

## Data List
Data Group
Accounts and Subscribed Access
Resident Records
Consent Records
Pilot Encounters
Follow-up and Referral Tasks
Hazard Reports
Approved Health Information
Service Access and Data Lifecycle
Security Audit Records
Google Identity

## Process List
Process,Functional Process,Layer,Trigger,User
A. Authenticate users,Establish authenticated session,Back-end,Google Identity Service returns a verified identity,"Contributor, Moderator, Administrator, System Administrator"
A. Authenticate users,End app session,Back-end,Contributor signs out,Contributor
  A. Authenticate users: a. Verify Google identity,Request identity verification,Back-end,Contributor selects a Google account,Contributor
  A. Authenticate users: b. Show sign-in error,Present Google rejection error,,Google rejects the sign-in attempt,Contributor
  A. Authenticate users: b. Show sign-in error,Present unprovisioned-account error,,Selected account is not provisioned,Contributor
B. Manage accounts and subscribed access,Create named account,Back-end,Administrator creates a named account,Administrator
B. Manage accounts and subscribed access,Update named account,Back-end,Administrator updates a named account,Administrator
B. Manage accounts and subscribed access,Deactivate named account,Back-end,Administrator deactivates a named account,Administrator
B. Manage accounts and subscribed access,Assign role and barangay scope,Back-end,Administrator assigns a role and barangay scope,Administrator
B. Manage accounts and subscribed access,Change subscribed access,Back-end,Administrator updates subscribed access,Administrator
C. Configure service access and recovery,Configure service access,Back-end,System Administrator changes an approved service setting,System Administrator
C. Configure service access and recovery,Perform recovery operation,Back-end,System Administrator confirms a recovery operation,System Administrator
C. Configure service access and recovery,View configuration status,Back-end,System Administrator requests the resulting configuration status,System Administrator
D. Record a consented pilot encounter,Display approved consent step,Front-end (Android),Contributor selects the pilot encounter workflow,Contributor
  D. Record a consented pilot encounter: c. Capture consent,Record consent decision,Front-end (Android),Contributor records the consent decision,Contributor
  D. Record a consented pilot encounter: d. Find or create a resident record,Find resident record,Front-end (Android),Contributor searches for the resident,Contributor
  D. Record a consented pilot encounter: d. Find or create a resident record,Create resident record,Front-end (Android),Contributor chooses to create a resident record,Contributor
  D. Record a consented pilot encounter: e. Capture the pilot encounter,Save pilot encounter,Front-end (Android),Contributor saves the pilot encounter information,Contributor
E. Capture and sync encounters,View synchronization status,Front-end (Android),Contributor checks the synchronization status,Contributor
  E. Capture and sync encounters: f. Save an encounter offline,Save encounter offline,Front-end (Android),Contributor saves an encounter while offline,Contributor
  E. Capture and sync encounters: g. Synchronize a pending encounter,Synchronize pending encounter,Back-end,Contributor restores connectivity and synchronizes a pending encounter,Contributor
  E. Capture and sync encounters: h. Resolve a sync conflict,Display sync conflict,Front-end (Android),Contributor retries after a synchronization conflict,Contributor
F. Manage follow-up and referral tasks,Record Moderator acknowledgment,Front-end (Web),Moderator records an acknowledgment or disposition,Moderator
  F. Manage follow-up and referral tasks: i. Assign a follow-up or referral,Assign follow-up or referral,Front-end (Android),Contributor enters a due date and approved destination,Contributor
  F. Manage follow-up and referral tasks: j. Track acknowledgment,View acknowledgment status,Front-end (Android),Contributor checks the acknowledgment status,Contributor
G. Submit a hazard report,Submit structured hazard report,Front-end (Android),Contributor submits a structured hazard report,Contributor
H. Review referrals and hazards,View assigned review queue,Front-end (Web),Moderator opens the assigned review queue,Moderator
H. Review referrals and hazards,Record referral disposition,Front-end (Web),Moderator records a referral comment and disposition,Moderator
H. Review referrals and hazards,Record hazard disposition,Front-end (Web),Moderator records a hazard comment and disposition,Moderator
I. Approve health information,Approve health information,Front-end (Web),Moderator approves health information,Moderator
I. Approve health information,Revise health information,Front-end (Web),Moderator revises health information,Moderator
J. Read public health information,Read approved information on Web,Front-end (Web),Guest selects approved public information on the Web,Guest
J. Read public health information,Read offline approved information,Front-end (Android),Guest selects approved information available offline,Guest
K. View a protected summary,View protected summary,Front-end (Web),Administrator opens the summary view,Administrator
K. View a protected summary,Apply summary filter,Front-end (Web),Administrator applies a summary filter,Administrator
L. Manage the data lifecycle,Change retention setting,Back-end,System Administrator confirms an approved retention-setting change,System Administrator
L. Manage the data lifecycle,Correct or delete approved records,Back-end,System Administrator confirms an approved correction or deletion,System Administrator
L. Manage the data lifecycle,Expire scheduled backup,Back-end,System Administrator confirms scheduled backup expiry,System Administrator
L. Manage the data lifecycle,Perform data recovery,Back-end,System Administrator confirms a recovery operation,System Administrator
L. Manage the data lifecycle,Record lost-device response,Back-end,System Administrator initiates the documented lost-device response,System Administrator
M. Verify pilot readiness,Exercise approved workflow,Front-end (Android),Contributor and Moderator exercise the approved workflow with synthetic data,"Contributor, Moderator"
M. Verify pilot readiness,Test offline capture and sync,Front-end (Android),Contributor tests offline capture and synchronization with synthetic data,Contributor
M. Verify pilot readiness,Test access controls,Back-end,System Administrator tests access controls with synthetic data,System Administrator
M. Verify pilot readiness,Test recovery and privacy safeguards,Back-end,System Administrator tests recovery and privacy safeguards with synthetic data,System Administrator

## Movement List
Process,Functional Process,Movement,Data Group
A. Authenticate users,Establish authenticated session,Entry,Google Identity
A. Authenticate users,Establish authenticated session,Read,Accounts and Subscribed Access
A. Authenticate users,Establish authenticated session,Write,Security Audit Records
A. Authenticate users,End app session,Entry,Accounts and Subscribed Access
A. Authenticate users,End app session,Write,Security Audit Records
  A. Authenticate users: a. Verify Google identity,Request identity verification,Entry,Accounts and Subscribed Access
  A. Authenticate users: a. Verify Google identity,Request identity verification,Exit,Google Identity
  A. Authenticate users: b. Show sign-in error,Present Google rejection error,Entry,Google Identity
  A. Authenticate users: b. Show sign-in error,Present Google rejection error,Exit,Accounts and Subscribed Access
  A. Authenticate users: b. Show sign-in error,Present unprovisioned-account error,Entry,Accounts and Subscribed Access
  A. Authenticate users: b. Show sign-in error,Present unprovisioned-account error,Read,Accounts and Subscribed Access
  A. Authenticate users: b. Show sign-in error,Present unprovisioned-account error,Exit,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Create named account,Entry,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Create named account,Write,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Update named account,Entry,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Update named account,Read,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Update named account,Write,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Deactivate named account,Entry,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Deactivate named account,Read,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Deactivate named account,Write,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Assign role and barangay scope,Entry,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Assign role and barangay scope,Read,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Assign role and barangay scope,Write,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Change subscribed access,Entry,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Change subscribed access,Read,Accounts and Subscribed Access
B. Manage accounts and subscribed access,Change subscribed access,Write,Accounts and Subscribed Access
C. Configure service access and recovery,Configure service access,Entry,Service Access and Data Lifecycle
C. Configure service access and recovery,Configure service access,Read,Service Access and Data Lifecycle
C. Configure service access and recovery,Configure service access,Write,Service Access and Data Lifecycle
C. Configure service access and recovery,Perform recovery operation,Entry,Service Access and Data Lifecycle
C. Configure service access and recovery,Perform recovery operation,Read,Service Access and Data Lifecycle
C. Configure service access and recovery,Perform recovery operation,Write,Service Access and Data Lifecycle
C. Configure service access and recovery,Perform recovery operation,Write,Security Audit Records
C. Configure service access and recovery,View configuration status,Entry,Service Access and Data Lifecycle
C. Configure service access and recovery,View configuration status,Read,Service Access and Data Lifecycle
C. Configure service access and recovery,View configuration status,Exit,Service Access and Data Lifecycle
D. Record a consented pilot encounter,Display approved consent step,Entry,Pilot Encounters
D. Record a consented pilot encounter,Display approved consent step,Read,Consent Records
D. Record a consented pilot encounter,Display approved consent step,Exit,Consent Records
  D. Record a consented pilot encounter: c. Capture consent,Record consent decision,Entry,Consent Records
  D. Record a consented pilot encounter: c. Capture consent,Record consent decision,Write,Consent Records
  D. Record a consented pilot encounter: d. Find or create a resident record,Find resident record,Entry,Resident Records
  D. Record a consented pilot encounter: d. Find or create a resident record,Find resident record,Read,Resident Records
  D. Record a consented pilot encounter: d. Find or create a resident record,Find resident record,Exit,Resident Records
  D. Record a consented pilot encounter: d. Find or create a resident record,Create resident record,Entry,Resident Records
  D. Record a consented pilot encounter: d. Find or create a resident record,Create resident record,Write,Resident Records
  D. Record a consented pilot encounter: e. Capture the pilot encounter,Save pilot encounter,Entry,Pilot Encounters
  D. Record a consented pilot encounter: e. Capture the pilot encounter,Save pilot encounter,Read,Consent Records
  D. Record a consented pilot encounter: e. Capture the pilot encounter,Save pilot encounter,Read,Resident Records
  D. Record a consented pilot encounter: e. Capture the pilot encounter,Save pilot encounter,Write,Pilot Encounters
E. Capture and sync encounters,View synchronization status,Entry,Pilot Encounters
E. Capture and sync encounters,View synchronization status,Read,Pilot Encounters
E. Capture and sync encounters,View synchronization status,Exit,Pilot Encounters
  E. Capture and sync encounters: f. Save an encounter offline,Save encounter offline,Entry,Pilot Encounters
  E. Capture and sync encounters: f. Save an encounter offline,Save encounter offline,Write,Pilot Encounters
  E. Capture and sync encounters: g. Synchronize a pending encounter,Synchronize pending encounter,Entry,Pilot Encounters
  E. Capture and sync encounters: g. Synchronize a pending encounter,Synchronize pending encounter,Read,Pilot Encounters
  E. Capture and sync encounters: g. Synchronize a pending encounter,Synchronize pending encounter,Write,Pilot Encounters
  E. Capture and sync encounters: h. Resolve a sync conflict,Display sync conflict,Entry,Pilot Encounters
  E. Capture and sync encounters: h. Resolve a sync conflict,Display sync conflict,Read,Pilot Encounters
  E. Capture and sync encounters: h. Resolve a sync conflict,Display sync conflict,Exit,Pilot Encounters
F. Manage follow-up and referral tasks,Record Moderator acknowledgment,Entry,Follow-up and Referral Tasks
F. Manage follow-up and referral tasks,Record Moderator acknowledgment,Read,Follow-up and Referral Tasks
F. Manage follow-up and referral tasks,Record Moderator acknowledgment,Write,Follow-up and Referral Tasks
  F. Manage follow-up and referral tasks: i. Assign a follow-up or referral,Assign follow-up or referral,Entry,Follow-up and Referral Tasks
  F. Manage follow-up and referral tasks: i. Assign a follow-up or referral,Assign follow-up or referral,Read,Pilot Encounters
  F. Manage follow-up and referral tasks: i. Assign a follow-up or referral,Assign follow-up or referral,Write,Follow-up and Referral Tasks
  F. Manage follow-up and referral tasks: j. Track acknowledgment,View acknowledgment status,Entry,Follow-up and Referral Tasks
  F. Manage follow-up and referral tasks: j. Track acknowledgment,View acknowledgment status,Read,Follow-up and Referral Tasks
  F. Manage follow-up and referral tasks: j. Track acknowledgment,View acknowledgment status,Exit,Follow-up and Referral Tasks
G. Submit a hazard report,Submit structured hazard report,Entry,Hazard Reports
G. Submit a hazard report,Submit structured hazard report,Write,Hazard Reports
H. Review referrals and hazards,View assigned review queue,Entry,Follow-up and Referral Tasks
H. Review referrals and hazards,View assigned review queue,Read,Follow-up and Referral Tasks
H. Review referrals and hazards,View assigned review queue,Read,Hazard Reports
H. Review referrals and hazards,View assigned review queue,Exit,Follow-up and Referral Tasks
H. Review referrals and hazards,View assigned review queue,Exit,Hazard Reports
H. Review referrals and hazards,Record referral disposition,Entry,Follow-up and Referral Tasks
H. Review referrals and hazards,Record referral disposition,Read,Follow-up and Referral Tasks
H. Review referrals and hazards,Record referral disposition,Write,Follow-up and Referral Tasks
H. Review referrals and hazards,Record hazard disposition,Entry,Hazard Reports
H. Review referrals and hazards,Record hazard disposition,Read,Hazard Reports
H. Review referrals and hazards,Record hazard disposition,Write,Hazard Reports
I. Approve health information,Approve health information,Entry,Approved Health Information
I. Approve health information,Approve health information,Read,Approved Health Information
I. Approve health information,Approve health information,Write,Approved Health Information
I. Approve health information,Revise health information,Entry,Approved Health Information
I. Approve health information,Revise health information,Read,Approved Health Information
I. Approve health information,Revise health information,Write,Approved Health Information
J. Read public health information,Read approved information on Web,Entry,Approved Health Information
J. Read public health information,Read approved information on Web,Read,Approved Health Information
J. Read public health information,Read approved information on Web,Exit,Approved Health Information
J. Read public health information,Read offline approved information,Entry,Approved Health Information
J. Read public health information,Read offline approved information,Read,Approved Health Information
J. Read public health information,Read offline approved information,Exit,Approved Health Information
K. View a protected summary,View protected summary,Entry,Pilot Encounters
K. View a protected summary,View protected summary,Read,Pilot Encounters
K. View a protected summary,View protected summary,Read,Follow-up and Referral Tasks
K. View a protected summary,View protected summary,Read,Hazard Reports
K. View a protected summary,View protected summary,Exit,Pilot Encounters
K. View a protected summary,Apply summary filter,Entry,Pilot Encounters
K. View a protected summary,Apply summary filter,Read,Pilot Encounters
K. View a protected summary,Apply summary filter,Read,Follow-up and Referral Tasks
K. View a protected summary,Apply summary filter,Read,Hazard Reports
K. View a protected summary,Apply summary filter,Exit,Pilot Encounters
L. Manage the data lifecycle,Change retention setting,Entry,Service Access and Data Lifecycle
L. Manage the data lifecycle,Change retention setting,Read,Service Access and Data Lifecycle
L. Manage the data lifecycle,Change retention setting,Write,Service Access and Data Lifecycle
L. Manage the data lifecycle,Correct or delete approved records,Entry,Resident Records
L. Manage the data lifecycle,Correct or delete approved records,Read,Resident Records
L. Manage the data lifecycle,Correct or delete approved records,Write,Resident Records
L. Manage the data lifecycle,Correct or delete approved records,Entry,Consent Records
L. Manage the data lifecycle,Correct or delete approved records,Read,Consent Records
L. Manage the data lifecycle,Correct or delete approved records,Write,Consent Records
L. Manage the data lifecycle,Correct or delete approved records,Entry,Pilot Encounters
L. Manage the data lifecycle,Correct or delete approved records,Read,Pilot Encounters
L. Manage the data lifecycle,Correct or delete approved records,Write,Pilot Encounters
L. Manage the data lifecycle,Correct or delete approved records,Entry,Follow-up and Referral Tasks
L. Manage the data lifecycle,Correct or delete approved records,Read,Follow-up and Referral Tasks
L. Manage the data lifecycle,Correct or delete approved records,Write,Follow-up and Referral Tasks
L. Manage the data lifecycle,Correct or delete approved records,Entry,Hazard Reports
L. Manage the data lifecycle,Correct or delete approved records,Read,Hazard Reports
L. Manage the data lifecycle,Correct or delete approved records,Write,Hazard Reports
L. Manage the data lifecycle,Correct or delete approved records,Entry,Approved Health Information
L. Manage the data lifecycle,Correct or delete approved records,Read,Approved Health Information
L. Manage the data lifecycle,Correct or delete approved records,Write,Approved Health Information
L. Manage the data lifecycle,Expire scheduled backup,Entry,Service Access and Data Lifecycle
L. Manage the data lifecycle,Expire scheduled backup,Read,Service Access and Data Lifecycle
L. Manage the data lifecycle,Expire scheduled backup,Write,Service Access and Data Lifecycle
L. Manage the data lifecycle,Perform data recovery,Entry,Service Access and Data Lifecycle
L. Manage the data lifecycle,Perform data recovery,Read,Service Access and Data Lifecycle
L. Manage the data lifecycle,Perform data recovery,Write,Service Access and Data Lifecycle
L. Manage the data lifecycle,Record lost-device response,Entry,Service Access and Data Lifecycle
L. Manage the data lifecycle,Record lost-device response,Write,Service Access and Data Lifecycle
L. Manage the data lifecycle,Record lost-device response,Write,Security Audit Records
M. Verify pilot readiness,Exercise approved workflow,Entry,Pilot Encounters
M. Verify pilot readiness,Exercise approved workflow,Write,Pilot Encounters
M. Verify pilot readiness,Exercise approved workflow,Exit,Pilot Encounters
M. Verify pilot readiness,Test offline capture and sync,Entry,Pilot Encounters
M. Verify pilot readiness,Test offline capture and sync,Read,Pilot Encounters
M. Verify pilot readiness,Test offline capture and sync,Write,Pilot Encounters
M. Verify pilot readiness,Test offline capture and sync,Exit,Pilot Encounters
M. Verify pilot readiness,Test access controls,Entry,Accounts and Subscribed Access
M. Verify pilot readiness,Test access controls,Read,Accounts and Subscribed Access
M. Verify pilot readiness,Test access controls,Exit,Accounts and Subscribed Access
M. Verify pilot readiness,Test recovery and privacy safeguards,Entry,Service Access and Data Lifecycle
M. Verify pilot readiness,Test recovery and privacy safeguards,Read,Service Access and Data Lifecycle
M. Verify pilot readiness,Test recovery and privacy safeguards,Exit,Service Access and Data Lifecycle
```
