## Notes
*  All patient ids going back to 2008 with MRN, Name, and a Validity Indicator
*  A pat_id1 will be marked as invalid if the ida(MRN) associated with it is blank and if it is an identified patient established for reporting
*  All patients in the Mosaiq DB were checked.  This needs to be monitored.  
*  Training needs to be done to catch newly created test patients.	

## Usage:  
Select pat_id1 from MosaiqAdmin.dbo.Patient_List where is_valid = 'Y'
## Author: 
Debbie Healy 11/17/21
