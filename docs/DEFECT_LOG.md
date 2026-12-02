# Defect Log

## Summary

| Metric | Value |
|---|---:|
| Total sample defects | 4 |
| Critical | 0 |
| High | 2 |
| Medium | 1 |
| Low | 1 |
| Open | 2 |
| Closed | 1 |
| Retest | 1 |

## Defects

| ID | Module | Summary | Severity | Priority | Status |
|---|---|---|---|---|---|
| BUG-001 | Scheduling | Overlapping schedules accepted for same teacher | High | P1 | Open |
| BUG-002 | Reports | Date filter includes records outside selected range | High | P1 | Open |
| BUG-003 | Assignments | Missing validation when title is blank | Low | P3 | Closed |
| BUG-004 | Attendance | Total does not refresh immediately after save | Medium | P2 | Retest |

## BUG-001 Example

**Title:** System accepts overlapping schedules for the same teacher

**Steps**
1. Log in as Coordinator.
2. Create a schedule for Teacher A at 10:00 AM.
3. Create another schedule for Teacher A at 10:00 AM.
4. Save the second schedule.

**Expected:** The system blocks the conflict and displays a clear validation message.

**Actual:** The second schedule is accepted.

**Severity:** High  
**Priority:** P1  
**Status:** Open

**Suggested fix:** Add server-side conflict validation before saving and return a user-friendly message.
