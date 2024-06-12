# 1. Information

> ## 1.1 PARAMETERS

This report gathers students who:

* Have a scholarship with a “Paid” amount greater than 0 for the semester.
* Have 0 credit hours or are not enrolled for the semester.

> ## 1.2 WHY THIS REPORT IS NEEDED

Students who drop all of their courses and have a scholarship need to be checked to ensure they are not receiving more in awards than their tuition charges. The report is for scholarship clean-up purposes.

> ## 1.3 REPORT FREQUENCY

Weekly - runs on the first day of the workweek.

> ## 1.4 AID YEAR OR TERM-SPECIFIC REPORT

Term

# 2. Steps

## 2.1 BANNER - ROAENRL

* Look up the UVUID number.
* Verify enrollment hours.
  * For report purposes, use the time listed in the “Current Hours Bill” column.

## 2.2 BANNER - TSICSRV

* Filter term.
* Find the scholarship(s).
* Find the tuition charges.
  * If there are **NO** tuition charges, then **cancel** the scholarship. Move to step 2.3 to cancel the scholarship on ScholarshipUniverse.
  * If the scholarship is **GREATER** than tuition charges and **is a waiver**, adjust the scholarship to what the tuition is. **Move** to Step 2.3 and reduce the scholarship on ScholarshipUniverse.
  * If the scholarship is **LESS than or EQUAL to** UG tuition charges, do not adjust the scholarship. Go to Step 2.7 to place a Y in ROAUSDF.

## 2.3 SCHOLARSHIPUNIVERSE

* If the student’s scholarship is greater than the tuition charges, adjust the amount of waiver to equal the amount of tuition charges.
  * Leave a comment – Student dropped all of their courses and is **still** being charged for tuition. They may keep their scholarship for the current semester. **Reduced** their waiver to the amount they’re being charged.
* If there are no tuition charges, cancel the student’s waiver.
  * Leave a comment – Student dropped all of their courses and is **not** being charged for tuition. Canceled their scholarship.

## 2.4 BANNER – RPAAWRD

* Check to make sure the scholarship was canceled or reduced.
  * If you reduced the student’s scholarship, check to make sure the paid amount is not greater than the award amount. If the two amounts do not match, you will need to pull back the extra funds (Step 2.5).
  * If you canceled the student’s scholarship, check to make sure there’s no paid amount on Banner. If the scholarship is paid out, you will need to pull it back (Step 2.5).

## 2.5 BANNER - ROAIMMP

* If the canceled scholarship has already been paid out, then pull it back by using the following instructions:
  * Check the box next to “Immediate Disbursement” and add the applicable aid period to the Period box.
  * Save (F10).

## 2.6 BANNER - RPAAWRD

* Check to make sure the money was pulled back.

## 2.7 BANNER - ROAUSDF

* Enter a Y in line 26x according to the report's semester so the processed students do not show up on the report again)
  * 270 – Fall
  * 271 – Spring
  * 272 – Summer

## 2.8 BANNER – RHACOMM

* Aid Year – SCHL
* Leave a comment:
  * Report 014—Student dropped all of their courses and is **not** being charged for tuition. Canceled their scholarship. Placed Y in 27x on ROAUSDF.
  * Report 014—Student dropped all of their courses and is **still** being charged for tuition. They may keep their scholarship for the current semester. Placed Y in 27x on ROAUSDF.
  * Report 014—Student dropped all of their courses and is **still** being charged for tuition. They may keep their scholarship for the current semester. **Reduced** their waiver to the amount they’re being charged. Placed Y in 27x on ROAUSDF.