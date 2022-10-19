## Purpose 
To categorize all CPT, HCPCS and Activities from Mosaiq.dbo.CPT table for use in UNMCCC CRIIS datawarehouse (dw) tables and other visit-reporting.
Categories: administrative, scheduling, billing, drug.  
Codes may be in more than 1 category.
## Description 
Categorizes Mosaiq Activities and CPTS according to use (may have multiple uses).  Combines fields from Mosaiq and MG IDX DW. Billing CPTS identified from IDX dw.
## Comments
Differs from the UNMCCC custom visit-system objects in that ALL codes are extracted, not just those used on scheduled visits (2014-onward)
Must be maintained with addition of new scheduling activities.
TIMING -- Must run AFTER dbo.sp_Ref_Patient_Drugs_Administered because it relies on administered drugs to classify J-code HCPCS (drugs)
## Definitions

### HCPCS codes
See [https://www.medicalbillingandcoding.org/hcpcs-codes/](https://www.medicalbillingandcoding.org/hcpcs-codes/)

*  Healthcare Common Procedure Coding System (HCPCS), commonly pronounced “hicks-picks. 
*  HCPCS identify WHAT A PROVIDER USES (drugs, devices, etc)
*  HCPCS have three levels.  Level 1 are the CPTs.  Level II represent non-physical services (ambulance rides, durable equipment, etc). Last level is about the hick picks modifiers.

 When we talk about HCPCS, we are referring to the alphanumeric codes that begin with a letter. Technically these are Level II HCPCS. The letter(generally) indicates the type. J-codes, for example, are the codes for non-orally administered medication and chemotherapy drugs. 

-- https://www.medicalbillingandcoding.org/intro-to-cpt/

### Current Procedural Terminology (CPT)
CPT CODES identify what a PROVIDER DOES (exams, surgery, treatment planning, administering a drug, etc)

Category I CPT CODEs describes procedures, services, and technologies administered by healthcare professionals.
* Evaluation and Management: 99201 – 99499
* Anesthesia: 00100 – 01999; 99100 – 99140
* Surgery: 10021 – 69990
* Radiology: 70010 – 79999
* Pathology and Laboratory: 80047 – 89398
* Medicine: 90281 – 99199; 99500 – 99607

 Category II codes provide additional info.  They are alpha codes with 4 digits ending in 'F'.
 Category III are temporary codes.

## Additional Notes from Debbie

I've tried lots of methods to categorize codes based on fields available to us and nothing is perfect.  
Fields in Mosaiq.dbo.cpt that should help are not consistently set correctly (including billable, cgroup, code_type, supply_type, drg_id)

SUGGESTION: work with MQ APPS clean up billable, code_type, and supply_type so that they could be reliable and add codes here ...

A more ambitious project would be to fix CGROUP -- I've tried and it's massive.  But I think this is field Elekta intended for classifiation.

Resist excluding "deleted" or "inactive" codes.  These may have been retired by the Medical Coders but have been used in the past.

IN Mosaiq the CPT table is used for true CPT codes, HCPCS, and user-defined scheduling and ordering and administrative codes.
 The CPT_Code field will contain true CPTs, HCPCs, and user-defined categories for scheduling and ordering codes ('np', 'ov', etc)
 The CPT Code field may be blank, especially for drugs.  Drugs are usually in the HSP_Code field ("hospital code").
 CPT.hsp_code = Schedule.activity
 Drug codes don't always have a drg_id (Drug table FK)

Some HSP_Codes have the modifier appended to the CPT_Code ('76000 TC','76000 26','J9035 JW')
The Primary Key for Mosaiq.dbo.CPT is prs_id.  There may be multiple prs_ids with the same cpt_code -- so be careful.
 It's a mess of a table
 IDX dss.proc_dim contains CPT Codes, HCPCS, Administrative codes (6-digit internally defined or alpha; see exclusion list below).
IDX calls the codes procedure (proc) codes.  The UH team (Michelle) usually refers to "proc Codes" instead of CPT.
Classification fields in IDX are also not set consistently, although I have included them here as extra info, but don't count on them.

Let's start by pulling all CPT codes and identifying Administrative codes. 
Identifying Admin codes is done by brute force and may not be all-inclusive.
These include appts with financial counselers and Medical Records; activites for provider comments, and to block off schedules. 
Also included are "Invalid" CPT Codes, such as those starting with 'X'.
 Fun fact:  "No Bill" is actually a schedulable RO event.  David Hopper named it because it is an appt that is not billed
   However,"No Bill" is not counted in visits because it was never include due to lack of clarity as to its purpose

## GIST of this code 
**Ref CPTs and Activities** categorizes code to properly help other data extractions.
* Extracts all relevant data from CPT
* Groups the 'Administrative' set of codes (hardcode values)
* Stash all non-admin codes in a temp table.
* Group Billing codes, leveraging billing system codes in IDX (About 1,500 codes)
* Group HCPCS codes, leveraging billing system codes in IDX (first code letter A,C,G,J,P,Q,S or ? and drug waste codes JW. (About 500 codes)
* Group Scheduling codes. Whatever is used in the schedule slip, plus a few hard coded stragglers such as 'gv, 'ir', etc. (About 1200 codes)
* Group Observation Order codes. Whatever codes used with the (Observation) Orders via ObsReq tables, leverages IDX again. (About a bit over 1000)
* Is there an IDX match? Note that in a flag
* Create final table, which has the original CPT pull with flags for isBilling, isAdministrative, etc



