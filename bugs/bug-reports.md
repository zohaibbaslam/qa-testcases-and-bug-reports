# Bug Reports

---

## BUG-001 — Login allows empty password submission (validation missing)

**Environment**
- OS: Windows 11
- Browser: Chrome
- Build/Version: N/A
- URL: /login

**Severity / Priority**
- Severity: High
- Priority: P1

**Precondition**
None

**Steps to Reproduce**
1. Open login page
2. Enter valid email
3. Leave password empty
4. Click Login

**Actual Result**
Login request is submitted; user sees generic error or inconsistent behavior.

**Expected Result**
Client-side validation blocks submit and shows a clear password-required message.

**Evidence**
N/A

**Notes**
Frequency: Always
Workaround: None
