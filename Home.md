 Jump to [Instructions](#Instructions)   


# Overview
The purpose of the Offline Land Model Testbed (OLMT) is to simplify the workflows for single site, regional and ensemble offline ELM simulations, which are otherwise cumbersome using only [CIME](https://github.com/ESMCI/cime). The new version in this repository replaces the command line interface. The user now can run a simulation using a single python run script that will perform the entire workflow.  This usually involves setting up three cases for biogeochemistry-enabled runs: the ad spinup, final spinup and transient simulations.  It is also possible to add additional cases beginning in later years where we apply treatment effects or otherwise modify forcings.  For example, in the [SPRUCE](https://mnspruce.ornl.gov) study we have 10 experimental treatments (different levels of temperature and CO2 modifications) that begin in 2015.  For those point simulations, we have a single run script that launches and manages 13 cases. 
 
For each case, the runscript will perform the create_newcase, case setup, and submission.  The case.build will be performed on the first case only, and then the same executable will be used for following cases.  When submitting cases, the correct dependencies will be applied, such that the second case will start running after the first has finished, etc.
 
Users can customize the simulations to run single points, a list of lat/lon coordinates, rectangular regions or global simulations. OLMT assumes surface, land use and domain data already exist (using the defaults for specified compsets and resolution) and will extract points or regions from these data.  The user can also set custom files, for example ultra high-resolution files created from kilocraft.  For single point runs, the PFT and soil information can be set to match observations, for example at AmeriFlux sites.
 
Finally, OLMT also has the capability to perform ensemble simulations.  Users can specify a list of parameters, with allowable ranges for each. Random samples can then be created.  Alternatively, the user can provide their own files with different parameter combinations.  When this ensemble option is enabled, the cases will be set up in the same way as above, but then multiple copies of run directories will be created. We then use another MPI-enabled python script to manage the multiple simulations in parallel.  Users can also specify a list of output variables and time frequency for which to postprocess.  A matrix of output values for all ensemble members is then created at the end of the simulation, which can then be used in Uncertainty quantification applications discussed in the other epics.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/9095a56b-405f-431a-82d5-e54431053c36" />

# Instructions
These instructions currently work on 3 machines only:  Perlmutter (pm-cpu), Chrysalis, and CADES baseline. A more general set of instructions for installing on a new machine will be provided soon.
Installing OLMT and conda environment:
 
Clone this repository:   
`git clone git@github.com:dmricciuto/elm-olmt.git`  
`cd elm-olmt`  

Load the module for anaconda, if you have not already:  
`module load <anaconda3>`  
Where `<anaconda3>` represents machine-specific modules:
    
*   Chrysalis:   anaconda3
*   Cades-baseline:  miniforge3/24.11.3-0 
*   Perlmutter:      conda/Miniforge3-24.7.1-0 AND python/3.11   

yml files are available for three machines:  Perlmultter (pm), Chrysalis and CADES-baseline (ORNL only).
the following commands will set up and activate the conda environment using these files (replace "machine" with the name of the machine you are on):  

`cd conda_envs`  
`conda env create -f OLMT_<machine>.yml `  
`conda activate OLMT_<machine>`    

To use OLMT, you will need to activate this conda environment each time you log in. Now, you are ready to view and edit a configuration file

**Revision 8/27/25 to use configuration files instead of run scripts**  
`cd ../config_files`  
Using your favorite editor, view the file **BGC_site.cfg** or click [here](https://github.com/dmricciuto/elm-olmt/blob/main/config_files/BGC_site.cfg) to view on Github. The default setup should work out of the box.  If you want to get started right away, you can launch this configuration simply by going back to the elm_olmt directory and typing:  
`./elm-olmt -c config_files/BGC_site.cfg`   
This script will launch a full site simulation at the Missouri Ozark flux site (US-MOz) with ad_spinup and final spinup, and a full transient simulation from 1850-2014.

The cfg file can be use to customize simulations in the following sections:  
**[machine]**      
`machine_name` - machine to use (if omitted, olmt will try to auto-detect the machine).  
`modelroot` - path to E3SM code directory. You must clone the E3SM repository separately.  
`caseroot` - where new cases will go (optional, will use machine default if omitted).  
`runroot` - where the run directories (optional, will use machine default if omitted).  
`queue` - queue to submit (optional, will use machine default if omitted).  

**[simulation]**  
`runtype` - can be site,latlon_list (list of lat/lon coordinates),or latlon_bbox (rectangular regions defined by min/max lat and lon values).  
`case_suffix` -  Unique identifier for the case.  Case name will be (date)_(site/region)_(compset)_(suffix).  
`sites` - Site(s) to run (comma-separate if multiple sites).  Assuming runtype is 'site'.  
`sitegroup` - Site group to run, assuming runtype is 'site'.

The site and sitegroup information is obtained from:  
<inputdata>/lnd/clm2/PTCLM/(sitegroup)_sitedata.txt  (site coordinates).  
<inputdata>/lnd/clm2/PTCLM/(sitegroup)_pftdata.txt   (site plant functional types).  
<inputdata>/lnd/clm2/PTCLM/(sitegroup)_soildata.txt  (site soil texture).  
New sites and sitegroups can be added in the PTCLM directory.  

`numproc` is the number of processors assigned to each individual simulation.  If omitted or if runtype is 'site', will assume 1.


For a list of point simulations to run ("latlon_list" option), the lat/lon coordinates are specified as a .csv file set as the "point_list_file". For running a rectangular region ("latlon_bbox" option), the latitude and longitude bounds are specified below.  
`lat_bounds = [-90,90]`  
`lon_bounds = [-180,180]`  
For both the latlon_list, latlon_bbox options, the number of processors may set using the numproc variable.  Note that the number of processors _must_ be less than or equal to the number of active land grid cells in the simulation.

The resolution is set by the "res" variable below.  
`res = 'hcru_hcru'`          #Resolution of global files to extract from.   
`mettype` -  Type of met forcing to use (site, gswp3, crujra currently supported).   
`use_cpl_bypass` - Use the coupler bypass option ('ICB' composts), True or False.  

**[biogeochemistry]**      
`nutrients` - nutrients to include in simulation:  C, CN, CNP, or none for SP mode.  
`nutrient_comp` - nutrient competition mode:  ECA or RD.  
`soil_decomp` - soil decomposition model:  RD or CTC.  
FATES options:  
`use_fates` - Set to True to use the FATES model.  
`fates_pft` - Index of FATES PFT to use.  
`pft_duplicates` - create a FATES parameter file with the fates_pft duplicated n times.  Useful for UQ applications.  

**[run_lengths]**  
`nyears_ad` - Number of years to run ad spinup.  
`nyears_final` - Number of years to run final spinup.    
`nyears_trans` - Number of years to run transient simulation.  
`trans_startyear` - Year to start transient simulation (usually 1850).  

**[case options]**  
Add here the options you would typically add to user_nl_elm to customize your simulation.
The example provided is:
`use_nofire = .true.` which disables the fire model.

The options below pertain to ensemble simulations and uncertainty quantification. They can be deleted if ensemble simulations are not desired.  

**[ensemble]**  
`parm_list` - List of parameters to use in the ensemble. format is [parameter_name pft min_val max_val] where pft is the pft index to modify. If it is column level parameter, set this index to 0. Min_val is the minimum allowable value for the parameter, and max_val is the maximum allowable value. Parameter samples will be constrained to this range.  
`nsamples` - Number of samples to generate in the ensemble.  
`np_ensemble` - Number of ensemble members to run in parallel.  
`ensemble_file` - Provided list of samples, where each column corresponds to the parameter row in 'parm_list' and each row represents an ensemble member. If not provided, olmt will produce random samples.  
 
**[postprocessing]**  
`variables` - list of variables for which to perform ensemble post-processing, surrogate model construction and UQ.   
`startyear` - Starting year for postprocessing.  
`endyear` - ending year for postprocessing.  
`frequency` - Desired frequency for postprocessing.  Annual, monthly and daily currently supported.  

**[observations]**
If you want to calibrate model parameters, you must provide observations.  Currently, olmt supports obtaining observations from standardized fluxnet files. Additional options to customize observations for calibration will be provided later.  
`location` - Path for standard fluxnet observation files.
`variables`- list of variables to use for calibration. Currently supports GPP, ER, NEE, EFLX_LH_TOT, FSH
Note olmt will use the frequency defined under postprocessing for calibration.  Calibration variables must also be included under the postprocessing variables.  
 
To run the simulation, from the elm-olmt directory do:  
./elm-olmt.py -c config_files/[config_file]


