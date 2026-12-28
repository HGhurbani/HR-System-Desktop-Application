<picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg"><img src=".github/assets/banner-light.svg" width="100%" alt="HR Desktop: employees, attendance, leave and salaries in Arabic"></picture>

A desktop HR app in Arabic for a small company. It keeps employees, attendance, leave and salaries in one local file, with no server to set up.

## What it covers

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Area | What it does |
| --- | --- | --- |
| <img src=".github/assets/icons/people.svg" width="22" alt=""> | **Employees** | Add, edit, search and export employee records |
| <img src=".github/assets/icons/shift.svg" width="22" alt=""> | **Attendance** | Check-in and check-out, working hours and a daily report |
| <img src=".github/assets/icons/leave.svg" width="22" alt=""> | **Leave** | Requests, approval or rejection, and leave statistics |
| <img src=".github/assets/icons/money.svg" width="22" alt=""> | **Salaries** | Basic pay, bonuses, deductions and net pay |
| <img src=".github/assets/icons/report.svg" width="22" alt=""> | **Reports** | Employee, attendance, leave and salary reports exported to CSV |
| <img src=".github/assets/icons/settings.svg" width="22" alt=""> | **Settings** | Administrator accounts and database tools |

## How a working day is recorded

<picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/flow-dark.svg"><img src=".github/assets/flow-light.svg" width="100%" alt="How a working day is recorded: check-in and check-out, hours, daily report, CSV file"></picture>

## Built with

Python 3, Tkinter and SQLite. It uses the Python standard library only.

## Run it

```bash
python main.py
```

The app creates its database on the first run, with the user `admin` and the password `admin`. Change that password in Settings before you add real data.

## Project layout

```text
main.py       sign-in window and all HR screens
database.py   database creation and upgrades
```

## Not finished yet

Printing payslips has a button but no logic behind it.

## Licence

No open-source licence. The code is published for viewing, so please ask before you reuse it.
