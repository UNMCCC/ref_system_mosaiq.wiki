## Code Author: 
Debbie Healy
## Overview
This datamart offers unique set of diagnoses (DX) for each patient and each day with appointments or procedures. A list of Dxs for each pat/date
We gather DX data from the charge capture process, distilling diagnoses for each procedure of the day into a unique list of diagnoses for the day.
THis DM builds on sister DM Ref_SchSetCharges.
Mostly encodes Dxs using ICD-10, but there are some ICD-9, as we go back to 2010-2015 years, when version 9 of the international code for diseases was the latest version
## Results in:
Table Ref_Patients_Diagnoses.
with the following field list:
* patID1
* appdt
* appdt_patid(fk-ish)
* dx + dx_desc
* rundate

## Code flows
* Capture previous content into temp table as well as oldids into a separate temp table
* Capture unique patID, appdt, DX from Ref_SchSet_Charges. (where the DX aint null)
* using Oldis, join new extract to have a delta of what is new from last time.
* Materialized the new items (the deltas) into a Ref_Patient_Diagnoses_NEW_RS21Incremental and the union of the previous capture in the new as new table.