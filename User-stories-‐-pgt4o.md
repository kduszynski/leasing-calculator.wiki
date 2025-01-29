I have analyzed the **LeasingCalculation.js** file and the overall project structure. Below are the **user stories** based on the logic in the **LeasingCalculation.js** file, following the structured format we discussed.

---

## **User Stories for Leasing Calculation Logic**

### **1️⃣ Calculate Total Net Leasing Cost**
**Title:** Calculate the total net cost of a lease.  
**User Story:**  
> _As a user, I want to calculate the total net cost of my lease so that I can understand the full expense without VAT._  
**Acceptance Criteria:**  
✅ The system should compute the total net cost using the formula:  
&nbsp;&nbsp;&nbsp;&nbsp;`Net Cost = Initial Payment + (Instalment Value × Tenors) + End Value - Net Amount`  
✅ The total cost should be displayed as a monetary value.  
✅ The calculation should be updated in real-time when input values change.  

---

### **2️⃣ Calculate Total Gross Leasing Cost**
**Title:** Calculate the total gross cost of a lease.  
**User Story:**  
> _As a user, I want to calculate the total gross cost of my lease so that I can see the total amount including VAT._  
**Acceptance Criteria:**  
✅ The system should compute the total gross cost using the formula:  
&nbsp;&nbsp;&nbsp;&nbsp;`Gross Cost = Gross Initial Payment + (Gross Instalment Value × Tenors) + Gross End Value - Gross Amount`  
✅ The calculation should account for the selected VAT rate.  
✅ The displayed amount should always be rounded to two decimal places.  

---

### **3️⃣ Calculate Gross Values Based on VAT Rate**
**Title:** Convert net values to gross values using VAT rate.  
**User Story:**  
> _As a user, I want the system to automatically calculate gross values when I enter net amounts so that I don’t have to manually compute VAT._  
**Acceptance Criteria:**  
✅ The system should apply the formula:  
&nbsp;&nbsp;&nbsp;&nbsp;`Gross Value = Net Value × (1 + VAT Rate / 100)`  
✅ The following fields should be updated dynamically:  
&nbsp;&nbsp;&nbsp;&nbsp;- Gross Amount  
&nbsp;&nbsp;&nbsp;&nbsp;- Gross Initial Payment  
&nbsp;&nbsp;&nbsp;&nbsp;- Gross End Value  
&nbsp;&nbsp;&nbsp;&nbsp;- Gross Monthly Instalment  
✅ If the VAT rate is modified, all gross values should recalculate immediately.  

---

### **4️⃣ Calculate RRSO (Real Annual Percentage Rate)**
**Title:** Compute the effective interest rate (RRSO).  
**User Story:**  
> _As a user, I want to calculate the RRSO (Real Annual Percentage Rate) so that I can compare different leasing offers effectively._  
**Acceptance Criteria:**  
✅ The system should compute RRSO using the formula:  
&nbsp;&nbsp;&nbsp;&nbsp;`RRSO = (Net Cost / Net Amount) × 100`  
✅ The RRSO percentage should be displayed with two decimal places.  
✅ If input values change, the RRSO should be recalculated dynamically.  

---

### **5️⃣ Calculate Deducted Monthly Instalment (For Companies)**
**Title:** Calculate deducted monthly instalment for company users.  
**User Story:**  
> _As a company user, I want to calculate my deducted monthly instalment so that I can determine my real leasing expense after tax deductions._  
**Acceptance Criteria:**  
✅ The system should only calculate deductions if `isCompany = true`.  
✅ The deducted instalment is computed as:  
&nbsp;&nbsp;&nbsp;&nbsp;`Deducted Instalment = Gross Instalment - (Income Tax Deduction + VAT Deduction)`  
✅ VAT Deduction should apply a percentage of VAT based on the deduction rate.  
✅ The deducted amount should be displayed separately in the UI.  

---

### **6️⃣ Persist Calculations in Local Storage**
**Title:** Save and retrieve leasing calculations.  
**User Story:**  
> _As a user, I want my leasing calculations to be saved so that I can review or reuse them later._  
**Acceptance Criteria:**  
✅ The system should store calculations using `localStorage`.  
✅ Saved calculations should be available even after refreshing the page.  
✅ Users should be able to delete stored calculations.  

---

### **7️⃣ Reuse Saved Calculations**
**Title:** Load a previous calculation into the form.  
**User Story:**  
> _As a user, I want to load a saved calculation so that I can adjust the details without re-entering everything._  
**Acceptance Criteria:**  
✅ Users should be able to click a "Reuse" button to populate the form.  
✅ The system should fill in all fields based on the saved data.  
✅ The form should automatically update dependent values (e.g., gross amounts).  

---

### **8️⃣ Generate PDF Report of Leasing Calculations**
**Title:** Export leasing calculations as a PDF.  
**User Story:**  
> _As a user, I want to download a PDF summary of my leasing calculations so that I can share it or keep a record._  
**Acceptance Criteria:**  
✅ The system should generate a PDF with:  
&nbsp;&nbsp;&nbsp;&nbsp;- Vehicle Name  
&nbsp;&nbsp;&nbsp;&nbsp;- Net & Gross Amounts  
&nbsp;&nbsp;&nbsp;&nbsp;- Monthly Instalment Breakdown  
&nbsp;&nbsp;&nbsp;&nbsp;- Total Leasing Cost  
✅ The PDF should be formatted clearly for readability.  
✅ Users should be able to download the PDF with a button click.  

---

### **Final Thoughts**
These user stories capture the core **calculation logic** and **user experience** for leasing computations. Let me know if you need any refinements or additional features! 🚀