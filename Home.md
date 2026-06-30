 Jump to [Instructions](#instructions)


# Overview
The purpose of the Offline Land Model Testbed (OLMT) is to simplify the workflows for single site, regional and ensemble offline ELM simulations, which are otherwise cumbersome using only [CIME](https://github.com/ESMCI/cime). The new version in this repository replaces the command line interface. The user now can run a simulation using a single python run script that will perform the entire workflow.  This usually involves setting up three cases for biogeochemistry-enabled runs: the ad spinup, final spinup and transient simulations.  It is also possible to add additional cases beginning in later years where we apply treatment effects or otherwise modify forcings.  For example, in the [SPRUCE](https://mnspruce.ornl.gov) study we have 10 experimental treatments (different levels of temperature and CO2 modifications) that begin in 2015.  For those point simulations, we have a single run script that launches and manages 13 cases. 
 
For each case, the runscript will perform the create_newcase, case setup, and submission.  The case.build will be performed on the first case only, and then the same executable will be used for following cases.  When submitting cases, the correct dependencies will be applied, such that the second case will start running after the first has finished, etc.
 
Users can customize the simulations to run single points, a list of lat/lon coordinates, rectangular regions or global simulations. OLMT assumes surface, land use and domain data already exist (using the defaults for specified compsets and resolution) and will extract points or regions from these data.  The user can also set custom files, for example ultra high-resolution files created from kilocraft.  For single point runs, the PFT and soil information can be set to match observations, for example at AmeriFlux sites.
 
Finally, OLMT also has the capability to perform ensemble simulations.  Users can specify a list of parameters, with allowable ranges for each. Random samples can then be created.  Alternatively, the user can provide their own files with different parameter combinations.  When this ensemble option is enabled, the cases will be set up in the same way as above, but then multiple copies of run directories will be created. We then use another MPI-enabled python script to manage the multiple simulations in parallel. Long multi-site cases can be split into dependent scheduler jobs with `resubmit_years` in the `[run_lengths]` config section; ensemble runs can use the same value or override it with `resubmit_years` in `[ensemble]`. Users can also specify a list of output variables and time frequency for which to postprocess. Indexed postprocessing variables can use suffixes like `_pft` or `_col`, with matching `pfts` or `cols` lists in the `[postprocessing]` config. A matrix of output values for all ensemble members is then created at the end of the simulation, which can then be used in Uncertainty quantification applications discussed in the other epics.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/9095a56b-405f-431a-82d5-e54431053c36" />

# Instructions
These instructions currently work on four machine configurations: Pathfinder, Perlmutter (pm-cpu), Chrysalis, and CADES baseline. Docker instructions are available on the [[Running elm-olmt using docker]] page. A more general set of instructions for installing on a new machine will be provided soon.
Installing OLMT and conda environment:
 
Clone this repository:   
`git clone git@github.com:dmricciuto/elm-olmt.git`  
`cd elm-olmt`  

Load the module for anaconda/miniforge, if you have not already:
`module load <anaconda3>`  
Where `<anaconda3>` represents machine-specific modules:
    
*   Chrysalis:   anaconda3
*   Cades-baseline:  miniforge3/24.11.3-0 
*   Perlmutter:      conda/Miniforge3-24.7.1-0 AND python/3.11   
*   Pathfinder:      see the Pathfinder section below

yml files are available for four machines: Pathfinder (pf), Perlmutter (pm), Chrysalis, and CADES-baseline (ORNL only).
On non-Pathfinder systems where you need to create your own conda environment, use the following commands and replace `machine` with the name of the machine you are on:

`cd conda_envs`  
`conda env create -f OLMT_<machine>.yml `  
`conda activate OLMT_<machine>`    

To use OLMT, you will need to activate this conda environment each time you log in. Pathfinder users should use the shared environment setup below instead of creating a new environment.

## Pathfinder

Pathfinder is supported by a shared OLMT conda environment and by Pathfinder-specific machine defaults in OLMT. Hostnames containing `pflogin` or `pathfinder` are detected as `pathfinder`; configuration files can also set `machine_name = pathfinder` explicitly.

Before using OLMT on Pathfinder for the first time, add the required modules and shared OLMT conda environment to `~/.bashrc`:

```bash
module load nco/5.2.4-mpi
module load miniforge3/24.11.3-0
conda activate /projects/hpcl-cli185/proj-shared/zdr/conda/envs/OLMT_pf
```

After updating `~/.bashrc`, log out and back in, or source it in the current shell:

```bash
source ~/.bashrc
```

Useful Pathfinder defaults and behavior:

* Default input data path: `/projects/hpcl-cli185/world-shared/e3sm/inputdata`
* Default user root: `/projects/hpcl-cli185/users/${USER}` unless the config overrides `caseroot` or `runroot`
* Default Slurm queue/QOS: `normal`
* Case builds are wrapped in an interactive `srun` on the serial partition to avoid login-node memory limits.
* Example configs are available in `config_files/SPRUCE_pf.cfg` and `config_files/Peatlands_pf.cfg`.

Minimal Pathfinder machine section:

```ini
[machine]
machine_name = pathfinder
modelroot = /projects/hpcl-cli185/proj-shared/${USER}/E3SM-Peatlands
caseroot = /projects/hpcl-cli185/proj-shared/${USER}/e3sm_cases
runroot = /projects/hpcl-cli185/proj-shared/${USER}/e3sm_run
inputdata = /projects/hpcl-cli185/world-shared/e3sm/inputdata
```

If a Slurm partition must be forced in generated batch scripts, add `partition = hpcl-cli185` or the appropriate partition name under `[machine]`. `queue` maps to the Slurm QOS used by OLMT-generated scripts and defaults to `normal` on Pathfinder.

Example Pathfinder run:

```bash
cd elm-olmt
./elm_olmt.py -c config_files/Peatlands_pf.cfg
```

**Revision 8/27/25 to use configuration files instead of run scripts**  
`cd ../config_files`  
Using your favorite editor, view the file **BGC_site.cfg** or click [here](https://github.com/dmricciuto/elm-olmt/blob/main/config_files/BGC_site.cfg) to view on Github. The default setup should work out of the box.  If you want to get started right away, you can launch this configuration simply by going back to the elm_olmt directory and typing:  
`./elm_olmt.py -c config_files/BGC_site.cfg`   
This launches the simulation defined in `BGC_site.cfg`. Check the `[machine]` paths and run lengths in the config before submitting, especially if you are not running on the machine the example was last edited for.

For more information on configuring OLMT, see:
[Configuration Options](Configuration)   

Note the site and sitegroup information is obtained from:  
<inputdata>/lnd/clm2/PTCLM/(sitegroup)_sitedata.txt  (site coordinates).  
<inputdata>/lnd/clm2/PTCLM/(sitegroup)_pftdata.txt   (site plant functional types).  
<inputdata>/lnd/clm2/PTCLM/(sitegroup)_soildata.txt  (site soil texture).  
New sites and sitegroups can be added in the PTCLM directory.  

For ensemble simulations, we use a "parm_list" file to identify parameters to vary in the ensemble.  The format is:  
[parameter_name pft min_val max_val]   
where pft is the pft index to modify. If it is column level parameter, set this index to 0. Min_val is the minimum allowable value for the parameter, and max_val is the maximum allowable value. Parameter samples will be constrained to this range.  

 
