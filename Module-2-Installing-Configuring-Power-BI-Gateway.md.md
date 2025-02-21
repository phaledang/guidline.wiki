
# **Module 2: Installing & Configuring Power BI Gateway**

## **Overview**
This module covers how to install, configure, and register Power BI Gateway for securely connecting Power BI Service to on-premises data sources.

---

## **1. Prerequisites**
Before installing Power BI Gateway, ensure the following:
- **Operating System:** Windows Server 2016 or later / Windows 10 or later.
- **Memory & CPU:** Minimum 8GB RAM and 4 CPU cores.
- **Network Access:** Open outbound ports **443, 5671, 9350-9354**.
- **Permissions:** Administrator access to install software.
- **Power BI Account:** Requires **Power BI Service admin** privileges.

---

## **2. Download & Install Power BI Gateway**
### **🔹 Steps to Install**
1. **Download Power BI Gateway:**  
   Go to [Power BI Gateway Download](https://www.microsoft.com/en-us/download/details.aspx?id=53127).
2. **Run the Installer:**  
   Double-click the downloaded file to start the installation.
3. **Choose Installation Mode:**
   - **On-premises Data Gateway (Standard Mode)** → Recommended for multiple users.
   - **Personal Mode** → Use for individual report development.
4. **Follow the Setup Wizard:**  
   - Accept terms & conditions.
   - Choose an **installation directory**.
   - Click **Install**.

---

## **3. Register & Configure Power BI Gateway**
### **🔹 Steps to Register the Gateway**
1. **Launch Power BI Gateway** after installation.
2. **Sign in** using your **Power BI Service** account.
3. Choose **"Register a new gateway on this computer."**
4. **Enter a Gateway Name** and set a **Recovery Key** (used for recovery/migration).
5. Click **"Configure"** to complete the setup.

---

## **4. Adding Data Sources in Power BI Service**
### **🔹 Steps to Add a Data Source**
1. **Sign in** to [Power BI Service](https://app.powerbi.com).
2. Click **Settings (⚙️) → Manage Gateways**.
3. Select the **Gateway Name** you registered.
4. Click **"Add Data Source"**.
5. Enter the **connection details**:
   - **SQL Server:** Server Name, Database Name, Authentication Type.
   - **ODBC:** Choose the pre-configured **ODBC DSN**.
   - **Oracle:** Connection String.
6. Click **"Test Connection"** and then **Save**.

---

## **5. Configuring Scheduled Refresh**
### **🔹 Steps to Enable Refresh**
1. In **Power BI Service**, go to **Datasets**.
2. Click **"Schedule Refresh"** under dataset settings.
3. Ensure the **Gateway Connection** is **Online**.
4. Set a refresh schedule (e.g., daily, hourly).
5. Click **Apply**.

---

## **6. Troubleshooting Common Issues**
| Issue | Solution |
|--------------|------------------------------------------------|
| Gateway appears **Offline** | Restart the Power BI Gateway service and check firewall settings. |
| **Invalid Credentials** error | Ensure correct username/password for the data source. |
| Unable to connect to SQL Server | Verify **SQL Server is accessible** from the Gateway server. |
| Slow data refresh | Optimize queries, use **DirectQuery** where possible. |

---

## **📌 Summary**
✅ Installed Power BI Gateway on an **on-premises server**.  
✅ Registered the gateway in **Power BI Service**.  
✅ Configured **data sources & scheduled refresh**.  
✅ Learned **troubleshooting techniques**.  

🔹 **Next Module**: [Managing Power BI Gateway & Security](./Module-3-Managing-Power-BI-Gateway.md) 🚀






















































































