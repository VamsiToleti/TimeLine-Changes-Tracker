# 📌 Timeline Changes Tracker (Dynamics 365 / Power Apps)

## 🚀 Overview
The Timeline Changes Tracker is a custom-built solution in **Microsoft Dynamics 365 (Power Apps - Model-Driven App)** designed to automatically track and display changes made to form fields.

It provides real-time visibility into data modifications by logging updates in a **Timeline section** embedded within the form.


## 🎯 Objective
To implement an automated mechanism that:
- Tracks field-level changes during form interactions  
- Logs updates in a structured timeline  
- Enhances data transparency and auditability  


## 🛠️ Technology Stack
- **Power Apps (Model-Driven Apps)**
- **Microsoft Dataverse**
- **Dynamics 365 Forms**
- **JavaScript (Client-side scripting)**
- **Web Resources**


## ⚙️ Features
- ✅ Automatic tracking of field changes  
- ✅ Supports both **Create** and **Update** operations  
- ✅ Timeline-based visualization of changes  
- ✅ Displays modified fields dynamically  
- ✅ Seamless integration with form events  


## 🧱 Solution Architecture

### 🔹 Form Customization
- Customized entity forms in Dynamics 365  
- Added a **Timeline section** at the bottom of the form  
- Configured form events (OnLoad, OnChange)


### 🔹 Dataverse Configuration
- Created required **tables and columns** to store change data  
- Maintains structured records for:
  - Modified fields  
  - Updated values  
  - Change timestamps  

### 🔹 JavaScript Implementation
A custom JavaScript logic was developed to:
- Capture field values on user interaction  
- Compare previous and updated values  
- Identify modified fields dynamically  
- Trigger change logging

