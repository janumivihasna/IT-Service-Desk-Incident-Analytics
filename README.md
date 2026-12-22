# IT Service Desk Incident Management & Analytics

## Project Overview

This project focuses on analyzing IT Service Desk incident management data using Microsoft Power BI.

The dashboard provides insights into incident trends, SLA compliance, incident priorities, resolution performance, and IT support team workloads.

## Project Objectives

- Analyze IT incident patterns and trends.
- Monitor SLA compliance and performance.
- Identify incident priorities and categories.
- Analyze incident reassignment and reopening patterns.
- Evaluate IT support team workloads.
- Support data-driven operational decisions.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel / CSV
- GitHub

## Dashboard Pages

### 1. Home
Main landing page with dashboard navigation.

### 2. Executive Overview
Provides an overview of incident KPIs, monthly incident trends, priority distribution, and incident categories.

### 3. SLA Performance
Analyzes SLA met incidents, SLA breached incidents, SLA compliance rate, and resolution performance.

### 4. Incident Analysis
Explores incident priorities, categories, states, impact, urgency, and reassignment patterns.

### 5. Team Performance
Analyzes assignment groups, team workloads, reassigned incidents, and monthly activity.

## Key Performance Indicators (KPIs)

- Total Incidents
- Resolved Incidents
- Unresolved Incidents
- Resolution Rate
- Average Resolution Time
- SLA Met Incidents
- SLA Breached Incidents
- SLA Compliance Rate
- Reopened Incidents
- Reassigned Incidents
- Total Reassignments
- Average Reassignments per Incident

## Data Preparation

Data preparation was performed using Power Query.

Key activities included:

- Handling missing values.
- Identifying and correcting data errors.
- Replacing invalid placeholder values.
- Correcting column data types.
- Validating date and numerical fields.

## Analytical Approach

DAX measures were used to calculate KPIs and analyze incident performance.

Distinct incident counting was applied where appropriate to avoid counting repeated event-log records as separate incidents.

SLA calculations were evaluated using closed incidents and the available SLA status field.

Team-level incident counts may overlap because an incident can be associated with multiple assignment groups during its lifecycle.

## Dataset

Source: Kaggle – IT Incident Log Dataset.

Please refer to the original dataset page for source details, licensing, and usage conditions.

## Project File
[Download Power BI Dashboard](ITSM_Incident_Management_Analytics.pbix)

## Dashboard Preview

### 1. Home Page
![Home Page](Home.jpg)

### 2. Executive Overview
![Executive Overview](Executive%20Overview.jpg)

### 3. SLA Performance
![SLA Performance](SLA%20Performance.jpg)

### 4. Incident Analysis
![Incident Analysis](Incident%20Analysis.jpg)

### 5. Team Performance
![Team Performance](Team%20Performance.jpg)
