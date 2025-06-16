With conda, you can create and update environment that have the necessary dependencies to run makeDesign.R. After having installed conda (see [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html)), you can creating a FEMA environment from the fema_env.yml file in the cmig_tools_util/r directory. 

To create the environment 
```
conda env create -f /path/to/cmig_tools_utils/r/fema_env.yml
```

If it already exists, and you need to update it
```
conda env update --file /path/to/cmig_tools_utils/r/fema_env.yml --prune
```

And activate it 
```
conda activate fema_env
```

Now [you can create your design matrices using makeDesign.R](https://github.com/cmig-research-group/cmig_tools/wiki/Creating-design-matrices-with-makeDesign)

