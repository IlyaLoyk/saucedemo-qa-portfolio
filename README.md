# SauceDemo QA Portfolio: Manual UI Testing

Manual testing of [Swag Labs](https://www.saucedemo.com/), a demo e-commerce web application.
The project covers the full manual testing flow: checklist, test cases, test execution, defect reporting in Jira and a test summary report.

> Language of the test artifacts: Russian.

## At a glance

| | |
|---|---|
| **Test object** | Swag Labs web store (saucedemo.com) |
| **Modules covered** | Authorization, Catalog (images, sorting), Cart, Navigation (logout), Checkout |
| **Test accounts** | `standard_user`, `problem_user` (full runs), `locked_out_user` (login only) |
| **Test design techniques** | Equivalence Partitioning, Boundary Value Analysis (255 / 256 characters), checklists |
| **Environment** | Windows 11, Google Chrome 157.0.8103.52 |
| **Tools** | Jira (Scrum project), Excel |

## Results

| Artifact | Volume | Outcome |
|---|---|---|
| Checklist | 19 checks × 2 users = 38 runs | 26 Pass / 9 Fail / 3 Blocked |
| Test cases | 20 test cases × 2 users = 40 runs | 27 Pass / 9 Fail / 4 Blocked |
| Defects | 8 reported in Jira | 1 Critical, 4 Major, 3 Minor |

## Defects found

The Jira project is private, so every issue is exported to [`bugs/jira-export`](bugs/jira-export) and the screenshots are in [`bugs/screenshots`](bugs/screenshots).

| Key | User | Summary | Severity |
|---|---|---|---|
| SCRUM-7 | `problem_user` | All products in the catalog show the same dog image | Major |
| SCRUM-8 | `problem_user` | Sorting "Price (high to low)" does not work | Major |
| SCRUM-9 | `problem_user` | Last Name field cannot be filled on Checkout (input overwrites First Name) | Critical |
| SCRUM-10 | `standard_user` | Checkout accepts whitespace-only values in required fields | Minor |
| SCRUM-11 | `standard_user` | Checkout accepts digits and special characters in name fields and special characters in Zip/Postal Code | Minor |
| SCRUM-12 | `standard_user` | Checkout accepts 256+ characters in text fields | Minor |
| SCRUM-13 | `problem_user` | Sorting "Price (low to high)" does not work | Major |
| SCRUM-14 | `problem_user` | Sorting "Name (Z to A)" does not work | Major |

## Methodology notes

- SauceDemo has no written requirements. Where the expected result is not obvious (whitespace-only input, special characters, 255 / 256 characters), it is based on common form validation practice and is marked as such in the documents.
- Checkout validation checks (C-3, C-4, C-5) under `problem_user` are marked **Blocked**, because the Last Name field defect (SCRUM-9) prevents running them.

## Scope and limitations

Not covered in this project:

- accounts `error_user`, `visual_user`, `performance_glitch_user`; `locked_out_user` is checked only on login
- cross-browser and mobile testing, accessibility
- API testing and test automation

## Repository structure

```
saucedemo-qa-portfolio/
├── README.md
├── docs/
│   ├── QA_Portfolio_SauceDemo.xlsx    # checklist, test cases, bug report, summary
│   └── Test_Summary_Report.pdf
└── bugs/
    ├── screenshots/                   # evidence for each defect
    └── jira-export/                   # PDF export of SCRUM-7 ... SCRUM-14
```

## How to read the workbook

| Sheet | Content |
|---|---|
| `CheckList` | 19 high-level checks with results for `standard_user` and `problem_user` and linked defect keys |
| `Test Cases` | 20 detailed test cases: preconditions, steps, test data, expected result, status per user, Bug ID |
| `Bug Report` | 8 defects with steps to reproduce, actual / expected result, severity, priority, environment, attachment |
| `Test Summary Report` | Run statistics per user, defect statistics, conclusion |

## Author

Loyk Ilya · [LinkedIn link] · loykilyaw@gmail.com
