# Admin (Dina) Screens – Needs for the UI Draft

Written by Claude on 2026-12-19 for Ken and GPT. It is based only on `SECOND_BRAIN.md`, because the other docs are not up to date yet.
Where this note and an older doc disagree, this note (and SECOND_BRAIN.md) wins.

---

## 1. What already exists (so the admin side matches it)

**Employee side (built in the app with sample data, not connected yet):**
- Tabs: **Record Input · Your Output · History · Profile**.
- **Record Input:**
  - The employee taps Time in, then the round **+** button (Add output): Boss → Style → Operation → pieces.
  - Time out saves and locks the day.
  - A day with no output needs a reason.
- **Your Output:**
  - Shows the unpaid days, with chips **All / Recording / Recorded / Awaiting Dina**.
  - Each day opens a details pop-up with the table Operation | Pieces | Rate | Amount.
  - The round **cash** button is Request payment.
- **History:** paid payments only (10 newest, then "See all").

**Status flow of a day:**

| Status | Meaning |
|---|---|
| Recording | Timed in today, still adding output |
| Recorded | Timed out; saved and locked; not yet sent to Dina |
| Awaiting Dina | The employee pressed Request payment; Dina is reviewing |
| Paid | Dina paid the request |

**Rules Dina's screens must follow (confirmed by Ken):**
- **No fixed payday.** The employee asks to be paid whenever they want. One request contains **all** their timed-out unpaid days.
- **Only one open request per employee.** The employee **cannot cancel** it. Days they record later go into their next request.
- **Dina reviews, then pays.** There is no separate "Approved" step.
- **Dina can change a number during the review.**
  - There is **no "Corrected" status**; the day stays Awaiting Dina.
  - The change shows only in the day's details as **"Changed 30 to 28"**.
  - The employee gets a **notification** that their output was changed.
- **Always paid in full.** Dina records:
  - the paid date (automatic);
  - the method, Cash or GCash (starts from the employee's profile; Dina can change it);
  - an optional note (for example a GCash reference).
- **Everything is per piece.** The price of a line = **Boss + Style + Operation**, because each boss has its own styles, operations and rates.
- **"Rate pending":** if an operation has no price yet, the app never invents an amount. That line is left out of the total.
- **Job roles:** Sewer, Trimmer/Folder, All Around.
  - Sewer: all operations except Marking, Trim, Packing and QC.
  - Trimmer/Folder: Marking, Trim, Packing and QC only.
  - All Around: every operation.
- **Workers:** inside and outside. About 11 inside and 20 outside, roughly 31 people.
- **Who adds what:**
  - Accounts and sign-up requests are handled by the **Super Admin (Ken) in the web portal**, not by Dina.
  - New bosses, styles and prices are also added by the Super Admin (future).

---

## 2. Screens Dina needs (proposal – Ken decides)

Suggested bottom bar for Dina: **Home · Requests · Employees · Profile**. Four tabs, the same count as the employee app.

### A. Home (overview first)
- Greeting and today's date.
- **Payment requests waiting:** how many, and the total peso amount to prepare. Tapping it opens Requests.
- **Today:** who is timed in (Recording), who has timed out, and who has not timed in. Show counts plus a short list.
- **Warnings:** requests that contain "Rate pending" lines; zero-output days with a reason.
- Later: simple production numbers (pieces this week by operation or boss), because analytics for Admin was planned.

### B. Requests (list)
- Chips: **Awaiting · Paid**, each with its count. Awaiting is the default.
- Each card shows:
  - employee name, worker type (inside/outside) and job role;
  - the date sent;
  - the number of days and pieces;
  - the **total**;
  - Cash/GCash;
  - a "Rate pending" flag when it applies.
- Search by name. Awaiting is sorted **oldest first** (first come, first paid). Paid is sorted newest first, 10 then "See all".
- An empty state for each chip.

### C. Request review (one employee's request)
- **Header:**
  - name, job role and worker type;
  - payment method, with the GCash number when GCash;
  - the date sent.
- **Days list:** date, time in/out, pieces and amount.
  - Tapping a day opens its table: Operation (with Boss · Style under it) | Pieces | Rate | Amount, plus the zero-day reason when there is one.
- **Change pieces** on a line opens a pop-up:
  - shows the current number and a box for the new number;
  - Cancel on the left (red outline), Save on the right (navy);
  - afterwards the line shows "Changed 30 to 28" and the total updates.
- **Total** of the whole request, always visible. Say how many lines are "Rate pending".
- **Main action (pinned at the bottom): Mark as paid.**

### D. Mark as paid (pop-up)
- The total, big.
- Method: Cash / GCash (pre-filled from the profile; the GCash number is shown).
- Note (optional, short, with a character limit).
- Cancel on the left (red outline); **Mark as paid** on the right (navy).
- It asks first and can't be undone.

### E. Employees
- A list with a search box and filters (inside/outside, job role).
- Each row shows today's status (Not timed in / Recording / Recorded), the unpaid amount, and whether a request is waiting.
- **Employee detail:**
  - profile info (read-only; the Super Admin edits accounts);
  - their unpaid days, with the same day pop-up;
  - their open request (opens screen C);
  - their paid history.

### F. Profile
- Already exists: Dina's details, language, Change password and Log out.

---

## 3. Design rules (same as the employee app)
- **Always light mode.** Palette:
  - navy #123B5D (main buttons), teal #168C88 and gold #D99A32;
  - success #287A4B, warning #A85B00, error #B42318.
- English and Filipino. Texts must fit both.
- **Screen size and fit:**
  - Must fit a small phone at **360 x 640 dp** and the same phone sideways at **640 x 360 dp**.
  - Cards and pop-ups are at most about 420 dp wide.
  - Touch targets are at least 48 dp.
- **Buttons:**
  - One main button per screen, pinned at the bottom.
  - Round icon-only buttons need a name that shows on long press.
  - In pop-ups, **Cancel on the left (red outline) and the confirm button on the right (navy)**.
  - Destructive actions are red and always confirmed.
- **Lists:**
  - Filters are chips with counts.
  - Details open in a **pop-up** that scrolls inside, with Close at the bottom.
  - Long lists show **10 newest, then "See all"**.
- Status badges: Recording / Recorded = blue (info), Awaiting Dina = orange (pending), Paid = green (ok).
- Money is shown as ₱1,234.50. Dates look like "Sat, Dec 19".

---

## 4. Questions for Ken before the draft is final
1. **Rate pending at pay time:**
   - Can Dina pay a request that still has "Rate pending" lines, so those lines are paid later?
   - Or must the Super Admin set the price first?
2. **Dina entering output:** the old rule said Dina can enter output for an employee, for example one without a phone. Is that still wanted, and from which screen?
3. **What Dina can change:**
   - Only the number of pieces?
   - Or also a wrong boss, style or operation, deleting a line, or adding a missing line?
   - Should a change need a short reason?
4. **Sending a request back:** can Dina return a request to the employee, or decline it? So far only review and pay exist.
5. **Outside workers:** the old plan said Dina counts the pieces when the delivery boy brings them, and her count is paid. Is that this module, or a later one?
6. **After paid:** the old rule was that paid output is locked and a mistake is fixed by an adjustment in the next payment. Is that still the rule?
7. **Two admins:** several admins are allowed. Should a request show "Dina is reviewing" so that two admins don't pay it twice?
8. **Home figures:** which numbers matter most to Dina every day?
9. **Bottom bar:** are Home · Requests · Employees · Profile right?

---

## 5. Ken's answers (2026-12-19)
- **Rate pending:** Dina can't pay a request that still has "Rate pending" lines. Mark as paid stays off and shows why ("Some operations have no price yet. Ask the Super Admin to set it."). Show those lines clearly in the review.
- **What Dina can change in the review:** not only the pieces – also boss, style and operation, and she can delete a line. Each change shows in the employee's details (e.g. "Changed 30 to 28"), and the employee is notified. She can also **add a line** the employee forgot (for example 20 pieces of Hemming on that day). A "line" = one output entry in a day: Boss · Style, Operation, Pieces. So the review screen needs, per day: Edit line, Delete line (red, confirm) and **Add line** (same Boss → Style → Operation → Pieces form as the employee's Add output).
- **No separate "enter output for an employee" screen and no sending a request back.** The review is only to check the output is correct, then Dina pays.
- **Outside workers:** no Time in / Time out (they work at any time); the rest of the UI is the same. Ken will review the outside-worker screens later.
- Still open: questions 6–9 above.

## 6. Update (Ken, 2026-12-19)
- **Outside workers DO time in and time out.** Inside and outside work the same way (this replaces the answer in section 5). Today's attendance on Dina's Home counts all workers.
- Confirmed by Ken: admins may edit Paid output (payment record shows the new total + "Adjusted by [admin]"), and only the admin reviewing a request can change or pay it.

