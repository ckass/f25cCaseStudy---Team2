# Case Study Team Repository

Welcome to DSA case study team project.

Healthcare fraud, waste, and abuse (FWA) drain billions of taxpayer dollars each year and undermine the integrity of federally funded programs, posing a persistent challenge to the U.S. healthcare system. In fact, FY2024 estimates indicate that improper payments totaled $31.7 billion in Medicare Fee-for-Service and $31.1 billion in Medicaid (CMS, Fiscal Year 2024 Improper Payments Fact Sheet). One particularly vulnerable area involves Durable Medical Equipment, Prosthetics, Orthotics, and Supplies (DMEPOS), which includes items such as wheelchairs, knee braces, and other medical supplies. According to the Office of Inspector General (OIG), Medicare payments for DMEPOS exceed $7 billion annually, and this category remains “a major concern” for FWA in federal programs (OIG, Durable Medical Equipment Fraud and Safeguards in Medicare). 

The U.S. legal and enforcement landscape has increasingly prioritized combating FWA, establishing it as a strategic focus of federal healthcare oversight. For example, on June 30, 2025, the U.S. Department of Justice announced the largest healthcare fraud takedown in U.S. history, charging 324 defendants in schemes amounting to $14.6 billion (United States Department of Justice, National Health Care Fraud Takedown). Although there has been a revitalized focus, FWA investigations rely heavily on public hotline referrals, interagency recommendations, manual audits, and retrospective reviews, which are often slow, resource-intensive, and reactive rather preventive.  Our project will explore how data-driven and predictive approaches can identify providers whose billing and financial behaviors deviate from expected norms. Using a machine-learning framework to analyze provider-level claims data and socioeconomic data to predict potential DME-related fraud, we will be positioning the integrity and anti-fraud agencies to stay ahead of emerging AI driven schemes. 

## SpIn Artifact Descriptions

Scripts are ordered by how they must run. Run all scripts folder by folder, in SpIn order. 

**SpIn_1_Artifacts**
Data Loading
1. medicare_enrollment_clean.ipynb - Cleaning the Medicare Enrollment Monthly Data
2. CMS_General_Payments_Data_Dict.json 
3. ownership_payment_clean.ipynb - Cleaning the CMS Ownership data
4. By_ZCTA.ipynb - Using the Census API to get location and poverty indicators by ZCTA
5. By_County.ipynb - using the Census API to get location and poverty indicators by County
6. Phase_2A_DMEPOS_rfrhpr.ipynb
7. cms_general_payments_clean.ipynb
8. oig_leie_clean.ipynb
9. Phase_2A_DMEPOS_rfrr.ipynb

**SpIn_2_Artifacts**
Data Carpentry and Feature Engineering
1. 'Creating Specialties Table.ipynb'
2. DMEPOS-Supplier_Service_Datacarpentary.ipynb
3. 'DMEPOS - BENE_DEMO.ipynb'
4. DMEPOS-Supplier_Datacarpentary.ipynb
5. Provider_and_Supplier.ipynb
6. 'NLP Feature Topic Modeling.ipynb'
7. rfrhpr_validation.ipynb
8. rfrr_validation.ipynb
9. 'Unifying Datasets.ipynb'
10. Provider_Amount_Metrics.ipynb
11. Unique_services.ipynb
12. RBCS_Grouping.ipynb
13. DMEPOS_Amount_stats_explore.ipynb

**SpIn_3_Artifacts** 
Database Setup
1. B_TEMP_SETUP_I1.ipynb
2. DB_PostgreSQL.ipynb

**SpIn_4_Artifacts**
EDA
1. cms_general_payments_eda.ipynb
2. oig_leie_eda.ipynb
3. rfrhpr_eda.ipynb
4. rfrr_eda.ipynb
5. 'Time Series.ipynb'
6. DMEPOS-by_supplier_EDA.ipynb
7. DMEPOS-by_supplier___service_EDA.ipynb 
8. Providers_and_Supplier_v02.ipynb
9. DMEPOS_Amount_stats_eda.ipynb
10. DMEPOS_Amount_stats_explore.ipynb

**SpIn_5_Artifacts**
Machine Learning and Feature Selection
1. 'K Means.ipynb'
2. 'Local Outlier Factor.ipynb'

**SpIn_6_Artifacts**
Final Visuals and Models
1. 