🚗 Garage Management System

A Salesforce-based application designed to streamline daily garage operations — from appointment scheduling and vehicle servicing to billing and feedback management.

📘 Project Overview

Traditional garages rely heavily on spreadsheets and paper forms, leading to inefficiencies and data duplication.
The Garage Management System (GMS) eliminates these issues by providing a centralized, cloud-based solution built on Salesforce.

🎯 Objectives

Centralize customer and vehicle data.

Simplify appointment scheduling and tracking.

Maintain accurate service and billing records.

Automate feedback and service updates.

Implement secure access levels for users (Manager, Salesperson).

Provide real-time analytics via reports and dashboards.

🧩 System Architecture
🏗️ Entity Relationships

Customer → Vehicle — One-to-Many

Vehicle → Appointment — One-to-Many

Appointment → Service Record — One-to-One

Service Record → Billing — One-to-One

User Role → Users — One-to-Many

Each entity maintains data integrity and automation through validation rules and flows.

⚙️ Features
🔒 Validation Rules
Object	Rule	Error Message
Appointment	Appointment_Date__c < TODAY()	You cannot book an appointment in the past.
Service Record	Status__c != 'Completed' && Feedback_Rating__c != NULL	Feedback can only be entered after service completion.
🔁 Automation

Flows: Auto-create a Service Record when an Appointment is marked “Completed.”

Apex Trigger: Validates Billing entries, ensuring related Service Records exist and data is consistent.

👥 User Roles & Security
Profile	Access	Purpose
Manager	Full CRUD on all entities + report access	Oversee entire operations
Salesperson	Create/Edit Appointments, Read-only on others	Handle customer bookings and interactions

Role Hierarchy:
Manager → Salesperson

Sharing Rules:

Organization-Wide Defaults: Private

Service Records owned by Sales Team are shared with Manager role.

📊 Reports & Dashboards
Reports
Report Name	Type	Key Filters	Purpose
New Service Information	Customers with Service Records	Service Date = Last 30 Days	Tracks recent services
High-Value Customers	Customers with Billing Summaries	Billing > ₹10,000	Identify top revenue clients
Dashboards

Service Rating Trend (Line/Bar Chart): Tracks average customer satisfaction over time.

Revenue Insights: Summarizes high-value billing trends and frequent service types.

🧠 Tech Stack
Layer	Technology
Platform	Salesforce Developer (CRM Cloud)
Logic	Apex, Flows
Database	Salesforce Objects
Analytics	Salesforce Reports & Dashboards
🧑‍💻 Team
Role	Name	Email

Team Leader	Prasanna Vishal S	prasannavishal@gmail.com

Team Member	Muthu Kumaran B	muthuari789@gmail.com

Team Member	Ganeshan M	mganeshmahindra@gmail.com

Team Member	Srithar N	srithars607@gmail.com

Team ID: NM2025TMID05848
Institution: P.S.R.R College of Engineering — AI & Data Science Department
