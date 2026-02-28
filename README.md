# Dental Case Management System

A full-stack case management platform built for a dental clinic specializing in orthodontic aligners. The system manages the complete lifecycle of patient cases — from initial submission by the treating doctor through fabrication, quality review, and final delivery — replacing a manual process that relied on email chains and spreadsheets.

This was a full-cycle client project delivered independently, covering architecture, development, infrastructure, and deployment.

---

## The Problem

The clinic's existing workflow had no central system. Doctors submitted case requests by email, staff tracked progress manually, and patients had no visibility into where their case stood. Files like X-rays and 3D models were shared through generic file storage with no access control. The client needed a platform that could formalize the workflow, enforce access boundaries between roles, and send automatic notifications at each stage.

---

## What I Built

### 7-stage case workflow
Each patient case moves through a defined sequence of states: Draft, Submitted, In Review, In Fabrication, Quality Check, Ready for Pickup, and Delivered. Transitions between stages are controlled — a case cannot skip stages or move backwards without the appropriate role taking action. The workflow logic is enforced server-side, not just in the UI.

### Multi-tenant role-based access control
Three distinct roles with different capabilities: doctors manage their own cases and patients, superadmins oversee the full operation and can intervene at any stage, and patients have read-only visibility into their own case status. Permissions are checked at the API level on every request.

### Secure file storage
X-rays and 3D STL model files are stored in Supabase Storage with access controlled through short-lived presigned URLs. Files are never exposed through public URLs. Each URL expires after a set window, so even a leaked link cannot be used indefinitely.

### 3D model viewer
Doctors and staff can preview STL files directly in the browser using a Three.js viewer. This eliminated the need to download files and open them in external software during case review.

### Real-time updates
Case status changes are pushed to connected clients via WebSockets so staff and doctors see updates without refreshing the page. This was particularly useful for the quality check stage where multiple staff members work simultaneously.

### Multi-channel notifications
The system sends automated notifications through two channels: email via Resend for formal communications like case approvals and delivery confirmations, and WhatsApp via CallMeBot for quick status updates that the client's staff and patients already preferred over email.

### Compliance audit logging
Every state transition, file access, and permission change is logged with a timestamp, the acting user, and the affected record. The log is append-only and surfaced in the admin panel for review. This was a requirement from the client for internal accountability.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React, TypeScript, Tailwind CSS |
| 3D Viewer | Three.js |
| Backend | Next.js API Routes |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth with custom RBAC |
| File Storage | Supabase Storage (presigned URLs) |
| Real-time | Supabase Realtime (WebSockets) |
| Cache / Queue | Redis |
| Email | Resend |
| WhatsApp | CallMeBot API |
| Infrastructure | Docker |

---

## Architecture Decisions Worth Noting

**Server-enforced workflow transitions** — Allowing the UI to drive state transitions would mean a motivated user could manipulate requests to skip stages. All transition logic lives in the API, with the UI reflecting state rather than controlling it.

**Presigned URLs over public buckets** — Medical files require access control that persists beyond the session. Short-lived presigned URLs mean access is granted per-request, per-user, and expires automatically without any cleanup job.

**Redis for session and queue management** — Used to handle concurrent access patterns during the fabrication and QC stages, where multiple staff members may be working the same queue simultaneously. Prevents race conditions in state transitions.

**Dual notification channels** — Email alone had low engagement from patients and field staff based on the client's prior experience. WhatsApp notifications increased response rates significantly. Keeping both channels in the same notification service made it easy to add or remove channels per user preference.

---

## Notes

This project is presented as a portfolio piece. The client name, patient data, and production credentials are not included in this repository. All file examples and demo data are synthetic.
