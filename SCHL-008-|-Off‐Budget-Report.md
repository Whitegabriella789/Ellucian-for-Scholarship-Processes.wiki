# 1. Information 

> ## 1.1 PARAMETERS

This report gathers students who:

  * Have an 89xx, WUENR, WRGP, WCG, or WRG fund code with an OFFR amount greater than $0 for the term we are running the report for (202320 right now)
  * Have one of the following Off-budget detail codes on TSAAREV for the term we are running the report:
    - C064
    - C911
    - C913
    - C914
    - C915
    - C922
    - C924
    - C925
    - C927
    - C929
    - CCL2
    - CCL3
    - CCL4
    - CONC
    - G911
    - G912
    - C917
    - C926
    - C928
    - C930

> ## 1.2 WHY THIS REPORT IS NEEDED

This will help us catch students who were awarded a scholarship but have an ineligible off-budget charge so that we may reduce or cancel their scholarship accordingly.

> ## 1.3 REPORT FREQUENCY

Weekly - runs on the first day of the workweek.

> ## 1.4 AID YEAR OR TERM-SPECIFIC REPORT

Term


# 2. Steps

## 2.1	BANNER - SGASTDN

Off-budget students who are not being charged regular tuition **cannot** have tuition waivers.

* Look up the UVUID number.
* In the Residence box
  * If there is an O, Cancel all waivers.
  * If there is a N or R, look at their program to see if it is a GLOBAL, ONLINE, or ELL

## 2.2 BANNER - TSICSRV

* Filter term
* Find the tuition waiver 89xxx Scholarship.
* Find the Off-Budget charges and the UG tuition charges.
  * If there are **NO** UG tuition charges, then **cancel** the 89xxx Scholarship (Step 2.3) and leave a RHACOMM note (Step 2.8).
  * If the 89xxx Scholarship is **GREATER** than UG tuition charges, **adjust** the Scholarship to what the UG fees (Step 2.3) and leave an RHACOMM note (Step 2.8).
  * If the 89xxx Scholarship is **LESS than or EQUAL to** UG tuition charges, **do not adjust** the Scholarship. Place Y in ROAUSDF (Step 2.7) and leave an RHACOMM note (Step 2.8).

## 2.3 SCHOLARSHIPUNIVERSE

* If the student’s scholarship is greater than the UG tuition charges, adjust the amount of 89xxx Scholarship to equal the amount of UG tuition charges.
  * Leave a comment – The student's scholarship amount needed to be adjusted to cover only their UG tuition charges, not their off-budget charges. Reduced their scholarship award.
* If there are no UG tuition charges and only off-budget charges, cancel the student’s 89xxx Scholarship.
  * Leave a comment – The student has no UG tuition charges and only off-budget charges, making them ineligible to keep their scholarship. Canceled their scholarship award.

## 2.4 BANNER – RPAAWRD

* Check to make sure the scholarship was canceled or reduced.
  * If you reduced the student’s scholarship, check to make sure the paid amount is not greater than the award amount. If the two amounts do not match, you will need to pull back the extra funds (Step 2.5).
  * If you canceled the student’s scholarship, check to make sure there’s no paid amount. If the scholarship is paid out, you will need to pull it back (Step 2.5).

## 2.5 BANNER - ROAIMMP

* If the Scholarship has already paid out, then pull it back by using the following instructions:
  * Check the box next to “Immediate Disbursement” and add the applicable aid period to the Period box.
  * SAVE (F10).

## 2.6 BANNER - RPAAWRD

* Check to make sure the money was pulled back.

## 2.7 BANNER - ROAUSDF

* Enter Y in line 26x that's applicable to the report's term so it does not show up on the report again.
  * Add Y to scholarships that have a dollar amount left.
  * Scholarships that are canceled do not need a Y added.
    * 261 – Fall
    * 262 – Spring
    * 263 – Summer

## 2.8 BANNER – RHACOMM

* Aid Year – SCHL
* Leave the applicable comment:

SCHL 008 - Student's scholarship amount is already adjusted to only cover their tuition and not off-budget charge. No action needed. Placed Y in 26x on ROAUSDF.

SCHL 008 - Student's off-budget charges do not interfere with their scholarship eligibility. Student may keep the full amount of their scholarship. Added Y in 26x on ROAUSDF.

SCHL 008 - Student's off-budget charges interfere with their scholarship eligibility. Student may keep a portion of their scholarship. Added Y in 26x on ROAUSDF.

SCHL 008 - Student's off-budget charges interfere with their scholarship eligibility. Canceled the student’s scholarship. Added Y in 26x on ROAUSDF.