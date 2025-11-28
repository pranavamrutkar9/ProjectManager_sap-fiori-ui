# 🎓 Student Project Manager - Fiori UI

A responsive **SAP Fiori Elements** application designed to track and manage student academic projects. Built using **SAP Business Application Studio (BAS)**, this app provides a modern "List Report" and "Object Page" interface driven dynamically by the backend.

---

## 📸 Application Screenshots

### 1. The Dashboard (List Report)
Users can view all projects, search by technology, and filter by status. The columns and filters are generated automatically from the ABAP CDS Annotations.

<img width="1919" height="863" alt="image" src="https://github.com/user-attachments/assets/d26ecbe7-5560-47bd-922e-b3196c53b5d5" />

### 2. Project Creation (Object Page)
A clean form to add new projects. The "Create" functionality communicates directly with the RAP Managed Backend.

<img width="1919" height="865" alt="image" src="https://github.com/user-attachments/assets/ae2a6599-d654-49aa-8971-cbca35a6731e" />


---

## 🚀 Key Features
* **Fiori Elements:** Utilizes the standard "List Report" floorplan for enterprise-grade consistency.
* **OData V2 Integration:** Consumes data live from the SAP BTP ABAP Backend.
* **Backend-Driven UI:** Layouts are controlled by the API, keeping frontend code minimal.
* **Responsive:** Fully optimized for Desktop, Tablet, and Mobile devices.

## 🛠️ Tech Stack
* **Framework:** SAPUI5 (Fiori Elements)
* **IDE:** SAP Business Application Studio (BAS)
* **Backend:** SAP BTP ABAP Environment
* **Deployment:** HTML5 Application Repository (Cloud Foundry)

---

## 🔗 Connected Backend
This UI relies on the custom ABAP RAP API.
* **Backend Repository:** (https://github.com/pranavamrutkar9/ProjectManager_sap-odata-api)

## ⚡ How to Run Locally
Prerequisites: Access to an SAP BTP Trial Account.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/yourusername/sap-ProjectManager-Fiori-ui.git](https://github.com/yourusername/sap-ProjectManager-Fiori-ui.git)
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    ```
3.  **Run the preview:**
    ```bash
    npm start
    ```

---
*Developed by [Your Name]*
