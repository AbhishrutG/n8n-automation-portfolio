# n8n Automation Portfolio - Abhishrut Giradkar

Automation Engineer | n8n Specialist | Building production-grade workflow systems

---

## About Me

I am an Automation Engineer specializing in n8n workflow development for startups and small businesses.

I build end-to-end automation systems from lead discovery to email outreach to CRM management, all running on self-hosted infrastructure with zero monthly SaaS cost.

- Location: India (Available for Remote Work)
- Currently: Automation Engineer at GetRepaired.de, Germany (Remote)
- 15+ production workflows built and deployed
- Contact: abhishrut.giradkar13@gmail.com

---

## Featured Project - Lead Generation & Outreach System

A fully automated B2B lead generation pipeline built for a German repair services startup.

### System Architecture

```
WF6: Lead Discovery  -->  WF7: Lead Enrichment  -->  WF8: Sales Pipeline  -->  WF9: Email Outreach
Google Places API         Verify + Score Leads        Status Management         3-Template Sequence
Store in PostgreSQL        Update verified_leads        Track Progress            Auto Follow-ups
```

### What It Does

| Workflow | Description |
|----------|-------------|
| WF6 - Lead Generation | Discovers local businesses via Google Places API, filters by category, stores in PostgreSQL |
| WF7 - Lead Enrichment | Verifies leads, scores quality, enriches with business data |
| WF8 - Sales Pipeline | Manages lead status: new, contacted, interested, negotiating, onboarded |
| WF9 - Email Outreach | Sends personalized cold emails with 3-step follow-up sequence |

### Tech Stack

- n8n - Workflow orchestration (self-hosted)
- PostgreSQL - Lead database with custom schema
- Google Places API - Business discovery
- Brevo SMTP - Professional email delivery
- Hetzner Cloud - Server infrastructure
- Docker - Container deployment
- JavaScript - Custom logic in Code nodes

### Key Features

- Fully automated, runs daily at 9am CET (business hours only)
- Smart deduplication, never contacts same business twice
- 3-email follow-up sequence with automatic scheduling
- PostgreSQL pipeline tracking with status management
- Self-hosted, complete data ownership, zero SaaS cost
- Error monitoring with automatic email alerts

---

## Complete Workflow List

### Lead Generation System
- WF6 - Google Places Lead Discovery
- WF7 - Lead Enrichment and Verification
- WF8 - Sales Pipeline Manager
- WF9 - Automated Email Outreach (3-step sequence)

### Lead Capture and Nurturing
- WF1 - Webhook Lead Capture
- WF2A - Lead Nurturing Entry Point
- WF2B - Email Sequence Scheduler
- WF2C - Email Open and Click Tracking

### WhatsApp Engagement
- WF3A - WhatsApp Outbound Scheduler
- WF3B - WhatsApp Inbound Handler
- WF3C - WhatsApp 48h Reminder

### Conversion and Registration
- WF4 - Multi-step Conversion Workflow (4 subworkflows)

### Infrastructure
- Error Monitoring Workflow - Detects failures, sends alerts
- Update Notification Workflow - Server update alerts
- Health Check - Every 5 minutes uptime monitoring

---

## Technical Skills

- Workflow Design: n8n, Make (Integromat), Zapier
- Programming: JavaScript, Python
- Database: PostgreSQL, MySQL
- APIs: REST APIs, Webhooks, Google Places, Brevo
- Infrastructure: Docker, Linux, Hetzner Cloud, Nginx, SSL
- Data: SQL, Power BI, Excel, Pandas

---

## System Stats

- 15+ production workflows deployed
- 10+ hours/week manual work automated
- 3 cloud services integrated (Google, Brevo, Hetzner)
- PostgreSQL database with custom lead pipeline schema
- 99%+ workflow uptime achieved

---

## Infrastructure Setup

```
Hetzner Cloud Server (Ubuntu 24.04)
    Docker
        n8n (self-hosted)
        PostgreSQL
    Nginx (reverse proxy)
    SSL (Let's Encrypt)
    Firewall (restricted access)
    Automated daily database backups
```

---

## Available For

- Freelance n8n workflow development
- Automation consulting
- Self-hosted n8n setup and configuration
- Lead generation system setup
- API integrations and webhook workflows

---

## Contact

| Platform | Link |
|----------|------|
| Email | abhishrut.giradkar13@gmail.com |
| LinkedIn | linkedin.com/in/abhishrutgiradkar13 |
| GitHub | github.com/AbhishrutG |

---

Built with n8n - the most powerful open-source workflow automation tool
