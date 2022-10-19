## Summary
Ref_SchSet_Charges was originally to extract charges that had a schedule associated and create a feed for the UNMCCC CRIIS Datawarehouse, mapping these data to procedures; for an appointment, there can be multiple procedures, these are captured with this code. Debbie expanded the feed by relaxing the appointment requirement. In the spirit of gathering all data about the procedures, we offer certain Mosaiq captured charges not performed at 1201 hospital, but elsewhere.  

## Overview and detailed notes
Charges are linked to Mosaiq.dbo.Schedule via sch_id, which may not the the current tip-record sch_id. 
So find the sch_set that the charge belongs to.
CHARGES table doesn't have appt date.  It has procedure_dtTm -- the date component = appt date but proc time and appt time may differ
SOMETIMES CHARGES do not have the correct SCH_ID assigned or have NO SCH_ID assigned at all
THE SCH_ID that is captured in CHARGE TABLE will the the id AT TIME TIME THE CHARGE WAS CODE CAPTURED and may not be the latest and greatest sch_id.  
SO ALWAYS USE SCH_SET_ID for comparisons
Some Charges (such as Interventional Radiation) are entered for procedures performed at other HSC facilities (OSIS...). 
Since these will not have an associated appt, they won't be used for RS21 (requirement of matching appt dt)
When a charge is Reviewed the codes are considered to be correct.  However, they can be re-reviewed, but there is no history of a re-review

There will still be charges that ARE NOT matched to Schedules.  

There are 3 main reasons for this:
1. Charges are for Radiation planning and simulation, which are billable events but the patient is not present
1. Charges are for activities for which the Activity Code was DELETED and so is not found in ref_SchSets
1. Procedure was done at another site (such as surgeries done at OSIS).  Appt is not scheduled at CCC in Mosaiq, but charges are entered in Mosaiq for our providers.

## Result in:
Multiple Charge rows for each SchSet (Appt Slip), which speaks about procedures, and the likes.
### Field List
* patid
* appdt
* appdt-patid
* schsetid
* appddtm
* activity
* schloc
* schProviderId
* chargePatID
* chgid
* prsid
* cptcode
* cptdescmq
* procnameIdx
* procCatIdx
* modifier (1,2,3 and 4)
* daysunits
* chgProviderID
* facility
* DX (1, 2 , 3 and 4)
* topogId (1,2,3 and 4)
* chgCreateDttm
* rundate

## Code overview and insights
* stash previous data extract contents in temp table
* specifically, stash previous chg_ids, so we can see which ones are new via join of new extract.
*  Criteria:
    *  Charge not voided 
    *  Charge has been reviewed
    *  Prof or Tech charge (or both) has been extracted (as long as 1 has exported, the coding is correct)
    *  Note that data is only as good as it is at the time it leaves Mosaiq.  Errors in coding are changed in the billing systems (IDX/Soarian)

* joins charge (restricted to newChgIds) with schedule, ref_SchSets, ref_CPTs_and_Activities, schedule, Topog.
* limits to billing CPY categories.
* outputs to Ref_SchSet_Charges.