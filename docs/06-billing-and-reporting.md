# Billing and Reporting

## Objective
Describe the billing lifecycle and reporting requirements for clinic operations.

## Billing

### Scope
- Invoice generation
- Payment capture
- Refund handling
- Discount and adjustment support
- Billing status tracking

### Billing Data Model
- `Invoice`: patientId, appointmentId, createdAt, dueDate, totalAmount, status
- `InvoiceItem`: invoiceId, description, quantity, unitPrice, totalPrice
- `Payment`: invoiceId, patientId, amount, paidAt, method, reference

### Validation
- Invoice must include patientId, createdAt, and totalAmount
- Status values: draft, issued, partially_paid, paid, overdue, cancelled
- Payment amount must be positive and cannot exceed outstanding balance
- Invoice total should equal the sum of invoice items plus tax/fees

### Workflow
1. Generate invoice after a visit, test, or service.
2. Validate invoice items and calculate totals.
3. Issue the invoice to the patient.
4. Record payments and update invoice status.
5. Process refunds or adjustments as needed.

### Billing Best Practices
- Keep invoice descriptions clear and service-specific.
- Track payment source and reference for reconciliation.
- Record partial payments and maintain outstanding balance.
- Retain billing audit history for every update.

## Reporting

### Scope
- Financial reports
- Appointment utilization
- Patient demographics and volume
- Doctor productivity
- Audit and compliance reports

### Report Data Model
- `Report`: id, name, type, generatedAt, generatedBy, filterCriteria, fileUrl
- `ReportSchedule`: id, name, frequency, nextRunAt, recipients

### Reporting Requirements
- Support report generation on demand and scheduled intervals.
- Allow export to PDF and CSV formats.
- Enable filtering by date range, provider, location, and status.
- Protect reports with role-based access controls.

### Workflow
1. User selects report type and filter criteria.
2. System compiles relevant data and generates the report.
3. Report is stored and made available for download.
4. Scheduled reports are dispatched to configured recipients.
5. Users review results and take action on operations or finances.

### Validation
- Ensure required filters are present for critical reports.
- Verify report totals and aggregates against source records.
- Maintain an audit trail of report generation and exports.

## Post-action Notes
- Use reports to identify high-utilization providers and optimize scheduling.
- Monitor billing and payment reports for revenue leakage.
- Track outstanding invoices and follow up with reminders.
