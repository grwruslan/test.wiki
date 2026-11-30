### Description

This test plan outlines the approach, scope, and guidelines for managing test documentation for the NocoDB web application (targeting version 2026.11.0 and building upon the existing test base).
Testing and documentation maintenance are handled by a single QA engineer. The primary focus is on completing and updating the current checklist and the core set of test cases maintained in .xlsx format within the QA repository without diverting effort toward secondary modules

### In Scope

* Functional and regression testing of the selected module (or of release 2026.11.0 within that module)

* Testing positive and negative scenarios involving data, the interface, and access rights within the target module

* Development of a checklist and test cases in accordance with the repository standard, with test run results recorded for build 2026.11.0

### In Scope Components

* Formulas & Rollups

### Out of Scope

* Modules and functions not included in In Scope Components

* Any paid corporate features

* Load testing, stress testing, security testing, and localization

* Integrations with third-party services (vaults, external databases, SSO)

### Setup Instructions



### Test Case Instructions

**Storage structure in the repository**

* One test set per module = a file in .xlsx
Example of a suite naming standard: TC_Formulas_and_Rollups_NocoDB.xlsx => Test Complect/Module names/App names
Sheets within the test suite spreadsheet are divided into the test cases themselves and a traceability matrix. Test case ID: TC-01, TC-02, etc.

* Important attributes of a test case: ID/MODULE/TITLE/PRIORITY/PRECONDITION/STEPS/EXPECTED RESULT/ACTUAL RESULT/STATUS/VERSION
Priority lists: Highest/High/Medium/Low | Status lists: Passed/Failed/In Proggres

Version handling policy: When a new version of NocoDB is released, reference test cases are not cloned into a new file, provided the feature logic remains unchanged; instead, a new test run is recorded in a column corresponding to the current version

### Bug Reporting Instructions

