# Introduction

This manual provides a step-by-step guide to harmonizing census and survey data for the purposes of small area estimation (SAE). More specifically, we describe how to create harmonized files of census data from IPUMS International (IPUMSI) and survey data from Demographic and Health Surveys (DHS). These harmonized data files can subsequently be used to construct SAE models for DHS indicator variables.

To motivate the technical instructions in this manual, we consider a case study involving data from the West African nation of Sierra Leone. Our objective is to construct SAE models for three DHS indicators: (1) Any contraceptive use, (2) modern contraceptive use, and (3) unmet need. To do so, we need to assemble harmonized data sets containing all the relevant predictor variables appearing in both the 2015 IPUMS sample and the 2019 DHS sample, as well as the appropriate geographic variables.





\pagebreak

# Step 1: Download data

## Step 1A: IPUMS data and shapefiles

Navigate to the [IPUMS International homepage](https://international.ipums.org/international). If this is your first time downloading data from IPUMS International, you will need to register for an account by clicking the blue "Register" button. If you already have an IPUMS International account, click the "Log In" button in the top right corner of the page.

Once you have logged into your account, you can begin creating a census data extract. Proceed as follows:

1. Click on "Select Data".
2. Click the blue "Select Samples" button in the top left corner.
3. You should see a column of countries, each with a corresponding row of years for which data are available. Identify the country of interest and check the box to the left of the year for which you would like to download the data. Then click the blue "Submit Sample Selections" button near the top of the page.
4. You should now have one sample in your data cart. Next, mark the circular button next to either "Harmonized Variables" or "Source Variables", depending on which type of variable you would like to use in your analysis. There is no wrong answer here — either harmonized variables or source variables can be used successfully for small area estimation. To read about the differences between the two, see the [IPUMS International FAQ page](https://international.ipums.org/international-action/faq). For the Sierra Leone case study, we will use source variables.
5. Click the "Display Options" button in the top right corner of the page. Under the "Variable groups" heading, select "Show all groups together". Then click "Apply Selections".
6. You should now see a long list of variables. Add all of them to your data cart by clicking the circular plus sign next to each variable. Once you have filled your cart with all of the variables, click the blue "View Cart" button in the upper right corner of the page.
7. Take a quick look at the list of variables on the next page and verify that everything looks correct. Then click the blue "Create Data Extract" button.
8. This will bring you to the extract request page. In the row labeled "Data Format", click on the word "Change". Then, under the "Data Format" heading, change the format from "Fixed-width text (.dat)" to "SPSS (.sav)". Then click the "Apply Selections" button at the bottom of the page.
9. If you'd like, you can add a short description of your data extract. Then click "Submit Extract".
10. This will bring you to a page where you can download your extract. Depending on the size of the extract you created, it may take a little while to process. You will receive an email when it is ready to download. To download your data, click the green "Download SPSS" button.
11. Give the downloaded file a meaningful name and move it to a suitable directory.

You will also need to download the shapefile for the sample you selected above. For most small area estimation models, the initial model will be constructed at IPUMS's first administrative level using the survey data, and the model will make predictions at IPUMS's second administrative level using the census data. In the case of Sierra Leone, for example, the DHS indicators are modeled at the district level (first administrative level), and predictions are made at the chiefdom level (second administrative level).

Navigate to IPUMS International's [GIS boundary files page](https://international.ipums.org/international/gis.shtml). Proceed as follows:

1. Click on "Year-specific second-level geography".
2. You should see a list of countries, along with a row of years for which the geographic data are available. Identify your country of interest and click the year for which you downloaded data above.
3. This will download a folder containing the corresponding shapefiles. Rename the folder if you'd like, and then move it to the directory from Step 11 above.



## Step 1B: DHS data and shapefiles

Navigate to the [DHS homepage](https://dhsprogram.com) and click on "Login" at the top of the page. If this is your first time downloading DHS data, you will need to register for a new account. If you have downloaded DHS data before, you can log into your existing account.

Once you have logged into your account, proceed as follows to download the survey data and corresponding shapefiles:

1. Hover over the "Data" menu at the top of the page and select "Download Datasets".
2. In the blue "Select Country" dropdown menu, select the country of interest.
3. You should see a list of surveys from the country of interest. Out of all the Standard DHS samples (see the "Type" column), identify the one closest in year to the IPUMS sample from Step 1A. Ideally, there should be no more than a four- or five-year gap between the IPUMS and DHS samples. In the "Survey Datasets" column, click on "Data Available" for this sample.
4. This will bring you to a page containing a long list of data files. Under the "Individual Recode" heading in the "Survey Datasets" section, download the .zip file for the SPSS dataset (.sav). Once this .zip file is downloaded, unzip it. Give the downloaded files meaningful names and place them in the directory from Step 11 above.
5. Under the "Geographic Data" heading in the "Geographic Datasets" section, download the .zip file for the shape file (.shp). Once this .zip file is downloaded, unzip it. Give the downloaded files meaningful names and place them in the directory from Step 11 above.





\pagebreak

# Step 2: SAE preliminaries

## Step 2A: Identify DHS variables of interest

After downloading the data, the first step is to identify which DHS indicator(s) you are interested in modeling. DHS samples contain many variables that record information about a wide range of topics, including health behaviors, family planning, and more. Since the processes of data harmonization and SAE modeling are often motivated by a specific real-world problem, it is likely that you have already identified the indicator(s) of interest.

At this stage, it is helpful to note the name(s) of the DHS variable(s) that can be used to construct these indicator(s). Each variable name is a string of capital letters and numbers, usually beginning with "V".

For the Sierra Leone case study, we are interested in three indicators:

1. Any contraceptive use (constructed using V313)
2. Modern contraceptive use (constructed using V313)
3. Unmet need (constructed using V626)



## Step 2B: Determine target population

Next, you should determine the target population for your analysis — i.e., the demographic subset that is comparable across the IPUMS and DHS samples. Four characteristics that often (but not always) define the target population are:

1. Sex
    - Since censuses collect data for respondents of both sexes, this is primarily a concern for the DHS sample. Are the DHS indicators of interest recorded for women only, men only, or both? (Note that if you know this in advance, you can also filter by sex when downloading the DHS data in Step 1B.)
2. Age
    - Since censuses collect data for respondents of all ages, this is primarily a concern for the DHS sample. DHS typically collects data only for individuals aged 15-49 (or 15-59).
3. Household ownership
    - Were the data in each sample collected from individuals in private households, collective dwellings, or both? This needs to be confirmed for both the IPUMS and DHS samples. DHS typically collects data only from private households, but censuses may collect data from collectives for some variables. This information can be retrieved from census documentation, which is often available on either the IPUMS website or the national statistical office of the country of interest. It can also be useful to check the [universe tab](https://international.ipums.org/international-action/variables/SL2015A_0404#universe_section) for individual variables in the IPUMS sample.
4. Residence status
    - Were the samples extracted from a de jure population or a de facto population? In a de jure survey/census, each respondent is enumerated based on their usual residence, regardless of where they are located on the day of the survey/census. In a de facto census, each respondent is enumerated based on their location on the day of the survey/census, regardless of where they usually reside. De jure/de facto status can usually be retrieved from census and DHS documentation.

In some cases, other variables (e.g., marital status, household occupancy/vacancy) may also shape the target population. It is important to consider the unique circumstances of your research question and analysis plan. For the Sierra Leone case study, the target population is the de facto population of women aged 15-49 in occupied, private households.





\pagebreak

# Step 3: Data preparation

For the remainder of this manual, we will illustrate the processes of data cleaning and harmonization using data from Sierra Leone. Please note that while the general procedures in Steps 3, 4, and 5 are applicable to other SAE projects, the specific tasks required for other projects may vary.

If you do not already have `R` and `RStudio` downloaded on your computer, you will need to download them before proceeding. [This page](https://cran.r-project.org) provides instructions for downloading `R`, and [this page](https://www.rstudio.com/products/rstudio/download/) provides instructions for downloading `RStudio`. Once you have downloaded them, create a new R script called `[Country name] harmonization.R`.



## Step 3A: Packages and user-defined functions

Before reading in the data sets you downloaded in Step 1, load the following packages into `R` using the `library()` function:

\fontsize{9}{11}
```{r warning = FALSE, eval = FALSE}
library(foreign)
library(tibble)
library(haven)
library(expss)
library(dplyr)
library(openxlsx)
```
\fontsize{11}{11}

We will also make use of four user-defined functions that are designed to clean up the harmonization process: `compare_categories()`, `new_var_label()`, `write_ipums_output()`, and `write_dhs_output()`. See the Appendix to read about these functions in detail. Feel free to ignore these details for now, though — you can always refer back to them later.



## Step 3B: IPUMS data preparation

First, identify the path to the IPUMS data file you downloaded in Step 1A:
\fontsize{9}{11}
```{r warning = FALSE, eval = FALSE}
path_ipums = "~/_OriginalData/SierraLeoneIPUMS2015/sl2015a_ipums.sav"
```
\fontsize{11}{11}

Next, store the IPUMS data file as a data frame. It may be helpful to store an original version of the data frame and make a copy for your actual analysis:
\fontsize{9}{11}
```{r warning = FALSE, eval = FALSE}
# Store original
sl2015_ipums_orig = read.spss(path_ipums, to.data.frame = TRUE)

# Make copy
sl2015_ipums = sl2015_ipums_orig
```
\fontsize{11}{11}

For the Sierra Leone data, it is necessary to convert age to a numeric variable, as it was categorical by default. This is an example of a country-specific data cleaning task. You may not need to do this for other countries, but you may also find that adjustments need to be made for other variables.
\fontsize{9}{11}
```{r warning = FALSE, eval = FALSE}
levels(sl2015_ipums$SL2015A_AGE)[1:3] = c("0", "1", "2")

levels(sl2015_ipums$SL2015A_AGE)[which(levels(sl2015_ipums$SL2015A_AGE) == "101+ years")] = "101"

sl2015_ipums$SL2015A_AGE = as.numeric(sl2015_ipums$SL2015A_AGE) - 1
```
\fontsize{11}{11}

Finally, filter the data frame to obtain the target population identified in Step 2B. You may need to explore the data frame a bit to figure out how to do this.
\fontsize{9}{11}
```{r warning = FALSE, eval = FALSE}
sl2015_ipums = sl2015_ipums[(sl2015_ipums$SL2015A_SEX == "Female" & 
                               sl2015_ipums$SL2015A_AGE >= 15 & sl2015_ipums$SL2015A_AGE <= 49 &
                               sl2015_ipums$SL2015A_HHTYPE == "Household"),]
```
\fontsize{11}{11}


## Step 3C: DHS data preparation

Here, we essentially reapply the procedures from Step 3B for the DHS sample. First, identify the path to the DHS data file you downloaded in Step 1B:
\fontsize{9}{11}
```{r warning = FALSE, eval = FALSE}
path_dhs = "~/_OriginalData/SierraLeoneDHS2019/SL_2019_DHS_10012021_1417_61748/SLIR7ASV/SLIR7AFL.SAV"
```
\fontsize{11}{11}

Next, store the DHS data file as a data frame. Again, it may be helpful to store an original version of the data frame and make a copy for your actual analysis:
\fontsize{9}{11}
```{r warning = FALSE, eval = FALSE}
# Store original
sl2019_dhs_ir_orig = read.spss(path_dhs, to.data.frame = TRUE)

# Make copy
sl2019_dhs_ir = sl2019_dhs_ir_orig
```
\fontsize{11}{11}

At this point, you may need to clean the data and/or filter it in some way to obtain the target population, much like we did in Step 3B. For the DHS data from Sierra Leone, neither of these tasks were necessary.

Next, you will need to rescale the individual sample weight variable (`V005`) by dividing it by 1,000,000. Then use the user-defined function `new_var_label()` to assign a label to the new weight variable. This new variable label should be the original label concatenated with "(recode)".
\fontsize{9}{11}
```{r warning = FALSE, eval = FALSE}
# Rescale sample weight
sl2019_dhs_ir$V005R = sl2019_dhs_ir$V005/1000000

# Add variable label
sl2019_dhs_ir = new_var_label(sl2019_dhs_ir,
                              "Women's individual sample weight (6 decimals) (recode)")
```
\fontsize{11}{11}



## Step 3D: Identify variables to harmonize

The next step is to identify all the variables that (1) appear in both the IPUMS and DHS samples and (2) could reasonably be used to predict the DHS indicator(s) listed in Step 2A. Here are some common predictor variables that are likely to appear in both the IPUMS and DHS samples:

- Age
- Marital status
- Educational attainment
- Religion
- Number of children ever born
- Number of children surviving
- Urban/rural status
- Employment status
- Occupation
- Literacy
- Primary language
- Ethnicity
- Relationship to household head
- Ownership of durable goods (e.g., car, bicycle, refrigerator, television, radio, phone)
- Household characteristics (e.g., floor material, roof material, wall material, water source, electricity, toilet, cooking fuel)

Note that this list is just a starting point — you may find other variables with predictive potential that appear in both samples.

In some cases, one variable in either the IPUMS or DHS sample may be comparable with a combination of two or more variables in the other sample. For example, variable `V125` from the Sierra Leone DHS data records whether the individual resides in a household that owns a car or a truck. However, in the Sierra Leone IPUMS data, this information is split up into two variables: `SL2015A_CAR` records whether the individual lives in a household that owns a car, while `SL2015A_TRUCK` records whether the individual lives in a household that owns a truck.

You will also need to harmonize the survey area variable, which is typically the first IPUMS administrative level. This variable should, by the principles of SAE, appear in both the DHS sample and the IPUMS sample. In the case of Sierra Leone, district is the survey area variable.

I would suggest making a spreadsheet to keep track of the variable names from each sample. Here is a short example for the Sierra Leone data:
\fontsize{9}{11}
```{r message = FALSE, warning = FALSE, echo = FALSE}
library(knitr)

example = data.frame(var = c("Age", "Marital status", "Educational attainment",
                             "Religion", "Children born"),
                     dhs = c("V013", "V501", "V149", "V130", "V201"),
                     ipums = c("SL2015A_AGE", "SL2015A_MARST",
                               "SL2015A_EDATTAIN", "SL2015A_RELIG",
                               "SL2015A_CHBORN"))

kable(example, col.names = c("Variable", "DHS", "IPUMS"), align = "c")
```
\fontsize{11}{11}

At this stage, you should also identify the census area variable, which is typically the second IPUMS administrative level. By the principles of SAE, this variable should appear in the IPUMS sample, but not the DHS sample. Thus, you cannot harmonize the census area across the two samples, but it is worthwhile to identify the variable name associated with it. In the case of Sierra Leone, chiefdom is the census area variable.



## Step 3E: Create supporting files

The final step before beginning the harmonization process is to create some supporting documents that will help you along the way.

First, in Excel, create a blank workbook called `[Country name] Harmonization - Output.xlsx`. You will send weighted frequency tables of the harmonized variables to this workbook in Step 4. Also, in `R`, use the `createWorkbook()` function to create an empty object that will help you send the harmonized output to Excel.
\fontsize{9}{11}
```{r warning = FALSE, eval = FALSE}
sl_harmonization_output = createWorkbook()
```
\fontsize{11}{11}

Next, in Excel, create a blank workbook called `[Country name] Harmonization - Recodes.xlsx`. You will use this to stay organized during the process of category harmonization. Each sheet of this workbook should look something like the following: