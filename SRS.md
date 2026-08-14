# Software Requirements Specification (SRS)

## 1. Document Control

- Product Name: HRMS
- Document Type: Software Requirements Specification
- Version: 1.0
- Date: 2026-08-14
- Status: Initial draft

## 2. Introduction

### 2.1 Purpose

This document defines the high-level software requirements for a cloud-based Human Resource Management System (HRMS) designed primarily for Indian businesses. It provides a structured foundation for phased product planning, design, development, testing, and future module expansion.

### 2.2 Product Vision

Build a modern, scalable, multi-tenant HRMS SaaS platform that simplifies the complete employee lifecycle:

Hire -> Onboard -> Manage -> Attend -> Leave -> Pay -> Perform -> Engage -> Exit

### 2.3 Intended Audience

- Product owner
- Business stakeholders
- UI/UX designers
- Developers
- QA engineers
- DevOps and infrastructure teams
- Implementation and support teams

### 2.4 Scope

The system will support employee lifecycle operations for Indian companies, with an initial focus on simple, reliable workflows for small and growing businesses. The product will evolve module by module, beginning with HR, attendance, leave, payroll, and employee self-service, and later expanding into recruitment, performance, workflows, analytics, and AI-enabled features.

### 2.5 Initial Product Principle

The first version should focus on making HR, attendance, leave, and payroll extremely simple for organizations with approximately 20 to 200 employees, rather than attempting to match every feature of large enterprise HR suites.

## 3. Business Context

### 3.1 Target Market

- Micro businesses: 1 to 20 employees
- Small businesses: 20 to 100 employees
- Medium businesses: 100 to 1,000 employees

### 3.2 Primary Target Segment

The recommended initial target segment is Indian businesses with approximately 10 to 200 employees.

### 3.3 Product Positioning

Simple HR. Smart Payroll. One Platform.

### 3.4 Key Differentiators

- Simple onboarding and easy-to-use workflows
- Modern user experience
- Affordable SaaS pricing
- India-first payroll and compliance support
- Strong mobile and employee self-service experience
- AI-driven assistance and anomaly detection in later phases

## 4. Product Overview

### 4.1 Deployment Model

- Cloud-based SaaS
- Multi-tenant architecture
- Subscription-driven commercial model

### 4.2 Business Goals

- Acquire first 5 to 10 real companies with MVP
- Expand to 50 to 100 paying companies in commercial phase
- Grow into a full HR suite with workflow and analytics capabilities

### 4.3 Success Criteria

- Fast customer onboarding
- Reliable attendance and payroll processing
- Accurate leave and payroll calculations
- Strong user adoption for ESS
- Configurable organization structures for multiple businesses

## 5. Technology Stack

### 5.1 Frontend

- Angular 22
- TypeScript
- Angular Material for standard UI components
- Tailwind CSS for utility-first layout and custom design where needed

### 5.2 Backend

- Laravel 13
- REST API architecture
- Background job processing for payroll, notifications, imports, and document generation

### 5.3 Database

- PostgreSQL as the primary relational database

### 5.4 Cache, Queue, and Session Support

- Redis for cache
- Redis-backed queues for asynchronous processing
- Redis for session and short-lived application state where appropriate

### 5.5 Authentication and Authorization

- Laravel Sanctum or JWT-based authentication for frontend API access
- Role-based access control for application permissions

### 5.6 Storage

- S3-compatible object storage for employee documents, generated letters, and attachments

### 5.7 Mobile Application

- Flutter for future employee and manager mobile applications

### 5.8 DevOps and Deployment

- Docker for local and deployment consistency
- Nginx as web server and reverse proxy
- GitHub Actions for CI/CD pipelines

### 5.9 Monitoring and Error Tracking

- Sentry for application error monitoring and alerting

## 6. System Architecture Approach

### 6.1 Architecture Style

The product should begin as a modular monolith with clear module boundaries. This approach will reduce early infrastructure complexity while still keeping the codebase organized for future scale.

### 6.2 Recommended Architectural Direction

- Single backend codebase for business logic
- Single frontend application for admin, HR, manager, and employee web access
- Tenant-aware application design from the beginning
- Shared authentication and authorization layer across modules
- Shared audit logging and notification framework

### 6.3 Module Organization

The codebase should be organized by business modules such as:

- Organization
- Employees
- Attendance
- Leave
- Payroll
- Documents
- Reports
- SaaS Administration

Each module should maintain its own:

- Controllers or API endpoints
- Services
- Validation rules
- Database models
- Policies and permissions
- Tests

### 6.4 Integration Strategy

- Use REST APIs between frontend and backend
- Use background jobs for long-running or scheduled operations
- Use adapter-based integration design for biometric devices, messaging, accounting systems, and external identity providers

### 6.5 Scalability Direction

The initial architecture should support future extraction of selected modules into services only when justified by real scaling or integration needs. Microservices should not be the initial implementation strategy.

## 7. Development Standards

### 7.1 Coding Standards

- Use TypeScript for frontend development
- Follow Angular recommended project structure and component patterns
- Follow Laravel conventions for controllers, services, models, policies, jobs, and migrations
- Keep business logic out of UI components and out of thin controllers

### 7.2 API Standards

- Use versioned REST APIs
- Standardize request and response structures
- Use proper validation and consistent error responses
- Enforce authentication and authorization on all protected endpoints

### 7.3 Database Standards

- Use normalized schema design for transactional modules
- Add audit fields such as created by, updated by, and timestamps where required
- Design key transactional tables with tenant awareness
- Use migrations and seeders for all schema changes

### 7.4 Security Standards

- Enforce tenant isolation in every relevant module
- Encrypt sensitive data where applicable
- Store passwords securely using framework-supported hashing
- Maintain audit logs for critical business actions
- Apply least-privilege permission design

### 7.5 Testing Standards

- Write unit tests for core business rules
- Write feature or integration tests for APIs and workflows
- Prioritize test coverage for payroll, leave, attendance, and permission-sensitive modules

### 7.6 UI and UX Standards

- Keep interfaces simple and task-oriented
- Ensure responsive layouts for desktop and tablet use
- Support mobile-friendly ESS workflows
- Maintain consistent form validation, error messaging, and approval flow behavior

### 7.7 Delivery Standards

- Develop module by module
- Release stable MVP features before advanced automation or AI features
- Treat payroll accuracy, attendance correctness, and permission safety as high-priority quality areas

## 8. User Roles

The system shall support the following roles:

- Super Admin
- Company Admin
- HR Admin
- Payroll Admin
- Manager
- Employee
- Finance

## 9. High-Level Module List

The product shall support the following modules:

1. Organization Management
2. Employee Management
3. Employee Onboarding
4. Attendance Management
5. Leave Management
6. Shift and Workforce Management
7. Payroll
8. Payroll Compliance
9. Employee Self-Service (ESS)
10. Manager Self-Service
11. Recruitment / ATS
12. Performance Management
13. Expense and Reimbursement
14. Asset Management
15. HR Helpdesk
16. Documents and Letters
17. Employee Exit / Offboarding
18. Reports and Analytics
19. Notifications
20. Workflow Engine
21. AI HR Assistant
22. AI Payroll Validation
23. HR Analytics and AI Insights
24. SaaS Administration
25. Security and Role Management
26. Integrations
27. Holiday Management
28. Payslip Management

## 10. Phase-Wise Product Scope

### 7.1 Phase 1 - MVP

- Organization Management
- Employee Management
- Attendance Management
- Leave Management
- Holiday Management
- Payroll
- Payslip Management
- Employee Self-Service
- Basic Reports
- SaaS Administration

### 7.2 Phase 2 - Commercial Product

- Employee Onboarding
- Documents and Letters
- Expense and Reimbursement
- Asset Management
- Advanced Payroll
- Compliance Reports
- Notifications
- Mobile Experience
- Advanced Reports

### 7.3 Phase 3 - HR Suite

- Recruitment / ATS
- Performance Management
- Employee Exit / Offboarding
- HR Helpdesk
- Workflow Engine
- Integrations
- Advanced Analytics

### 7.4 Phase 4 - AI HRMS

- AI HR Assistant
- AI Payroll Validation
- AI Resume Screening
- AI HR Analytics
- AI Document Processing
- AI Policy Assistant
- Predictive Insights

## 11. Functional Requirements

### 8.1 Organization Management

The system shall:

- Maintain company master data
- Manage business units, branches, departments, teams, and locations
- Manage designations, grades, reporting hierarchy, and cost centres
- Support organization hierarchy mapping
- Allow authorized users to configure organization structure per tenant

### 8.2 Employee Management

The system shall:

- Maintain a central employee database
- Generate and manage employee IDs
- Store personal, contact, employment, and salary information
- Store manager, department, designation, and work location details
- Store bank details, emergency contacts, education, skills, and previous employment
- Upload and manage employee documents such as Aadhaar, PAN, passport, resume, and employment letters
- Support employee profile updates subject to role permissions

### 8.3 Employee Onboarding

The system shall:

- Support offer generation and acceptance workflows
- Collect pre-joining forms and joining documents
- Capture KYC and bank details
- Create employee records upon successful onboarding
- Assign department, manager, and initial assets
- Track onboarding checklists and orientation status
- Allow future extension for AI-assisted onboarding workflows

### 8.4 Attendance Management

The system shall:

- Record employee check-in and check-out
- Track working hours, breaks, late arrivals, early departures, and overtime
- Support attendance regularization requests
- Support weekly offs and holiday calendar mapping
- Accept attendance input from web, mobile, GPS, QR, biometric, and API sources
- Generate daily and monthly attendance reports
- Generate absenteeism, late arrival, and overtime reports

### 8.5 Leave Management

The system shall:

- Define and configure multiple leave types
- Track leave balances and accrual rules
- Allow employees to apply for leave
- Support manager approval and multi-level approval workflows
- Support leave cancellation, carry forward, and encashment
- Integrate leave calculations with holidays and payroll loss-of-pay calculations
- Provide leave calendar visibility

### 8.6 Shift and Workforce Management

The system shall:

- Create and manage shifts
- Assign shifts to employees or teams
- Support rotational, night, and weekly-off schedules
- Support shift swaps and grace periods
- Apply shift-linked attendance policies
- Track shift-based overtime rules

### 8.7 Holiday Management

The system shall:

- Maintain organization-level and location-level holiday calendars
- Allow different holiday calendars by branch or region
- Integrate holiday calendars with attendance, leave, and payroll

### 8.8 Payroll

The system shall:

- Define salary structures and salary components
- Support earnings such as basic, HRA, allowance, bonus, incentives, overtime, and reimbursements
- Support deductions such as PF, ESI, PT, TDS, loans, advances, and LOP
- Process payroll using attendance and leave inputs
- Support payroll review and approval before finalization
- Generate payroll output for payslips and bank payment workflows

### 8.9 Payroll Compliance

The system shall:

- Support India-specific statutory compliance rules
- Support PF, ESI, Professional Tax, TDS, Labour Welfare Fund, bonus, and gratuity calculations where applicable
- Generate payroll-related compliance reports
- Allow configurable compliance logic to support regulatory updates

### 8.10 Payslip Management

The system shall:

- Generate employee payslips after payroll finalization
- Allow employees to download payslips through ESS
- Maintain historical payslip records
- Restrict access to payslips based on role and employee ownership

### 8.11 Employee Self-Service (ESS)

The system shall allow employees to:

- View profile information
- Update permitted profile fields
- Check attendance and leave balances
- Apply for leave
- Download payslips and tax documents
- Submit expenses
- Raise HR requests
- Access company documents and announcements

### 8.12 Manager Self-Service

The system shall allow managers to:

- View team members and team structure
- Approve leave requests
- Approve attendance correction requests
- Approve expense requests
- Review attendance and team calendars
- Review performance data where available
- Handle employee requests routed to them

### 8.13 Recruitment / ATS

The system shall:

- Create and manage job openings
- Maintain candidate records and resume uploads
- Support application status tracking
- Schedule interviews
- Capture interview feedback and evaluation
- Manage offer workflows
- Convert selected candidates into onboarding records

### 8.14 Performance Management

The system shall:

- Define goals, KPIs, KRAs, and OKRs
- Support review cycles
- Support self-assessment and manager reviews
- Store ratings, feedback, and promotion recommendations
- Maintain performance history for each employee

### 8.15 Expense and Reimbursement

The system shall:

- Allow employees to submit expense claims
- Support categories such as travel, food, accommodation, fuel, internet, and office expenses
- Upload receipts and supporting documents
- Configure category limits and approval rules
- Support approval workflow through manager and finance
- Track reimbursement status until payment

### 8.16 Asset Management

The system shall:

- Maintain asset inventory
- Assign assets to employees
- Track assignment date, condition, and return date
- Support asset categories such as laptop, mobile, monitor, SIM, access card, and vehicle
- Support asset recovery during offboarding

### 8.17 HR Helpdesk

The system shall:

- Allow employees to raise HR or support tickets
- Support request types such as payroll, attendance, leave, IT, and policy queries
- Assign tickets to responsible staff
- Track status, ownership, comments, and resolution

### 8.18 Documents and Letters

The system shall:

- Support configurable document templates
- Generate letters such as offer, appointment, confirmation, promotion, increment, experience, relieving, and salary certificate
- Associate generated letters with employee records
- Control access to sensitive documents

### 8.19 Employee Exit / Offboarding

The system shall:

- Capture resignation requests
- Support manager approval and notice period tracking
- Track knowledge transfer and asset return
- Support full and final settlement
- Generate exit letters such as experience and relieving letters
- Mark employee lifecycle closure

### 8.20 Reports and Analytics

The system shall:

- Provide HR dashboards for headcount, new joiners, exits, attendance, leave, payroll, and attrition
- Provide department, gender, and employee cost distribution reports
- Provide management analytics for salary trends, absenteeism, overtime, and department costs
- Support date range and organization filters
- Provide exports for business reporting

### 8.21 Notifications

The system shall:

- Send email and in-app notifications
- Support push notifications in future mobile channels
- Optionally support SMS
- Support event-driven notifications such as leave approval, missing attendance, payslip generation, birthdays, anniversaries, and document expiry
- Support future WhatsApp-based notifications

### 8.22 Workflow Engine

The system shall:

- Support configurable approval workflows
- Allow workflow setup by module, condition, and role
- Support multi-step approval routing
- Support examples such as long leave requests and high-value expense requests
- Provide a framework to reduce module-specific hardcoding

### 8.23 AI HR Assistant

The system shall, in future phases:

- Answer employee questions about leave, payslips, and policies
- Answer manager questions about attendance and team exceptions
- Answer HR queries about document or compliance gaps
- Answer management queries about employee cost and business trends

### 8.24 AI Payroll Validation

The system shall, in future phases:

- Detect unusual salary changes
- Detect abnormal LOP, reimbursement, and overtime patterns
- Flag anomalies before payroll finalization
- Present alerts for payroll administrator review

### 8.25 HR Analytics and AI Insights

The system shall, in future phases:

- Identify important HR trends automatically
- Highlight attrition spikes, overtime changes, and unusual leave patterns
- Provide actionable insights to HR and management

### 8.26 SaaS Administration

The system shall:

- Manage organizations and tenant accounts
- Manage plans, subscriptions, and trials
- Manage feature access and plan-based limits
- Manage employee count, user count, storage, and usage limits
- Manage billing and support status
- Support tenant suspension and configuration

### 8.27 Security and Role Management

The system shall:

- Enforce tenant isolation
- Enforce role-based access control
- Protect sensitive information using encryption where applicable
- Store passwords securely
- Support MFA in future or advanced security phase
- Maintain audit logs
- Manage sessions securely
- Support backup, recovery, export, and deletion controls
- Secure APIs and integrations

### 8.28 Integrations

The system shall support future integrations for:

- Biometric attendance devices
- Email, SMS, and WhatsApp
- Microsoft 365 and Google Workspace
- Tally, Zoho Books, and other accounting systems
- Google login, Microsoft login, and SSO
- Bank file generation and banking integrations

## 12. User Journeys

### 9.1 Employee Lifecycle

Recruitment -> Offer -> Onboarding -> Employee Record -> Attendance -> Leave -> Payroll -> Performance -> Exit

### 9.2 Payroll Lifecycle

Attendance -> Leave -> LOP -> Salary Calculation -> Compliance Calculation -> Review -> Approval -> Payslip -> Bank Payment

### 9.3 Expense Lifecycle

Employee Submission -> Manager Approval -> Finance Approval -> Payment

### 9.4 Offboarding Lifecycle

Resignation -> Approval -> Notice Period -> Knowledge Transfer -> Asset Return -> Clearance -> Final Settlement -> Exit Letter

## 13. Non-Functional Requirements

### 10.1 Performance

- The system should provide acceptable response times for standard HR operations
- The system should support concurrent usage by multiple users within each tenant

### 10.2 Scalability

- The platform should support multi-tenant SaaS growth
- The architecture should allow addition of new modules without major redesign

### 10.3 Security

- Sensitive employee and payroll data must be protected
- Access must be restricted by role, tenant, and ownership rules
- Auditability must be maintained for critical actions

### 10.4 Availability and Reliability

- The system should support regular backups and disaster recovery planning
- Core workflows such as attendance and payroll should be reliable and recoverable

### 10.5 Maintainability

- Modules should be designed independently where practical
- Business rules should be configurable instead of hardcoded where frequent change is expected

### 10.6 Usability

- Interfaces should be simple for HR teams, managers, and employees
- ESS and common workflows should be mobile-friendly

### 10.7 Compliance

- Payroll compliance logic should be configurable to handle changing Indian statutory requirements

## 14. Assumptions and Constraints

### 11.1 Assumptions

- The primary initial market is India
- The product will be delivered in phases
- Customers will vary in structure, policy, and statutory applicability
- Payroll and approval rules will require configurable setup

### 11.2 Constraints

- Initial versions should avoid unnecessary enterprise complexity
- Enterprise-grade SSO, global payroll, and advanced analytics are out of MVP scope
- Not all future integrations and AI capabilities will be available in initial releases

## 15. Out of Scope for MVP

- Full recruitment suite
- Performance management
- HR helpdesk
- Workflow engine
- Advanced integrations
- AI assistant capabilities
- AI payroll validation
- Predictive analytics
- Enterprise SSO and deep enterprise controls

## 16. Risks and Considerations

- Payroll and compliance rules may change and require frequent updates
- Multi-tenant security and data isolation are business-critical
- Attendance sources such as biometric and GPS may need additional integration effort
- AI features should be introduced only after core transactional accuracy is stable

## 17. Recommended Development Sequence

The recommended module-by-module development order is:

1. Organization Management
2. Employee Management
3. Holiday Management
4. Attendance Management
5. Leave Management
6. Payroll
7. Payslip Management
8. Employee Self-Service
9. Basic Reports
10. SaaS Administration

## 18. Long-Term Vision

The product should evolve gradually from:

HRMS -> Payroll and Workforce Platform -> Complete Employee Lifecycle Platform -> AI-powered HR Operating System

## 19. Conclusion

This SRS establishes the foundation for building an India-first, SaaS-based HRMS platform. The delivery approach should remain phase-based and module-driven, with early emphasis on simplicity, payroll accuracy, usability, and operational reliability for small and growing businesses.
