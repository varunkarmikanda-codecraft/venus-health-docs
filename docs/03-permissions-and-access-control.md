# Permissions and Access Control Strategy

## Objective
Establish a permission model and access control strategy that secures clinic workflows and enforces role-based boundaries.

## Permission Model

### Permission Types
- `CRUD` permissions for core entities (patients, appointments, encounters, billing)
- `workflow` permissions for actions (schedule_appointment, complete_encounter, issue_invoice)
- `admin` permissions for system configuration, audit access, and role management

### Example Permission Keys
- `users.create`
- `patients.read`
- `appointments.update`
- `encounters.create`
- `prescriptions.sign`
- `tests.update_results`
- `billing.payments.manage`
- `reports.generate`
- `audit.view`

## Role Definitions

### Admin
- Full access to all modules
- Can create and update roles and permissions
- Can view audit history and all clinic data

### Clinic Manager
- Manage schedules, users, and operational reports
- View patient and appointment data
- Cannot modify billing system configuration or change admin roles

### Doctor
- Access own appointments, patient encounters, prescriptions, and lab orders
- View patient history and clinical reports
- Cannot manage users or system settings

### Receptionist
- Create and update patient records
- Schedule, reschedule, and cancel appointments
- View appointment availability and patient basic info
- Limited access to billing and clinical notes

### Lab Technician
- Access assigned test orders and update result status
- View relevant patient identifiers and order details
- Cannot access full clinical chart or billing settings

### Accountant
- Manage invoices and payments
- View patient billing history and financial reports
- Cannot change clinical encounter or prescription data

## Access Control Enforcement

### Authentication
- Use secure session tokens or JWT for API authentication
- Enforce MFA for high-privilege roles and administrative access
- Invalidate tokens on role changes and logout

### Authorization
- Check permissions at the API gateway and service layer
- Use role-based permission mapping for fast decision-making
- Evaluate contextual constraints, such as clinic scope and doctor ownership

### Scoped Access
- Clinic-level isolation for multi-clinic deployments
- Limit record visibility to users assigned to the same clinic
- Doctors and staff only see patients and appointments within assigned locations

## Permission Matrix Example

| Role | Patient | Appointment | Encounter | Prescription | Billing | Audit |
|---|---|---|---|---|---|---|
| Admin | CRUD | CRUD | CRUD | CRUD | CRUD | VIEW/EXPORT |
| Clinic Manager | READ | CRUD | READ | READ | READ | VIEW |
| Doctor | READ | READ | CRUD | CREATE | READ | VIEW OWN |
| Receptionist | CRUD | CRUD | NONE | NONE | CREATE READ | NONE |
| Lab Tech | READ | NONE | NONE | NONE | NONE | NONE |
| Accountant | READ | NONE | NONE | NONE | CRUD | NONE |

## Implementation Notes
- Store permissions in a dedicated table and link them to roles.
- Use middleware or guards in the application stack for authorization checks.
- Audit permission changes and role assignments.
- Provide a UI for admins to review role permissions and adjust access safely.

## Validation and Testing
- Create unit tests for permission evaluation functions.
- Perform scenario tests for each role against critical workflows.
- Validate that unauthorized access returns `403 Forbidden`.
- Review audit logs for permission changes and blocked access attempts.
