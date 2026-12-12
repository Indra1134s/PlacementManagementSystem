# Placement Management System Frontend

This folder contains the React frontend for the KLE Technological University placement workflow. It follows the three primary user roles in the project scope: Student, Placement Officer, and Placement Coordinator.

## Run the frontend

From this folder, install the listed packages and start Vite:

```powershell
npm install
npm run dev
```

The seven supplied CSV files in `public/data` are the initial source of student, company, drive, eligibility, application, placement-history, and notification records. Changes made in the frontend are saved in browser `localStorage`. The app does not connect to a backend, database, email service, or real authentication provider.

## Demo accounts

| Role | Email |
| --- | --- |
| Student | Use any email present in `public/data/students.csv` |
| Placement Officer | `officer@kletech.ac.in` |
| Placement Coordinator | `coordinator@kletech.ac.in` |

Any password value works in this frontend-only demo. Choose the role first. The student quick-access card uses a student email from the CSV; placement officer and coordinator use the demo emails above.

Students see opportunities that pass the branch, CGPA, and backlog checks, and can confirm their seat number and phone number in the application form. The placement officer can verify submitted details, shortlist applicants, and update selection results.
