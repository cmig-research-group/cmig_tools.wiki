`FEMA_wrapper` is a function designed to simplify analysis using ABCD Study data. Here, we focus on the most frequently adjusted parameters but details on all parameters are given in the function documentation. 

You will need adequate memory to be able to load ABCD concatenated data:
* ~32GB for voxelwise data
* ~13GB for vertexwise data

# Required inputs for FEMA_wrapper
The slowest part of running FEMA is loading the imaging data. To save time, FEMA allows you to run multiple design matrices with the same imaging data (e.g., multiple design matrices to be run with the RNI data). Therefore, you can supply `FEMA_wrapper` with a cell array of a single file path or multiple file paths as separate rows:
```
% option 1 - single design matrix 
fname_desmat = {'/path/to/design/matrix1.txt'};

% option 2 - multiple design matrices 
fname_desmat = {'/path/to/design/matrix1.txt'; '/path/to/design/matrix2.txt'; '/path/to/design/matrix2.txt'; '/path/to/design/matrix2.txt'; }; 
```

You also need to specify the output directory where your results will be saved. The number of output directories must match the number of input directories. 
```
% option 1 - single design matrix 
dirname_out = {'/path/to/output1'};

% option 2 - multiple design matrices 
dirname_out = {'/path/to/output1'; '/path/to/output2'; '/path/to/output3'; '/path/to/output4'; }; 
```

FEMA expects a specific directory structure for the concatenated imaging data. Users should maintain the original directory structure from the download and avoid making any modifications to it. It should be `{datatype}/{modality}/{phenotype}.mat`, where:
1. `datatype` is either `corrmat`, `vertexwise`, `voxelwise`; 
1. modality will be dependent on the `datatype`
1. vertexwise data:  includes `dti`, `rsi`, `smri`, `surf`, `tfmri`;
1. voxelwise data:  `dti`, `roi`, `rsi`, `smri`, `tfmri`;
1. corrmat: `rsfmri`, `tfmri`;
1. `phenotype` will pertain to your phenotype of interest, e.g., surface area or cortical thickness for vertexwise sMRI data. 
See the ABCD Release Notes for more details. 

You need to specify the path to the imaging data directory:
```
dirname_imaging = '/path/to/imaging/directory/datatype/modality';
```

Next, you need to specify the `datatype` you wish to analyse. The options are `voxel`, `vertex`, `corrmat`, and `external`. (`external` allows you to work with non-ABCD or non-imaging/concatenated data.) Here, we will focus on ABCD data, using vertexwise cortical surface data as our example: 
```
datatype='vertex';
```

You must specify the imaging phenotype of interest. This will be the stem of the filename for the phenotype you are interested in. For example, the stem for vertexwise cortical surface area data with no smoothing is `area_sm0`, and the stem for voxelwise RNI data is `rni`. More details are given in the ABCD Release Notes. For the vertexwise data, each hemisphere is saved separately, however, FEMA will automatically read in both. In our example, we specify that we want the vertexwise cortical surface area data with the highest level of smoothing: 
```
fstem_imaging = 'area_sm1000'; 
```

We are ready to run FEMA! 
```
FEMA_wrapper(fstem_imaging, fname_desmat, dirname_out, dirname_imaging, datatype); 
```

# Optional inputs to FEMA
There are many optional parameters you can specify from `FEMA_wrapper`. Here, we cover a few of the most commonly used parameters, for more details see the function documentation. We will assume that the required inputs are already specified as above. 


## Normalising the imaging data 
You can choose to apply variance normalisation, inverse rank normalisation, or no normalisation to the imaging data. The default is no normalisation, however, the other two options can be supplied with the ranknorm and varnorm flags. In this example, we will apply inverse rank normalisation and not variance normalisation. 
```
ranknorm = 1; 
varnorm = 0; 
```

You then can run FEMA as follows: 
```
FEMA_wrapper(fstem_imaging, fname_desmat, dirname_out, dirname_imaging, datatype, 'ranknorm', ranknorm, 'varnorm', varnorm); 
```

## Mediation
In the [makeDesign tutorial](https://github.com/cmig-research-group/cmig_tools/wiki/Creating-design-matrices-with-makeDesign) we outline how to create coupled design matrices for mediation analysis. 

To run the mediation analysis in FEMA, provide the path to the coupled design matrices: 
```
fname_desmat = {'/path/to/desmat_full.tx'; '/path/to/desmat_reduced.txt'};
```

Set mediation to 1: 
```
mediation = 1; 
```

Run FEMA_wrapper:
```
FEMA_wrapper(fstem_imaging, fname_desmat, dirname_out, dirname_imaging, datatype, 'ranknorm', ranknorm, 'varnorm', varnorm, 'mediation', mediation); 
```

## Random effects
As a mixed analysis tool, you can specify the random effects you wish to estimate in your model. For a complete description of the random effects in FEMA see [Parekh et al., HBM 2024, and Smith et al., Cerebral Cortex 2024](https://onlinelibrary.wiley.com/doi/10.1002/hbm.26579). 

The options are
* family relatedness (F)
* subject - required for longitudinal analyses (S)
* error (E) - always required
* additive genetic relatedness (A) - must include file path to genetic relatedness data
 
The default is `{'F','S','E'}`. If you choose to include `A`, you need to specify the path to the genetic relatedness data via the `pihat_file` flag. To include all four random effects: 
```
randEff = {'F','S','E', 'A'}
fname_pihat = '/path/to/genetic/data';
```

Run FEMA: 
```
FEMA_wrapper(fstem_imaging, fname_desmat, dirname_out, dirname_imaging, datatype,'RandomEffects', randEff, 'pihat_file', fname_pihat); 
```

## Permutations 
You can run permutation testing in FEMA by specifying the number of permutations and the type of permutations. The permutation type can be specified by permtype as either `wildbootstrap` or  `wildbootstrap-nn`, and the number of permutations can be specified using `nperms`:
```
nperms = 10000;
permtype = 'wildbootstrap'; 
```

Run FEMA: 
```
FEMA_wrapper(fstem_imaging, fname_desmat, dirname_out, dirname_imaging, datatype,'nperms', nperms, 'permtype', permtype);
```

## Save outputs as nifti
You can save the outputs of FEMA as nifti files by specifying the output option as nifti. 
```
output = 'nifti'; 
```

And run FEMA:
```
FEMA_wrapper(fstem_imaging, fname_desmat, dirname_out, dirname_imaging, datatype,'output', output); 
```

# FEMA_wrapper outputs 
## Statistical maps 
### Beta coefficients
```
beta_hat: [98x151937 single]
vol_beta_hat: [100x100x130x98 double]
```

`beta_hat` is a matrix of the estimated beta coefficients .If contrasts are specified, the first c rows are the estimates for the contrasts. Each row contains the beta coefficients for each column/variable of your design matrix. The columns are the voxels within the brain mask. 

`vol_beta_hat` is a 4D volume of estimated beta coefficients; if contrasts are specified, the first c volumes (the first c indices of the 4th dimention) are the estimates for the contrasts. 

You can convert beta_hat into 4D volume using the `fullvol` function:
```
new_beta_hat_vol = fullvol(beta_hat, mask); 
```

### Standard error
```
beta_se: [98x151937 single]
```

`beta_se` is a matrix of estimated standard error for the beta coefficients; if contrasts are specified, the first c rows are the standard errors for the contrasts

### Z scores 
```
vol_z: [100x100x130x98 double]
zmat: [98x151937 double]
```

`zmat` and `vol_z` are the matrix and 4D volume, respectively, of the estimated Z statistics (beta/SE), the rows and columns are specified in the same way as for beta_hat. If contrasts are specified, the first c rows are the Z statistics for contrasts

### p-values
```
logpmat: [98x151937 double]
```

`logpmat` is the matrix of log10(p) values; where the sign reflects the sign of the Z statistics. If contrasts are specified, the first c rows are the log10(p) values for contrasts; note that the p values are signed. 
To calculate -log10(p)
```
pmat = normcdf(-abs(zmat))*2;
logpmat_new = -log10(max(realmin, pmat));
```

Which you can convert it into a 3D volume using `fullvol` again
```
vol_logpmat_new = fullvol(logpmat_new, mask);
```

## Summary of inputs and analysis parameters 
Column names for the model
```
colnames_model: {1x98 cell}
```

Additional contrasts used 
```
contrasts: []
```

Data type analysed
```
datatype: 'voxel'
```

Time point (session) IDs
```
eid: {3326x1 cell}
```
Participant IDs
```
iid: {3326x1 cell}
```
Summary of your input parameters
```
inputs: [1x1 inputParser]
```

Brain mask from the atlas 
```
mask: [100x100x130 double]
```

A list of the parameters saved
```save_params: [1x1 struct]
```

Final design matrix used in the analysis 
```
X: [3326x98 double]
```

## Variance estimates from the model
Covariance of design matrix coefficients at each voxel
```
coeffCovar: [98x98x151937 double]
```

Normalized estimates of variance components for each random effect in the order in which RandomEffects are defined
```
sig2mat: [3x151937 single]
```

Total residual variance for each voxel. 
```
sig2tvec: [0.2296 0.2244 0.2256 0.2232 0.1982 0.2131 0.2084 0.2046 0.2082 0.2133 0.2108 0.2184 0.2160 0.2133 0.2166 0.2225 0.2164 0.2025 0.2158 0.2165 0.2151 0.2145 0.2201 ... ]
```



