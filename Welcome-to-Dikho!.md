# Dikho Project Documentation

Yeh Dikho project ka official wiki page hai. Is page mein project ke architecture, core features, aur development setup ki technical details di gayi hain.

---

## Project Overview
Dikho ek internal web application aur automation system hai. Iska primary objective workflows ko optimize karna, batch document retrieval ko automate karna, aur complex data structures ko efficiently manage karna hai.

## Core Features & Technologies

### 1. Automation & Scripting
Company ke purchase orders aur vendor tax invoices ke batch downloads ko automate karne ke liye Python scripts ka upyog kiya gaya hai. Is process mein fast aur efficient data retrieval ensure karne ke liye `requests.Session`, `HTTPAdapter`, aur `ThreadPoolExecutor` ka implemention kiya gaya hai.

### 2. Database Schema
System mein vendors, sales, sales orders, aur purchase orders ke liye ek detailed database layout design kiya gaya hai. Data integrity maintain karne ke liye `salesorders` table mein primary key constraints ko strictly handle kiya jata hai.

### 3. CRM & Operations (Airtable)
User data collection, marketing campaigns, team productivity tracking, aur social media management ke liye Airtable aur custom web forms ka extensive integration kiya gaya hai. 

### 4. Custom Internal Tools
Custom internal software applications aur workflows develop karne ke liye Google AI Studio ka upyog kiya ja raha hai, jisse bina deep programming knowledge ke bhi complex management tasks easily execute kiye ja sakein.

---

## Local Development Setup

Project ko apne local environment mein setup karne ke liye nimnlikhit steps follow karein:

1. **Repository Clone Karein:**
   ```bash
   git clone [https://github.com/Axoineo/dikho.git](https://github.com/Axoineo/dikho.git)
   cd dikho