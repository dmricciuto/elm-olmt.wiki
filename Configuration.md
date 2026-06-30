# Configuration Options for OLMT

This page lists the commonly used OLMT configuration options. These options are grouped by their respective sections in the configuration file.

---

## Table of Contents
1. [Machine Settings](#machine-settings)
2. [Simulation Options](#simulation-options)
3. [Biogeochemistry Options](#biogeochemistry-options)
4. [Run Lengths](#run-lengths)
5. [Case Options](#case-options)
6. [Parameter Overrides](#parameter-overrides)
7. [Surface Data Overrides](#surface-data-overrides)
8. [Treatment Options](#treatment-options)
9. [Postprocessing Options](#postprocessing-options)
10. [Ensemble Options](#ensemble-options)
11. [Pathfinder Example](#pathfinder-example)
12. [Observations](#observations)

---

## Machine Settings
[machine]:      These options define the machine and environment where the simulation will run.

| Key           | Description                                                                                     | Example Value                                      |
|---------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `machine_name`| Name of the machine to use. Supported values include `pathfinder`, `cades-baseline`, `cades`, `chrysalis`, `pm-cpu`, `docker`, and `linux-generic`. | `pathfinder`                                     |
| `modelroot`   | Path to the root directory of the E3SM model.                                                   | `/projects/hpcl-cli185/proj-shared/${USER}/E3SM-Peatlands` |
| `inputdata`   | Path to the input data directory.                                                               | `/projects/hpcl-cli185/world-shared/e3sm/inputdata` |
| `queue`       | Scheduler queue/QOS to use. Defaults come from the detected machine; Pathfinder defaults to `normal`. | `normal`                                         |
| `partition`   | Optional Slurm partition override emitted in generated batch scripts.                           | `hpcl-cli185`                                    |
| `project`     | Optional scheduler account/project.                                                             | `CLI185`                                         |
| `walltime`    | Walltime in hours for generated batch scripts.                                                   | `24`                                             |
| `caseroot`    | Path to the directory where cases will be created.                                              | `/projects/hpcl-cli185/proj-shared/${USER}/e3sm_cases` |
| `runroot`     | Path to the directory where runs will be executed.                                              | `/projects/hpcl-cli185/proj-shared/${USER}/e3sm_run` |
| `exeroot`     | Optional path to an existing executable build directory.                                        | `/projects/hpcl-cli185/proj-shared/${USER}/e3sm_run/[case]/bld` |
| `apptainer`   | Optional Apptainer image used to run CIME and ELM commands.                                     | `/path/to/image.sif`                             |

On Pathfinder, hostnames containing `pflogin` or `pathfinder` are detected automatically. OLMT sets Pathfinder defaults for root directories, input data, and queue/QOS, and it builds on a compute node with `srun` to avoid login-node memory limits. Use `partition` to force a Slurm partition in generated batch scripts. If `queue = hpcl-cli185` is used on Pathfinder, OLMT also sets `MAX_TASKS_PER_NODE` to `128` for the generated case.

---

## Simulation Options
[simulation]:  These options define the type of simulation and its configuration.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `runtype`      | Type of simulation to run. Options: `site`, `latlon_list`, `latlon_bbox`.                       | `site`                                           |
| `case_prefix`  | Optional prefix for generated case names.                                                       | `test`                                           |
| `case_suffix`  | Suffix to append to the case name.                                                              | `experiment1`                                    |
| `sites`        | List of site names to simulate.                                                                 | `US-SPR, CA-Mer`                                 |
| `sitegroup`    | Group of sites (e.g., AmeriFlux).                                                               | `AmeriFlux`                                      |
| `res`          | Resolution of the simulation.                                                                   | `hcru_hcru`                                      |
| `mettype`      | Type of meteorological forcing.                                                                 | `site`                                           |
| `metdir`       | Path to the meteorological data directory.                                                      | `%(inputdata)s/atm/datm7/[forcing_path]`  |
| `use_cpl_bypass` | Whether to use coupler bypass mode.                                                           | `True`                                           |
| `lat_bounds`   | Latitude bounds for `latlon_bbox` simulations. Use comma-separated values without brackets.      | `-90,90`                                         |
| `lon_bounds`   | Longitude bounds for `latlon_bbox` simulations. Use comma-separated values without brackets.     | `-180,180`                                       |
| `point_list_file` | Path to the file containing a list of latitude/longitude points for `latlon_list` runs.       | `points.txt`                                     |
| `name`         | Name used for `latlon_bbox`, global, or point-list cases.                                       | `global`                                         |
| `numproc`      | Number of MPI tasks for regional, global, or point-list runs.                                   | `64`                                             |
| `offline_driver` | Build and run `elm_offline_driver` instead of `e3sm.exe`.                                    | `False`                                          |

---

## Biogeochemistry Options
[biogeochemistry]  These options configure the biogeochemistry model.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `nutrients`    | Nutrient cycling mode. Options: `none`, `CNP`, `CN`, `SP`.                                      | `CNP`                                            |
| `nutrient_comp`| Nutrient competition mode. Options: `RD`, `ECA`.                                                | `RD`                                             |
| `soil_decomp`  | Soil decomposition model. Options: `CTC`, `CNT`.                                                | `CTC`                                            |
| `use_fates`    | Whether to use the FATES ecosystem demography model.                                            | `False`                                          |
| `fates_pft`    | Plant functional type configuration for FATES.                                                  | `0`                                |
| `pft_duplicates` | Number of duplicate PFTs to use in FATES simulations.                                         | `1`                                              |
| `use_crop`     | Whether to enable crop modeling.                                                                | `False`                                          |

---

## Run Lengths
[run_lengths]:  These options define the duration of different simulation phases.

| Key              | Description                                                                                   | Example Value                                      |
|------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------|
| `nyears_ad`      | Number of years for accelerated decomposition spinup.                                         | `200`                                             |
| `nyears_final`   | Number of years for final spinup.                                                             | `400`                                             |
| `nyears_trans`   | Number of years for transient simulation.                                                     | `165`                                             |
| `trans_startyear`| Start year for the transient simulation.                                                      | `1850`                                           |
| `nyears`         | Number of years for single-phase runs when `nutrients = none`.                                | `34`                                             |
| `startyear`      | Start year for single-phase runs when `nutrients = none`.                                     | `1980`                                           |
| `resubmit_years` | Optional segment length for long multi-site workflows. If set below a case length, OLMT creates dependent segment scripts that restart/continue the case every `resubmit_years` years. | `100`                                            |

---

## Case Options
[case_options]:  These options define additional case-specific settings. Anything that you would add to user_nl_elm may be added here to customize the case.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `use_nofire`   | Whether to disable fire modeling.                                                               | `.true.`                                         |
| `humhol`       | enable humhol (2-column hummock and hollow microtopography).                                  | `.true.`                                         |
| `paramfile`    | Custom ELM parameter file.                                                                      | `%(inputdata)s/lnd/clm2/paramdata/clm_params.nc` |
| `fates_paramfile` | Custom FATES parameter file.                                                                 | `%(inputdata)s/lnd/clm2/paramdata/fates_params.nc` |
| `surffile` or `fsurdat` | Custom surface data file for the case.                                                | `/path/to/surfdata.nc`                           |
| `domainfile` or `fatmlndfrc` | Custom domain file for the case.                                                  | `/path/to/domain.nc`                             |
| `surffile_global` | Source global surface data file for point, regional, or global extraction.                   | `/path/to/global_surfdata.nc`                    |
| `domainfile_global` | Source global domain file for point, regional, or global extraction.                       | `/path/to/global_domain.nc`                      |
| `pftdynfile` or `flanduse_timeseries` | Custom dynamic PFT/land-use time series file.                              | `/path/to/surfdata.pftdyn.nc`                    |


---

## Parameter Overrides
[parameters]:  These options modify ELM or FATES parameter files before the case is built.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| ELM parameter name | Any key that does not start with `fates_` is applied to the ELM parameter file. Scalar values set the full variable. | `q10_mr_pft = 1.7`                                |
| Indexed ELM parameter | For 1D variables, use comma-separated `index,value` pairs. Use `-1,value` to set all indices. For 2D variables, use `index1,index2,value` groups. | `leafcn = 2,81.01,3,41.71`                       |
| `fates_*` parameter name | Keys starting with `fates_` are applied to the FATES parameter file.                       | `fates_q10_mr = -1,1.5`                          |

---

## Surface Data Overrides
[surface_data]:  These options modify generated surface data after OLMT subsets or copies the surface file. Use the same scalar or indexed value syntax as `[parameters]`.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| Surface data variable name | NetCDF variable to modify in the generated surface data file. Scalar values set the full variable. | `PCT_SAND = 60.0`                                 |
| Indexed surface data variable | For indexed variables, use comma-separated `index,value` pairs.                         | `PCT_NAT_PFT = 4,100.0`                          |

---

## Treatment Options
[treatment_options]:  These options define global and case-specific settings for experimental treatments (e.g. CO2 or temperature manipulations.  See SPRUCE.cfg for an example of how to set up treatment cases.

| Key                  | Description                                                                               | Example Value                                      |
|----------------------|-------------------------------------------------------------------------------------------|--------------------------------------------------|
| `nyears`             | Number of years for each treatment case.                                                  | `9`                                              |
| `startdate_add_co2`  | Start date for additional CO2 treatments.                                                 | `20160301`                                       |
| `metdir`             | Path to meteorological data for treatment cases.                                          | `%(inputdata)s/SPRUCE_data/2024_version/plot07`  |

---

## Postprocessing Options
[postprocessing]:  These options define the variables and settings for postprocessing.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `variables`    | List of variables to include in postprocessing.                                                 | `'NPP','GPP','TOTVEGC'`                          |
| `startyear`    | Start year for postprocessing.                                                                  | `2007`                                           |
| `endyear`      | End year for postprocessing.                                                                    | `2014`                                           |
| `frequency`    | Frequency of postprocessing output. Options: `daily`, `monthly`, `annual`.                      | `daily`                                          |
| `pfts`         | PFT indices to extract for variables whose names end in `_pft`.                                 | `19,20,28,32,49`                                 |
| `cols`         | Column indices to extract for variables whose names end in `_col`.                              | `0,1,2`                                          |
| `timeaverage`  | Whether to time-average postprocessed output.                                                   | `1`                                              |
| `sens_plot_ntimesteps` | Optional number of timesteps to include in sensitivity plots.                            | `24`                                             |

---

## Ensemble Options
[ensemble]:  These options define settings for ensemble simulations.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `parm_list`    | Path to the parameter list file with parameter names, pft, and range.                                                                | `parm_list`                                      |
| `nsamples`     | Number of total ensemble samples.                                                                     | `480`                                            |
| `np_ensemble`  | Number of ensemble jobs to run in parallel.                                                               | `1000`                                            |
| `ensemble_file`| Optional file containing user-provided parameter samples.                                            | `parm_samples/my_samples.txt`                    |
| `finidat_root` | Optional directory containing restart files for ensemble members.                                    | `/path/to/restarts`                              |
| `resubmit_years` | Optional ensemble segment length. Overrides `[run_lengths] resubmit_years` for ensemble jobs and creates dependent ensemble segment scripts. | `100`                                            |

---

## Pathfinder Example

The repository includes Pathfinder-oriented example configs in `config_files/SPRUCE_pf.cfg` and `config_files/Peatlands_pf.cfg`. A typical Pathfinder machine section is:

```ini
[machine]
machine_name = pathfinder
modelroot = /projects/hpcl-cli185/proj-shared/${USER}/E3SM-Peatlands
caseroot = /projects/hpcl-cli185/proj-shared/${USER}/e3sm_cases
runroot = /projects/hpcl-cli185/proj-shared/${USER}/e3sm_run
inputdata = /projects/hpcl-cli185/world-shared/e3sm/inputdata
# partition = hpcl-cli185
```

On Pathfinder, add the required modules and shared OLMT conda environment to `~/.bashrc` the first time you use OLMT:

```bash
module load nco/5.2.4-mpi
module load miniforge3/24.11.3-0
conda activate /projects/hpcl-cli185/proj-shared/zdr/conda/envs/OLMT_pf
```

Then run one of the Pathfinder example configurations from the OLMT repository root:

```bash
./elm_olmt.py -c config_files/Peatlands_pf.cfg
```

## Observations
[observations]:  These options define settings for observational data used in calibration.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `location`     | Path to the directory containing FLUXNET observational data.                                            | `/path/to/observations`                          |
| `variables`    | List of observational variables to use.                                                         | `'GPP','NPP'`                                    |
| `startyear`    | Start year for observational data.                                                              | `2007`                                           |
| `endyear`      | End year for observational data.                                                                | `2014`                                           |
| `months`       | Optional list of months to use when reading observations.                                       | `6,7,8`                                          |

---
