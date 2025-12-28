# SAP API Endpoints Requirements
**To:** Business Analyst - Basem Nabil  
**From:** Integration Team  
**Subject:** SAP API Endpoints Needed for Amer Group Middleware  
**Date:** 2025-12-28

---

## Executive Summary

This document enumerates the SAP-side API endpoints our middleware requires for Amer Group’s dynamic ERP-Agnostic integration. Each endpoint’s purpose and expected payload structure are detailed to facilitate coordination with the SAP technical team. These endpoints are core for synchronizing customer and contract master data, units, and associated financials between SAP and other ERPs/CRMs, as described in the Integration Architecture documentation.

---

## Requested Endpoints & Required Data

### 1. **Endpoint: Get All Customers (Paginated)**

**Purpose:**  
Fetch a paginated list of all customers stored in SAP with full masterdata needed for Amer Group operations.

**Sample Request:**  
- Method: `GET`
- Example: `/api/customers?page={page}&pageSize={pageSize}`

**Expected Fields:**
```json
[
  {
    "Custcode": "100204557",
    "Natio50": "",
    "Type": "FS0001",
    "Custname": "Mr. الابيارى احمد عبدالحميد رسلان",
    "Natio": "",
    "Idtype": "28611232701654",
    "Owner": "X",
    "Telephone": "",
    "Mobile": "",
    "Address1": "ع54ش طيبه الابراهيميه -د4ش7",
    "Address2": "",
    "City": "الاسكندرية",
    "Maritalstatus": "",
    "Religion": "",
    "Birthdate": "19861123",
    "Email": "",
    "Emergencyname": "",
    "Emerygencyrelation": "",
    "Emergencynumber": "",
    "Status": "",
    "Notes": "",
    "Isactive": true,
    "BUKRS": "0212",
    "SMENR": "122721",
    "SWENR": "PWALKDEE",
    "RECNNR": "0500000000027",
    "CHANGE_DATE": null,
    "CHANGE_FROM": "0000-00-00",
    "CHANGE_TO": "0000-00-00"
  }
]
```

---

### 2. **Endpoint: Get Customer Debts**

**Purpose:**  
Retrieve all outstanding debts or dues for a specific customer (by ID), including breakdowns if available.

**Sample Request:**  
- Method: `GET`
- Example: `/api/customers/{Custcode}/debts`

**Expected Output:**  
- To be finalized; should reflect all debt items, including contract/payment context, debt value, due dates, and any penalty details if available.

---

### 3. **Endpoint: Get All Units (Paginated, All Types)**

**Purpose:**  
Fetch a paginated list of all property units (all types) managed by Amer Group, with detailed attributes for each unit.

**Sample Request:**  
- Method: `GET`
- Example: `/api/units?page={page}&pageSize={pageSize}`

**Expected Fields:**
```json
[
  {
    "Bukrs": "3200",
    "Swenr": "PMATROUH",
    "Smenr": "69103",
    "Sgenr": "69",
    "Snunr": "0001",
    "UsageType": "Apartment",
    "Xmetxt": "Porto Matrouh - Building  69 Flr 1 Apt 69103",
    "Unitprice": 879000.0,
    "Condvalidto": "",
    "Condvalidfrom": "0000-00-00",
    "Condtype": "U001",
    "Xcondtypel": "Unit Price",
    "Txt04": "P_L",
    "Txt30": "Contracted Ready",
    "Xgetxt": "",
    "Rgebzust": "00",
    "Neighborh1": "B",
    "Xzusttxt": "GENERAL",
    "Count": 1,
    "Intreno": "IM00100034445",
    "Measvalue": 48.0,
    "MeaA103": 48.0,
    "MeaA300": 1.0,
    "MeaA400": 1.0,
    "MeaA500": 1.0,
    "MeaA600": 1.0,
    "MeaA800": 1.0,
    "MeaA900": 1.0,
    "MeaA902": 1.0,
    "Xstockl": "1st floor",
    "Sgebt": "02",
    "Xgebk": "Sea View",
    "Category": "Residential for Sale",
    "Check": "",
    "ResidentUsable": 48.0,
    "ShareOfLand": 0.0,
    "ShareOfGarden": 0.0,
    "Roof": 0.0,
    "Month": "",
    "Year": "",
    "Dbear": "2023-05-24",
    "Tbear": "16:51:10",
    "Compcode": "",
    "Businessentity": "",
    "Unitno": "",
    "Lastdatefrom": "0000-00-00",
    "Lastdateto": "0000-00-00",
    "Lasttimefrom": "00:00:00",
    "Lasttimeto": "00:00:00"
  }
]
```

---

### 4. **Endpoint: Get All Customer Contracts**

**Purpose:**  
Return all contracts for each customer, with mandatory fields as per Mystro CRM integration and any additional identifiers from SAP.

**Sample Request:**  
- Method: `GET`
- Example: `/api/customers/{Custcode}/contracts`

**Fields Guidance:**  
- Refer to current contract objects exchanged with Mystro CRM for required structure (contract ID, dates, linked unit, contract type/status, customer linkage, etc.).
- Confirm required keys with the Mystro CRM documentation/team if differences exist.

---

### 5. **Endpoint: Get All Contract Details (Linked to Customers)**

**Purpose:**  
Provide detailed information about all contracts including their relationship to each customer (for aggregation, reporting, financials).

**Sample Request:**  
- Method: `GET`
- Example: `/api/contracts?withCustomerData=true&page={page}&pageSize={pageSize}`

**Fields Guidance:**  
- Review Mystro integration for contract detail fields (e.g. payment schedules, contract terms, unit mapping, payment method/data, etc).
- Data should enable joining contracts to customers and units in a single API call if feasible.

---

### 6. **Endpoint: Get All Unit Contracts History**

**Purpose:**  
Return the full history of contracts per unit, including old, current, and possibly future/pre-signed contracts, contract status (active/inactive/expired), and related events.

**Sample Request:**  
- Method: `GET`
- Example: `/api/units/{Smenr}/contracts/history`

**Fields:**  
- Unit identifier, all contracts with start/end dates, customer linkages, status, and change logs if available (ownership changes, contract status transitions).

---

## Additional Notes & Clarifications

- **Paging Parameters:** All list endpoints must support pagination (page number & size), total count in header or response.
- **Filtering/Sorting:** Add filters by key fields if SAP team can expose them (by project/BUKRS/customer/unit/type/status, etc).
- **Field Naming:** Field names as provided in the samples; adjust mapping to match SAP objects if needed but return agreed keys.
---

**Please coordinate with the SAP team to ensure these endpoints are available and returning all required fields for integration. For any questions or clarifications, contact the middleware/backend team.**
