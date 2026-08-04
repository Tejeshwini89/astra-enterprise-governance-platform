# astra-enterprise-governance-platform
Enterprise Application Quality &amp; Governance Platform built on ServiceNow.
# ASTRA

ASTRA is a ServiceNow application that I started building to understand how enterprise applications can be designed, governed, and improved throughout their lifecycle.

The idea behind ASTRA is simple: instead of managing applications with scattered spreadsheets or manual tracking, everything should be connected in a single platform where projects, applications, quality assessments, findings, and recommendations can be managed together.

This project is being developed incrementally, with each phase adding new capabilities such as automation, governance, reporting, and engineering intelligence.

---

## Why I built this

While preparing for the ServiceNow Certified Application Developer (CAD) certification, I wanted to go beyond certification and build something that reflects how ServiceNow is actually used in enterprise environments.

Rather than creating another Employee Management or Library Management application, I wanted to build something that demonstrates application design, relational data modeling, automation, security, and governance.

ASTRA is my attempt to solve a realistic enterprise problem while improving my ServiceNow development skills.

---

## Current Features

### Scoped Application

- Built using App Engine Studio
- Custom scoped application
- Role-based access (Admin and User)

### Data Model

The application currently consists of five core tables:

- Project
- Application
- Quality Scan
- Finding
- Recommendation

These tables are connected using reference relationships to represent a complete governance workflow.

```
Project
   │
   └── Application
            │
            └── Quality Scan
                     │
                     └── Finding
                              │
                              └── Recommendation
```

### Current Capabilities

- Create and manage enterprise projects
- Register applications under projects
- Record quality assessment results
- Track findings discovered during assessments
- Store recommendations for improvement
- Navigate records using related lists
- Source control integration with GitHub

---

## Technology Used

- ServiceNow App Engine Studio
- ServiceNow Studio
- Scoped Applications
- Custom Tables
- Reference Fields
- Choice Fields
- Related Lists
- Access Controls (ACLs)
- GitHub Source Control

---

## Project Status

**Current Version:** 1.0

Phase 1 has been completed.

Completed work includes:

- Application foundation
- Data model
- Table relationships
- Sample enterprise data
- Related list navigation
- GitHub integration

The next phase will focus on automation, dashboards, business rules, and application intelligence.

---

## Future Improvements

Some of the features planned for future versions include:

- Flow Designer automation
- Business Rules
- Scheduled governance jobs
- Executive dashboards
- Quality scoring
- Governance insights
- Technical debt tracking
- AI-assisted recommendations

---

## Learning Outcomes

This project has helped me gain practical experience with:

- Designing relational data models
- Working with scoped applications
- Configuring security
- Managing reference relationships
- Using ServiceNow Studio
- Integrating applications with GitHub
- Building applications using App Engine Studio

---

## Author

**Tejeshwini Walikar**

- ServiceNow Certified System Administrator (CSA)
- ServiceNow Certified Application Developer (CAD)
- B.Tech – Robotics and Artificial Intelligence

This repository is an active learning project and will continue to evolve as new features are implemented.
