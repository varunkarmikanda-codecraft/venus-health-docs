# Appointment and Patient Management Flows

## Objective
Document the key flow designs for appointment scheduling, patient registration, and check-in processes.

## Patient Management Flow

### 1. New Patient Registration
- Receptionist searches using name, DOB, and contact.
- System displays potential duplicates with match confidence.
- Receptionist creates a new patient record with demographics and emergency contact.
- Patient record is confirmed and stored with required validation.

### 2. Patient Profile Update
- Authorized staff open the patient profile.
- Update fields such as address, phone, and medical history.
- System validates updated contact values.
- Changes are logged with audit metadata.

### 3. Patient Record Retrieval
- Search by patient name, phone, email, or ID.
- Filter results by active status or last visit.
- Open patient's dashboard with demographics, appointments, invoices, and recent encounters.

## Appointment Scheduling Flow

### 1. Book Appointment
- Receptionist selects patient and provider or specialty.
- System suggests available times based on doctor schedule and room availability.
- Receptionist selects slot and enters reason for visit.
- Appointment is created with `confirmed` status and notification is sent.

### 2. Reschedule Appointment
- User finds the existing appointment.
- Selects a new date/time from available slots.
- System validates conflict rules and updates the appointment.
- Patient and provider receive updated confirmation.

### 3. Cancel Appointment
- User opens appointment details and chooses cancel.
- System captures cancellation reason and updates status to `cancelled`.
- Optional follow-up actions: notify patient and free the slot.

### 4. Check-in and Arrival
- On patient arrival, receptionist marks appointment `arrived`.
- System may prompt for outstanding forms or payment.
- Status changes to `in-progress` when the provider begins the encounter.

### 5. No-show Handling
- Appointment is marked `no-show` if the patient does not arrive.
- Notify staff and optionally trigger follow-up outreach.
- Slot is released or held based on clinic policy.

## Validation Matrix for Flows

| Step | Validation | Rule |
|---|---|---|
| New patient registration | required fields | firstName, lastName, dob, gender, phone |
| Duplicate check | search matching | name + dob + contact combination |
| Appointment booking | slot availability | no double-booking for doctor or room |
| Reschedule | conflict check | ensure new slot is free and within working hours |
| Cancel appointment | cancellation reason | optional but recommended for analytics |
| Check-in | timing | must be on the same day as appointment |

## Integration Points
- Doctor schedule service for availability lookups
- Notification service for confirmations and reminders
- Patient portal for self-service appointment requests
- Billing service for payment capture at check-in

## Suggested User Interfaces
- Patient dashboard with active and past appointments
- Appointment calendar with provider availability overlays
- Quick actions for check-in, reschedule, and cancel
- Duplicate detection panel during registration

## Post-Flow Actions
- After booking: schedule reminders and prepare the encounter chart.
- After check-in: prompt staff for forms collection and payment status.
- After cancellation: offer rescheduling and collect patient feedback.
- After registration: assign a primary care provider or care team if applicable.
