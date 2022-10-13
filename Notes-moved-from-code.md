## Notes from SchSets

check for valid appointment slips
set sequence so that the 1st appt of the day can be easily identified (seq_by_apptTm = 1)

* BUILT FOR CRIIS DataWarehouse but has many uses
* Don't uses Schedule.schStatus_Hist_SD : it can be set to concatenated values:  ' C,X' for example!
* Vw_Schedule script picks the TOP 1 from the Schedule Status table -- A REASON TO NOT ALLOW 1 APPT SLIP TO BE RE-USED!
* To See for yourself TRY THIS: select distinct sch.SchStatus_Hist_SD FROM Mosaiq.dbo.Schedule sch
* Then get charges associated with each visit
* Gathers data from both Charge and Charge_Audit

RESULT:  1 row per each Visit (SchSet/Appt Slip)

12/17/21 -- added incremental extract code based on schedule-create-dttm

Adds materialized table for CRIIS incremental framework.