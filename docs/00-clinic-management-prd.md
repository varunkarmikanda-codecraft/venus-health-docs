# Clinic Management System PRD

## 0. Objective
Build a comprehensive clinic management system that supports secure access, user/role administration, doctor and patient lifecycle management, appointment booking, clinical records, tests, billing, reporting, and audit tracking.

---

## 1. Modules

### 1. Auth
- Sign in / sign up
- Multi-factor authentication (MFA)
- Session management
- Password reset / recovery
- Token-based API access
- SSO / OAuth optional integration

### 2. User & Permission Management
- User profiles
- Roles and permissions
- Role assignment
- Permission groups
- User activity status
- Organization/clinic-level scoping

### 3. Doctors
- Doctor profiles
- Specialties
- Availability
- Schedules
- Qualifications and licensing
- Clinic locations / rooms

### 4. Patient Management
- Patient registration
- Demographics
- Medical history
- Family contacts / emergency contacts
- Patient documents

### 5. Appointment Scheduling
- Appointment creation and modification
- Doctor and room availability
- Recurring appointments
- Appointment status and reminders
- Walk-in / emergency scheduling
- Patient waitlist

### 6. Clinical Records and Digital Prescription
- Encounter notes
- Visit summaries
- Vital signs
- Diagnoses
- Treatment plans
- Prescriptions
- Medication history

### 7. Tests
- Lab orders
- Imaging orders
- Test results
- Test status tracking
- Sample collection
- Integration with lab systems

### 8. Billing
- Invoices
- Payments
- Refunds
- Discount handling

### 9. Reports
- Financial reports
- Appointment utilization
- Patient demographics
- Doctor productivity
- Clinical quality metrics
- Audit reports

### 10. Audit
- Auditable action history
- Change logs for sensitive records
- Time-stamped events
- Actor identity tracking
- Immutable audit trails

---

## 2. Domain Models

### 2.1 Auth
- `User`
  - id, email, passwordHash, status, roleId, mfaEnabled, lastLoginAt
- `Session`
  - id, userId, token, issuedAt, expiresAt, ipAddress, deviceInfo

### 2.2 User & Permission Management
- `Role`
  - id, name, description, permissions[]
- `Permission`
  - id, key, description
- `UserRole`
  - id, userId, roleId, assignedAt

### 2.3 Doctors
- `Doctor`
  - id, userId, name, specialtyId, qualifications[], licenseNumber, active
- `Specialty`
  - id, name, description
- `DoctorAvailability`
  - id, doctorId, dayOfWeek, startTime, endTime, locationId

### 2.4 Patient Management
- `Patient`
  - id, firstName, lastName, dob, gender, phone, email, address
- `PatientMedicalHistory`
  - id, patientId, condition, notes, startDate, endDate, status
- `Contact`
  - id, patientId, name, relationship, phone, email, type

### 2.5 Appointment Scheduling
- `Appointment`
  - id, patientId, doctorId, scheduledAt, duration, status, locationId, reason, createdBy
- `AppointmentStatus`
  - id, code, label
- `AppointmentReminder`
  - id, appointmentId, reminderAt, type, sentAt

### 2.6 Clinical Records and Digital Prescription
- `Encounter`
  - id, appointmentId, patientId, doctorId, encounterDate, notes, diagnosisCode[], treatmentPlan
- `Prescription`
  - id, encounterId, patientId, doctorId, medication[], dosage, frequency, duration, instructions
- `Medication`
  - id, prescriptionId, name, strength, route, quantity

### 2.7 Tests
- `TestOrder`
  - id, encounterId, patientId, doctorId, testTypeId, requestedAt, status, priority
- `TestResult`
  - id, testOrderId, resultData, unit, normalRange, status, completedAt
- `TestType`
  - id, name, category, defaultInstructions

### 2.8 Billing
- `Invoice`
  - id, patientId, appointmentId, createdAt, dueDate, totalAmount, status
- `InvoiceItem`
  - id, invoiceId, description, quantity, unitPrice, totalPrice
- `Payment`
  - id, invoiceId, patientId, amount, paidAt, method, reference

### 2.9 Reports
- `Report`
  - id, name, type, generatedAt, generatedBy, filterCriteria, fileUrl
- `ReportSchedule`
  - id, name, frequency, nextRunAt, recipients

### 2.10 Audit
- `AuditLog`
  - id, entityType, entityId, action, userId, timestamp, changes, sourceIp
- `AuditSnapshot`
  - id, auditLogId, beforeData, afterData

---

## 3. Validation Matrix

| Entity | Required Fields | Format / Constraints | Business Rules |
|---|---|---|---|
| User | email, password, roleId | valid email, password min 8 chars | unique email |
| Role | name | non-empty, unique | only admins can create roles |
| Doctor | name, specialtyId, licenseNumber | license format, active boolean | license required for active doctors |
| Patient | firstName, lastName, dob, gender | dob <= today, gender in allowed list | duplicate detection by name + dob + contact |
| Appointment | patientId, doctorId, scheduledAt, duration, status | future date, duration > 0 | no double-booking for doctor/location |
| Encounter | appointmentId, doctorId, patientId | notes max length 5000 | encounter required for prescriptions |
| Prescription | encounterId, medication[] | medication name required, dosage positive | validate medication interactions |
| TestOrder | encounterId, testTypeId, status | status in open/in-progress/completed | priority only within defined values |
| Invoice | patientId, createdAt, totalAmount, status | totalAmount >= 0 | cannot close invoice if unpaid amount remains |
| Payment | invoiceId, amount, method | amount > 0 | payment cannot exceed invoice balance |

---

## 4. Permission Matrix

| Module | Role: Admin | Role: Clinic Manager | Role: Doctor | Role: Receptionist | Role: Lab Tech | Role: Accountant |
|---|---|---|---|---|---|---|
| Auth | manage users | view users | view self | none | none | none |
| User Management | CRUD users/roles | assign roles | none | none | none | none |
| Doctors | CRUD doctors | view/edit doctors | view self | view | none | none |
| Patients | CRUD patients | view/edit patients | view patients | create/edit patients | view | view |
| Appointments | full | manage schedule | view own | book/cancel | none | none |
| Encounters | view/edit | view | create/edit own | none | none | none |
| Prescriptions | view/edit | view | create own | none | none | none |
| Tests | view | order tests | view own results | none | update results | view |
| Billing | view/edit | view/edit | view own patients | create invoices | none | manage invoices/payments |
| Reports | full | run reports | view own | view schedules | view | run finance reports |
| Audit | full | view audit | view own actions | none | none | none |

---

## 5. Workflows

### 5.1 User Onboarding
1. Admin creates user account
2. User receives activation email
3. User sets password and optionally enables MFA
4. Admin assigns role and clinic access

### 5.2 Patient Registration
1. Receptionist creates patient profile
2. Capture emergency contact details
3. Verify duplicates and optionally merge prior records
4. Link patient to temporary visit record if walk-in

### 5.3 Appointment Scheduling
1. Receptionist or patient requests appointment
2. System checks doctor availability and room slots
3. Appointment booked with status `Confirmed`
4. Reminder sent 24h before and 1h before appointment
5. Patient checks in and status changes to `Arrived`

### 5.4 Clinical Encounter & Digital Prescription
1. Doctor opens patient encounter
2. Record symptoms, vitals, diagnoses
3. Add tests and prescriptions during encounter
4. Save encounter; auto-generate digital prescription
5. Prescription signed and shared to patient portal

### 5.5 Test Order and Result Delivery
1. Doctor orders lab/imaging test
2. Lab tech receives test order
3. Lab updates sample collection and completion status
4. Result attached to patient encounter
5. Notification sent to ordering doctor and patient

### 5.6 Billing Lifecycle
1. Generate invoice after visit or tests
2. Apply service charges and payment rules
3. Send invoice to patient
4. Record payments, refunds, and adjustments
5. Close invoice when fully paid

### 5.7 Reporting
1. Clinic manager selects report type
2. Set date range and filters
3. Generate report and export as PDF/CSV
4. Schedule recurring reports for stakeholders

---

## 6. Audit / Auditable Action History

### 6.1 Audit Events
- User login / logout
- Role/permission changes
- Patient record create/update/delete
- Appointment create/update/cancel
- Encounter entry update
- Prescription issuance/change
- Test order status change
- Invoice and payment actions
- Report generation
- System configuration changes

### 6.2 Audit Trail Structure
- `AuditLog`
  - actor: userId
  - action: `CREATE`, `UPDATE`, `DELETE`, `VIEW`, `LOGIN`, `APPROVE`
  - entityType: `Patient`, `Appointment`, `Invoice`, etc.
  - entityId
  - timestamp
  - sourceIp
  - changes: diff object
- `AuditSnapshot`
  - beforeData
  - afterData

### 6.3 Key Audit Requirements
- Immutable audit records
- Full history for sensitive operations
- Search and filter by user, action, date, entity
- Export audit reports
- Retention policy configurable by clinic

---

## 7. Validation & Compliance

### 7.1 Data Validation
- Required fields validated at UI and API level
- Date/time and numeric ranges enforced
- Unique indexes on emails, license numbers, appointment slots

### 7.2 Regulatory / Privacy
- PHI protection via role-based access
- Encryption for sensitive data in transit and at rest
- Audit logs retained for compliance
- Consent capture for record sharing

---

## 8. Post-action Workflow Suggestions

- After appointment booking:
  - send SMS/email confirmation
  - auto-create follow-up task for pre-visit forms
- After encounter completion:
  - trigger digital prescription delivery
  - schedule follow-up visit or teleconsultation
- After test result entry:
  - notify ordering clinician and patient
  - if critical result, escalate immediately
- After invoice generation:
  - send payment link
  - add overdue reminder schedule
- After role changes:
  - send notification to affected user
  - require re-login if permissions changed

---

## 9. Success Criteria

- Secure access and role-based permissions across all modules
- Smooth patient and appointment lifecycle
- Complete medical records with prescription and test tracking
- Accurate billing and payment reconciliation
- Actionable reporting for operations and finance
- Reliable audit trail with searchable history

---

## 10. Recommended Next Steps

1. Define core user personas and high-priority workflows
2. Build data schema for users, patients, appointments, encounters, billing, audit
3. Implement permissions and access control first
4. Develop appointment and patient management flows
5. Add clinical records, prescriptions, and test integrations
6. Layer billing and reporting
7. Validate audit logging on all sensitive operations
