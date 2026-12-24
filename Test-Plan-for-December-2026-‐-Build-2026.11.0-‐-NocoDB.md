### Description
This test plan outlines the approach, scope, and guidelines for managing test documentation for the **NocoDB** web application (targeting version **2026.11.0** and building upon the existing test base). Testing and documentation maintenance are handled by a single QA engineer. The primary focus is on creating the checklist and the set of test cases maintained in `.xlsx` format within the QA repository without diverting effort toward secondary modules.

---

### In Scope
* Functional and regression testing of the Formula and Rollup field components within the Table (Grid View) module (including release 2026.11.0 updates).
* Verification of Formula creation, syntax validation, mathematical/string/date/logical expressions, and automatic recalculation upon source data updates.
* Verification of Rollup field configuration over linked records (`Link to Another Record`) and aggregation functions (`SUM`, `COUNT`, `AVG`, `MIN`, `MAX`, etc.), including handling of empty/`NULL` values.
* Testing positive and negative scenarios involving data types, UI behavior, and role-based access rights (`Owner` vs. `Viewer`) for Formula and Rollup columns.
* Development of a checklist and test cases in accordance with the repository standard, with test run results recorded for build 2026.11.0.

### In Scope Module
**Table**

---

### Out of Scope
* Modules and functions not included in `In Scope Module`.
* Any paid corporate or Enterprise-only features.
* Load testing, stress testing, and localization.
* Integrations with third-party services (vaults, external databases, SSO).

---

### Setup Instructions
**Prerequisites**
- **Supported OS:** Windows 10/11 (x64) or Linux (Ubuntu / Debian-based distributions)
- **Runtime / Container Engine:** Docker Engine / Docker Desktop
- **Browser:** Latest version of Firefox, Chrome, or Edge
- **Target Application Build:** NocoDB `2026.11.0`

**Installation & Environment Deployment**

**1. Local Deployment via Docker (Manual QA & Test Debugging)**
Docker is used locally across Windows (PowerShell / Windows Terminal with Docker Desktop) and Linux (Bash) to run manual checklists, reproduce defects, and debug automated tests.

**Pull and run NocoDB (`2026.11.0`) with SQLite (Linux Bash / Windows PowerShell):**
```
docker run -d --name nocodb-2026-11-0 -v nocodb_qa_data:/usr/app/data/ -p 8080:8080 nocodb/nocodb:2026.11.0
```

**2. CI Execution (GitHub Actions)**
Automated test suites (`pytest-playwright` for UI and `newman` for Postman API collections) execute automatically in GitHub Actions against an ephemeral NocoDB `2026.11.0` container spun up during the workflow run.

**Test Data**

**Create Accounts, Projects, and Tables with such data:**

- **Accounts:**
  - **Owner:** `owner@test.qa` / `12345678` *(full access to create, edit, and delete Formula and Rollup fields)*
  - **Viewer:** `viewer@test.qa` / `12345678` *(read-only access to verify calculated Formula and Rollup values)*
- **Project / Base:**
  - `qa_formulas_rollups_base`
- **Tables:**
  - `qa_projects` *(parent table - Rollup fields and aggregated metrics)*
  - `qa_tasks` *(child table - source fields and Formula fields, linked to `qa_projects`)*

**Environment**

**Automation & API configuration:**

- **Automation Mapping (`pytest-playwright` & `newman`):**
  - Store the static test credentials and entity names directly in `.env.example` (as a template for `.env`) and in the Postman environment JSON as ready-to-use defaults for both local runs and GitHub Actions workflows.
- **Test File Naming (`pytest-playwright`):**
  - Place automated test files under `qa/autotests/` as `test_<id_test_case>_<module_name>_<app_name>.py` (e.g., `test_tc_01_sign_up_nocodb.py`) and prefix test functions with `test_`.
- **API Collection & Environment Naming (`newman`):**
  - Split exported Postman collections under `qa/api/` by module using `<module_name>_<app_name>.postman_collection.json` (e.g., `sign_up_nocodb.postman_collection.json`), organize requests inside by action folders (e.g., `owner_registration`), and manage variables via `<app_name>.postman_environment.json` (e.g., `nocodb.postman_environment.json`).

---

### Test Case Instructions

**Storage Structure in the Repository**
* **One test suite per module:** stored as a single `.xlsx` file.
* **Saving to directory and suite naming convention:** `qa/test_suites/` `TS-<Module_Name>-<App_Name>.xlsx` (e.g., `TS-Table-NocoDB.xlsx`).
* **Test case ID format:** `TC-01`, `TC-02`, etc.

**Test Case Attributes**

* **Important columns:** `ID` / `Module` / `Priority` / `Description` / `Precondition` / `Steps` / `Expected result` / `Actual result` / `Status` / `Version`
* **Priority values:** `Highest` / `High` / `Medium` / `Low`
* **Status values:** `Passed` / `Failed` / `In Progress`

**Version Handling Policy**
When a new version of NocoDB is released, reference test cases are not cloned into a new file, provided the feature logic remains unchanged; instead, a new test run is recorded in a column corresponding to the current version.

**Traceability matrix**

* **Purpose:** A static reference map linking functional requirements to their corresponding test cases across modular test suites. Used to verify test coverage and support impact analysis when feature logic changes.
* **Saving to directory and naming convention:** `qa/` `traceability_matrix-<App_Name>.xlsx` (e.g., `traceability_matrix-NocoDB.xlsx`).
* **Requirement ID format:** `REQ-01`, `REQ-02`, etc.
* **Important columns:** `ID` / `Description` / `Test case ID / Module Name` *(arranged horizontally as consecutive columns to represent test chains, e.g., `TC-01 / Sign_In`, `TC-45 / WorkSpace`)*.
* **Maintenance Policy:** The matrix serves strictly as a passive dependency map and is updated only when new test case dependencies are identified during testing or new requirements are added.

---

### Bug Reporting Instructions
**Where Bugs Are Reported**
All confirmed defects discovered during testing are logged directly in the official **NocoDB GitHub repository** (`nocodb/nocodb => Issues => New Issue => Bug Report`), rather than in this QA repository.

**Pre-Submission Checks**
1. **Reproduce twice:** Verify that the issue is consistently reproducible on a clean table/formula setup in build `2026.11.0`.
2. **Isolate the cause:** Confirm the failure is not caused by invalid formula syntax or misconfigured field types.
3. **Search for duplicates:** Search existing open and active Issues in `nocodb/nocodb` using keywords (module name, function name, error message) before creating a new ticket.

**Bug Report Template & Required Information**
When opening a bug report in the official NocoDB issue tracker (`nocodb/nocodb` => **Issues** => **Bug Report**), complete the following fields from their official form:

- **Add a title:** Add a short title containing the module name and a brief, concise description of the error: `[Module] - Brief description`  
  *(e.g., `[Table] - Rollup aggregation returns blank when linked record contains NULL values`)*.
- **Duplicate confirmation checkbox:** Check *"Please confirm that the bug report does not already exist"* after searching existing open and active Issues.
- **Steps to reproduce:** Minimal, numbered sequence of actions leading to the defect (including precondition, field types, and formula expression), ending with what actually happens.
- **Desired Behavior:** Clear and concise description of what should happen according to NocoDB documentation or expected logic, contrasted with the actual result observed.
- **Project Details:** Fill out the environment fields from the GitHub issue template using your Docker setup details (`NocoDB used as docker: true`, `NocoDB version: 2026.11.0`, `Database used in NC_DB URL: sqlite3`, `Project was created by clicking: New Project`, `Database on which spreadsheet is created: sqlite3`, `OS on which NocoDB is running: Linux (Docker container)`, plus `Node.js version` / `Database version` if applicable).
- **Attachments:** Cropped screenshot highlighting the issue, short screen recording (for UI/rendering bugs), or browser console / network logs.

**Linking Defects to Test Case**
After submitting an issue to [nocodb/nocodb](https://github.com/nocodb/nocodb/issues):
1. Set the test case status to `Failed` in the corresponding `.xlsx` test suite.
2. Record a brief, clear summary of the observed failure in the `ACTUAL RESULT` column for traceability and future retesting.