# Use Case Model

TITLE: Development of an Android and Web-based offline-first community health record and referral-support tool using Flutter, React, and Supabase/PostgreSQL for Barangay Health Workers serving geographically isolated and disadvantaged areas in the Philippines.
TEAM: Fructose

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate users
    a. Verify Google identity
    b. Show sign-in error
B. Manage accounts and subscribed access
C. Configure service access and recovery
D. Record a consented pilot encounter
    c. Capture consent
    d. Find or create a resident record
    e. Capture the pilot encounter
E. Capture and sync encounters
    f. Save an encounter offline
    g. Synchronize a pending encounter
    h. Resolve a sync conflict
F. Manage follow-up and referral tasks
    i. Assign a follow-up or referral
    j. Track acknowledgment
G. Submit a hazard report
H. Review referrals and hazards
I. Approve health information
J. Read public health information
K. View a protected summary
L. Manage the data lifecycle
M. Verify pilot readiness

## Actors
1. Contributor
2. Moderator
3. Administrator
4. System Administrator
5. Guest
6. Google Identity Service

## Generalizations

## Communications
1 -> {A, D, E, F, G, M}
2 -> {A, H, I, M}
5 -> J
A <- {3, 4, 6}
B <- 3
C <- 4
E <- 2
F <- 2
G <- 2
K <- 3
L <- 4
M <- {3, 4}
a <- 6

## Relationships
A -> a
b <- A
D -> {c, d, e}
E -> {f, g}
h <- E
F -> {i, j}

## Specifications
A:
- pre-condition: The user has an administrator-provisioned account and can access Google sign-in.
- post-condition: The account is authenticated and an app session is established, or an active session is ended on sign-out.
- exception: If the account is not provisioned or Google rejects sign-in, then show an authentication error on the sign-in page.
B:
- pre-condition: The Administrator is signed in and is acting within the partner organization's scope.
- post-condition: The named account, role, barangay assignment, or subscribed access reflects the requested change.
- exception: If the requested assignment is outside the Administrator's scope, then show an authorization error on the account management page.
C:
- pre-condition: The System Administrator is signed in.
- post-condition: The configured service access or recovery operation is applied.
- exception: If a service setting is invalid, then show a configuration error on the service administration page.
D:
- pre-condition: The Contributor is signed in and the pilot-approved encounter workflow is available.
- post-condition: The consented encounter is saved with its minimal resident record, or no encounter is saved after refusal.
- exception: If the resident refuses consent, then show the refusal outcome on the encounter screen and save no health encounter.
E:
- pre-condition: The Contributor is signed in and an approved encounter is ready to be saved.
- post-condition: The encounter is preserved locally and its status accurately shows pending, synced, or error.
- exception: If synchronization fails, then show the error status on the sync screen and retain the saved encounter.
F:
- pre-condition: The Contributor is signed in and an approved follow-up or referral workflow is available.
- post-condition: The task has an approved destination and due date, and its acknowledgment status is available to the assigned worker.
- exception: If the destination is not available in the approved workflow, then show a validation error on the task form.
G:
- pre-condition: The Contributor is signed in and has an assigned community.
- post-condition: The structured hazard report is submitted for review by an assigned Moderator.
- exception: If the report lacks a required category or location, then show a validation error on the hazard report form.
H:
- pre-condition: The Moderator is signed in and an assigned referral or hazard report is available.
- post-condition: The Moderator's comment and configured disposition are available to the assigned worker.
- exception: If the item is not assigned to the Moderator, then show an access error on the review queue.
I:
- pre-condition: The Moderator is signed in and approved health information is available for review.
- post-condition: The approved information is available for public use, or revised information remains subject to approval.
- exception: If the information does not meet the approval requirements, then show its review status on the content review page.
J:
- pre-condition: Approved health information is available on the Web or in the Android offline content bundle.
- post-condition: The Guest can read the approved public information without accessing resident records.
- exception: If offline information is unavailable on the device, then show its availability status on the public information page.
K:
- pre-condition: The Administrator is signed in and agreed barangay-level summary measures are available.
- post-condition: The Administrator sees only a summary that complies with the approved suppression rules.
- exception: If a result does not meet the suppression rules, then show no value for that result on the summary view.
L:
- pre-condition: The System Administrator is signed in and the applicable lifecycle procedure is approved.
- post-condition: The requested retention, correction, deletion, scheduled backup expiry, recovery, or lost-device operation is applied without selling or commercially reusing health data.
- exception: If the operation conflicts with the approved lifecycle procedure, then show a validation error on the lifecycle controls page.
M:
- pre-condition: Synthetic data and the approved pilot workflows are available for readiness checks.
- post-condition: The approved workflow, access, offline sync, recovery, and privacy checks are exercised with synthetic data before real resident data is used.
- exception: If a readiness check fails, then show the failed check on the readiness screen.

## Basic flow
A:
1. The Contributor opens the sign-in page. -> The system displays Google sign-in.
2. The Contributor selects an account. -> The system verifies the Google identity.
3. The Google Identity Service returns a verified identity. -> The system confirms the account is provisioned and establishes an app session.
4. The Contributor signs out. -> The system ends the app session.
B:
1. The Administrator opens account management. -> The system displays accounts within the organization's scope.
2. The Administrator creates, updates, or deactivates a named account. -> The system saves the account change.
3. The Administrator assigns a role and barangay scope. -> The system applies the assignment.
4. The Administrator updates subscribed access. -> The system reflects the access change.
C:
1. The System Administrator opens service administration. -> The system displays service access and recovery controls.
2. The System Administrator changes an approved setting or performs a recovery operation. -> The system applies the operation.
3. The System Administrator checks the resulting configuration. -> The system displays the current status.
D:
1. The Contributor selects the pilot encounter workflow. -> The system displays the approved consent step.
2. The Contributor records the consent decision. -> The system stores the approved consent details and continues only if consent is granted.
3. The Contributor searches for the resident. -> The system displays matching minimal resident records without GPS or unnecessary profile fields.
4. The Contributor selects a matching record or creates a new one. -> The system displays the approved encounter fields.
5. The Contributor enters the encounter information. -> The system validates the fields and displays approved referral prompts when applicable.
6. The Contributor saves the encounter. -> The system stores it with the resident record.
E:
1. The Contributor saves the encounter on Android. -> The system preserves it locally and marks it pending.
2. The Contributor restores network connectivity. -> The system synchronizes the pending encounter without creating a duplicate.
3. The Contributor checks the sync status. -> The system displays pending, synced, or error status.
4. The Contributor retries after a sync conflict. -> The system preserves the encounter and displays the conflict for resolution.
F:
1. The Contributor opens a saved encounter's follow-up or referral task. -> The system displays approved destinations and task fields.
2. The Contributor enters a due date and destination. -> The system saves the assigned task.
3. The Moderator reviews the synced task. -> The system displays the available disposition controls.
4. The Moderator records an acknowledgment or disposition. -> The system updates the task status for the assigned worker.
G:
1. The Contributor opens hazard reporting. -> The system displays the structured report form.
2. The Contributor selects a hazard category and enters a purok/sitio-level location. -> The system validates the report.
3. The Contributor submits the report. -> The system routes it to an assigned Moderator.
H:
1. The Moderator opens the assigned review queue. -> The system displays assigned referrals and hazard reports.
2. The Moderator selects an item. -> The system displays its review details.
3. The Moderator records a comment and configured disposition. -> The system updates the item for the assigned worker.
I:
1. The Moderator opens health information for review. -> The system displays the information and its current status.
2. The Moderator approves or revises the information. -> The system publishes approved information or retains the revised information for review.
J:
1. The Guest opens public health information on the Web or Android app without signing in. -> The system displays approved public information.
2. The Guest selects an education item or advisory. -> The system displays its approved text and icons.
K:
1. The Administrator opens the summary view. -> The system displays available barangay-level measures.
2. The Administrator applies a filter. -> The system applies suppression rules and displays only permitted summary results.
L:
1. The System Administrator selects an approved retention, correction, deletion, scheduled backup expiry, recovery, or lost-device operation. -> The system displays the applicable controls.
2. The System Administrator confirms the operation. -> The system applies it and displays its status.
M:
1. The Contributor and Moderator exercise the approved workflow with synthetic data. -> The system processes the test encounter without real resident data.
2. The Contributor tests offline capture and sync. -> The system displays the resulting sync status.
3. The System Administrator tests access, recovery, and privacy safeguards. -> The system displays the result of each check.
```
