---
title: "Week Thirty-Nine - ROB Completes Its Final Assessment, REN and MAT Connect More Workflows"
date: 2026-12-06
week: "Week Thirty-Nine"
period: "November 30, 2026 - December 6, 2026"
tags:
  - post
  - neo-hef
  - history
  - week
layout: layouts/post.njk
lang: en
translationKey: neo-hef-2026-w49
permalink: /en/posts/neo-hef-2026-w49/
summary: "ROB closed the open items in its final report on parity with the original application and is handing the results over for follow-up QA. REN expanded parcel lists and selections, while MAT (Civil Registry) progressed with printing and eMatrika exports. MTZ (Warehouse Management) and RUV (Budgeting) began analysing their original code in preparation for migration."
---

## Summary for Non-Technical Readers

In week thirty-nine of the NEO_HEF project, **ROB (Population Register) closed the open items in its final report on parity with the original application**. The team has documented test coverage of requirements and the results of targeted verification. This is another step towards the customer testing we discussed last week. Follow-up quality checks continue. **Beta releases of ROB, SAU (Application and User Administration) and UIR (Territorial Identification Register) for pilot testing are planned for next week.** Making these three modules available for customer testing is the commitment for the fourth quarter of 2026.

**REN (Property Register) expanded its parcel workflows from individual records to lists and selections.** Users gain more ways to find the properties they need and produce an overview or print output.

In MAT (Civil Registry), documents, printing and electronic outputs are being connected. For eMatrika exports, automated verification passed across the entire path from starting the export to creating the file and making the corresponding database changes. Live comparisons of some workflows with the original application are still awaiting the quality assurance team.

**MTZ (Warehouse Management) and RUV (Budgeting)** also entered migration preparation. Both modules began analysis of their original code to map their functions, rules and dependencies as a basis for planning the migration.

## What Happened

The week of November 30–December 6, 2026 illustrates several concurrent stages of the HAIFA team's work on the NEO_HEF project. ROB consolidated its migration results into a final assessment. REN and MAT continued connecting migrated functions into the workflows users need, from opening an agenda to producing an output. MTZ and RUV began preparation by analysing their original code.

### ROB Closes the Open Items in Its Final Report

At the end of November, a final report comparing ROB with the original application was produced. The repeat assessment on December 2 records the closure of all four previously open items. The final step of the implementation plan is marked as complete.

Checks verified that requirements recorded in the plan have traceable tests and that the register of deviations corresponds to their test coverage. The application built without errors, and targeted suites verified, among other things, application startup and the handling of separate copies of the test database. For module acceptance, the key is that results are linked to specific requirements and documented measurements.

**The closure of the report has a clearly defined scope.** Some results from user interface walkthroughs come from earlier runs and predate the latest application changes. The report explicitly distinguishes these results, and follow-up QA work includes updating tests and further verification. This milestone therefore does not, by itself, announce the start of customer testing or production use.

### REN Adds Lists and More Detailed Parcel Selections

Following last week's core property records, parcel lists were connected to the application menu. Nine menu entries provide access to parcel lists by group and number, as well as overviews of houses, structures and garages. These paths were compared live in the new and original applications against a test database, including related actions and outputs within the scope of the task.

Further work focused on standard and advanced parcel selections. Selection dialogs, saved conditions, sorting and result views with associated reports were added. The aim is to let users prepare an overview for a specific query and continue from the results to a detail screen or printing.

The scope of verification differs between components. The lists already have documented live walkthroughs; targeted tests are ready for the new advanced selection result windows, with live verification to follow in the next step. REN is expanding its usable workflows while migration of the entire module continues.

### MAT Connects Document Printing and Electronic Outputs

Verification of civil registry document printing continued after integration into the application. Targeted tests check report selection, data transfer, previews, cancellation and error scenarios for four register books and duplicate documents. For Word outputs, they also cover storage location selection and the connection to issued-document records. Operational comparison using Word, Crystal Reports and the original application has been handed over to QA.

For eMatrika, all **24 export integration test cases passed**. The tests followed the path from the button through book selection and file creation to validation of the file structure and recording the export version in the database. They covered four books across three export stages, as well as empty selections, cancellation and selected error scenarios.

This demonstrates that important parts of the export are connected. Live interaction on screen and a complete comparison of outputs with the original application remain separate checks. Verifying these complete paths is essential to MAT's progress: the correct result must be produced both within individual functions and during everyday user workflows.

### MTZ and RUV Begin Analysing Their Original Code

**MTZ (Warehouse Management) and RUV (Budgeting)** began the *code-dissection* phase: a systematic analysis of the original source code. Its purpose is to describe the applications' actual behaviour, including the functions they offer, how they work with data and which other parts of the system they depend on.

This analysis provides the basis for the migration plan and subsequent verification of parity between the new and original applications. Both modules are at the start of migration preparation; this phase maps what needs to be preserved and migrated.

[Back to the homepage]({{ lang | homeUrl | url }})
