I'll provide **comprehensive user stories** covering the entire **codebase logic**, ensuring they follow **best Agile principles** (INVEST: Independent, Negotiable, Valuable, Estimable, Small, Testable). These stories will reflect functionality across **leasing calculations, user interactions, UI components, data persistence, localization, and reporting**.

---

# **📌 User Stories for Leasing Calculator Application**

---

## **1️⃣ User Story: Calculate Net Leasing Cost**
**Title:** Compute net leasing cost.  
**User Story:**  
> _As a user, I want to calculate the total net leasing cost so that I can understand my financial obligation._  
**Acceptance Criteria:**  
✅ System calculates net cost using:  
&nbsp;&nbsp;&nbsp;&nbsp;`Net Cost = Initial Payment + (Instalment Value × Tenors) + End Value - Net Amount`  
✅ The cost is updated dynamically when inputs change.  
✅ The cost is displayed in currency format with two decimal places.  

---

## **2️⃣ User Story: Calculate Gross Leasing Cost**
**Title:** Compute gross leasing cost.  
**User Story:**  
> _As a user, I want to see the total gross leasing cost, including VAT, so that I can compare it with different financial options._  
**Acceptance Criteria:**  
✅ System calculates gross cost using:  
&nbsp;&nbsp;&nbsp;&nbsp;`Gross Cost = Gross Initial Payment + (Gross Instalment × Tenors) + Gross End Value - Gross Amount`  
✅ The calculation accounts for the specified VAT rate.  
✅ The total cost is displayed dynamically in the UI.  

---

## **3️⃣ User Story: Auto-Calculate Gross Values from Net Values**
**Title:** Convert net values to gross values automatically.  
**User Story:**  
> _As a user, I want the application to auto-calculate gross values based on VAT rate so that I don’t have to enter them manually._  
**Acceptance Criteria:**  
✅ The system applies:  
&nbsp;&nbsp;&nbsp;&nbsp;`Gross Value = Net Value × (1 + VAT Rate / 100)`  
✅ The following fields are updated dynamically:  
&nbsp;&nbsp;&nbsp;&nbsp;- Gross Amount  
&nbsp;&nbsp;&nbsp;&nbsp;- Gross Initial Payment  
&nbsp;&nbsp;&nbsp;&nbsp;- Gross End Value  
&nbsp;&nbsp;&nbsp;&nbsp;- Gross Monthly Instalment  
✅ Changing the VAT rate recalculates all values instantly.  

---

## **4️⃣ User Story: Calculate RRSO (Annual Percentage Rate)**
**Title:** Compute RRSO for lease offers.  
**User Story:**  
> _As a user, I want to see the RRSO (Real Annual Percentage Rate) so that I can compare lease offers effectively._  
**Acceptance Criteria:**  
✅ RRSO is computed as:  
&nbsp;&nbsp;&nbsp;&nbsp;`RRSO = (Net Cost / Net Amount) × 100`  
✅ The value is rounded to two decimal places.  
✅ The UI updates RRSO dynamically when values change.  

---

## **5️⃣ User Story: Calculate Deducted Monthly Instalment (For Companies)**
**Title:** Compute deducted instalment for company users.  
**User Story:**  
> _As a company user, I want to see my deducted monthly instalment so that I can determine my real expenses after tax deductions._  
**Acceptance Criteria:**  
✅ Calculation only applies when `isCompany = true`.  
✅ Deducted Instalment is computed as:  
&nbsp;&nbsp;&nbsp;&nbsp;`Deducted Instalment = Gross Instalment - (Income Tax Deduction + VAT Deduction)`  
✅ VAT Deduction applies a percentage based on company tax rules.  
✅ The deducted amount appears separately in the UI.  

---

## **6️⃣ User Story: Save and Retrieve Leasing Calculations**
**Title:** Persist leasing calculations in storage.  
**User Story:**  
> _As a user, I want my leasing calculations to be saved so that I can review or reuse them later._  
**Acceptance Criteria:**  
✅ Calculations are stored in `localStorage`.  
✅ Saved calculations persist even after page refresh.  
✅ Users can delete stored calculations.  

---

## **7️⃣ User Story: Reuse a Saved Calculation**
**Title:** Load a previous calculation into the form.  
**User Story:**  
> _As a user, I want to reuse a saved calculation so that I can adjust the details without re-entering everything._  
**Acceptance Criteria:**  
✅ Clicking "Reuse" fills the form with saved values.  
✅ Gross values are recalculated automatically.  
✅ The user can modify and recalculate new results.  

---

## **8️⃣ User Story: Generate PDF Report of Leasing Calculation**
**Title:** Export leasing calculations as a PDF.  
**User Story:**  
> _As a user, I want to download a PDF report of my leasing calculations so that I can share it or keep a record._  
**Acceptance Criteria:**  
✅ The PDF includes:  
&nbsp;&nbsp;&nbsp;&nbsp;- Vehicle Name  
&nbsp;&nbsp;&nbsp;&nbsp;- Net & Gross Amounts  
&nbsp;&nbsp;&nbsp;&nbsp;- Monthly Instalment Breakdown  
&nbsp;&nbsp;&nbsp;&nbsp;- Total Leasing Cost  
✅ The PDF format is structured and easy to read.  

---

## **9️⃣ User Story: Multi-Language Support**
**Title:** Switch between different languages.  
**User Story:**  
> _As a user, I want to change the application language so that I can use it in my preferred language._  
**Acceptance Criteria:**  
✅ Users can switch between English and Polish.  
✅ The entire UI updates dynamically when language changes.  
✅ Language preferences persist after page refresh.  

---

## **🔟 User Story: Display Historical Calculations in a List**
**Title:** View previously saved leasing calculations.  
**User Story:**  
> _As a user, I want to see a list of my past leasing calculations so that I can easily compare them._  
**Acceptance Criteria:**  
✅ The list displays:  
&nbsp;&nbsp;&nbsp;&nbsp;- Calculation Date  
&nbsp;&nbsp;&nbsp;&nbsp;- Vehicle Name  
&nbsp;&nbsp;&nbsp;&nbsp;- Net & Gross Leasing Amounts  
✅ Users can delete or reuse saved calculations.  

---

## **1️⃣1️⃣ User Story: Real-Time Input Validation**
**Title:** Validate user input dynamically.  
**User Story:**  
> _As a user, I want the system to prevent incorrect values so that my calculations are always accurate._  
**Acceptance Criteria:**  
✅ System ensures all fields contain valid numbers.  
✅ Invalid inputs trigger error messages.  
✅ VAT rate is limited between `0%` and `100%`.  

---

## **1️⃣2️⃣ User Story: Mobile-Friendly Responsive UI**
**Title:** Support mobile and desktop usage.  
**User Story:**  
> _As a user, I want the leasing calculator to work seamlessly on mobile devices so that I can access it anywhere._  
**Acceptance Criteria:**  
✅ The UI adapts to different screen sizes.  
✅ Inputs, buttons, and tables adjust layout on mobile.  
✅ The leasing summary remains visible without scrolling.  

---

# **🚀 Summary**
✅ **Full Coverage:** The user stories capture all major functionalities.  
✅ **Best Practices Applied:** Each story follows Agile principles (INVEST).  
✅ **Structured and Clear:** Easy to implement and test.  

Would you like me to refine or expand any of these stories? 😊