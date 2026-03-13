
# ERP Discovery Sprint Spec Pack Demo

This repository contains a single-file interactive demo that illustrates how a structured discovery sprint can produce a developer-ready specification package for an ERP-connected web application.

The demo simulates the outcome of a focused discovery sprint designed to modernize legacy Excel-macro workflows into a dashboard-driven web application while keeping the ERP as the system of record.

The file can be hosted directly on GitHub Pages or Netlify with no dependencies.

---

## Demo Purpose

The goal of the demo is to show how a Business Analyst / Product Owner would structure discovery outputs so designers and developers can implement the system with minimal clarification.

It demonstrates:

- Page level specification structure
- Workflow definition through wireflows
- Data ownership between ERP, extension database, and integrations
- Entity mapping and key relationships
- Integration backlog prioritization
- Review process with limited SME availability
- Complete developer handoff package

---

## Architecture Concept

The discovery model assumes a three-layer architecture.

ERP System (TrulinX SQL Server)
Remains the system of record for core operational data.

Extension Database
Stores attributes not modeled in the ERP.

Integration Layer
Vendor APIs or EDI messages such as X12 846 inventory inquiry.

The demo highlights how these layers interact and how ownership rules are defined.

---

## Demo Sections

The interface contains eight navigable sections accessible through the sidebar.

### 1. Sprint Overview
Explains the objective of the discovery sprint and the expected outputs that make up the specification package.

### 2. Google Sheets Page Specs
Simulates the workbook used to define each application page. Each tab represents a module with field-level details including format, validation, source mapping, permissions, and error states.

### 3. Wireflows
Shows the primary workflows of the system. These flows combine user actions, decisions, and system responses rather than static wireframes.

### 4. Data Ownership Matrix
Defines whether each data element belongs to ERP, the extension database, or vendor API/EDI integrations. It also documents the owner, synchronization rule, and fallback behavior.

### 5. Data Dictionary and Key Mapping
Documents entities such as Item, Customer, Vendor, Location, RMA, Pricing Rules, and Vendor Stock Snapshot along with their unique identifiers and relationships.

### 6. Integration Backlog
Lists integration tasks with priorities and notes including API-based and EDI-based vendor stock visibility.

### 7. Reviewer Workflow
Shows how the discovery process works efficiently when a SQL or BI reviewer is only available for limited time.

### 8. Handoff Package
Lists the artifacts delivered at the end of the sprint including the specification workbook, wireflows, data dictionary, architecture assumptions, and walkthrough session.

---

## Running the Demo

The demo is a single HTML file and requires no build process.

Steps:

1. Open the HTML file directly in a browser.
2. Upload it to GitHub Pages.
3. Or deploy it on Netlify for sharing with clients.

---

## Intended Audience

This demo is designed for:

- Product teams planning ERP extension applications
- Developers preparing to implement workflow systems
- Designers translating business logic into UI
- Stakeholders reviewing discovery sprint outputs

---

## Discovery Deliverables Modeled in This Demo

The sprint produces a specification pack containing:

- Google Sheets page specifications
- Workflow wireflows
- Data dictionary
- Integration backlog
- ERP vs extension database ownership rules
- Developer handoff documentation

---

## Repository Structure

This repository intentionally stays minimal.

demo.html  
README.md

The HTML file contains the full interactive dashboard.

---

## Hosting the Demo

To host on GitHub Pages:

1. Push this repository to GitHub.
2. Enable GitHub Pages in repository settings.
3. Select the main branch.
4. The demo will become publicly accessible via the GitHub Pages URL.

To host on Netlify:

1. Drag and drop the repository or HTML file into Netlify.
2. The site will be deployed instantly.

---

## Author

Discovery sprint and specification structure designed to demonstrate how ERP-connected workflow systems can be documented clearly before development begins.
