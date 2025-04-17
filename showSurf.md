This tutorial describes how to visualize vertexwise results from `FEMA_wrapper`. `showSurf` is a tool to plot surface based statistics onto a pial or inflated cortical surface based on FreeSurfer segmentation. This tool produces MATLAB figures across different views of the brain (lateral and medial; left and right hemispheres).

Load your results from `FEMA_wrapper`
```
fname_results = '/path/to/FEMA_wrapper_output_vertex_area_sm1000.mat'; 
load(fname_results)
```

Set up the inputs for `showSurfPlot`
```
% colormap for plotting 
cmap = redblackblue;
% load surface templates
load SurfView_surfs.mat 
 %  icosahedral order number 
ico=5;
% index for ico number (icnum = ico + 1)
icnum=ico+1; 
% indices of vertices for specified icosahedral order per hemisphere 
icnvert = size(icsurfs{icnum}.vertices,1); 
% to calculate the Bonferroni threshold
nvert = 2*icnvert; 
thresh_bonfcorr=abs(norminv(0.05/nvert));
% determine which variable(s) to plot: colnames_model(index)
varname = 'my_variable';
index = find(contains(colnames_model, varname));
% vertvals determines which vertexwise statistics to plot
% plot -z to 
vertvals = -zmat(index,:);
% minimum value for colorbar
climMin = -thresh_bonfcorr;
% maximum value for colorbar
climMax = -climMin;
% polarity of the statistic 
% set to 1 for unipolar values e.g. values that range 0 to 1
% set to 2 for bipolar values e.g. values that range -1 to 1	
polarity = 2;
% string for colorbar label
str = 'z score'; 
% optional input to set the figure title
fhtitle = 'My Title'; 	
```

Plot using showSurfPlot
```
fh = showSurfPlot(vFor example, plotting the associations between surface area and gestational age at birth in the ABCD study: ertvals, str, cmap, polarity, climMin, climMax, ico, 'fhtitle', fhtitle);
```
![fig1_cortical_surface](https://github.com/cmig-research-group/cmig_tools/blob/main/docs/pictures/showSurfWiki/fig1.png)

