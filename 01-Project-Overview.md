# 01 – Project Overview
**Dina's Garments Piece-Rate Management System**
Status: DRAFT v0.2 (2026-12-15) – items marked **[TBC]** need confirmation.

## 1. Title Page
- Project: Dina's Garments Piece-Rate Management System (D-Garments System)
- Client/Owner: Dina's Garments (family business)
- Roles: Employee, Admin (Dina), Super Admin (Ken)
- Platforms: Flutter mobile app (Employees, Admin) and web portal (Super Admin)
- Backend: Supabase (Ken's own account; Ken maintains the system long-term)

## 2. Introduction and Background
Dina's Garments pays employees by the piece (some roles by the dozen). Today, output and pay are tracked **only in a paper logbook**. The workforce is about **31 people: 11 in-house and 20 outside** (outside workers include roles such as Trimmer and Folder, who are paid per dozen; more outside roles will be defined later).

## 3. Problem Statement
The paper logbook causes:
- human errors in recording and computing pay;
- disputes over output and pay;
- employees cannot see their own earnings;
- no data or facts to analyze – the admin simply trusts what employees report about their output.

## 4. Purpose and Objectives
1. Let employees record daily output per garment operation in the app (or have Admin record it for them).
2. Let Admin review and approve entries before they count toward pay.
3. Maintain a price list of garment operations; only the Super Admin can edit prices.
4. Compute pay automatically from approved output and the rates in effect when the work was done.
5. Support weekly payroll plus employee-requested early payouts.
6. Record payments (cash or GCash) for history and data.
7. Give employees visibility into their own output and earnings.
8. Give the Super Admin analytics, data monitoring, reports, and account management.
9. Work offline and sync when the internet returns.

## 5. Scope and Limitations
**In scope:** accounts and profiles, garment/operation/price list, output entry and approval, payroll and payment records, early-payout requests, analytics and reports, user administration, English + Filipino UI, offline mode.
**Out of scope for now (planned for the future):** deductions (cash advance, penalties, SSS/PhilHealth/Pag-IBIG), bonuses, additional roles beyond the final role list, sending payments through GCash/bank (system records only).
**Limitations:** some employees have no smartphone and keep using the logbook; Admin enters their output. Shared devices are possible.

## 6. Significance and Intended Benefits
Fewer errors and disputes, transparent earnings, faster payroll, and a real data history for decisions.

## 7. Key Decisions Captured
| Topic | Decision |
|-------|----------|
| Output entry | Employee enters; Admin approves. Admin can also enter/correct output (auto-approved, logged). Super Admin monitors only. |
| Outside workers | Use the app with a different interface; log input and output; a delivery boy carries work; Admin counts on delivery and her count is paid. |
| Per-dozen roles | Trimmer, Folder: paid whole dozens; Admin makes dozens from separated loose pieces. |
| Output tie | Employee + date + operation only (no order/boss reference yet). |
| Defects | Employees separate defects and never enter them. |
| Login | Updated 2026-12-16: Employees and Admin log in with their Google account registered by the Super Admin (no PIN), stay signed in until Log out; new workers send a Sign-up request. Super Admin: Gmail + strong password. |
| Payroll week | Monday to Sunday; payday Sunday; early payout pays all approved unpaid output. |
| Exports / devices | PDF and Excel; Android employees, cross-platform Flutter. |
| Payroll cycle | Weekly by default; employee may request early payout; Admin manages request dates. |
| Platforms | Employees and Admin: Flutter app. Super Admin: web portal. |
| Rates | One standard rate per operation; no skill-level or per-employee rates. Super Admin only edits prices; changes must not alter past entries. |
| Defective pieces | Not paid; separated from good pieces. |
| Deductions/bonuses | None now; future. |
| Payment | Cash or GCash by employee preference; system records payments only. |
| Language | English and Filipino. |
| Connectivity | Stable internet, but app should work offline and sync later. |
| Shared devices | Several accounts per device (log out, then log in with another Google account; recent accounts list); each phone's own screen lock protects it. |
| Backend | Supabase on Ken's account. |
| Docs | Numbered `.md` files in root. |

## 8. Definitions
| Term | Meaning |
|------|---------|
| Piece rate | Amount paid per completed piece of an operation. |
| Per-dozen rate | Rate paid per 12 pieces (used by some outside roles, e.g. Trimmer, Folder). |
| Garment / item | A product made, first item: Uniform (Polo Straight). |
| Operation (part) | One step in making a garment with its own standard price, e.g. Attach Sleeve. |
| Output entry | A record of pieces done for an operation on a date. |
| Approval | Admin confirmation that an entry counts toward pay. |
| Defective piece | A rejected piece; not paid. |
| Early payout | Employee-requested payment before the weekly payday for approved output so far. |
| In-house / Outside employee | Works at the workshop / works off-site. |
