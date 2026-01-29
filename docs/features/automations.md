# Feature PRD: Automations

**Version:** 1.0
**Last Updated:** January 30, 2026
**Status:** Draft
**Phase:** Phase 2 - Power Features (Months 4-6)

---

## Overview

Automation engine eliminates repetitive manual work by creating rules that trigger actions automatically. Teams can move tasks, assign work, send notifications, and update fields based on conditions, saving hours of manual coordination each week.

**Landing Page Promise:**
> "Save time by automating repetitive tasks. Create rules to move tasks, assign owners, or send notifications."

**Key Capabilities:**
- Visual rule builder (no coding required)
- Trigger conditions (when X happens)
- Conditional logic (if Y is true)
- Actions (then do Z)
- Pre-built automation templates
- Automation history and debugging
- Quota limits to prevent runaway automations

---

## User Stories

### Story 1: Create Simple Automation Rule
**As a** team lead
**I want to** create a rule that assigns high-priority tasks to me automatically
**So that** I don't miss critical issues

**Acceptance Criteria:**
- User can create automation rule via visual builder
- Trigger: task priority changed to "High"
- Action: assign to me
- Rule activates immediately after saving
- Rule can be toggled on/off without deleting

---

### Story 2: Multi-Condition Automation
**As a** project manager
**I want to** create a rule that moves tasks to "Done" when marked complete AND approved
**So that** tasks follow our approval workflow automatically

**Acceptance Criteria:**
- Support multiple conditions (AND/OR logic)
- Trigger: task status changed
- Conditions: status = "Complete" AND custom field "Approved" = "Yes"
- Action: move to "Done" status
- Rule shows preview of matching tasks before activating

---

### Story 3: Scheduled Automations
**As a** operations manager
**I want to** create recurring tasks every Monday for weekly standups
**So that** I don't have to manually create them each week

**Acceptance Criteria:**
- Trigger: scheduled (daily, weekly, monthly)
- Conditions: time-based (every Monday at 9 AM)
- Action: create task with template
- Scheduled automations show next run time
- Can skip or run manually

---

### Story 4: Notification Automations
**As a** team member
**I want to** receive Slack notification when assigned to urgent tasks
**So that** I can respond immediately

**Acceptance Criteria:**
- Trigger: task assigned to me
- Condition: priority = "Urgent"
- Action: send Slack message to me
- Slack message includes task title and link
- User can customize notification text

---

### Story 5: Use Automation Templates
**As a** new user
**I want to** choose from pre-built automation templates
**So that** I don't have to build common workflows from scratch

**Acceptance Criteria:**
- Library of 10+ templates (auto-assign, status sync, reminders)
- Template preview shows trigger, conditions, actions
- One-click to enable template
- Template customizable after enabling
- Templates tagged by category (workflow, notifications, assignments)

---

### Story 6: Debug Failed Automations
**As a** admin
**I want to** view history of automation runs and see why some failed
**So that** I can fix rules that aren't working correctly

**Acceptance Criteria:**
- Automation history shows: timestamp, trigger task, status (success/failed)
- Failed automations show error message
- Click on history entry shows full execution log
- Retry failed automation manually
- Disable automation if it fails 3+ times consecutively

---

## Acceptance Criteria (Comprehensive)

### Rule Builder UI
1. "Create Automation" button on project page
2. Visual rule builder with 3 sections: Trigger, Conditions, Actions
3. Trigger dropdown: task created, task updated, task completed, task assigned, field changed, scheduled
4. Condition builder: field dropdown, operator (equals, contains, greater than), value input
5. Multiple conditions with AND/OR toggle
6. Action dropdown: assign to, move to status, add tag, set priority, send notification, create subtask
7. Multiple actions per rule (executed in order)
8. Rule name (required) and description (optional)
9. Active/inactive toggle
10. "Test Rule" button (shows matching tasks without executing)

### Trigger Types
11. Task Created: when new task added to project
12. Task Updated: when any field changes (or specific field)
13. Task Completed: when task marked as done
14. Task Assigned: when assignee changes
15. Field Changed: when specific field updated (e.g., priority changed)
16. Due Date Approaching: X days before due date
17. Task Overdue: past due date
18. Scheduled: daily/weekly/monthly at specific time

### Conditions
19. Field comparisons: equals, not equals, contains, starts with, ends with
20. Numeric comparisons: >, <, ≥, ≤, between
21. Date comparisons: is, is after, is before, is within (next X days)
22. Status checks: is "To Do", is "In Progress", is "Done"
23. Assignment checks: assigned to me, assigned to anyone, unassigned
24. Tag checks: has tag "urgent", does not have tag
25. Custom field checks (all field types supported)
26. Advanced: regular expressions, "changed from X to Y"

### Actions
27. Assign to: user dropdown or "rule creator" or "task reporter"
28. Move to status: status dropdown
29. Set priority: priority dropdown
30. Add tag(s): tag input (multiple)
31. Remove tag(s): tag input (multiple)
32. Set due date: date picker or relative ("+7 days from today")
33. Set custom field: field + value
34. Create subtask: task template
35. Add comment: text with variable substitution ({task.title}, {user.name})
36. Send notification: email, Slack, in-app
37. Trigger webhook: HTTP POST to external URL

### Automation Templates
38. Template library page with search and categories
39. Template categories: Workflow, Assignments, Notifications, Recurring Tasks
40. Built-in templates: Auto-assign high priority, Notify on overdue, Weekly standup creation
41. Template preview shows full rule configuration
42. Enable template with one click (copies rule to project)
43. User can modify template after enabling
44. Community templates (user-submitted, curated)

### Automation Management
45. Automation list page shows all rules for project
46. Toggle active/inactive without deleting
47. Edit automation (updates existing rule)
48. Delete automation with confirmation
49. Duplicate automation (copy and modify)
50. Automation permissions: only project admins can create/edit/delete

### Execution & History
51. Automations run asynchronously (background jobs)
52. Execution logs stored for 90 days
53. History page shows: rule name, trigger task, timestamp, status, execution time
54. Filter history by: rule, status (success/failed), date range
55. Failed executions show error message and stack trace
56. Manual retry button for failed executions
57. Automatic disable after 5 consecutive failures (with notification to creator)

### Quotas & Limits
58. Free tier: 0 automations (feature not available)
59. Pro tier: 25 automation rules per project
60. Enterprise tier: unlimited automation rules
61. Rate limit: max 1,000 executions per hour per project
62. Action limit: max 10 actions per rule
63. Quota exceeded error shows upgrade prompt

---

## Edge Cases

### Edge Case 1: Infinite Loop Detection
**Scenario:** Rule A updates field X, triggering Rule B which updates field X, triggering Rule A again

**Handling:**
- Track rule execution chain (rule A → rule B → rule A)
- Detect cycle after 3 iterations
- Stop execution and mark as failed: "Infinite loop detected"
- Notify automation creator to fix rules
- Disable both rules automatically

---

### Edge Case 2: Failed Action Rollback
**Scenario:** Rule has 5 actions, action 3 fails (e.g., user to assign doesn't exist)

**Handling:**
- Actions 1 and 2 are already committed (cannot rollback)
- Action 3 fails, log error
- Actions 4 and 5 are skipped
- Execution marked as "Partially Failed"
- Show which action failed in history
- Option to fix and retry from failed action

---

### Edge Case 3: Webhook Timeout
**Scenario:** Webhook action calls external URL that doesn't respond

**Handling:**
- Timeout after 10 seconds
- Retry 3 times with exponential backoff
- If all retries fail, mark action as failed
- Continue with remaining actions (don't block)
- Log error: "Webhook timeout: https://example.com/hook"

---

### Edge Case 4: Quota Exceeded
**Scenario:** Project hits 1,000 executions per hour limit

**Handling:**
- Queue executions beyond limit
- Show warning in UI: "Automation quota exceeded, executions queued"
- Process queued executions in next hour
- If queue > 10,000, drop oldest executions
- Notify project admin to review automations

---

### Edge Case 5: Scheduled Automation Missed
**Scenario:** Server downtime causes scheduled automation to miss execution time

**Handling:**
- Track last successful execution timestamp
- On server restart, check for missed executions
- Execute missed automations up to 24 hours old
- If > 24 hours old, skip and log warning
- Notify automation creator of missed execution

---

### Edge Case 6: Deleted User in Assignment Action
**Scenario:** Automation tries to assign task to user who was deleted

**Handling:**
- Validation before execution: check user exists and has project access
- If user deleted, action fails gracefully
- Log error: "User 'john@example.com' no longer exists"
- Leave task unassigned (don't pick random user)
- Suggest editing automation to use active user

---

### Edge Case 7: Concurrent Automation Executions
**Scenario:** Two rules trigger on same task update, both try to change assignee

**Handling:**
- Execute rules in order of creation (older first)
- Use database transactions to prevent conflicts
- If conflict detected, retry with exponential backoff
- Final state reflects last executed rule
- Log both executions in history

---

## Dependencies

### Internal Dependencies
- **Task Management:** Automations act on tasks and fields
- **Permissions System:** Automations respect user permissions
- **Activity Log:** Track automation executions for audit

### External Dependencies
- **Job Queue:** Bull or BullMQ for async execution
- **Cron Scheduler:** node-cron or Agenda for scheduled automations
- **Webhook Client:** Axios for HTTP requests to external URLs
- **Notification Services:** Email (SendGrid), Slack (Slack API), in-app

### Technical Constraints
- Automations must execute asynchronously (don't block user actions)
- Infinite loop detection required (prevent runaway rules)
- Quota enforcement to prevent abuse
- Execution logs stored for compliance and debugging

---

## Tier Availability

| Feature | Basic (Free) | Pro ($29) | Enterprise ($99) |
|---------|--------------|-----------|------------------|
| Automations | ❌ | ✅ | ✅ |
| Rules per project | 0 | 25 | Unlimited |
| Trigger types | - | All | All |
| Condition types | - | All | All |
| Action types | - | All except webhooks | All |
| Automation templates | - | ✅ | ✅ |
| Scheduled automations | - | ✅ | ✅ |
| Execution history | - | 30 days | 90 days |
| Webhook actions | - | ❌ | ✅ |
| Advanced logic (regex) | - | ❌ | ✅ |
| API automation management | - | ❌ | ✅ |

---

## Success Metrics

- **Automation Adoption:** 70% of Pro teams create ≥1 automation rule
- **Average Rules per Team:** 5-10 active automations
- **Execution Success Rate:** >95% of executions succeed
- **Time Savings:** User-reported time saved on manual work (target: 5+ hours per week)
- **Template Usage:** 60% of automations created from templates (not from scratch)

---

## Future Enhancements (Out of Scope for Phase 2)

- AI-suggested automations (learn from patterns)
- Branching logic (if-else, switch-case)
- Sub-automations (call another automation as action)
- Approval workflows (require human approval before action)
- Time delays (wait X hours before next action)
- Variable storage (store values across executions)
- Integration with Zapier/IFTTT
- Visual flowchart editor (instead of list-based builder)
- A/B testing automations (test multiple versions)
- Automation marketplace (buy/sell templates)

---

## Open Questions

1. Should automations run on every task update or only specific field changes?
2. How do we handle automations when tasks are bulk-updated (100+ at once)?
3. Should we allow custom JavaScript code for advanced users?
4. Do we need approval workflows before automations execute?
5. Should execution history be exportable for compliance audits?
