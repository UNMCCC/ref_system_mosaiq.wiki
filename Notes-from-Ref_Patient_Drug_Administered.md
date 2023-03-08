## Purpose 
Extracts all reliable data from Mosaiq regarding drug treatments for integration with other clinical assets
## Description 
Extract uses PharmAdm, Drug and Orders tables along our Ref_CPTs_and_Activities to produce these drug events along with
as much standardize data as we can to prep for OMOP/Athena
## Comments
Newer version can still be refined - not sure the RxNorm and other sparsely used vocabs are helpful.
Timing : Runs before Ref_CPTs_and_Activities, interestingly, despite its dependency.
## Definitions
Definitions follow the Mosaiq Data Dictionary, there are no derivates here.

## GIST of this code 
* Uses the PharmAdm in Mosaiq as central place to extract drug administrations
* Couples with orders and CPTs_and_Activitites to see date and CPT/activity used
* Uses some conditions to narrow on relevant data (status, type of drug, dates)
* Create final table, adding as many standardized vocab terms as we think is useful.


