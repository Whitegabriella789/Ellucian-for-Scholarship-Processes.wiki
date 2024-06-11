# 1. Information

> ## 1.1 Parameters
This report gathers students whose scholarships have an error when transferring Scholarship Universe information over to Banner.
> ## 1.2 WHY THIS REPORT IS NEEDED
This will help us catch students who have errors on their accounts so we can properly update the correct scholarship awards and their status on Banner.
> ## 1.3 REPORT FREQUENCY
Daily

# 2. Steps

> ## 2.1 BANNER - RPAAWRD
* Search the student ID number pulled from the student on the 001 Scholarship Report.
* Compare the student’s scholarship information on RPAAWRD to the Report. You will need to ensure the following information is correctly saved on RPAAWRD:
  * Fund Code, Fund Name, Year, Term, Amount, and Status

Report:
<img width="470" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/6f3b09bb-64a6-47e1-bfaf-6fb6cbdc9466">

Banner:
<img width="408" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/2be41db1-fd06-4af1-9f2d-aeef974860f1">

* Once all the information is inputted or updated on RPAAWRD, save it by pressing F10. 
  * If it saves successfully, no further action is needed, and you will see the following message box:
<img width="297" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/42095717-6295-4979-8aba-cdf4a81a17c4">

* If there is an error, you will see one of the error messages:
 
**Exceeds Unmet Need -**

<img width="296" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/3983f09b-1925-45ec-8848-7f21cc39a779">

**Violates Min. or Max. -**

<img width="300" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/d3d10f1a-bb98-4bc3-812e-585cbf893341">

**No Funds Available -**

<img width="300" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/552697f2-2b89-4e48-bdb4-d1fd6cfc12fc">

**Aid Period -**

<img width="302" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/268d1155-89c7-43ac-b373-495bf0dad1cc">


### 2.1.1 UNMET NEED STEPS

* Check that the student is not exceeding their budget nor over-awarded with waivers and need-based financial aid.
  * Students may not exceed their Cost of Attendance when the scholarship is added.  
    * You may need to adjust or cancel the Subsidized Loan. 
    * You may need to reduce or cancel Work-Study. If you change their Work-Study award, notify the counselor who oversees Work-Study.
    * You may need to reduce or cancel Private Education Loans. 
    * **Do not cancel or reduce the student’s Pell Grant.** 
    * **Do not reduce the SEOG Grant.**
  * Tuition Waivers and Resources cannot exceed tuition. You may need to reduce or cancel scholarship awards on Scholarship Universe.
    * **Do not cancel or reduce Employee Tuition Waivers.**
  * Students cannot receive more financial aid than their budget. You may need to reduce Unsubsidized Loans or Private Education Loans.
* If the student is not over-awarded or exceeding their budget, you may need to override the transaction. 
  * On the new entry’s row in RPAAWRD, and under the column titled Unmet Need Override, switch the status from N to Y and save (F10):
<img width="72" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/d4d64cfb-7251-4476-8b42-d584ed1bf00d">

* Sometimes, the transaction has properly loaded on the Award Schedule Tab but not the Award Maintenance Tab. 
  * To solve the error, add an Unmet Need Override to the scholarship entry on the Award Maintenance page.
  * Navigate to the Award Schedule Tab. 
<img width="191" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/cdf0f42b-eab0-4880-a7c4-087c9cd01fa0">

  * On the scholarship’s row, under the Period Lock column, switch the status from N to Y and save (F10).
<img width="60" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/ccba56bd-ee4c-4244-b96d-dc43b9a67849">

  * Switch the Y back to an N and save (F10).
<img width="63" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/89b1653f-d940-4818-84f7-85087536c935">


### 2.1.1.1 RHACOMM

* If you adjusted the student’s Title IV Aid, you need to leave a RHACOMM note describing the changes you made to the student’s account.

> ## 2.1.2 VIOLATES MIN. MAX.

* Notify your supervisor if you receive this error, as the fund's minimum/maximum amount for the aid period needs to be adjusted, or there may be an issue with the amount awarded. Once fixed by your supervisor, you will be able to save the transaction. 
  * You likely will need to update the status on RPAAWRD’s Award Schedule tab. Click on the Scholarship’s Status and change from PEND to the applicable status by typing it in and saving (F10). 
    * ACPT = Accepted
    * OFFR = Offered
    * PEND = Pending (and a clear sign there is an issue)
<img width="309" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/fd1dc72a-f5b2-481c-91c5-caaaa2777694">

> ## 2.1.3 NO FUNDS AVAILABLE

* You receive this error message due to insufficient funds being available. Notify your supervisor if you receive this error so they may add funds to the scholarship. Once fixed by your supervisor, you will be able to save the transaction.

> ## 2.1.4 AID PERIOD

### 2.1.4.1 RBAPBUD

* Check the Aid Period field to determine the student’s current aid period.
  * This should only be FASP (Fall and Spring) or ASP (Spring only) if Summer Semester budgets have not yet been added.
* Update the Aid Period field to the appropriate code to encompass each semester the student was/is enrolled.
  * Fall, Spring, Summer = AFSS
  * Spring and Summer = ASPSU
* Save (F10).

### 2.1.4.2 ROAIMMP

* In the Period Budget Grouping drop-down, select Actual.
* Tab over to the Period and enter the Summer semester (20xx30).
  * Save = F10
* In the Needs Analysis Calculation drop-down, select L=Long.
  * Save = F10

### 2.1.4.3 RBAPBUD

* Go to the Budget Maintenance tab and ensure all the correct periods are added (e.g. if they should be a Fall, Spring, and Summer student, they should have an entry for 20xx40, 20xx20, and 20xx30).

### 2.1.4.4 RHACOMM

* If you adjusted the student’s budget grouping, you need to leave a RHACOMM note describing the changes you made to the student’s account.

## 2.2	SCHOLARSHIPUNIVERSE

* Pull the student up on Scholarship Universe and double check the following information is accurately saved on RPAAWRD:
  * Fund Code, Year, Term, Amount, and Status

## 2.3 BANNER – ROAUSDF

* If the student’s unmet need amount is in the negatives due to an Unmet Need Override, you will need to add that amount to ROAUSDF:
<img width="301" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/e3b26882-4874-44cc-a1bf-2b65aaccf19e">

  * Click the Fields 281-320 tab.
<img width="245" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/ee2efefd-217e-4633-b01f-26ce2ebef2c1">

  * Add the Unmet Need amount to field 320.
<img width="504" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarships-Processes/assets/172323441/f6911421-70b8-4ddf-80b3-3c7d33c00b88">

  * Save = F10