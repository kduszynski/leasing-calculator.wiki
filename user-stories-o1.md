Below is an **updated** set of user stories that **explicitly cover the financial calculations** and formulas used by the Leasing Calculator. These stories incorporate the existing functionality (inputting data, saving/deleting calculations, producing PDFs, etc.) plus **clear acceptance criteria** detailing how to compute net/gross costs, RRSO, and company-specific deductions.

---

## 1. Calculator Form & Financial Computations

### 1.1 Compute Leasing Costs (Net/Gross)
**User Story**  
As a **user**, I want **to input vehicle and leasing details (net amount, VAT rate, etc.)** so that **I can immediately see the overall leasing cost, net/gross amounts, monthly instalments, and interest details**.

**Acceptance Criteria**  
1. **Given** I provide the following fields in the calculator form:  
   - **netAmount** (the net vehicle cost)  
   - **initialPayment** (net, one-time payment)  
   - **tenors** (number of monthly instalments)  
   - **endValue** (final net payment at the end of the lease)  
   - **instalmentValue** (net monthly instalment)  
   - **vatRate** (percentage, e.g. 23 for 23%)  

   **When** I click **Calculate**  
   **Then** the system computes (and displays) each of the following using the formulas below:

   - **Gross values**:  
     1. **Gross Amount** = `netAmount * (1 + (vatRate / 100))`  
     2. **Gross Initial Payment** = `initialPayment * (1 + (vatRate / 100))`  
     3. **Gross End Value** = `endValue * (1 + (vatRate / 100))`  
     4. **Gross Instalment** = `instalmentValue * (1 + (vatRate / 100))`

   - **Total Net Cost** =  
     \[
       initialPayment + (instalmentValue * tenors) + endValue - netAmount
     \]

   - **Total Gross Cost** =  
     \[
       (Gross Initial Payment) + (Gross Instalment * tenors) + (Gross End Value) - (Gross Amount)
     \]

2. **Given** I enter invalid values (e.g., negative amounts or zero months)  
   - **When** I submit the form  
   - **Then** I should see a validation error and must correct my input before a result can be displayed.

---

### 1.2 Calculate RRSO (APR) & Display
**User Story**  
As a **user**, I want **to see an estimated RRSO (annual percentage rate)** so that **I can compare how expensive the lease is relative to other financing options**.

**Acceptance Criteria**  
1. **Given** I have entered valid numeric data (netAmount, instalments, etc.)  
   - **When** the system computes net cost  
   - **Then** RRSO is calculated as:

     \[
       RRSO = \bigl(\frac{\text{Total Net Cost}}{\text{netAmount}}\bigr) \times 100 \quad (\%)
     \]

2. **Given** the RRSO is computed  
   - **When** I view the result  
   - **Then** I see RRSO displayed as a percentage with two decimal places (e.g. “12.34%”).

---

### 1.3 Company-Specific Deductions
**User Story**  
As a **company user**, I want **to enable "Company Calculation" mode** so that **I can see how tax and VAT deductions affect my monthly instalments**.

**Acceptance Criteria**  
1. **Given** I toggle the “Company Calculation” switch and provide:  
   - **deductionPercentage** (e.g. 50 for 50% VAT deduction)  
   - **taxRate** (e.g. 19 for 19% income tax)  

   **When** I press **Calculate**  
   **Then** the system computes **Deducted Monthly Instalment** using:

   1. **Gross Instalment** = `instalmentValue * (1 + (vatRate / 100))`  
   2. **VAT Part** = `Gross Instalment - instalmentValue`  
   3. **Income Tax Deduction** = `instalmentValue * (taxRate / 100)`  
   4. **VAT Deduction** = `VAT Part * (deductionPercentage / 100)`  
   5. **Deducted Instalment** = `Gross Instalment - (Income Tax Deduction + VAT Deduction)`

2. **Given** I calculate as a company user  
   - **When** I view the summary  
   - **Then** I see both standard net/gross instalments AND a special “Deducted Monthly” value for the company scenario.

---

## 2. Calculation History & Reuse

### 2.1 Save a Calculation
**User Story**  
As a **user**, I want **to save my completed leasing calculation** so that **I can review, reuse, or export it later**.

**Acceptance Criteria**  
1. **Given** the system has successfully computed net/gross costs, RRSO, etc.  
   - **When** I click “Save” in the summary  
   - **Then** the system stores the calculation in **localStorage** and displays it in the “Calculations List.”

2. **Given** I have saved multiple calculations  
   - **When** I refresh the page or reopen the browser  
   - **Then** I should see all previously saved calculations.

---

### 2.2 View & Compare Previous Calculations
**User Story**  
As a **user**, I want **to see a list of all my saved calculations** so that **I can compare them by net cost, RRSO, or date**.

**Acceptance Criteria**  
1. **Given** there is at least one saved calculation  
   - **When** I look at the “Calculations” section  
   - **Then** I see each calculation’s name, date, net/gross amounts, monthly instalments, RRSO, and whether it’s for a company (showing “Deducted Monthly” if applicable).

2. **Given** multiple calculations  
   - **When** I look at them in the table  
   - **Then** I can visually compare the RRSO or total net/gross cost to decide which lease option is more favorable.

---

### 2.3 Reuse a Previously Saved Calculation
**User Story**  
As a **user**, I want **to quickly refill the form with a previous calculation** so that **I can tweak some numbers or recalculate** without typing everything from scratch.

**Acceptance Criteria**  
1. **Given** the calculation is listed in “Calculations”  
   - **When** I click a “Reuse” or “Replay” button  
   - **Then** the form fields (netAmount, instalmentValue, VAT rate, etc.) get populated, and I see a success notification.

2. **Given** the form is populated  
   - **When** I modify at least one field (e.g., increase netAmount) and reclick **Calculate**  
   - **Then** the system recalculates net/gross cost, new RRSO, and (if applicable) the new “Deducted Instalment” based on the changed inputs.

---

### 2.4 Delete a Saved Calculation
**User Story**  
As a **user**, I want **to delete calculations** I no longer need so that **my list remains uncluttered**.

**Acceptance Criteria**  
1. **Given** I have multiple saved items in the “Calculations” list  
   - **When** I click the “Delete” icon on one item  
   - **Then** it is removed from localStorage and disappears from the list.

2. **Given** the entry is deleted  
   - **When** I refresh or reopen the app  
   - **Then** that item does not reappear.

---

## 3. PDF Report Generation

### 3.1 Export All Calculations to PDF
**User Story**  
As a **user**, I want **to download a PDF report** containing all the saved calculations (including net/gross costs, RRSO, and “Deducted Monthly” for companies) so that **I can archive or share them**.

**Acceptance Criteria**  
1. **Given** I have at least one saved calculation  
   - **When** I click **“Download PDF”** in the “Calculations” section  
   - **Then** the system generates a file (e.g. “leasing-calculations.pdf”) containing a table for each calculation, including net/gross amounts and interest details.

2. **Given** one or more calculations use “Company Calculation” mode  
   - **When** I open the PDF  
   - **Then** there is a column “Deducted Monthly” to show the final monthly instalment for those calculations.

---

## 4. Multi-Language Support

### 4.1 Switch Application Language
**User Story**  
As a **multi-lingual user**, I want **to switch between English and Polish** so that **I can use the app in my preferred language**.

**Acceptance Criteria**  
1. **Given** I see the language selector in the top-right corner  
   - **When** I toggle “English” or “Polski”  
   - **Then** the UI text, placeholders, and button labels change to the chosen language, including all form labels and PDF headings.

2. **Given** I select a language  
   - **When** I reopen the app  
   - **Then** it persists that choice (e.g., via local storage or language detector) and displays the UI in the previously chosen language.

---

## 5. Application Layout & UI

### 5.1 Responsive Interface
**User Story**  
As a **mobile user**, I want **the interface to adapt to smaller screens** so that **I can input data and view calculations comfortably on my phone**.

**Acceptance Criteria**  
1. **Given** I load the application on a phone (small viewport)  
   - **When** I view the “Calculations List”  
   - **Then** the table reflows into a vertical layout, each row showing date, amounts, and actions in a mobile-friendly manner.

2. **Given** I switch to a larger desktop screen  
   - **When** I use the same features  
   - **Then** the standard table layout with columns is shown.

---

## 6. Data Persistence & Versioning

### 6.1 Persist & Migrate Saved Data
**User Story**  
As a **returning user**, I want **my calculations to stay saved** and **migrate if the app version changes** so that **I do not lose data**.

**Acceptance Criteria**  
1. **Given** I have saved calculations in localStorage  
   - **When** I close my browser and reopen the app  
   - **Then** those calculations are restored and displayed in the “Calculations List.”

2. **Given** a new version introduces different storage schemas  
   - **When** I load the app  
   - **Then** older data is automatically migrated to the new format without data corruption or loss.

---

## 7. Developer & Documentation Stories (Optional)

### 7.1 Clear Documentation with Formulas
**User Story**  
As a **developer or finance stakeholder**, I want **the `README.md` or code comments** to explain the **financial formulas** used for net/gross cost, RRSO, and company deductions so that **I can quickly understand and verify the accuracy of the calculations**.

**Acceptance Criteria**  
1. **Given** I look at the `README.md`  
   - **When** I scroll to the “Usage” or “Overview” section  
   - **Then** I see references or a summary of the net cost, gross cost, and RRSO formulas, confirming the math behind the code.

2. **Given** a new developer joins the project  
   - **When** they read the code comments in `LeasingCalculation.js`  
   - **Then** they see function-level descriptions showing how net/gross cost, RRSO, and company deductions are derived.

---

## Conclusion

By explicitly embedding **financial formulas** into the acceptance criteria, these user stories provide clear requirements for **how** the application should compute and display leasing costs. This ensures correctness, verifiability, and transparency—critical elements for a financial-focused tool. Each story also includes the relevant features around saving and reusing calculations, PDF generation, multi-language support, and responsive UI, giving a complete picture of **both functional and financial accuracy**.