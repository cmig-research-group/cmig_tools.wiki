We can model nonlinear associations between imaging data and variables of interest using a natural spline function by applying a mass univariate general additive mixed effects model. 

# Create basis functions 
Load the DEAP dataset that contains the variable you would like to model using splines. 
```
fname_deapdata1 =<- '/path/to/deap/datafile1.csv'
data = readtable(fname_general);
```


Specify the name of your variable of interest and identify the column number where it is stored, in this example we will use age:
```
var_interest = 'ab_g_dyn__visit_age';
col_interest = find(strcmp(var_interest, data.Properties.VariableNames)); 
```

We need to specify a vector of values, valvec, for which basis functions need to be created, which cannot contain any NaNs: 
```
idx_incl_basis = find(~isnan(data{:, col_interest}) & data{:, col_interest}>=9);
data_sub = data(idx_incl_basis, :);
valvec = data_sub{:, col_interest};
```

We need to specify the knots for our basis functions. Knots are values of the independent variable (e.g., age) where the piecewise polynomial segments of a spline function meet. Knots determine where the behavior of the spline can change, allowing for flexibility while maintaining smoothness. If you do not specify knots, by default, `createBasisFunction` places knots at the 0, 25, 50, 75, and 100th percentiles of valvec. If you do specify knots but do not include the minimum and maximum value of the linearly spaced vector used to create the basis functions, `createBasisFunction` will add boundary knots. 

We will specify knots at 9, 12, 15 and 18 to correspond to the approximate cohort age at each visit:
```
knots = [9 12 15 18]; 
```

We need to specify the type of splines, `splineType`, we would like to use in our model. The options are 
1. `nsk` - natural cubic splines with unit heights at knots
2. `nsk-R` - natural cubic splines with unit heights at knots created using nsk in 
3. `ns` -  naturalnautral cubic splines
4. `bs` - B-splines


We will specify natural cubic splines: 
```
splineType = 'nsk'; 
```

We need to specify `Xpowers` which indicates the powers of the linearly spaced variables that should be regressed from the basis functions. For example `Xpowers = 0` would mean regressing out the intercept from the variable. Regressing out the intercept equates to demeaning the basis functions. `Xpowers = [0 1]` would mean regressing out the intercept and the linear effect of the variable. This equates to removing the linear effect of our variable of interest from the demeaned basis functions. In our example, we will regress out only the intercept, meaning that our basis functions will contain both the linear and nonlinear effects of age. 
```
Xpowers = 0;
```

We can either use the basis functions as such (raw) or create their orthonormal basis using singular value decomposition (SVD). This is specified by the `method` parameter, and in our example we will use `svd`:```
```
method = 'svd'; 
```

We need to specify the minimum and the maximum values to create a vector of linearly spaced values; if three values are provided, the third value is used as the number of linearly spaced values; if only two values are specified, by default 101 linearly spaced values are created. If `minMax` is left empty, the min and max of `valvec` is used. Here we specify 
```
minMax = [9,18];
```

And finally run `createBasisFunctions`
```
[basisFunction, basisSubset, Xvars, bfRank, settings, timing] = createBasisFunctions(valvec, knots, splineType, Xpowers, method, dirname_designMat, minMax);
```

add basis function to data 
```
visit_age_basis = table(); 
visit_age_basis.participant_id = data_sub.participant_id;
visit_age_basis.session_id = data_sub.session_id;
for bi=1:size(basisFunction,2)
	vname = [var_interest, '_bf', num2str(bi)]; 
	visit_age_basis.(vname) = basisFunction(:,bi);
end 
```

  add to data
```
for bi=1:size(basisFunction,2)
	vname = [var_interest, '_bf', num2str(bi)]; 
	data.(vname) = NaN(size(data,1),1);
	data.(vname)(idx_incl_basis) = basisFunction(:,bi);
end 
```

And save the data 
```
fname_data = fullfile(dirname_general, 'dataset_visit_age_bf.csv');
writetable(data, fname_data);
%  save basis functions interpolated to data
fname_bf = fullfile(dirname_designMat, 'visit_age_basisFunction.txt');
writetable(visit_age_basis, fname_bf);
%  save basis function (not interpolated)
fname_bfsub = fullfile(dirname_designMat, 'visit_age_basisSubset.txt');
writetable(array2table(basisSubset), fname_bfsub);
%  save Xvars
fname_Xvars = fullfile(dirname_designMat, 'visit_age_Xvars.txt');
writetable(array2table(Xvars), fname_Xvars);
%  save valvec why not
fname_valvec = fullfile(dirname_designMat, 'visit_age_valvec.txt');
writetable(array2table(valvec), fname_valvec);
```

To visualise your basis functions
```
figure()
for i = 1:size(basisSubset,2)
	hold on 
	plot(Xvars, basisSubset(:,i), 'LineWidth', 2)
end
title('Visit Age Basis Functions')
xlabel('Age (years)')
ylabel('Basis Function')
for bi=1:size(basisFunction,2)
	legendname{bi} = ['BF', num2str(bi)]; 
end
legend(legendname)
fname_fig = '/path/to/figure.fig';
savefig(fname_fig)
close all
```

# Create design matrix 
You can create your design matrix as outlined in the [Creating design matrices with makeDesign](https://github.com/cmig-research-group/cmig_tools/wiki/Creating-design-matrices-with-makeDesign) tutorial, making sure to include all the basis functions `{var_interest}_bf` as continuous variables in your design matrix. 

# Run FEMA 
Run FEMA as outlined in the [Running analyses using FEMA_wrapper](https://github.com/cmig-research-group/cmig_tools/wiki/Running-analyses-using-FEMA_wrapper) tutorial. 
Convert the test statistics output by FEMA into a brain volume or surface 
We can convert the voxelwise or vertexwise test statistics of a FEMA analysis using spline basis functions into 4D volumes or cortical surfaces using the FEMA_convert_splinevols and FEMA_convert_splinesurfs functions, respectively.
## Voxelwise
Converting FEMA test statistics to 4D volumes 

Load the results output by FEMA_wrapper:
```
fname_results = '/path/to/results/FEMA_wrapper_output_voxel_*.mat'; 
load(fname_results);
```

Get the columns of the spline basis functions and the intercept 
```
% define the variable modeled using splines 
valname = 'ab_g_dyn__visit_age'; 
% find spline and intercept columns 
idx_splines = find(contains(colnames_model, [valname, '_bf']));
idx_intercept = find(contains(colnames_model, 'intercept'));
```

Convert spline betas to 4D volumes
```
[vols_dbf, sevols_dbf, zvols_dbf, volmat_dbf, vols_bf, sevols_bf, zvols_bf, volmat_bf, semat_bf] = FEMA_convert_splinevols(basisSubset, Xvars, beta_hat, idx_splines, idx_intercept, mask, coeffCovar, []);
```

The outputs of `FEMA_convert_splinevols` are as follows
`vols_dbf`: 4D array of volumes to be read by a 3D volume viewer; 4th dimension represents different values of x over which spline function is evaluated; volumes corresponding to the derivatives of spline estimates for different values of Xvars
`sevols_dbf`: 4D array of volumes corresponding to the standard error of the derivative of the spline estimates for each value of Xvars
`zvols_dbf`: 4D array of volumes corresponding to the z-scores of the derivative of the spline estimates
`volmat_dbf`: matrix containing the weighted sum of the betas for the derivatives of the splines
`vols_bf`: 4D array of volumes corresponding to the spline estimates (not their derivatives) for different values of Xvars
`sevols_bf`: 4D array of volumes corresponding to the standard error of the spline function itself
`zvols_bf`: 4D array of volumes corresponding to the z-scores of the spline estimates
`volmat_bf`: matrix containing the weighted sum of the betas for the spline basis functions


To compute statistical significance, we can compute the Wald statistic, and corresponding p-value using `FEMA_WaldTest`. The Wald test can be used to test a single hypothesis on multiple parameters (our basis functions). We define the inputs to `FEMA_WaldTest`:
```
%define the weights to be used for Wald test
L = zeros(size(beta_hat, 1));
L(idx_splines, idx_splines) = eye(length(idx_splines));
% define the hypothesised value against which the null hypothesis will be tested
hypValue = 0;
% whether or not F test should be conducted
doF = false;
% number of observations
numObs = size(beta_hat, 2);
```

And then compute the Wald test and the `-log10(p-value)`: 
```
[W, pW, logpW, dfW, LW] = FEMA_WaldTest(L, beta_hat, coeffCovar, hypValue, doF, numObs);
vol_W = fullvol(W, mask);
```

If we want to carry out the F test instead, change the doF to true and run:
```
doF = true;
[F, pF, logpF, dfF, LF] = FEMA_WaldTest(L, beta_hat, coeffCovar, hypValue, doF, numObs);
vol_F = fullvol(F, mask);
```

## Visualising the results 
Here we present two options for viewing the results of the spline analysis. We can visualise the whole-brain voxelwise maps showing the instantaneous rate of change of our imaging phenotype with respect to our variable of interest evaluated at specific values of the variable of interest (visit age in this example), or we can view line plots of the trajectory of the imaging phenotype as a function of our variable of interest. 
### Voxelwise maps 
`vols_dbf` gives a 4D array of volumes of whole-brain volumes corresponding to the derivatives of spline estimates for different values of `Xvars`, where `Xvars` is the linearly spaced vector over which basis functions are evaluated. The 4th dimension of `vols_dbf` corresponds to the different values of `Xvars` over which the spline function is evaluated. To visualise the instantaneous rate of change of our imaging phenotype with respect to our variable of interest evaluated at specific values of the variable of interest we apply `convertFEMAVols` (see the [showVol](https://github.com/cmig-research-group/cmig_tools/wiki/Visualising-voxelwise-results-using-showVol) tutorial) to each value if `Xvars` we wish to visualise. 
```
% showVol settings 
cmap = redblackblue;
showPval = false;                
bg_vol = [];                     
CSFprob = [];                    
interpMethod = [];
index = 1;  
lim = 0.005;
lmin = -lim; 
lmax = lim; 
limits = [lmin lmax]; 
%  select which values of variable of interest to visualise
iterations = 1:8:size(vols_dbf,4); 
showVols_dbf = []; 
showVols_dbf_grey = [];
% call convertFEMAVols
for i = iterations
	vol_stat = vols_dbf(:,:,:,i);
	%vol_stat = vols_dbf_int(:,:,:,i);
	vol_name = strcat('beta week', num2str(xvec(i)));
	vols_tmp = convertFEMAVols(vol_stat, fstem_imaging, vol_name, varname, index, limits, showPval, cmap, 	bg_vol, CSFprob, interpMethod, atlasVersion);
	showVols_dbf = cat(2, showVols_dbf, vols_tmp(2));
	showVols_dbf_grey = cat(2, showVols_dbf_grey, vols_tmp(1));
end
% visualise the colormaps 
showVol(showVols_dbf)
% visualizevisdualise the greyscale maps
showVol(showVols_dbf_grey)
```

### Line plots of trajectories
To plot the trajectory of the imaging phenotype as a function of our variable of interest we want to plot values from `volmat_bf`, whcich is a matrix of the weighted sum of the betas for the spline basis functions. `volmat_bf` contains values from all voxels therefore we want to summarise this in a coherent way. One option is plot values averaged over a given region of interest (ROI). For this we can use the `extract_roi_val` function. For this you will have to download the roi folder from the [ABCD concatenated data](https://www.nbdc-datahub.org/data-tools-lasso). 

To extract the volmat_bf values from the right thalamus from the Desikan–Killiany–Tourville atlas:
```
% define roi names
roinames = {'Right-Thalamus-Proper'}; 
% define the full path to the aseg.mat file 
fname_parc = '/path/to/concat/imaging/voxelwise/roi/aseg.mat'; 
% define a threshold for binarizing the ROI masks
thresh = 0.8;
% extract average basis function values 
roi_bf = extract_roi_val(volmat_bf, roinames, thresh, fname_parc); 
% plot 
figure;
plot(Xvars, roi_bf, 'b-', 'LineWidth', 2);
```

### Vertexwise 
The test statistics from a FEMA analysis of vertexwise data using spline basis functions can be converted into a cortical surface that can be viewed using `showSurf` is handled analogously by `FEMA_convert_splinesurfs`. 

Load the results output by FEMA_wrapper:
```
fname_results = '/path/to/results/FEMA_wrapper_output_vertex_*.mat'; 
load(fname_results);
```

Get the columns of the spline basis functions and the intercept 
```
% define the variable modeled using splines 
valname = 'ab_g_dyn__visit_age'; 
% find spline and intercept columns 
idx_splines = find(contains(colnames_model, [valname, '_bf']));
idx_intercept = find(contains(colnames_model, 'intercept'));
```

Convert the spline betas into cortical surfaces
```
[surf_dbf, semat_dbf, zmat_dbf, surf_bf, semat_bf, zmat_bf] = FEMA_convert_splinesurfs(basisSubset, Xvars, beta_hat, idx_splines, idx_intercept, mask, coeffCovar, [])
```

The outputs of `FEMA_convert_splinesurfs` are as follows: 
`surf_dbf`: derivatives of spline estimates for different values of Xvars
`semat_dbf`: standard error of the derivative of the spline estimates for each value of Xvars
`zmat_dbf`: z-scores of the derivative of the spline estimates
`surf_bf`: the spline estimates (not their derivatives) for different values of Xvars
`semat_bf`: the standard error of the spline function itself
`zmat_bf`: z-scores of the spline estimates

### Visualising the results 
Similarly to the voxelwise data, we can visualise the cortical surface maps showing the instantaneous rate of change of our imaging phenotype with respect to our variable of interest evaluated at specific values of the variable of interest , or we can view line plots of the trajectory of the imaging phenotype as a function of our variable of interest. 

Cortical surface maps 
To visualise the instantaneous rate of change of our imaging phenotype with respect to our variable of interest evaluated at specific values of the variable of interest we apply `showSurfPlot` (see the [showSurf](https://github.com/cmig-research-group/cmig_tools/wiki/Visualising-vertexwise-results-with-showSurf) tutorial) to each value if `Xvars` we wish to visualise. 
```
iterations = 1:8:size(vols_dbf,4);
index = iterations; 
% showSurg parameters
climMin = -0.125;
climMax = -climMin;
polarity = 2;
ico=5; 
str = sprintf('\\nabla%s ', fstem_imaging); 
cmap = redblackblue;
for ii=1:length(index)
            zi = index(ii);
	% values to plot
	vertvals = surf_dbf(zi,:);
	% plot title 
	fhtitle = sprintf('%s variable of interest', num2str(round(Xvars(zi))));
	% plot
	fh = showSurfPlot(vertvals, str, cmap, polarity, climMin, climMax, ico, 'fhtitle', fhtitle);
end 
```

