# STIKI HR

Google Sheets is the database, Google Apps Script is the front end and back end, and GitHub Pages serves the installable app (PWA).

    Phone or PC -> GitHub Pages wrapper -> Apps Script web app -> Google Sheet

## 1. Sheet and script (about 15 minutes)
1. Create a new Google Sheet named "STIKI HR database". Do not share it with staff.
2. Open Extensions > Apps Script.
3. Replace the contents of Code.gs with `apps-script/Code.gs`.
4. Add an HTML file named `Index` and paste in `apps-script/Index.html`.
5. Choose the `setup` function and click Run. Allow the permissions.
6. Open the execution log and write down the admin ID and password. It is shown only once.

## 2. Deploy the web app
1. Deploy > New deployment > Web app.
2. Execute as: **Me**. Who has access: **Anyone**.
3. Copy the URL ending in `/exec` and open it. You should see the time clock.
4. After editing code, use Deploy > Manage deployments > Edit > New version, so the URL stays the same.

## 3. GitHub Pages
1. In `docs/index.html`, replace `PASTE_YOUR_EXEC_URL_HERE` with the `/exec` URL.
2. Create a repository and upload this folder. On the free plan it must be public.
3. Settings > Pages > Deploy from a branch > `main`, folder `/docs`.
4. Open the Pages address, then "Install app" (Chrome) or "Add to Home Screen" (iPhone).

Never put passwords, employee data or the Sheet link in the repository.

## First use
Log in as STK-001, add each employee with their own password, then test time in and time out.
To change the admin password, edit STK-001 under Employees.
If you lose it, delete the STK-001 row in the Sheet and run `setup` again.

## Included
Time clock, admin and staff logins, employees, attendance, leave requests and approval, semi-monthly payroll with payslips.

## Not included yet
Shift schedule, hiring board, 13th month pay, holiday pay, overtime, late and absence deductions, staff changing their own password.

## Limits to know
- "Anyone" access means the login page is public. Passwords are what protect the data, so make them strong.
- Staff can time in from anywhere with the link. There is no location check.
- A login lasts one hour.
- It needs internet. Nothing is recorded offline.
- Payroll figures are 2026 estimates. Have your accountant check them.
