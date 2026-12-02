### Description
This test plan outlines the approach, scope, and guidelines for managing test documentation for the **NocoDB** web application (targeting version **2026.11.0** and building upon the existing test base). Testing and documentation maintenance are handled by a single QA engineer. The primary focus is on create the checklist and the set of test cases maintained in `.xlsx` format within the QA repository without diverting effort toward secondary modules..

### In Scope
* Functional and regression testing of the selected module (including release `2026.11.0` updates within that module).
* Testing positive and negative scenarios involving data, the interface, and role-based access rights within the target module.
* Development of a checklist and test cases in accordance with the repository standard, with test run results recorded for build `2026.11.0`.

### In Scope Module
**Formulas & Rollups**

### Out of Scope
* Modules and functions not included in `In Scope Components`.
* Any paid corporate or Enterprise-only features.
* Load testing, stress testing, and localization.
* Integrations with third-party services (vaults, external databases, SSO).

### Setup Instructions
*(To be completed)*

### Test Case Instructions

**Storage Structure in the Repository**
* **One test suite per module:** stored as a single `.xlsx` file.
* **Suite naming convention:** `TC_<Module_Name>_<App_Name>.xlsx` (e.g., `TC_Formulas_and_Rollups_NocoDB.xlsx`).
* **Workbook sheets:** divided into the test cases themselves and a traceability matrix.
* **Test case ID format:** `TC-01`, `TC-02`, etc.

**Test Case Attributes**

* Importand columns:** `ID` / `MODULE` / `TITLE` / `PRIORITY` / `PRECONDITION` / `STEPS` / `EXPECTED RESULT` / `ACTUAL RESULT` / `STATUS` / `VERSION`
* Priority values:** `Highest` / `High` / `Medium` / `Low`
* Status values:** `Passed` / `Failed` / `In Progress`

**Version Handling Policy**
When a new version of NocoDB is released, reference test cases are not cloned into a new file, provided the feature logic remains unchanged; instead, a new test run is recorded in a column corresponding to the current version.

### Bug Reporting Instructions
When opening a bug report in the official NocoDB issue tracker (`nocodb/nocodb` => **Issues** => **Bug Report**), complete the following fields from their official form:

* **Add a title:** Concise, specific summary including the affected module  
  *(e.g., `[Formulas & Rollups] Rollup aggregation returns blank when linked record contains NULL values`)*.
* **Duplicate confirmation checkbox:** Check *"Please confirm that the bug report does not already exist"* after searching existing open and closed Issues.
* **Steps to reproduce:** Minimal, numbered sequence of actions leading to the defect (including precondition, field types, and formula expression), 
* **Desired Behavior:** Clear and concise description of what should happen according to NocoDB documentation or expected logic.
* **Project Details:** Click the `…` button next to the base in the left sidebar of NocoDB, select **Copy Base Info**, and paste the generated block directly into this field.
* **Attachments:** Cropped screenshot highlighting the issue, short screen recording (for UI/rendering bugs), or browser console / network logs.