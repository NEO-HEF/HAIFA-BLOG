---
title: "Week Forty - REN Expands Parcel Workflows, MAT Connects Registers and Payments"
date: 2026-12-13
week: "Week Forty"
period: "December 7, 2026 - December 13, 2026"
tags:
  - post
  - neo-hef
  - history
  - week
layout: layouts/post.njk
lang: en
translationKey: neo-hef-2026-w50
permalink: /en/posts/neo-hef-2026-w50/
summary: "The holiday period is beginning, and our next regular update will arrive on January 4, 2027. Our main plan for the rest of the year is to release beta versions of UIR (Territorial Identification Register), ROB (Population Register) and SAU (Application and User Administration) for pilot testing. This week brought expanded parcel workflows in REN (Property Register), connections between registers and payments in MAT (Civil Registry), and a draft migration plan for MTZ (Warehouse Management)."
---

## Summary for Non-Technical Readers

In week forty of the NEO_HEF project, the HAIFA team continued connecting migrated functions into complete workflows. **REN (Property Register) expanded its parcel workflows with simplified parcel records, soil quality data and summary land reports.** These areas have already been compared directly with the original application, including their controls and print outputs.

**MAT (Civil Registry) progressed with connections to the basic registers and with linking administrative procedures to payments and document printing.** The individual parts need to work together correctly: a printing error, for example, must not undo a payment already recorded. Automated checks verify these connections; testing them with the actual connected systems remains a subsequent stage.

For **MTZ (Warehouse Management)**, analysis of the original program was followed by a draft implementation plan. It divides the future migration into thirty steps and is ready for approval. Alongside the modules already being migrated, the project is preparing another migration.

## What Happened

The week of December 7–13, 2026 moved REN towards more complete parcel workflows and MAT towards verification of interconnected parts of the application.

### REN Connects Simplified Parcel Records

Building on last week's lists and selections, **ten menu items for simplified parcel records** were connected. They provide access to individual parcels, comparisons with the property cadastre, parcels on an ownership sheet, lists by origin and parcel group selections.

Live comparison with the original application covered opening these workflows, their internal buttons and dialogs, and the associated reports. It also checked the situation where a cadastral area has no simplified parcel records and the corresponding menu must remain unavailable. Bugs found in the new application were fixed; the remaining differences are documented in the deviation register.

For users, the significance is that the entire path is being migrated, from selecting the records and finding a parcel to producing an output. Implementation and comparison of this part of REN are documented, while formal acceptance and migration of the whole module continue.

### REN Adds Soil Quality Data and Summary Land Reports

Another seven menu items connect parcel soil quality data, summaries for a cadastral area or district, and aggregate figures by land type. Alongside individual properties, REN is expanding its view of an area as a whole.

Here too, both applications were compared live. Rows in summary reports were compared for both cadastral areas and districts; after excluding the variable print date, the checked outputs matched. Migrating these reports matters for work that requires an overview of a larger dataset rather than the details of a single parcel.

### MAT Connects Basic Registers and Cashier Workflows

Automated checks verified the combined integration of four civil registry books and the detail view in **VIL (Document Copy and Signature Certification)** with the basic registers. The checks demonstrated that these parts use a shared connection and services for register queries. Live verification of communication with the actual registers has been handed over to the next verification stage.

Integration with Pantheon continued in VIL's cashier workflows. Integration checks followed the path from a command in the book through document creation and local recording of payment to automatic or repeat printing. They also covered write failures and cases where printing fails only after the payment has been saved.

These tests use actual application commands, but replace the external system and other inputs with test adapters. They therefore demonstrate the behaviour of the connected code; verification of the actual transfer and its effects in both systems is still to follow.

### MAT Establishes an Automated Verification Baseline for Further Integration

After the individual parts were connected, a combined run of developer and architectural tests took place. **A total of 26,907 test variants passed, none failed and 25 were not executed.** The run covered MAT as well as selected checks of shared services and related modules.

The result provides a verified baseline for further integration work. Its scope is specific: some checks requiring a live database were excluded from this run, and live application walkthroughs continue separately. This is therefore an important basis for further verification of the whole application, rather than an announcement that MAT is complete.

### MTZ Has a Draft Migration Plan

A complete draft implementation plan was created for MTZ, divided into **thirty steps**. It builds on analysis of the original source code and specifies what to migrate, in what order, and how to verify that behaviour is preserved.

The plan has undergone checks of its individual steps and their dependencies and is recorded as a draft awaiting approval. Remaining open questions have dedicated investigation tasks. This marks a move from mapping the original program to defining concrete migration work; it does not yet mean implementation of MTZ has begun.

[Back to the homepage]({{ lang | homeUrl | url }})
