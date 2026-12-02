# Daily Task List

A one-page timesheet you run in your browser. Press **Start** when you begin a task and **Stop** when you finish. The date and time are stamped for you, and each session is rounded up to the next 15 minutes. At the end of the month you can download the spreadsheet, email it to your boss, or print it.

## How to use it

1. Open `index.html` in a browser (double-click it, or host it, see below).
2. In **Settings** at the bottom of the page, enter your name and your boss's email. The shift length is 8 hours unless you change it.
3. Add the jobs you plan to do to the **To-do list**, or type a task into **Start working**.
4. Press **Start**. A timer runs, and you can type *What did you do this session?* while you work.
5. Press **Stop & save**. If you didn't type anything, it asks what you did before saving.
   Pressing **Switch** on another task stops the current one and starts the next.
6. **Today's shift** shows your 8 hours as 32 blocks of 15 minutes, filling up as you go. **What I did today** lists each session.
7. Tap any entry to fix it: change the task or note, move the time up or down 15 minutes, or delete it. If you forgot to press Start, use **+ Add a missed entry**.

## Rounding

Each session is rounded **up** to the next quarter hour, with a minimum of 15 minutes:

| Time worked | Counts as |
|---|---|
| 1–15 min | 0:15 (0.25 h) |
| 16–30 min | 0:30 (0.50 h) |
| 31–45 min | 0:45 (0.75 h) |
| 46–60 min | 1:00 (1.00 h) |
| 1 h 5 min | 1:15 (1.25 h) |

## End of the month

The month sheet shows every day you worked, with daily totals against your shift and a month total. Use the arrows to go back to earlier months.

- **Download Excel**: a real `.xlsx` file with two sheets. *Timesheet* lists every session (date, task, what you did, start, end, hours) with a total for each day, the month total, and signature lines. *Daily totals* gives hours per day against your shift.
- **Email to boss**: on a phone, *Share with the spreadsheet attached* opens the share menu with the Excel file already attached, so you can pick Mail. Otherwise use *Download Excel*, then *Open new email* (the address, subject and summary are filled in) and attach the file.
- **Print**: prints a one-page timesheet with totals and signature lines. Choose *Save as PDF* in the print window to get a PDF instead.

## Where your data is kept

Everything is saved in your browser on the device you use. Nothing is sent anywhere unless you email or share it.

Clearing your browser data erases it, so use **Download backup** in Settings now and then. **Restore backup** brings it back on the same device or a new one.

## Putting it online (optional)

To open it from your phone's home screen, host the folder as a website. One way is GitHub Pages: in the repository go to **Settings → Pages**, choose this branch and the root folder, and open the address it gives you. Then use *Add to Home Screen* on your phone. (Each browser and device keeps its own copy of your data.)
