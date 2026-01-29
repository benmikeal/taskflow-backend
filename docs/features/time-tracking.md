# Feature PRD: Time Tracking

**Version:** 1.0
**Last Updated:** January 30, 2026
**Status:** Draft
**Phase:** Phase 2 - Power Features (Months 4-6)

---

## Overview

Built-in time tracking helps teams track billable hours, generate reports, and create invoices directly from time logs. One-click timers eliminate manual tracking errors, and automated reporting reduces administrative overhead.

**Landing Page Promise:**
> "Built-in timers help you track billable hours. Generate reports and invoices directly from your time logs."

**Key Capabilities:**
- Start/stop timers directly on tasks (one-click)
- Manual time entry for retroactive logging
- Billable vs non-billable categorization
- Time reports by project, person, client, date range
- Invoice generation from billable time logs
- Export time data to CSV or PDF

---

## User Stories

### Story 1: Track Time with Timers
**As a** consultant
**I want to** start a timer when I begin working on a task
**So that** I capture accurate billable hours without manual logging

**Acceptance Criteria:**
- One-click to start timer on any task
- Timer shows elapsed time in HH:MM:SS format
- Only one timer can run at a time (auto-stop previous)
- Timer continues running across page refreshes and sessions
- User can pause/resume timer
- User can stop and save timer to create time entry

---

### Story 2: Manual Time Entry
**As a** team member
**I want to** manually log time for work I forgot to track
**So that** my hours are accurate even if I forget to start the timer

**Acceptance Criteria:**
- User can add time entry with task, date, duration
- Duration can be entered as hours (2.5) or time format (2:30)
- Time entry includes: task, description, billable flag, date
- User can edit or delete their own time entries
- Cannot create overlapping time entries for same user

---

### Story 3: Generate Time Reports
**As a** project manager
**I want to** view time reports filtered by project, person, or date range
**So that** I can monitor team utilization and project budgets

**Acceptance Criteria:**
- Report filters: date range, project(s), user(s), billable status
- Report shows: total hours, billable hours, breakdown by task
- Report visualizations: bar chart (hours per day), pie chart (hours per project)
- Export report to CSV or PDF
- Report updates in real-time as time entries are added

---

### Story 4: Create Invoices from Time Logs
**As a** freelancer
**I want to** generate an invoice from my billable time entries
**So that** I can bill clients without manual spreadsheet work

**Acceptance Criteria:**
- Select time entries to include in invoice
- Invoice shows: client name, line items (task + hours), hourly rate, subtotal, tax, total
- User can edit hourly rate per line item
- Invoice generated as PDF (downloadable)
- Invoice can be emailed directly from TaskFlow
- Invoice tracks payment status (unpaid, paid, overdue)

---

### Story 5: Set Hourly Rates
**As a** team lead
**I want to** set default hourly rates for projects and team members
**So that** invoice amounts are calculated automatically

**Acceptance Criteria:**
- Set default hourly rate at project level
- Set default hourly rate per user (overrides project rate)
- Set custom rate for specific time entries
- Invoice calculates totals using applicable rates
- Rate history tracked for audit purposes

---

### Story 6: Track Non-Billable Time
**As a** team member
**I want to** track internal meetings and admin work as non-billable
**So that** I have a complete picture of my time without inflating invoices

**Acceptance Criteria:**
- Time entries can be marked billable or non-billable
- Default billable status is configurable per project
- Reports separate billable vs non-billable hours
- Invoices only include billable time
- User can convert non-billable to billable (and vice versa)

---

## Acceptance Criteria (Comprehensive)

### Timer Functionality
1. Start button on every task to begin timer
2. Timer shows in task detail panel and global header
3. Running timer displays elapsed time (updates every second)
4. User can add description/notes while timer is running
5. Pause button stops timer without saving (can resume)
6. Stop button stops timer and saves time entry
7. Discard button cancels timer without saving
8. Timer persists across page navigation
9. If user closes browser with timer running, resume on next session
10. Global timer indicator shows which task is being tracked

### Manual Time Entry
11. "Add Time" button on tasks and project pages
12. Form fields: task (dropdown), date (date picker), duration (HH:MM or decimal), description, billable checkbox
13. Duration validation (cannot exceed 24 hours in single entry)
14. Cannot create time entries for future dates
15. Auto-suggest recently tracked tasks
16. Batch time entry mode (add multiple entries at once)

### Time Entry Management
17. User can view all their time entries in a list
18. Edit time entry (change task, duration, billable status)
19. Delete time entry with confirmation
20. Filter time entries by date range, project, billable status
21. Duplicate time entry (quick copy for similar work)
22. Lock time entries after billing (prevent accidental edits)

### Reporting
23. Time report dashboard with date range selector (today, this week, this month, custom)
24. Total hours summary card (total, billable, non-billable)
25. Breakdown by project (table and bar chart)
26. Breakdown by user (for managers)
27. Daily breakdown (line chart showing hours per day)
28. Export to CSV includes all entry details
29. Export to PDF formatted for printing
30. Schedule reports to be emailed daily/weekly

### Invoicing
31. "Create Invoice" from time report
32. Select time entries to include (filter by date, project)
33. Invoice header: invoice number (auto-generated), date, due date, client info, your business info
34. Line items: task name, description, hours, rate, amount
35. Subtotal, tax (configurable %), total
36. Save invoice as draft (can edit later)
37. Finalize invoice (locks time entries, marks as invoiced)
38. Download invoice as PDF
39. Email invoice to client (with customizable message)
40. Track invoice status (draft, sent, paid, overdue)
41. Record payment against invoice

### Performance
42. Timer start/stop operations < 100ms
43. Time report loads 1,000 entries in < 500ms
44. Invoice PDF generation < 2 seconds
45. Real-time timer updates use minimal CPU (< 1%)

---

## Edge Cases

### Edge Case 1: Timer Crosses Midnight
**Scenario:** User starts timer at 11:45 PM and stops at 12:15 AM next day

**Handling:**
- Create two time entries (one per date)
- Split duration: 15 minutes on Day 1, 15 minutes on Day 2
- Show notification: "Timer crossed midnight, split into 2 entries"
- User can merge entries if they prefer single entry

---

### Edge Case 2: Browser Crash While Timer Running
**Scenario:** Browser crashes or computer restarts while timer is running

**Handling:**
- Timer state saved to server every 60 seconds
- On next login, show notification: "You had a timer running. Continue?"
- Options: Resume (continue from saved time), Save (create entry with elapsed time), Discard
- If user ignores notification, auto-save after 24 hours

---

### Edge Case 3: Overlapping Time Entries
**Scenario:** User manually creates time entry that overlaps with existing entry

**Handling:**
- Validation error: "Time entry overlaps with another entry (Task X, 2:00-3:00 PM)"
- Show conflicting entries in error message
- User must adjust time to not overlap
- Exception: Different tasks can have overlapping time (multitasking allowed if intentional)

---

### Edge Case 4: Invoiced Time Entry Edited
**Scenario:** User tries to edit time entry that's already been invoiced

**Handling:**
- Show warning: "This time entry is part of Invoice #1234. Editing will mark invoice as modified."
- Options: Cancel, Proceed (marks invoice as "modified"), Create Credit Note
- Audit log tracks changes to invoiced time

---

### Edge Case 5: Deleted Task with Time Entries
**Scenario:** User deletes task that has associated time entries

**Handling:**
- Soft delete task (retain in database)
- Time entries remain intact, show deleted task name with strikethrough
- Cannot start new timer on deleted task
- Reports still include time for deleted tasks
- Admin can restore deleted task to restore full functionality

---

### Edge Case 6: Negative Duration
**Scenario:** User manually enters end time before start time

**Handling:**
- Validation error: "End time cannot be before start time"
- Suggest swapping start/end times
- If time spans midnight, detect and split into two entries

---

### Edge Case 7: Large Invoice (100+ Line Items)
**Scenario:** Invoice includes hundreds of time entries

**Handling:**
- PDF generation uses streaming (prevents timeout)
- Group line items by task or date (user configurable)
- Show summary totals at top of invoice
- Detailed breakdown in appendix
- Invoice generation progress indicator

---

## Dependencies

### Internal Dependencies
- **Task Management:** Time entries linked to tasks
- **User Management:** Time tracked per user, hourly rates per user
- **Permissions System:** Users can only edit their own time entries; managers can view team time

### External Dependencies
- **PDF Generation Library:** PDFKit or Puppeteer for invoice PDFs
- **Background Job Queue:** Bull or BullMQ for scheduled reports and invoice generation
- **Email Service:** SendGrid or AWS SES for invoice delivery

### Technical Constraints
- Timer state must persist across sessions (stored in database + browser cache)
- Real-time timer updates must be efficient (avoid constant re-renders)
- Invoice PDFs must be formatted for printing (A4 or Letter size)

---

## Tier Availability

| Feature | Basic (Free) | Pro ($29) | Enterprise ($99) |
|---------|--------------|-----------|------------------|
| Time tracking | ❌ | ✅ | ✅ |
| Manual time entry | ❌ | ✅ | ✅ |
| Timers | ❌ | ✅ | ✅ |
| Time reports | ❌ | ✅ | ✅ |
| Billable tracking | ❌ | ✅ | ✅ |
| Invoice generation | ❌ | ✅ | ✅ |
| CSV export | ❌ | ✅ | ✅ |
| PDF export | ❌ | ✅ | ✅ |
| Scheduled reports | ❌ | ✅ | ✅ |
| Hourly rate management | ❌ | ✅ | ✅ |
| Invoice tracking | ❌ | ✅ | ✅ |
| Team time reports | ❌ | ❌ | ✅ (manager view) |
| Time entry locking | ❌ | ❌ | ✅ |
| Audit logs | ❌ | ❌ | ✅ |

---

## Success Metrics

- **Timer Adoption:** 70% of Pro users start ≥1 timer per week
- **Time Entry Accuracy:** Average entry duration 30-120 minutes (sweet spot)
- **Invoice Generation:** 40% of teams with billable tracking generate ≥1 invoice per month
- **Time Savings:** User-reported time saved on invoicing (target: 2 hours per invoice)
- **Manual Entry Usage:** 30% of time entries are manual (not from timer)

---

## Future Enhancements (Out of Scope for Phase 2)

- Mobile timer (iOS/Android apps)
- Idle detection (auto-pause timer if no activity)
- Integration with accounting tools (QuickBooks, Xero)
- Recurring invoices (auto-generate monthly)
- Time budget tracking (alert when approaching project budget)
- Pomodoro timer mode (25-min work + 5-min break)
- Calendar integration (sync time entries to Google Calendar)
- Approval workflow for time entries (manager approval before billing)

---

## Open Questions

1. Should we allow multiple timers running simultaneously (for multitasking)?
2. What's the max duration for a single time entry (24 hours? 8 hours)?
3. How long should we keep time entry history (forever? 7 years for tax compliance)?
4. Should invoices support multiple currencies or just USD?
5. Do we need to integrate with payment gateways (Stripe) or just track payment status manually?
