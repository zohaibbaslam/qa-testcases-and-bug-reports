# Test Plan (Manual QA)

## 1. Objective
Validate core functionality, usability, and basic non-functional expectations for a web application:
- Authentication
- Profile management
- Search
- Basic data validation
- Error handling

## 2. In Scope
- Login / Logout
- Form validations (required fields, formats, boundary values)
- Navigation and access control (basic)
- CRUD on profile (view/edit)
- Search results correctness and empty-state handling

## 3. Out of Scope
- Full penetration testing
- Large-scale load testing
- Payment gateway certification
- Mobile-native app testing (unless stated)

## 4. Test Approach
### Test Types
- Smoke testing
- Functional testing
- Regression testing
- Negative testing
- UI validation (basic)

### Test Design Techniques
- Equivalence partitioning
- Boundary value analysis
- Decision tables (for login outcomes)
- Error guessing

## 5. Entry / Exit Criteria
### Entry
- Stable build available
- Test environment accessible
- Requirements/user stories available (or assumptions documented)

### Exit
- Smoke suite passes
- No open Critical/High severity defects
- Test execution report completed

## 6. Environment
- Browser: Chrome / Edge (latest)
- OS: Windows 10/11

## 7. Test Deliverables
- Test cases: `testcases/test-cases.csv`
- Bug reports: `bugs/bug-reports.md`
- Traceability matrix: `traceability/traceability-matrix.csv`

## 8. Risks
- Unstable environment causing false failures
- Requirement ambiguity
- Limited test data coverage

## 9. Reporting
Daily: execution status + defect summary (counts by severity)
Final: test summary with pass/fail metrics and major risks