# Test Plan

## 1. Objective
Validate that the Work Teaching System performs its core business workflows correctly, protects role-specific data, maintains data accuracy, and is suitable for UAT.

## 2. Test Approach
Testing follows a risk-based manual QA approach:
- Review requirements before execution.
- Design positive and negative scenarios.
- Execute functional and integration tests.
- Log defects with reproducible evidence.
- Retest fixes.
- Run regression testing on impacted workflows.
- Validate business-critical data and reports.
- Support UAT and release recommendation.

## 3. Entry Criteria
- Requirements available for review.
- Test environment available.
- Test users/roles available.
- Test data prepared.
- Build deployed and accessible.

## 4. Exit Criteria
- Critical defects: 0 open.
- High defects: resolved or formally accepted.
- Core regression suite passed.
- Requirements have traceable test coverage.
- UAT checklist completed.
- Known risks documented.

## 5. Roles
| Role | Responsibility |
|---|---|
| QA Analyst | Planning, test design, execution, defects, reporting |
| Developer | Defect investigation and fixes |
| Business/User | UAT validation |
| Coordinator/Admin | Workflow and access validation |

## 6. Risks
- Incorrect role permissions
- Duplicate/overlapping schedules
- Incorrect attendance totals
- Inaccurate reports
- Missing validation messages
- Regression after fixes

## 7. Priority
**P0:** Security/data-loss/blocking issues  
**P1:** Critical business workflow failures  
**P2:** Functional defects with workarounds  
**P3:** Cosmetic/minor issues
