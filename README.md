# UCU Robotics and AI Chapter Website: Software Project Management

Project management documentation for the design, build and handover of an informational website for the UCU Robotics and AI Chapter, produced for the SYE3104 Software Project Management practical examination (Uganda Christian University, Advent 2026).

## Repository layout

| Folder | Contents |
|---|---|
| `report/` | LaTeX source for the project report: full report (charter, stakeholder register, WBS, schedule, budget) and the standalone Part (c) planning baseline |
| `report/drafts/` | Earlier drafts kept for reference |
| `planning/` | Editable schedule and budget workbook (`SPM_Schedule_and_Budget.xlsx`): WBS, Gantt schedule, budget and cash flow |
| `evidence/` | Dated supporting evidence, in `01_Approval`, `02_Planning`, `03_Execution` and `04_Closure`, with files named `YYYY-MM-DD_description` |

## Building the report

The LaTeX files compile with pdfLaTeX (the Overleaf default). Compile twice so the table of contents and cross-references resolve.

```
pdflatex SYE3104_Project_Report.tex
pdflatex SYE3104_Project_Report.tex
```

`Part_C_Planning_Baseline.tex` is a self-contained document and compiles the same way.

## Project summary

- **Duration:** 14 calendar days
- **Scope:** a static, mobile-responsive website of four to five pages (Home, About, Sessions, Contact/Join and an optional Gallery), with an editable upcoming-sessions section
- **Planning baseline v1.0:** 13 work packages, 31 activities, 8 milestones, 82 hours of planned effort and a budget of UGX 71,300 including a 15% contingency
- **Sponsor:** Ms. Rebekah Mugenyi, Chapter President

## Status

Planning baseline complete. Execution, risk register, communication plan, progress updates and closure documents will be added as the project proceeds.
