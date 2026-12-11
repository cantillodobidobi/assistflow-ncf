# AssistFlow Demo — Naga College Foundation, Inc.

A Next.js front-end prototype based on the AssistFlow Chapter 4 architecture and Chapter 5 wireframes/workflows.

## Run locally
Requirements: Node.js 18.17+ (Node.js 20 LTS recommended) and npm.

1. Extract this ZIP.
2. Open a terminal in this folder.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open http://localhost:3000.

## Demo features
- Four role-based demo workspaces: Student, Department/Office, OSA, and SASP.
- Student application submission and status viewing.
- Department requisition submission and status tracking.
- OSA application/requisition review, forwarding, return, GTC progression, and placement.
- SASP requisition decisions and applicant evaluation.
- Shared demo records persist in the browser using localStorage. Switch roles in the sidebar to view the same records.

## Important limitations
This is a front-end demo, not a production system. It has no real authentication, database, Supabase integration, file upload, or email delivery. Login/security is simulated; role switching is not access control. Required document names are demo checklist entries only. Do not enter real student personal information. GTC actions are represented in OSA's workflow; GTC is not a separate portal. Attendance/time-in/time-out is not implemented.

Chapter 4 of the project document specifies Next.js/React/Tailwind, Node.js, Supabase PostgreSQL/Storage/Authentication/RLS, and Resend. This starter uses Next.js, React, TypeScript and CSS only so the demo can run without external accounts. Supabase and email integrations can be added in a later implementation phase.

## Suggested workflow test
1. Department: create a requisition.
2. OSA: validate and forward the requisition.
3. SASP: approve or reject it.
4. Student: submit an application.
5. OSA: forward the application to SASP or GTC.
6. SASP: approve/endorse or reject the applicant.
7. OSA: record progression and assign placement.
8. Student/Department: view the updated status.

Use fictional test data only and validate institutional procedures with your adviser before any real deployment.

## Deploy to Vercel

### Option A — Deploy with GitHub (recommended)
1. Create a GitHub repository and upload the contents of this `assistflow-demo` folder.
2. Sign in to https://vercel.com and choose **Add New → Project**.
3. Import the GitHub repository.
4. Keep the framework preset as **Next.js**.
5. Keep the build command as `npm run build` and the output setting as the default.
6. Select **Deploy**. Vercel will build the app and provide a public URL.

### Option B — Deploy with the Vercel CLI
1. Install Node.js 20 LTS.
2. In this folder, run `npm install`.
3. Run `npx vercel` and follow the prompts.
4. For a production deployment, run `npx vercel --prod`.

No environment variables are required for this front-end demo.

## Before using with real students
This deployment remains a demonstration only. Browser localStorage is device/browser-specific and is not a shared database. The role switcher is not authentication or authorization. Before handling real student data, integrate Supabase (database, authentication, file storage and row-level security), enforce role permissions server-side, and configure institutional privacy, retention and security requirements. Do not enter real student personal information in this demo.
