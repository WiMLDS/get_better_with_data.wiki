

# [CMS Open Payments](https://docs.google.com/document/d/1LcFRMuo1JFl--kkQ56W1TuayqOAuPwqJoZUIzULu1F0/edit)

***

# [Elhadad](https://docs.google.com/document/d/1YhtGam0k6NGmo1KyrxBY4wOXRAmvJv7HQgVxYUf8rB4/edit)

## [Data Source](https://github.com/bwallace/w3phi-2015)
The goal was to predict when an article is newsworthy. To do that they built two datasets:

1. Articles from a diverse range of biomedical and health journal and kept the articles that were considered newsworthy because they were covered by Reuters. (1,431 rows)
2. Articles from JAMA journals and kept the one that were they were given press release by the journal editors. (1,007 rows)


Columns for *_article_info.csv:
- PubMed ID, 
- citation title
- journal, 
- authors, 
- affiliation (or missing), 
- abstract, 
- MeSH terms: Medical Subject Headings (MeSH) is a comprehensive controlled vocabulary for the purpose of indexing journal articles and books in the life sciences; it serves as a thesaurus that facilitates searching.

To add columns to the dataframe create by pd.read CSV do the following:
reuters.columns=['PubMed_ID', 'citation_title', 'journal', 'authors', 'affiliation', 'abstract', 'MeSH terms']
 
There are 2 other datasets that they call negative instances. These contain articles having some similarities but not considered newsworthy. The two datasets are :
 
1. Negative instances linked to the article from Reuters. (28,359 rows)
2. Negative instances linked to articles from JAMA. (10,026 rows)

These datasets are the datasets jama_article_info.csv and all_reuters_artcile_info.csv. 

Columns for *matched_articles_*.csv:
- PubMed ID,[ This is the pmid of the corresponding article for which the row was 'matched']
- PubMed ID,
- citation title
- journal, 
- authors, 
- affiliation (or missing), 
- abstract, 
- MeSH terms
 
There are 2 other datasets that they call negative instances. These contain articles having some similarities but not considered newsworthy. The two datasets are :
 
3. Negative instances linked to the article from Reuters. (28,359 rows)
4. Negative instances linked to articles from JAMA. (10,026 rows)
 
These are the datasets all_reuters_matched_articles_filtered.csv and jama_pmids.txt_matched_articles_filtered.csv.
Negative instances contain X articles for each positive article (1) or (2) published in the same journal in the same year that did not receive coverage in the Reuters corpus or no press release was issued for JAMA. They also used several filtering heuristics to do this « matched  sampling ».  Not more explanations on how they matched this negative instances.
 
The columns are the same as (1) and (2) except that the first column corresponds to the PubMed ID from the newsworthy corresponding article.
 
### [What they did in the paper](http://people.dbmi.columbia.edu/noemie/papers/15w3phi.pdf)

They built citation features: journal name, institution of first author, extract words (uni and bi-grams) from titles, abstracts and MeSH terms. At the end they had 14,614 features. Then they used a L2 regularized regression to predict the newsworthiness.

***

# [Chronic Conditions](https://docs.google.com/document/d/1P9lTe1hYGjt8FsA43aHbaSqgurlHwbbs9fVHOnmvXyg/edit)

Each cell is a record  defined by all combinations of age category, gender, various chronic conditions, and dual-eligibility status (eligible for both Medicare and Medicaid) of the beneficiaries.

2010_Chronic_Conditions_PUF.csv
3.6 MB, 22003 rows, 55 columns - see data dictionary

## COLUMNS
###Profile features:
- BENE_SEX_IDENT_CD: 1 or 2
- BENE_AGE_CAT_CD: 6 groups

###Conditions:
- CC_ALZHDMTA
- CC_CANCER
- CC_CHF
- CC_CHRNKIDN
- CC_COPD
- CC_DEPRESSN
- CC_DIABETES
- CC_ISCHMCHT
- CC_OSTEOPRS
- CC_RA_OA
- CC_STRKETIA
- CC_2_OR_MORE

- DUAL_STUS

###Claims variables (in the form of counts and averages):
####Part A: less than 12 months
- BENE_COUNT_PA_LT_12
- AVE_MO_EN_PA_LT_12
- AVE_PA_PAY_PA_LT_12
- AVE_IP_PAY_PA_LT_12
- AVE_SNF_PAY_PA_LT_12
- AVE_OTH_PAY_PA_LT_12
- AVE_IP_ADM_PA_LT_12
- AVE_SNF_DAYS_PA_LT_12

####Part A: equal to 12 months
- BENE_COUNT_PA_EQ_12
- AVE_PA_PAY_PA_EQ_12
- AVE_IP_PAY_PA_EQ_12
- AVE_SNF_PAY_PA_EQ_12
- AVE_OTH_PAY_PA_EQ_12
- AVE_IP_ADM_PA_EQ_12
- AVE_SNF_DAYS_PA_EQ_12

####Part B: less than 12 months
- BENE_COUNT_PB_LT_12
- AVE_MO_EN_PB_LT_12
- AVE_PB_PAY_PB_LT_12
- AVE_CA_PAY_PB_LT_12
- AVE_OP_PAY_PB_LT_12
- AVE_OTH_PAY_PB_LT_12
- AVE_CA_VST_PB_LT_12
- AVE_OP_VST_PB_LT_12

####Part B: equal to 12 months
- BENE_COUNT_PB_EQ_12
- AVE_PB_PAY_PB_EQ_12
- AVE_CA_PAY_PB_EQ_12
- AVE_OP_PAY_PB_EQ_12
- AVE_OTH_PAY_PB_EQ_12
- AVE_CA_VST_PB_EQ_12
- AVE_OP_VST_PB_EQ_12

####Part C:
- BENE_COUNT_PC_LT_12
- AVE_MO_EN_PC_LT_12
- BENE_COUNT_PC_EQ_12

####Part D:
- BENE_COUNT_PD_LT_12
- AVE_MO_EN_PD_LT_12
- AVE_PDE_CST_PD_LT_12
- AVE_PDE_PD_LT_12
- BENE_COUNT_PD_EQ_12
- AVE_PDE_CST_PD_EQ_12
- AVE_PDE_PD_EQ_12

Here is a [useful read about how the data can be used](https://www.cms.gov/mmrr/Downloads/MMRR2013_003_02_b02.pdf).

####About Medicare Part A, B, C, D
Different parts of Medicare cover different services. Original Medicare, made up of Parts A and B, is administered by the federal government:
1. Part A (Hospital Insurance) covers most medically necessary hospital, skilled nursing facility, home health and hospice care. No monthly premium if you’ve worked more than 10 years.
2. Part B (Medical Insurance) covers most medically necessary doctors’ services, preventive care, durable medical equipment, hospital outpatient services, laboratory tests, x-rays, mental health care, and some home health and ambulance services. You pay a monthly premium for this coverage.
3. Part C is the part of Medicare policy that allows private health insurance companies to provide Medicare benefits. 
4. Part D provides prescription drug coverage and is provided only through private insurance.

Notes: payments distribution is very skewed (90% of cost comes from 1% of patients). Consider taking logs.

***

# [NPDB Malpractice Claims](https://docs.google.com/document/d/1pAV55bTaACC5UwQVYliooYyQ5E8VOfEG4lmGAfL6hfg/edit)

***
# [Medicare Provider Utilization and Payment Data](https://docs.google.com/document/d/193TXNFdlE0UHEL3wB01jBGCSOHmIOU5bdfKe1VUv294/edit)

***
# [SPARCS](https://drive.google.com/drive/u/1/folders/0BxNZS3I0vdhHUzVQU2F1MEhORms)

Hospital inpatient discharges 2012-2013: [datasets](https://health.data.ny.gov/en/browse?q=SPARCS).
When you open the dataset on the website you can access the definitions of each variables directly.

More information about the Clinical Classification Software (CCS) may be found [here](http://www.hcup-us.ahrq.gov/toolssoftware/ccs/ccs.jsp).

All Patient Refined Diagnosis Related Groups and Major Diagnostics Category (APR-DRG and APR-MDC) information are [here](http://www.health.ny.gov/statistics/sparcs/sysdoc/appy.htm).

The Emergency Department Indicator is set based on the submitted revenue codes. If the record contained an emergency department revenue code of 045X, the indicator is set to Y, otherwise it will be N.

SPARCS 2012 (Hospital_Inpatient_Discharges__SPARCS_De-Identified___2012.csv): 2,529,422 rows and 38 columns 963.3 Mo.

SPARCS 2013 (Hospital_Inpatient_Discharges__SPARCS_De-Identified___2013.csv): 2,418,874 rows and 38 columns 913.5 Mo.

The columns of both data sets are for the discrete variables:

- Health_Service_Area
- Hospital_County
- Operating_Certificate_Number
- Facility_Id
- Facility_Name
- Age_Group
- Zip_Code_3_digits
- Gender
- Race
- Ethnicity
- Admit_Day_of_Week
- Type_of_Admission
- Patient_Disposition
- Discharge_Year
- Discharge_Day_of_Week
- CCS_Diagnosis_Code
- CCS_Diagnosis_Description
- CCS_Procedure_Code
- CCS_Procedure_Description
- APR_DRG_Code
- APR_DRG_Description
- APR_MDC_Code
- APR_MDC_Description
- APR_Severity_of_Illness_Code
- APR_Severity_of_Illness_Description
- APR_Risk_of_Mortality
- APR_Medical_Surgical_Description
- Source_of_Payment_1
- Source_of_Payment_2
- Source_of_Payment_3
- Attending_Provider_License_Number
- Operating_Provider_License_Number
- Other_Provider_License_Number
- Abortion_Edit_Indicator
- Emergency_Department_Indicator

CCS= Clinical Classification.

APR_DRG= All Patient Refined Diagnosis Related Groups.

APR_MDC=All Patient Refined Major Diagnostics Category is set based on the submitted revenue codes. If the record contained an Emergency Department revenue code of 045X, the indicator is set to "Y", otherwise it will be "N".

The columns of both data sets are for the continuous variables:
- Length_of_Stay
- Birth_Weight
- Total_Charges