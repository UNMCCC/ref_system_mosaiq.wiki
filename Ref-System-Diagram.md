![Ref_system_diag](https://user-images.githubusercontent.com/403087/195725866-ddb3decd-5bac-4430-9fa7-a8f6e0687837.PNG)

### What are you looking at, you ask

On the left, you see the custom stored procedures (SP) that run on nightly replicated instance of the production Mosaiq DB.   On the right, you see the datamart (DM) names produced by the stored procedures. The SPs depend on each other, thus those need to be run in a particular order.

The resulting DMs have a better layout of data - The patient DM would have all the necessary info. Provider contains metadata about the docs and providers.  while diagnoses (DX) would have mostly ICD-10 coded DXs.  SchSets would speak to the visits of the patients, while procedures talk about the interventions (labs, infusions, etc) done during said visits to the UNMCCC (outpatient!). Assessments refer to questionnaire type of recordings. Observations are contain lab-results and similar measurable outcomes.  Most of these somewhat map to the OHDSI OMOP data model.

CPTs and Activities contained a cleaned and classified uses of the HSP_codes, CPTs, HCPCS, J-codes used in Mosaiq in otherwise creative ways.
What are SchSet_Charges. Well, our Mosaiq codes procedures performed in places that Mosaiq does not schedule (Say, Gallup clinic, OSIS, etc). In an effort to provide a more comprehensive view of the patient record, we augment the data (DXs, etc) with the added charges that we capture in our Mosaiq. We paired them up with the Schedules, even though there is no schedule/visit in a Mosaiq location, and it is the basis to add more DXs.    