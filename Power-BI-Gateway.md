# **Introduction to Power BI Gateway**

## **Overview**  
Power BI Gateway acts as a **secure bridge** that connects **on-premises data sources** to Power BI Service, Power Automate, and Power Apps. It enables **scheduled refresh, live queries, and enterprise-wide data access** while maintaining security and compliance.  

---

## **1. What is Power BI Gateway?**  
Power BI Gateway allows **Power BI Service (Cloud)** to access **on-premises** databases (SQL Server, MS Access, Oracle, etc.) securely.  

### **Why Use Power BI Gateway?**  
- 🔹 Securely connect Power BI reports to **on-prem data sources**.  
- 🔹 Enable **Scheduled Refresh** for imported datasets.  
- 🔹 Support **DirectQuery** for real-time data access.  
- 🔹 Work with **Power Automate & Power Apps** for automation.  

---

## **2. Types of Power BI Gateway**  

### **🔹 Personal Mode vs. Standard Mode**  

| Feature | **Personal Mode** | **Standard Mode (Enterprise)** |
|---------|------------------|--------------------------------|
| **Usage** | Single user only | Multiple users |
| **Best For** | Personal reports | Organization-wide deployment |
| **Data Sources** | Power BI only | Power BI, PowerApps, Power Automate |
| **Scheduled Refresh** | ✅ Yes | ✅ Yes |
| **DirectQuery Support** | ❌ No | ✅ Yes |
| **Security** | Less control | Centralized user management |

### **🔹 When to Choose?**  
- Use **Personal Mode** for **individual** report building.  
- Use **Standard Mode** for **enterprise-wide data sharing**.  

---

## **3. When to Use Power BI Gateway?**  

| Scenario | Is a Gateway Required? |
|------------|----------------------|
| **Connecting to an on-prem SQL Server** | ✅ Yes |
| **Connecting to a cloud-based data source (Azure SQL, SharePoint Online, etc.)** | ❌ No |
| **Scheduled refresh for local Excel files** | ✅ Yes |
| **DirectQuery to an on-prem Oracle database** | ✅ Yes |
| **Importing a CSV file from OneDrive** | ❌ No |
| **Using Power Automate for local data automation** | ✅ Yes |

---

## **4. Power BI Gateway Architecture**  
Power BI Gateway **securely transmits data** between on-premises databases and the cloud.

### **🔹 Key Components**  
1️⃣ **Data Source** → On-premises database (SQL Server, MS Access, Oracle, etc.)  
2️⃣ **Power BI Gateway** → Encrypts and transmits queries securely.  
3️⃣ **Power BI Service** → Processes and refreshes reports.  

### **🔹 How It Works?**  
1. Power BI Service **sends a query request** to the **gateway**.  
2. The gateway **encrypts & forwards** the request to the **on-prem data source**.  
3. The database **executes the query** and returns the result.  
4. The gateway sends the **encrypted response** back to Power BI Service.  

### **🔹 Security Features**  
- Uses **Azure Service Bus** for secure data transmission.  
- **Data remains on-premises** and is **not stored in the cloud**.  
- Supports **role-based access control** for enhanced security.  

---

## **5. Activity: Identify On-Premises Data Sources**  
🔍 **Task:** List down all the **on-premises data sources** used in your organization.  

**Example:**  
- ✅ **SQL Server** (HR & Sales database)  
- ✅ **MS Access** (Finance transactions)  
- ✅ **Oracle** (Customer & inventory management)  
- ✅ **Local Excel Files** (Budgeting & forecasting)  

### **Discussion Questions:**  
- **What type of data do these sources contain?**  
- **How frequently do you refresh the reports?**  
- **Who should have access to the data via the gateway?**  

---

## **📌 Summary**  
✅ Power BI Gateway enables **secure** access to **on-premises data** from Power BI Service.  
✅ Two types: **Personal Mode** (for single users) & **Standard Mode** (for enterprises).  
✅ Required when accessing **SQL Server, MS Access, Oracle**, and **local files**.  
✅ Uses **encrypted architecture** for **secure data transmission**.  

🔹 **Next Module**: [Installing & Configuring Power BI Gateway](./Module-2-Installing-Configuring-Power-BI-Gateway.md) 🚀  
