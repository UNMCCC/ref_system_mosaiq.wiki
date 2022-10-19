## Notes from SchSets

This creates a datamart of curated appointments

Check for valid appointment slips, set sequence so that the 1st appt of the day can be easily identified (seq_by_apptTm = 1)

### Purpose 
Ref_SchSets is a visit extract for the UNMCCC CRIIS DataWarehouse but has many uses beyond that.

### Results in  
1 row per each Visit (SchSet/Appt Slip). Here is a pseudo Field list:
  * patid1
  * appdate
  * schsetid
  * activity (code, desc)
  * schloc
  * providerid
  * duration
  * schsetcreatedttm
  * pk: apptdt-patid1
  * facility (name and id)
  * rundate
### Notes
* Don't uses Schedule.schStatus_Hist_SD : it can be set to concatenated values:  ' C,X' for example!
* Vw_Schedule script picks the TOP 1 from the Schedule Status table -- A REASON TO NOT ALLOW 1 APPT SLIP TO BE RE-USED!
* To See for yourself TRY THIS: select distinct sch.SchStatus_Hist_SD FROM Mosaiq.dbo.Schedule sch
* Then get charges associated with each visit
* Gathers data from both Charge and Charge_Audit
