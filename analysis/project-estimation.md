# Project Estimation (IFPUG-FPA)
TITLE: Development of an Android and Web-based offline-first community health record and referral-support tool using Flutter, React, and Supabase/PostgreSQL for Barangay Health Workers serving geographically isolated and disadvantaged areas in the Philippines.
TEAM: Fructose

## Estimate

```
# Project Estimation (Target)
Capsicum

## Data List
Data Group,Function Code,DET,RET
Accounts and Subscribed Access,ILF,5,2
Resident Records,ILF,1,1
Consent Records,ILF,5,1
Pilot Encounters,ILF,1,1
Follow-up and Referral Tasks,ILF,3,1
Hazard Reports,ILF,4,1
Approved Health Information,ILF,5,1
Service Access and Data Lifecycle,ILF,5,2
Security Audit Records,ILF,0,0
Google Identity,EIF,1,1

## Process List
Process,Function Code,DET,FTR
A. Authenticate users,EI,4,2
  A. Authenticate users: a. Verify Google identity,EI,1,1
  A. Authenticate users: b. Show sign-in error,EO,2,2
B. Manage accounts and subscribed access,EI,5,1
C. Configure service access and recovery,EI,4,2
D. Record a consented pilot encounter,EI,7,4
  D. Record a consented pilot encounter: c. Capture consent,EI,5,2
  D. Record a consented pilot encounter: d. Find or create a resident record,EQ,1,1
  D. Record a consented pilot encounter: e. Capture the pilot encounter,EI,1,3
E. Capture and sync encounters,EI,4,1
  E. Capture and sync encounters: f. Save an encounter offline,EI,2,1
  E. Capture and sync encounters: g. Synchronize a pending encounter,EI,3,1
  E. Capture and sync encounters: h. Resolve a sync conflict,EI,2,1
F. Manage follow-up and referral tasks,EI,5,2
  F. Manage follow-up and referral tasks: i. Assign a follow-up or referral,EI,2,2
  F. Manage follow-up and referral tasks: j. Track acknowledgment,EQ,2,1
G. Submit a hazard report,EI,4,2
H. Review referrals and hazards,EI,4,3
I. Approve health information,EI,3,2
J. Read public health information,EQ,4,1
K. View a protected summary,EO,3,4
L. Manage the data lifecycle,EI,5,9
M. Verify pilot readiness,EO,4,9
```
