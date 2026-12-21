# 01 – Project Overview
**Dina's Garments Piece-Rate Management System**
Status: UPDATED 2026-12-21 to match the app as built and tested by Ken. Where this file and the app differ, the app is right.

> Writing convention for these files: `##` = a main heading of the Google Doc, `###` = sub-heading, `####` = small heading. Sections marked "(md only)" are not copied to the Google Doc, because the Doc already has Ken's own text there (Introduction, Objectives, Project Overview, Project Scope).

## Title Page (md only)
- Project: Dina's Garments Piece-Rate Management System (D-Garments System)
- Owner: Dina's Garments (family business). Developer and maintainer: Ken.
- Roles: Employee (inside or outside), Admin (Dina), Super Admin (Ken).
- Platforms: Android app (Flutter) for Employees and Admin; web portal (React + Vite) for the Super Admin.
- Backend: Supabase (one project, Ken's account). Web hosting: Netlify (free plan).

## Introduction and Background (md only)
Dina's Garments pays its workers by the piece. Before this system, output and pay were kept in a paper logbook only. There are about 31 workers: 11 work in the workshop (inside) and 20 work away from it (outside).

## Problem Statement
Dina's Garments recorded employee output and calculated piece-rate pay in a paper logbook only. This caused:
- human errors in recording output and computing pay;
- disputes between the admin and employees about output and pay;
- employees who could not see their own output and earnings;
- no stored data or facts to learn from; the admin had to trust what employees said about their output.

The business needs a reliable, traceable way to record work, check it, and pay for it.

## Purpose and Objectives (md only)
Ken's own Introduction and Objectives in the Google Doc are the official version. In short, the system lets employees record their daily output in an app, lets Dina check it and pay for it, keeps a price list so earnings are computed the same way every time, and gives Ken a web portal to manage accounts and (later) prices, analytics and reports.

## Scope and Limitations
### Built and tested (as of 2026-12-21)
- **Accounts and login:** worker sign-up requests, approval by the Super Admin, temporary passwords, login with Gmail and password or Google, forgot password by emailed code, profile editing, automatic log-out after 15 days unused, deactivate, reactivate and delete accounts.
- **Output recording:** time in and time out, adding output lines (style, operation, pieces), the daily record, earnings per line from the price list.
- **Payment requests:** the employee sends all recorded days to Dina whenever he wants to be paid; Dina reviews, corrects if needed, and marks the request paid (cash or GCash).
- **History and notices:** paid history, and in-app notices when Dina changes something.
- **Offline and real time:** employees can record without internet and it syncs later; screens update live.
- **Super Admin portal:** sign-in and password reset, overview counts, sign-up requests, accounts.
- **Languages and look:** English and Filipino; always light mode.
- **First catalog:** one style, Polo Straight, with 14 operations and per-piece prices; three job roles.

### Not built yet (see 04 for the planned modules)
- Portal screens to manage styles, operations and prices.
- Analytics for Dina and for Ken.
- Reports and the automatic 3-weekly Excel and PDF archive.
- Portal views of work days, payments and the audit trail.
- Screens for outside workers and Trimmer/Folder beyond the shared screens (Ken will review them later).
- Go-live work: removing testing tools, wiping test data, backups, training.

### Limitations and future work
- Pay is per piece only. There are no deductions, bonuses, hourly pay or dozens.
- The system records payments only; it does not send money by GCash or bank.
- Android only for workers and Dina (the Flutter code keeps iOS possible).
- A worker without a smartphone cannot record in the app; this case is not designed yet.
- Other features such as inventory tracking or customer order management will be considered during development and added as their requirements are defined (Ken's Open Scope Decision).

## Significance and Intended Benefits
- Fewer recording and computing errors.
- Fewer disputes, because every line, change and payment is recorded.
- Employees see their own output and earnings.
- Dina and Ken get real data to learn from.
- Workers are paid when they ask, without waiting for a fixed payday.

## Definitions of Important Terms
| Term | Meaning |
|---|---|
| Piece rate | The amount paid for each completed piece of an operation. |
| Style | A garment design that Dina's Garments makes, for example Polo Straight. |
| Operation | One step in making a style, with its own price, for example Pocket. |
| Output line | One record of an operation done in a day: style, operation and number of pieces. |
| Work day | One employee's day in the app: time in, output lines, time out. |
| Time in / Time out | The start and end of the work day, recorded by the employee. Time out locks the day. |
| Recorded | A work day that has been timed out and saved but not yet sent to Dina for payment. |
| Payment request | The employee's request to be paid. It contains all his recorded days. |
| Review | Dina checking a payment request, with the chance to correct it. |
| Paid | The request has been paid in full; Dina recorded the method and an optional note. |
| Rate pending | An operation that has no price yet. The app never invents an amount for it. |
| Job role | The group that decides which operations an employee sees: Sewer, Trimmer/Folder, All Around. |
| Inside / Outside worker | Works at the workshop / works away from it. In the app both work the same way. |
| Notice | An in-app message telling an employee that Dina changed his output. |

## Users and Roles
| Role | Platform | Main responsibilities |
|---|---|---|
| Super Admin (Ken) | Web portal | Approves sign-up requests, creates and manages accounts, resets passwords, sees the overview. Later: prices and catalog, analytics, reports, audit trail. There is exactly one Super Admin. |
| Admin (Dina) | Android app | Reviews payment requests, corrects output lines, marks requests paid, watches today's workers. Several admins are allowed. |
| Employee (inside or outside) | Android app | Times in and out, records output, sees earnings, requests payment, reads notices and paid history. |

## Key Design Decisions (final, as built)
| Topic | Decision |
|---|---|
| Login | Employees and Admin: registered Gmail with password, or Google sign-in. Super Admin: Gmail and password in the portal. No PIN. |
| Passwords | At least 12 characters, one capital letter and one special character, for everyone. New accounts get a temporary password that must be changed at first login. |
| Accounts | Workers send a sign-up request; Ken approves it. Names must be unique. Employees edit only mobile, address, payment method, GCash number and language. |
| Recording | One work day per employee per day. Style, then operation, then pieces. One line per style and operation per day. |
| Price | One price per operation of a style, the same for everyone. No boss, no skill levels. Everything per piece. |
| Pay timing | There is no fixed payday. The employee requests payment when he wants it. Dina pays the full amount. |
| Review | Dina can change, delete or add lines in a request. The employee is told. Only the reviewer can change or pay. |
| Statuses | Recording, Recorded, Awaiting Dina, Paid. |
| Offline | Employees record offline; syncing is automatic. Dina's app is view-only offline. |
| Outside workers | Same screens and same time in/out as inside workers. |
| Language and look | English and Filipino; always light mode. |
| Data | Nothing is deleted or reset; all history is kept. A full Excel and PDF archive every 3 weeks is planned. |
| Tools | Free tools only (Flutter, React, Supabase free tier, Netlify free plan). |
