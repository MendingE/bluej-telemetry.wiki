# BlueJ Telemetry

**COMP3607- Object-Oriented Programming II**  
University of the West Indies, St. Augustine

**Group 12**
- Avidesh Sampath
- Nirvala Ramnarine
- Joshua Samai

---

## Project Overview

BlueJ Telemetry is a Java extension for the BlueJ IDE designed to record and analyse programming activity during student coding sessions.

The extension collects events related to project and class activity, editor changes, compilation attempts, and program execution. These events are stored with timestamps and used to generate JSON telemetry data and PDF summary reports.

## Project Purpose

The purpose of this project is to provide insight into students' programming activity by collecting and analysing development-session telemetry. The collected information can help summarize coding behaviour, estimate active coding time, identify periods of inactivity, and track programming progress.

## Project Scope

The project focuses on collecting programming activity within the BlueJ IDE, storing telemetry events, analysing coding-session information, and generating reports in JSON and PDF formats. Its functionality is based on the events supported by the BlueJ Extension API and the analysis of the telemetry data collected during a session.

## Main Features

- Tracks project and class creation, modification, and deletion events.
- Records editor changes and detects periods of inactivity.
- Tracks compilation attempts, successes, failures, and warnings.
- Records supported program execution events.
- Calculates estimated active coding time and idle time.
- Exports telemetry data in JSON format.
- Generates PDF reports containing session statistics and coding progress information.

## Technologies Used
```
- Java 21
- BlueJ Extension API 6.0.1
- Apache Maven
- JUnit 5
- Jackson
- OpenPDF
- Git and GitHub
```
## Team Members and Responsibilities

- **Avidesh Sampath:** Code Implementation, Documentation
- **Nirvala Ramnarine:** Code Implementation, Documentation
- **Joshua Samai:** Code Implementation, Documentation

---

## Wiki Navigation

Use the Wiki navigation menu to access the project's design documentation, implementation details, setup instructions, testing results, and other project resources.