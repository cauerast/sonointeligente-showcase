<div align="center">

# Sono Inteligente

**Administrative platform for monitoring CPAP therapy patients**

Patient records, device report review and WhatsApp reminders in one place.

![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=nodedotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

![Dashboard](pics/desktop-dashboard.png)

</div>

## Table of contents

- [About](#about)
- [Features](#features)
- [Screenshots](#screenshots)
- [Mobile version](#mobile-version)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Source code](#source-code)
- [Authors](#authors)

## About

Sono Inteligente is an administrative system built for a sleep therapy company that follows up patients using CPAP devices (treatment for sleep apnea). Before the system, the team handled everything manually: downloading usage reports from each manufacturer portal, matching them to the right patient, reviewing the numbers and sending them one by one over WhatsApp, along with filter cleaning and replacement reminders.

The platform centralizes that workflow:

1. Patients are registered with their personal data, CPAP device, mask, filter type and physician.
2. Monthly usage reports exported from the manufacturer portals (ResMed AirView, Philips Care Orchestrator and React Health Smart Live) are imported as PDFs and automatically matched to patients.
3. A staff member reviews the extracted indicators and approves the report.
4. The report and maintenance reminders are delivered to the patient through WhatsApp, with a queue, history, retries and an optional admin approval step before anything is sent.

> This project was developed for a private client as a university project. The data shown in the screenshots is fictitious.

## Features

**Patients**
- Registration with personal data, CPAP model and serial number, mask, filter type, physician and polysomnography PDF
- Search by name, phone, CPF or device serial, with filters and pagination
- Patient profile with activity timeline, documents, reports, messages and change history
- Deactivation that keeps the history and stops future automations

**Reports**
- Batch import of PDF reports from AirView, Care Orchestrator and Smart Live
- Automatic matching by CPF or CPAP serial number, with manual association as a fallback
- Duplicate detection based on file content
- Review screen with the PDF side by side with the extracted indicators (usage days, daily average, adherence, AHI, leak)
- Approval flow before the report can be sent

**Messages and WhatsApp**
- WhatsApp Business integration through the Evolution API, including QR code pairing
- Scheduled reminders for filter cleaning, filter replacement and annual maintenance
- Editable message templates with variables and a live WhatsApp preview
- Message queue with status tracking and retry of failed deliveries
- Optional approval mode: when enabled, every message waits for an administrator to approve it before it is sent

**Automations and settings**
- Overview of automation jobs, report connectors and recent runs
- Sending window, allowed weekdays and timezone
- Reminder periodicity per filter type and CPAP model mapping
- Light and dark themes

**Security**
- JWT access tokens with rotating refresh tokens stored in HttpOnly cookies
- Role based access (`ADMIN` and `STAFF`) and ABAC
- Rate limiting on authentication routes
- Private file storage for medical documents and an audit log of changes

## Screenshots

### Sign in

![Login](pics/desktop-login.png)

### Patients

| Patient list | Patient profile |
| :---: | :---: |
| ![Patients](pics/desktop-patients.png) | ![Patient profile](pics/desktop-patient-details.png) |

| New patient |
| :---: |
| ![New patient](pics/desktop-patient-form.png) |

### Reports

| Import queue | Report review |
| :---: | :---: |
| ![Reports](pics/desktop-reports.png) | ![Report review](pics/desktop-report-review.png) |

| Send preview |
| :---: |
| ![Send preview](pics/desktop-report-send.png) |

### Messages

| Message queue | Template editor |
| :---: | :---: |
| ![Messages](pics/desktop-messages.png) | ![Template editor](pics/desktop-message-template.png) |

### Automations and settings

| Automations | Reminder rules |
| :---: | :---: |
| ![Automations](pics/desktop-automations.png) | ![Reminder rules](pics/desktop-reminder-rules.png) |

## Mobile version

The interface is fully responsive. On small screens the sidebar becomes a floating tab bar, tables turn into lists and long forms are split into steps.

| Dashboard | Patients | Patient profile | New patient |
| :---: | :---: | :---: | :---: |
| <img src="pics/mobile-dashboard.png" width="200" alt="Mobile dashboard"> | <img src="pics/mobile-patients.png" width="200" alt="Mobile patients"> | <img src="pics/mobile-patient-details.png" width="200" alt="Mobile patient profile"> | <img src="pics/mobile-patient-form.png" width="200" alt="Mobile new patient"> |

| Messages | Reports | Automations | WhatsApp pairing |
| :---: | :---: | :---: | :---: |
| <img src="pics/mobile-messages.png" width="200" alt="Mobile messages"> | <img src="pics/mobile-reports.png" width="200" alt="Mobile reports"> | <img src="pics/mobile-automations.png" width="200" alt="Mobile automations"> | <img src="pics/mobile-whatsapp-connect.png" width="200" alt="Mobile WhatsApp pairing"> |

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, React Router 7, Axios |
| Backend | Node.js, Express 5, TypeScript, Prisma 7, Zod, JWT, bcryptjs |
| Database | PostgreSQL 16, S3 | 
| Integrations | Evolution API (WhatsApp Business) |
| Infrastructure | Docker Compose |

## Architecture

The backend is a REST API with a layered structure: routes validate every request with Zod DTOs, controllers handle HTTP concerns and services hold the business rules and talk to PostgreSQL through Prisma. Message sending and report processing are recorded as automation jobs, so they can be tracked, audited and retried when they fail.

The frontend is a React single page application with protected routes, an in memory access token and automatic session renewal through the refresh cookie.

## Source code

This repository is a showcase of the project. The source code is private because the system is a commercial product in use by a client.

If you are a recruiter or a company interested in the system, feel free to reach me out for a demo or access to the code.

## Authors

| [@cauerast](https://github.com/cauerast) | [@rosa7788](https://github.com/rosa7788) | [@iccarvalho](https://github.com/iccarvalho) |
| :---: | :---: | :---: |

Copyright © 2026 the authors. All rights reserved.
