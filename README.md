# Ghana Loan Application Portal

A deployable, independent loan-application intake website for Ghana. It stores submitted applications in SQLite and provides a password-protected administrator page.

## Important limits

- This is an independent application portal, not an official MTN website or MTN product.
- The MTN MoMo option records the applicant's preferred channel only. It does **not** initiate payments or disburse loans.
- Live MTN MoMo payments/disbursements require an authorized MTN MoMo business account, official API access/credentials, integration testing, and relevant regulatory approvals.
- Do not ask applicants for MoMo PINs, OTPs, passwords, or SMS codes.
- Before collecting real customer data, publish a privacy notice, retention policy, operator contact details, and obtain any legal/regulatory advice and approvals required for your lending business.

## Run locally

Requires Node.js 20+.

```bash
npm install
ADMIN_USER=admin ADMIN_PASSWORD='use-a-long-unique-password' npm start
```

Open `http://localhost:3000`. Admin page: `http://localhost:3000/admin`.

For local use without environment variables, the admin defaults are `admin` / `change-this-local-password`. Change them immediately; production refuses to start without explicit credentials.

## Deploy to Render

1. Create a new GitHub repository and upload the contents of this folder.
2. In Render, choose **New + → Blueprint** and connect the repository. Render reads `render.yaml`.
3. Set `ADMIN_USER` and a unique `ADMIN_PASSWORD` of at least 14 characters in the Render environment settings.
4. Deploy. The blueprint creates a persistent disk at `/var/data` so SQLite data survives restarts.
5. Visit `/` for the application form and `/admin` for administration.

## Included endpoints

- `GET /health` — health check.
- `POST /api/applications` — validate and save a new application.
- `GET /api/admin/applications` — list applications (HTTP Basic authentication).
- `PATCH /api/admin/applications/:id` — update application status (HTTP Basic authentication).

## Before going live

This starter is an application intake system, not a complete regulated lending operation. Add a reviewed privacy notice, data-protection controls and operational procedures. Consider a managed database, audit logging, backups, stronger administrator authentication, and an independent security review before production use.
