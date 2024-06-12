# 1. Information

> ## 1.1 PARAMETERS

This report gathers students who have a scholarship amount in “Offer” status with an amount greater than 0 that has not been disbursed (0 in “Paid” on RPAAWRD).

> ## 1.2 WHY THIS REPORT IS NEEDED

This will help us catch students who were awarded a scholarship that hasn’t paid out due to not meeting the scholarship requirements or not accepting their scholarship by the deadline.

> ## 1.3 REPORT FREQUENCY

Daily

> ## 1.4 AID YEAR OR TERM-SPECIFIC REPORT

Term

# 2. Steps

## 2.1 SCHOLARSHIPUNIVERSE

* Look up the student ID number.
* On the “Action Required” tab, look for the scholarship's deadline.
  * If the deadline has passed, you must cancel the scholarship and leave a RHACOMM note (Step 2.6).
  * If the deadline has not passed, you do not need to do anything. The student will stay on the report until the scholarship pays out or the acceptance deadline passes.

<img width="504" alt="image" src="https://github.com/Whitegabriella789/Ellucian-for-Scholarship-Processes/assets/172323441/5e39af39-6c3d-402f-acfc-cf81d2baee1f">

* If the scholarship is accepted, it will not appear on the “Action Required” tab. Move to the “Awards” tab.
* Check the scholarship status by looking under the “Status” column.
  * If it’s “Pending,” then the scholarship has been accepted and needs to be posted.
  * If it’s “Posted,” move to Banner.

## 2.2 BANNER - RPAAWRD

* Check to see if the scholarship has paid out.
  * If it has paid out, no action is required.
  * If it has not been paid out, check RRAAREQ to see why it has not been disbursed.

## 2.3 BANNER - RRAAREQ

* Look for any SCH requirement codes in an R status.
* Verify the R status is correct on the necessary Banner pages.
  * If the R status is correct, then you will need to cancel the scholarship, as the student can’t receive it if they’re not meeting their scholarship requirements.
    * Move back to ScholarshipUniverse to cancel the scholarship.
    * Check RPAAWRD to ensure the transaction is loaded onto Banner.
    * Leave a RHACOMM note (Step 2.6).
  * If the R status is incorrect, satisfy the status by replacing the R with an S.
    * Save (F10).
    * Move to ROAIMMP to disburse the scholarship.
    * Check RPAAWRD to make sure it was successfully disbursed.
    * Leave a RHACOMM note.

## 2.4 BANNER - ROAIMMP

For the scholarships that have been canceled, if the scholarship has already been paid out, then pull it back by using the instructions below.

For the scholarships that need to be disbursed, also follow the instructions:

* Check the box next to “Immediate Disbursement” and add the applicable aid period to the Period box.
* Save (F10)

## 2.5 BANNER – RPAAWRD

* Check to make sure the scholarship was canceled or disbursed.

## 2.6 BANNER - RHACOMM

* Leave a note in RHACOMM:
  * SCHL 011 - Student had a scholarship award that didn’t pay out. The student did not meet the credit requirements of their scholarship by the deadline. Canceled it.
  * SCHL 011 - Student had a scholarship award that didn’t pay out. The student did not accept their scholarship by the deadline. Canceled it.
  * SCHL 011 - Student had a scholarship award that didn’t pay out. The student did not enroll in any courses by the deadline. Canceled it.
  * SCHL 011 - Student had a scholarship award that didn’t pay out. Determined it could pay out. Disbursed their scholarship.