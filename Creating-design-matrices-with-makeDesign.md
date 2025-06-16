Before trying to generate your design matrices, make sure that [your R environment is set up correctly.](https://github.com/cmig-research-group/cmig_tools/wiki/Setting-up-R-environment-to-use-makeDesign.R)

When running FEMA with ABCD data using the FEMA_wrapper function, the design matrix supplied to `FEMA_wrapper` needs to be in a specific format with specific variables included. The participant ID, visit ID, family ID and age variables __must__ be included as the first 4 columns, in that order, for use by FEMA to intersect with imaging data and calculate random effects.

The variables included in the design matrix from column 5 onwards will comprise the design matrix used by FEMA. This means that if you wish to include age as a predictor in your model, you need to include it in your design matrix.

We have created an R function called `makeDesign` that creates a tab-separated file with the exact structure expected by FEMA. This function also checks for rank deficiency, adds an intercept, and dummy codes categorical variables.

The following R tutorial outlines how to combine variables from different ABCD instruments and input them to makeDesign to create design matrices for the FEMA package. It includes how to create design matrices for the following types of analyses:
* cross-sectional analysis to model the inter-subject variability associated with your predictors while accounting for repeated measures if you include multiple time points;
* longitudinal analysis to model both the inter-subject and intra-subject variability associated with predictors of your choice across multiple time points;
* analyses including interactions;
* mediation analysis.

Spline regression analysis for testing non-linearity in the predictor variables is covered in the Spline Analysis tutorial.

# Download your data
Download the concatenated imaging data that you wish to use in your analyses. 

Download the non-imaging tabulated data from DEAP. Your DEAP dataset must include the following variables: 
1. `participant_id`
1. `session_id` (visit ID)
1. `ab_g_stc__design_id__fam` (family ID)
1. `ab_g_dyn__visit_age` (age)

The following example uses a dataset downloaded as a csv file, but you can use any format that can be read into R. For larger datasets it is recommended that you download data in the parquet format because it offers more efficient storage & compression, faster read performance, schema & data type support, parallel processing & big data compatibility and reduced I/O operations.

It is strongly recommended that you only include data from participants whose MRI data pass QC for the modality you wish to analyze. This information is included in the ABCD → Core → Imaging → Quality Control table in DEAP. The variable names are `mr_y_qc__incl__{modality}_indicator`.

# Create your design matrix
## Loading your DEAP dataset in R
If you choose to not use [our .yml file to set up a conda environment ](https://github.com/cmig-research-group/cmig_tools/wiki/Setting-up-R-environment-to-use-makeDesign.R) for `makeDesign`, you still need to install and load the necessary R libraries:
```
install.packages(c('tidyverse', 'psych', 'ordinal', 'pracma', 'plyr',  'dplyr', 'Matrix', 'arrow'))
```

 Load the data from DEAP
```
fname_deapdata1 <- '/path/to/phenotype/data/datafile1.parquet'
deapdata1 <-  read_parquet(fname_deapdata1)
```

If the variables you wish to include in your analysis are spread across different DEAP datasets, combine these into a single data frame. You can do this manually: 
```
fname_deapdata2 <- '/path/to/phenotype/data/datafile2.parquet'
deapdata2 <-  read_parquet(fname_deapdata2)
deapdata <- join(deapdata1, deapdata2, by=c('participant_id', 'session_id'))
```

If you wish to create new variables from existing ones, for example combine the household income and parental education variables into a single variable each, you can do so as follows: 
```
# income 
deapdata$ab_p_demo_comb_income <- coalesce(deapdata$ab_p_demo__income__hhold_001, deapdata$ab_p_demo__income__hhold_001__v01)
# education
deapdata$ab_p_demo_prnt_ed <- coalesce(deapdata$ab_p_demo__ed__slf_001, deapdata$ab_p_demo__ed__slf_001__v01, deapdata$ab_p_demo__ed__slf_001__v02)
```

As mentioned previously, we strongly recommend restricting your analysis to participants whose MRI data pass QC, thus we filter out any data that do not pass QC, using the dMRI flag as an example. 
```
idx_dmri_inc <- which(deapdata$mr_y_qc__incl__dmri_indicator==1)
deapdata_dmri_inc <- deapdata[idx_dmri_inc,]
```

Depending on your analysis you may wish to convert “Don’t know”, coded as 999, and/or “Refuse to answer”, coded as 777, into NAs. This is either encouraged nor discouraged, and is entirely case specific. 
```
# empty values
deapdata_dmri_inc[deapdata_dmri_inc == ''] <- NA	
# 999 ("Don't know")
deapdata_dmri_inc[deapdata_dmri_inc == 999] <- NA
# 777 ("Refuse to answer")
deapdata_dmri_inc[deapdata_dmri_inc == 777] <- NA
```

## Design matrix for cross-sectional analysis
Make sure that R knows where to find the makeDesign function:
```
source('/path/to/cmig_tools/cmig_tools_utils/r/makeDesign.R')
```

Define the path to the directory where you would like to save out your design matrix:
```
outpath <- '/path/to/design/matrix/directory'
```

Define the name of the design matrix file:
```
fname <- 'designMat1.txt'
outfile <- paste0(outpath, '/', fname) 
```

Specify the variables you wish to include your analysis. Continuous (`contvar`) and categorical (`catvar`) variables are handled differently by makeDesign, so they are specified separately. For this example, we’ve included variables which we recommend be included in most analyses as standard covariates (i.e., top 10 genetic principal components, sex, scanner software and device):
```
# specify continuous variables
contvar <- c('ab_g_dyn__visit_age', 'ab_g_stc__gen_pc__01', 
		'ab_g_stc__gen_pc__02', 'ab_g_stc__gen_pc__03', 
		'ab_g_stc__gen_pc__04', 'ab_g_stc__gen_pc__05',
		'ab_g_stc__gen_pc__06', 'ab_g_stc__gen_pc__07', 
		'ab_g_stc__gen_pc__08', 'ab_g_stc__gen_pc__09', 
		'ab_g_stc__gen_pc__10')
# specify categorical variables 
catvar <- c('ab_g_stc__cohort_saab', 'ab_g_dyn__design_mr__software', 
		'ab_g_dyn__design_mr__serial')
```

Specify the time points for which you wish to extract data:
```
time <- c('ses-00A', 'ses-02A', 'ses-04A', 'ses-06A') 
```

Run makeDesign:
```
des1 <- makeDesign(deapdata_dmri_inc, outfile, time, contvar=contvar, catvar=catvar, delta=NULL, interact=NULL, subjs=NULL, demean=TRUE)
```

You can modify multiple flags when running `makeDesign` (they are all set to `NULL` by default). The most important flag is the `demean` flag, which specifies whether or not continuous variables should be demeaned. The default is set to `FALSE`, although, for this example, we have set `demean` to `TRUE`. The other flags are covered in later steps of the tutorial.

## Design matrix for longitudinal analysis
The following describes how to set up a design matrix for longitudinal analysis, to model both the inter-subject and intra-subject variability associated with predictors of your choice across multiple time points. The following example creates a design matrix to model longitudinal changes associated with age, with the same covariates as the cross-sectional analysis example above.

Specify a different name for your design matrix:
```
fname <- 'designMat2.txt'
outfile <- paste0(outpath, '/', fname) 
```

As we want to model variability associated with change in age, it is no longer included in `contvar`. Age is now specified using the `delta` flag, which separates the age variable into its baseline value (or the earliest time point you specify) and the change in age. The column names output in the design matrix for variables specified with the `delta` flag are saved as `{variable}_base` and `{variable}_delta` , so the age variable will be saved as `ab_g_dyn__visit_age_base` and `ab_g_dyn__visit_age_delta`.
```
delta <- c('ab_g_dyn__visit_age');
```

We specify the other inputs as before:
```
# specify continuous variables
contvar <- c('ab_g_stc__gen_pc__01', 
		'ab_g_stc__gen_pc__02', 'ab_g_stc__gen_pc__03', 
		'ab_g_stc__gen_pc__04', 'ab_g_stc__gen_pc__05',
		'ab_g_stc__gen_pc__06', 'ab_g_stc__gen_pc__07', 
		'ab_g_stc__gen_pc__08', 'ab_g_stc__gen_pc__09', 
		'ab_g_stc__gen_pc__10')
# specify categorical variables 
catvar <- c('ab_g_stc__cohort_saab', 'ab_g_dyn__design_mr__software', 
		'ab_g_dyn__design_mr__serial')

# time points to include
time <- c('ses-00A', 'ses-02A', 'ses-04A', 'ses-06A') 
```

And run makeDesign:
```
des2 <- makeDesign(deapdata_dmri_inc, outfile, time, contvar=contvar, catvar=catvar, delta=delta, interact=NULL, subjs=NULL, demean=TRUE)
```

## Design matrix with interactions
The following section describes how to create a design matrix that includes interactions. This example uses a cross-sectional model that includes an interaction between sex and age, as well as the standard covariates.
Again, we specify a new file name:
```
fname <- 'designMat3.txt'
outfile <- paste0(outpath, '/', fname)
```

Both age and sex are included explicitly in contvar and catvar , respectively, as we want to model the main effect of age and sex in addition to their interaction:
```
# specify continuous variables
contvar <- c('ab_g_dyn__visit_age', 'ab_g_stc__gen_pc__01', 
		'ab_g_stc__gen_pc__02', 'ab_g_stc__gen_pc__03', 
		'ab_g_stc__gen_pc__04', 'ab_g_stc__gen_pc__05',
		'ab_g_stc__gen_pc__06', 'ab_g_stc__gen_pc__07', 
		'ab_g_stc__gen_pc__08', 'ab_g_stc__gen_pc__09', 
		'ab_g_stc__gen_pc__10')
# specify categorical variables 
catvar <- c('ab_g_stc__cohort_saab', 'ab_g_dyn__design_mr__software', 
		'ab_g_dyn__design_mr__serial')

# time points to include
time <- c('ses-00A', 'ses-02A', 'ses-04A', 'ses-06A') 
```

The interaction term is specified using the convention ab_g_dyn__visit_age*ab_g_stc__cohort_saab:
```
interact <- c('ab_g_dyn__visit_age*ab_g_stc__cohort_saab');
```

Now run makeDesign:
```
makeDesign(deapdata_dmri_inc, outfile, time, contvar=contvar, catvar=catvar, delta=NULL, interact=interact, subjs=NULL, demean=TRUE, quadratic=NULL)
```

## Design matrix for mediation
The following section describes how to create design matrices for a mediation analysis. This code will produce two design matrices, or nested models: one termed `_reduced` and the other termed `_full`. In this example, the mediator is waist circumference, `ph_y_anthr__waist_001`.
The full model will include all of the independent variables specified in `contvar` and `catvar`, while the reduced model will have all of these variables, excluding the mediator.
Using this code ensures the two design matrices have the same number of subjects and are nested.
We specify a new output file name, `catvar`, and time as before, and we include `ph_y_anthr__waist_001` in `contvar`:
```
fname <- 'designMat4.txt'
outfile <- paste0(outpath, '/', fname) 

# specify continuous variables
contvar <- c('ab_g_dyn__visit_age', 'ab_g_stc__gen_pc__01', 
		'ab_g_stc__gen_pc__02', 'ab_g_stc__gen_pc__03', 
		'ab_g_stc__gen_pc__04', 'ab_g_stc__gen_pc__05',
		'ab_g_stc__gen_pc__06', 'ab_g_stc__gen_pc__07', 
		'ab_g_stc__gen_pc__08', 'ab_g_stc__gen_pc__09', 
		'ab_g_stc__gen_pc__10', 'ph_y_anthr__waist_001')
# specify categorical variables 
catvar <- c('ab_g_stc__cohort_saab', 'ab_g_dyn__design_mr__software', 
		'ab_g_dyn__design_mr__serial')

# time points to include
time <- c('ses-00A', 'ses-02A', 'ses-04A', 'ses-06A') 
```

We then add a mediator:
```
mediator <- 'ph_y_anthr__waist_001'
```

And run makeDesign:
```
makeDesign(deapdata_dmri_inc, outfile, time, contvar=contvar, catvar=catvar, delta=NULL, interact=NULL, subjs=NULL, demean=TRUE, quadratic=NULL, mediator=mediator)
```

## Additional flags in `makeDesign`
The additional flags in `makeDesign` that we have not covered explicitly are `quadratic` and `subjs`.
If you wish to include a quadratic term for independent variable(s) you can supply a list of terms to quadratic, in the same way that we assign variables to supply `contvar` and `catvar`.
If you wish to limit your analysis to a specific subset of participants, you can use the `subjs` flag. You can supply this flag with the full path to a text file (with no header) containing a list of participant IDs of interest. 


