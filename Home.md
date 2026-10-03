# Dikho Project Documentation

This is the official wiki page for the Dikho project. This page provides technical details regarding the project's architecture, core features, and development setup.

---

## Project Overview
Dikho is an internal web application and automation system. Its primary objective is to optimize workflows, automate batch document retrieval, and efficiently manage complex data structures.

## Core Features & Technologies

### 1. Automation & Scripting
Python scripts are used to automate the batch downloads of the company's purchase orders and vendor tax invoices. To ensure fast and efficient data retrieval in this process, `requests.Session`, `HTTPAdapter`, and `ThreadPoolExecutor` have been implemented.

### 2. Database Schema
A detailed database layout has been designed in the system for vendors, sales, sales orders, and purchase orders. To maintain data integrity, primary key constraints are strictly handled in the `salesorders` table.

### 3. CRM & Operations (Airtable)
Airtable and custom web forms have been extensively integrated for user data collection, marketing campaigns, team productivity tracking, and social media management. 

### 4. Custom Internal Tools
Google AI Studio is being used to develop custom internal software applications and workflows, enabling the easy execution of complex management tasks even without deep programming knowledge.

---

## Local Development Setup

Follow the steps below to set up the project in your local environment:

1. **Clone the Repository & Run :**
   ```bash
   git clone https://github.com/Axoineo/dikho.git
   ```
   ```bash
   cd dikho
   ```
   ```bash
   npm install
   ```
   ```bash
   npm run dev
   ```