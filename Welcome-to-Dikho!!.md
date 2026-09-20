# 🚀 Dikho Project Documentation

Welcome to the official Wiki for **Dikho**! Yeh page project ke architecture, features, aur setup instructions ki poori jaankari deta hai. 

---

## 📖 Overview
**Dikho** ek comprehensive internal web application aur automation system hai. Iska main focus workflow ko streamline karna, automated batch downloads (jaise Purchase Orders aur Vendor Tax Invoices) manage karna, aur data schemas ko efficiently handle karna hai.

## ✨ Key Features
- ⚡ **Automated Document Retrieval:** Python scripts (`requests.Session`, `ThreadPoolExecutor`) ka use karke company POs aur vendor tax invoices ka fast aur automated batch download.
- 🗄️ **Robust Database Schema:** Vendors, sales, sales orders, aur purchase orders ke liye highly optimized database layout (including primary key constraint management).
- 📊 **Airtable Integration:** User data collection, ad campaigns, social media management, aur team productivity tracking ke liye custom web forms aur Airtable bases.
- 🤖 **Custom AI Tools:** Internal software applications aur workflows ko power karne ke liye Google AI Studio ka integration.
- 🚀 **Fast Deployment:** Cloudflare Pages aur Wrangler CLI ka use karke seamless web application deployment.

---

## 🛠️ Tech Stack
Yahan un sabhi technologies aur tools ki list hai jo Dikho project ko power karte hain:

| Category | Technologies / Tools |
| :--- | :--- |
| **Frontend / Web App** | Node.js, `npm`, Cloudflare Pages |
| **Automation Scripts** | Python, `requests.Session`, `HTTPAdapter`, `ThreadPoolExecutor` |
| **Database & Schema** | Relational DB (Salesorders, POs, Vendors) |
| **Management & CRM** | Airtable |
| **Deployment** | Wrangler CLI |

---

## 💻 Getting Started (Local Development)

Agar aap is project ko locally apne system par run karna chahte hain, toh in steps ko follow karein:

1. **Repository Clone Karein:**
   ```bash
   git clone [https://github.com/Axoineo/dikho.git](https://github.com/Axoineo/dikho.git)
   cd dikho