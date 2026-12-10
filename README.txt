Sugar Tree Okinawa - Shift Management update

Files:
- index.html: updated app. Replace the existing deployed index.html with this file.
- shift_schedules.sql: run this once in Supabase SQL Editor before using the new Shift Management tab.

What was added:
- New manager-only シフト管理 tab.
- Shift entry by existing staff name, date, start/end time, break minutes, OFF status, and statutory holiday flag.
- Biweekly/custom date-range shift table.
- Per-staff salary projection using the existing hourly_rate value.
- Excel .xlsx export (uses SheetJS CDN).
- PDF/print export (opens the browser print dialog; choose Save as PDF).

Existing attendance, actual payroll, employee management, and Supabase attendance records were not intentionally changed.

Important setup:
1. Open Supabase Dashboard > SQL Editor.
2. Run shift_schedules.sql once.
3. Deploy index.html to Vercel in place of the old index.html.
4. Open Manager > シフト管理.

Projection assumptions and limitations:
- Overtime estimate: over 8 hours/day and over 40 hours/week, without double-counting daily overtime.
- Late-night premium estimate: 22:00-05:00.
- Monthly overtime over 60 hours receives the additional premium only based on shift rows loaded in the selected date range; a partial-month range may undercount the monthly threshold.
- A shift marked 法定休日 receives the 35% statutory holiday premium; the app cannot determine the employer's designated statutory holiday automatically.
- Break timing is not entered, so breaks are assumed to reduce daytime hours first when estimating night work.
- This is a planning estimate, not a legally finalized payroll calculation. Confirm workweek definition, statutory holiday designation, and applicable labor rules for your workplace.

Security note:
The current app uses a browser-side manager PIN and a Supabase publishable/anon key. The SQL policy intentionally follows that existing public client-access pattern for the new table. This does not provide server-side manager-only authorization; anyone with the app and public key may be able to access the shift table through the API. Do not store sensitive payroll data until server-side authorization is implemented.
