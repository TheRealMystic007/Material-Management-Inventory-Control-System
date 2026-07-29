<img width="1919" height="814" alt="image" src="https://github.com/user-attachments/assets/920f80f0-54e9-4037-8d96-669092651a46" />
<img width="1919" height="745" alt="image" src="https://github.com/user-attachments/assets/1994657c-2477-4154-8491-bf4ab8056559" />
<img width="1919" height="798" alt="image" src="https://github.com/user-attachments/assets/8b485ba2-80c7-472c-bbbf-d6626cfcdba4" />


BHEL Haridwar Inventory Management System
Central Material Management & Heavy Stores Portal (Prototype)

An enterprise-grade, role-based resource planning (ERP) platform designed for **Bharat Heavy Electricals Limited (BHEL), HEEP Haridwar, India**. This system acts as a secure, audited gateway managing heavy industrial machinery assets, procurement pipelines, dynamic store vouchers, and predictive demand analytics.

---

🚀 Core Features

1. Role-Based Access Control (RBAC) Simulation
The portal features an active simulation mode with five predefined workflows to demonstrate end-to-end security and corporate hierarchy approval chains:
* **Admin (Corporate IT Cell):** Full system override, master catalog modifications, and complete audit tracking.
* **Store Manager:** Physical stock authentication, voucher validation, and digital stamping.
* **Department Approver:** Review, validation, and multi-layered cryptographic sign-offs for material allocations.
* **Employee:** Internal supply demands and electronic Store Issue Slip (SIV) submissions.
* **Supplier:** Procurement portal to access active RFQs, submit quotes, and track bid allocations.

2. Comprehensive Inventory Modules
* **Real-Time Inventory Ledgers:** Complete visibility of heavy components (e.g., Turbine Shaft Rotors, Copper Stator Windings) paired with physical location tracking (Bay/Block) and automatic "REORDER" flagging.
* **Matcode Master:** A national material registry standardizing technical specification profiles across categories like *Turbine Components, Electrical Components, Valves & Fittings, and Raw Materials*.
* **Integrated SIV Workflow:** Automates the internal logistics lifecycle: `Draft` ➔ `Authorized` ➔ `Issued & Stock Adjusted`.

3. Predictive Demand Analytics
* **Mathematical Forecasting:** Includes an advanced data visualization module utilizing **Exponential Smoothing** models. 
* **Dynamic Control:** Features an adjustable Smoothing Factor ($\alpha$) slider with interactive projection lengths up to 6 months.
* **Data Portability:** Seamless reporting capabilities with exports compliant with BHEL PDF and Excel formatting layouts.

---

🛠️ Technical Stack

* **Frontend:** React.js, Tailwind CSS / Material-UI (MUI), Recharts / Chart.js
* **Backend:** Node.js, Express.js, Python (Flask / FastAPI for processing forecasting math models)
* **Database:** MongoDB (for flexible Matcode catalog schemas) or PostgreSQL (for ACID-compliant financial/ledger transactions)
* **Security & Session Layer:** ISO 27001 Audited Layer Compliance framework, JSON Web Tokens (JWT)

---

📸 Media Showcase
For a dynamic review of the functional user journeys, role switching, and calculation engine, refer to the project file: 
📁 

https://github.com/user-attachments/assets/2373616c-6dd4-4735-953b-6d12ac1dee2d

---

🔒 Security & Privacy Notice
*This repository is a simulation prototype created for academic evaluation. All credentials, access keys, asset valuations, and connection string representations used within the demonstration database are mock values generated for testing purposes.*
