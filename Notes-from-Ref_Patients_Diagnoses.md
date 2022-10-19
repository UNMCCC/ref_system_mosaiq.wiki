## Code Author: 
Debbie Healy
## Overview
This datamart offers unique set of diagnoses (DX) for each patient and each day with appointments or procedures. A list of Dxs for each pat/date
We gather DX data from the charge capture process, distilling diagnoses for each procedure of the day into a unique list of diagnoses for the day.
THis DM builds on sister DM Ref_SchSetCharges.

## Results in:
Table Ref_Patients_Diagnoses.
with the following field list:
* patID1
* appdt
* appdt_patid(fk-ish)
* dx + dx_desc
* rundate