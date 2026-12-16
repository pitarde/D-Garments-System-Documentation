# D-Garments System Documentation — ChatGPT / Claude Handoff

## Working arrangement
- ChatGPT (GPT) drafts the front-end UI and prepares UI specifications, screen flows, and related documentation.
- Claude uses the front-end drafts as the basis for backend implementation.
- Save ChatGPT's work and handoff notes in this folder: `C:\Users\pitar\Documents\D-Garments-System-Documentation\ChatGPT notes`.
- Keep this note current so Claude can see the project status, decisions, and next steps.

## Project
**Dina’s Garments Piece-Rate Management System**

The system is intended to replace handwritten employee output records and memory-based piece-rate tracking with a cross-platform system for output entry, review, and payroll calculation.

## Confirmed decisions
- Initial roles: Super Admin Ken, Admin Dina, in-house employees, and outside employees.
- Employees enter their completed output in the mobile application.
- Dina reviews submitted output against the work completed.
- The system calculates employee earnings from recorded output. Dina reviews the calculation before payment.
- The exact rates and payment formula will be supplied during the development phase and then added to the documentation.
- Employees and Dina use mobile apps. Ken uses a desktop web portal.
- Additional features such as inventory or customer order management will be considered during development as requirements are defined.
- Current planned stack in project notes: Flutter and Supabase; backend details remain to be discussed.

## Documentation status
- Google Doc: [Dina’s Garments Piece-Rate Management System](https://docs.google.com/document/d/1cFXqO3YkXVrnt89zsinFhVavJ1ie8eTnu6b9X6KRKYs/edit)
- Existing content includes title, introduction, objectives, and initial project scope.
- Project overview format requested: Title page; Introduction and background; Problem statement; Purpose and objectives; Project scope and limitations; Significance or intended benefits; Definitions of important terms.
- The user asked to proceed with that format. Complete and arrange the sections in the Google Doc, editing only the requested documentation content.

## Front-end UI drafting status
- No UI screens or UI specification drafts have been created yet.
- Start UI drafting after completing/organizing the requested project overview, unless the user directs otherwise.

## Next steps
1. Complete the project overview sections in the linked Google Doc based on confirmed project facts; ask the user about unresolved requirements rather than inventing them.
2. Begin front-end UI drafts for the employee mobile app, Dina’s admin app, and Ken’s desktop web portal.
3. For each draft, document screen purpose, role access, key fields/actions, navigation, and any backend data needs for Claude.
4. Update this handoff note after meaningful decisions or completed drafts.
