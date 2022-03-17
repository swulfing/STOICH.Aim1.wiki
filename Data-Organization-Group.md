# Data Organization Assignment 1 Due March 10

Hey everyone! 

We have a lot to accomplish before our next meeting on March 11. The biggest goal to hit before March 11 is to standardize our other parameters. We all need to work together on this - it would take one person a long time but we can split the work up and it should be relatively easy, just make sure to start early and give yourself time to complete this. Keep in mind that your assigned dataset may not have all of these. That's ok. 

##  Parameters to keep and how to name them:
### ions 
* CHLORIDE
* SULFATE
* CALCIUM
* MAGNESIUM
* SODIUM
* POTASSIUM
* IRON
* MANGANESE

### forms of C,N,P
This might be the hardest part. You will need to look at your dataset to determine which forms are available. Naming structure will be to abbreviate in all caps, e.g., total kjeldahl nitrogen == TKN; total particulate phosphorus == TPP; total carbon == TC. For ammonium, ammonia, and nitrite, I think it will be best to use the form like our 3 main parameters. So NH4 as N, NH3 as N, and NO2 as N. **Note: _you may need to convert_ these things to _as N_.** Sometimes they are reported as the compound. You might need to look at metadata to determine, but also check units column, sometimes it will tell you there, e.g., "NH4 as N" vs. "NH4 as NH4." If you don't know where to start with conversions, take a look at this handy [document](https://www.waterboards.ca.gov/drinking_water/certlic/drinkingwater/documents/drinkingwaterlabs/InterconvertingNitrate-NandNitrate-NO3.pdf). When you convert NO3 to _NO3 as N_, you must divide by the atomic weight of NO3 and multiply by the atomic weight of N. 
* DOC (already standardized)
* NO3 AS N (already standardized)
* PO4 AS P (already standardized)

### other things
* TEMP
* SP_COND
* DO
* CHLA
* pH

If you have time, please convert units. Everything should be mg/L except TEMP will be "deg_C", SP_COND will be "uS/cm", and pH is unitless. 

When you are finished, save the new dataset as "NAME_1.csv" in the [Data/other_vars_datasets](https://github.com/swulfing/STOICH.Aim1/tree/main/Data/other_vars_datasets) folder, i.e., do not overwrite the dataset that is in there, rather make a new one, e.g., EU_1.csv. 


## Assignments:
### Datasets found in [Data/other_vars_datasets](https://github.com/swulfing/STOICH.Aim1/tree/main/Data/other_vars_datasets) folder
### Metadata found in [Data/Metadata](https://github.com/swulfing/STOICH.Aim1/tree/main/Data/Metadata)
* Uche - NRC.csv
* Daniel - EU.csv
* Sophie - LAGOS.csv and LTER.csv (you get 2, but these are much more straightforward than NRC and EU!)
* Linnea - NEON.csv + need to download another NEON dataset to get more parameters + standardize the 8 datasets that Daniel sent a couple weeks ago.
* All - save your workflow scripts to the [Data/Dataset_Creation](https://github.com/swulfing/STOICH.Aim1/tree/main/Code/Dataset_Creation) folder and write a little blog post of work completed or any issues that are preventing you from working to our wiki page. Include your name and the date when you write that. Please write that post by the end of the day March 10, so that I can get my report to Reilly before our Friday meeting. The way to write is to click the edit button at the top right of this page. An example update is included at the bottom.

Thanks all! I hope things go smoothly and splitting the work up like this helps. If you have a better idea, please let me know!!

## Updates for Assignment 1:
Linnea 02/28/2022: today I created this assignment. After I complete my work, I will update the team here with how things went 😃  

Sophie 03/04/2022: Hi all. Working on this but was just wondering if we're including things like collection date, lake IDs, lat/lon stuff? 
--------Hey! this is Linnea 3/7 - thanks for asking this Sophie! So the datasets located in this folder: https://github.com/swulfing/STOICH.Aim1/tree/main/Data/other_vars_datasets contain column headers LAT, LON, SITE_ID, ECO_TYPE, DATE_COL, VARIABLE, RESULT, UNIT. Please keep all headers the same. Your job is to filter the datasets to keep the variables discussed above in the post and to standardize units. No need to change anything else or work with the raw datasets if you don't have to. I've already put in a lot of work to make these "tidy" datasets :) 

Daniel Gschwentner 03/09/2022: Edited the data but kept in extra variables such as total organic N, total oxidised N, total inorganic N: no partiuclate data in this data set. Let me know if I should kick the supplementary N variables....

Sophie Wulfing 03/09/2022: ^ I also kept other N and P variables. Used field pH measurements. If the metadata didn't explicitly say units were "no3 as n" I assumed they were just the no3 weights and converted them.

Daniel Gschwentner 04/09/2022: ^ To echo Sophie's point, I did a similar thing with NO3, NO2, NH4 and NH3 and converted them to NO4 as N, etc using the weights. For any form of total N or P, I assumed that it was TN as N, etc.
Also, I converted NO3 mg/L to NO3 as N in EU data set; I was unsure whether this was already standardised as the name in the data set did not imply so; @Linnea could you confirm that NO3 in EU needed converting to NO3 as N? If not, I can easily change...

Linnea 03/10 -- Thanks @Daniel and @Sophie for bringing this up. The NO3 as N, PO4 as P data were already standardized to as N and as P in all the datasets. If you could amend your code and resave the datasets when you have time that would be super helpful! Thank you!! 

Daniel 04/09/2022 ^ @Linnea: re-ran code and uploaded data with fix for NO3 as N. Thanks!

Linnea 03/10/22: Completed formatting NEON and data from EDIC that Daniel sent via email on 2-16. Only 2 of those 8 datasets were appropriate for our use. I confirmed with Uche that he is working on this assignment today. Next steps for data organization team will be to determine minimum observations per site. 

Daniel 03/17/22: Cleaned and uploaded NRC data. Some issues
N.B.!!!! For the NRC data set following parameters have issues:
- Calcium: doesn't exist in data set.
- Chloride: only dissolved fraction present.
- Sodium: only dissolved fraction present.
- Potassium: only dissolved fraction present.
- Magneisum is the sum of the particulate and dissolved fractions.
- Assuming following vars are already converted to N based on names and prior information: AMMONIA DISSOLVED MG/L N, 
- Particulate P calculated as TP - Dissolved P
Lots of dissolved N that I did not include in data tidying.
