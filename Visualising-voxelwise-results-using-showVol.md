`showVol` is a tool to plot whole brain voxelwise statistics. It uses an interactive GUI that allows the user to move around the brain, explore effects from different planes and overlay regions of interest (ROIs). For the ABCD Study, subcortical parcellations from Freesurfer and other external atlases have been registered to the ABCD atlas space. For these to provide accurate spatial labelling, statistical volumes also need to be within the ABCD atlas space. The function `convertFEMAVols` ensures volume data are aligned with these ROIs. This function also allows the user to set color overlays of statistical effects on top of a background image (default: T1w image).

# Setting up showVol
Get the ABCD3 atlas for showVol 
```
link to download showVol atlas data to follow soon!
```

You should maintain the following directory structure for the ABCD3 atlas data: 
```
showVolData
├── Atlas
    ├── 6.0_ABCD3_cor10
        ├── CO_6.0_ABCD3_cor10.mat
        ├── T1_6.0_ABCD3_cor10.mat
        ├── T2_6.0_ABCD3_cor10.mat
        ├── aparcaseg_rgb_6.0_ABCD3_cor10.mat
        ├── aseg_rgb_6.0_ABCD3_cor10.mat
        ├── fiber_rgb_6.0_ABCD3_cor10.mat
        ├── pauli_T1_6.0_ABCD3_cor10.mat
        ├── pauli_T2_6.0_ABCD3_cor10.mat
        ├── pauli_rgb_6.0_ABCD3_cor10.mat
        ├── pauli_rgb_T1_6.0_ABCD3_cor10.mat
        ├── showVolAtlases_6.0_ABCD3_cor10.mat
        ├── thalamus_T1_6.0_ABCD3_cor10.mat
        ├── thalamus_rgb_6.0_ABCD3_cor10.mat
        └── thalamus_rgb_T1_6.0_ABCD3_cor10.mat
```

To complete the `showVol` setup you will need to run the `showVol` command, however we first need to prepare the inputs for `showVol`. 

# Visualising your results
Load your the output from `FEMA_wrapper`
```
fname_results = '/path/to/FEMA_wrapper_output_voxel_RNI.mat');
load(fname_results)
```

There are two options for viewing the results from `FEMA_wrapper` using `showVol`. You can directly view the volumes outputs, `vol_beta_hat` and `vol_z`, as greyscale images or transform the greyscale images into color maps using `convertFEMAVols`. 

To view your greyscale images, say for the whole-brain maps of the z statistic, you can simply run: 
```
showVol(vol_z)
```

If this is your first time running the showVol command, please review the Running showVol for the first time section. 

Running the showVol command will bring up the showVol GUI
![fig1_showVol_GUI](https://github.com/cmig-research-group/cmig_tools/blob/main/docs/pictures/showVolWiki/fig1.png)

Here each volume represents the z statistics for a single variable in our model. 

To transform the greyscale images into colormaps and view them, first define your settings for `convertFEMAVols`:
```
% showVol settings 
% imaging phenotype used for analysis
fstem_imaging = 'RNI'
% select color map included with showVol 
cmap = redblackblue;
% Limits for colormap: (1) min (2) max (3) threshold (leave third value empty to have unthresholded maps)
lmin = -lim; 
lmax = lim; 
% supply only min and max to show unthresholded maps
limits = [lmin lmax]; 
% if you want to threshold on by Bonferroni
% get the number of voxels included in the analysis from the mask
nvox = sum(mask,'all'); 
% calculate Bonferroni threshold
thresh_bonfcorr=abs(norminv(0.05/nvox)); 
% set limits including the Bonferroni threshold 
limits = [lmin lmax thresh_bonfcorr]; 
% If showPval==true, creates a map of log10 p-values
showPval = false;   
% Set background image to overlay statistics. Default: atlas T1             
bg_vol = [];  
% Probabilistic threshold for masking CSF e.g. if CSFprob=0.8, only voxels in which 80% of participants labelled that voxel as CSF will be masked (Default: no masking)                   
CSFprob = [];   
% By default uses linear interpolation to go from 2mm to 1mm voxels. Specify 'nearest' to show actual resolution                 
interpMethod = [];
% atlas version
atlasVersion = 'ABCD3'; 
% Indicates which variable(s) to plot: colnames_model(index)
varname = 'my_variable';
index = find(contains(colnames_model, varname)); 
% specify output to plot e.g. vol_z, vol_beta_hat etc
vol_stat = vol_z;
% name to label output
stat_name = 'z stat'; 
```

Run `convertFEMAVols`
```
viewVol = convertFEMAVols(vol_stat, fstem_imaging, stat_name, colnames_model, index, limits, showPval, cmap, bg_vol, CSFprob, interpMethod, atlasVersion);
```

Now we are ready to run `showVol`. 
```
showVol(viewVol)
```

This will bring up the `showVol` GUI, with two volumes loaded. The first will be a greyscale image of the statistical map we passed to convertFEMAVols. The `VoxVal` field on the bottom gives the value for that voxel. 
![fig2_convertFEMAVols_vol1](https://github.com/cmig-research-group/cmig_tools/blob/main/docs/pictures/showVolWiki/fig2.png)

The second volume is the colormap view of the statistical map: 
 ![fig3__convertFEMAVols_vol2](https://github.com/cmig-research-group/cmig_tools/blob/main/docs/pictures/showVolWiki/fig3.png)

To add ROI outlines and overlays, click on the field that says `-pick atlas` on the bottom right and select the atlas from which you wish to add ROIs. The options are `aseg`, `aparcaseg`, `fiber`, `thalamus` and `pauli`.
![fig4_select_atlas](https://github.com/cmig-research-group/cmig_tools/blob/main/docs/pictures/showVolWiki/fig4.png)

Here we can select multiple ROIs to overlay
![fig5_select_rois](https://github.com/cmig-research-group/cmig_tools/blob/main/docs/pictures/showVolWiki/fig5.png)

Which then brings up the ROI overlays. 
![fig6_roi_outline](https://github.com/cmig-research-group/cmig_tools/blob/main/docs/pictures/showVolWiki/fig6.png)
![fig7_roi_outline](https://github.com/cmig-research-group/cmig_tools/blob/main/docs/pictures/showVolWiki/fig7.png)

The slider below the atlas selection field allows to increase or decrease the opacity for the ROI fills. 
![fig8_roi_filled](https://github.com/cmig-research-group/cmig_tools/blob/main/docs/pictures/showVolWiki/fig8.png)

# Running showVol for the first time

If this is the first time you are running the `showVol command`, you need to complete the set up by specifying where the ABCD3 atlas data were saved. 

Run the showVol command with viewVol
```
showVol(viewVol)
```

And a Matlab window will pop-up: 
 ![fig9_matlab_window](https://github.com/cmig-research-group/cmig_tools/blob/main/docs/pictures/showVolWiki/fig9.png)

Here you can edit your `abcdConfig.json` file to include the path to where you saved the ABCD3 atlas showVol data. 
```
{
"data":
	{"abcd_sync":
		"This is not necessary anymore I think",
	"showVolData":
		"/your/path/to/showVolData"}   
}
```

After you edit your json file, save it, and close it. 

