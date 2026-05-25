# Core Data Schema for Clinic Management

## Objective
Define the foundational data schema for users, patients, appointments, encounters, billing, and auditable actions.

## Core Entities

### 1. User
- id: UUID
- email: string
- passwordHash: string
- fullName: string
- status: enum (active, suspended, pending)
- roleId: UUID
- clinicId: UUID
- createdAt: timestamp
- updatedAt: timestamp

### 2. Role
- id: UUID
- name: string
- description: string
- permissions: JSON array or relation to `Permission`
- createdAt: timestamp
- updatedAt: timestamp

### 3. Permission
- id: UUID
- key: string (e.g. `appointments.create`)
- description: string
- module: string
- createdAt: timestamp
- updatedAt: timestamp

### 4. Patient
- id: UUID
- firstName: string
- lastName: string
- dob: date
- gender: enum
- phone: string
- email: string
- address: text
- emergencyContactName: string
- emergencyContactPhone: string
- createdAt: timestamp
- updatedAt: timestamp

### 5. Doctor
- id: UUID
- userId: UUID
- licenseNumber: string
- specialization: string
- phone: string
- email: string
- clinicId: UUID
- status: enum (active, inactive, suspended)
- createdAt: timestamp
- updatedAt: timestamp

### 6. Appointment
- id: UUID
- patientId: UUID
- doctorId: UUID
- scheduledAt: timestamp
- durationMinutes: integer
- status: enum (pending, confirmed, arrived, completed, cancelled, no-show)
- locationId: UUID
- reason: text
- createdBy: UUID
- createdAt: timestamp
- updatedAt: timestamp

### 7. Encounter
- id: UUID
- appointmentId: UUID
- patientId: UUID
- doctorId: UUID
- encounterDate: timestamp
- symptoms: text
- vitals: JSON
- diagnoses: JSON array
- treatmentPlan: text
- notes: text
- createdAt: timestamp
- updatedAt: timestamp

### 8. Prescription
- id: UUID
- encounterId: UUID
- patientId: UUID
- doctorId: UUID
- medicationItems: JSON array
- instructions: text
- issuedAt: timestamp
- status: enum (draft, signed, dispensed)
- createdAt: timestamp
- updatedAt: timestamp

### 9. Invoice
- id: UUID
- patientId: UUID
- appointmentId: UUID
- totalAmount: decimal
- taxAmount: decimal
- paidAmount: decimal
- status: enum (draft, issued, partially_paid, paid, overdue, cancelled)
- dueDate: date
- createdAt: timestamp
- updatedAt: timestamp

### 10. AuditLog
- id: UUID
- entityType: string
- entityId: UUID
- action: enum (CREATE, UPDATE, DELETE, VIEW, LOGIN, ASSIGN_ROLE)
- userId: UUID
- timestamp: timestamp
- sourceIp: string
- changes: JSON

## Relationship Map
- `User` 1..* -> `Appointment` via `createdBy`
- `User` 1..1 -> `Doctor` via `userId`
- `Patient` 1..* -> `Appointment`
- `Doctor` 1..* -> `Appointment`
- `Appointment` 1..1 -> `Encounter`
- `Encounter` 1..* -> `Prescription`
- `Appointment` 1..1 -> `Invoice`
- `User` 1..* -> `AuditLog`

## Database Design Notes
- Use UUIDs for global uniqueness and audit traceability.
- Persist permissions as normalized relations or structured JSON depending on access patterns.
- Keep clinical notes and medication details as JSON/text fields with validation at the application layer.
- Implement unique constraints for `email`, `licenseNumber`, and `appointment` time slots.

## Minimum Viable Schema
- `users`, `roles`, `permissions`
- `patients`, `appointments`, `encounters`
- `prescriptions`, `invoices`, `audit_logs`

## Schema Validation Priorities
- Enforce required fields and type constraints in the database and API.
- Validate appointment time ranges and doctor availability before insert.
- Record audit entries for all writes and sensitive reads.
- Use foreign-key constraints where applicable to maintain referential integrity.