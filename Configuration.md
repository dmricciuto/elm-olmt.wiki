# Configuration Options for OLMT

This page provides a comprehensive list of all configuration options available in the OLMT configuration file. These options are grouped by their respective sections in the configuration file.

---

## Table of Contents
1. [Machine Settings](#machine-settings)
2. [Simulation Options](#simulation-options)
3. [Biogeochemistry Options](#biogeochemistry-options)
4. [Run Lengths](#run-lengths)
5. [Case Options](#case-options)
6. [Treatment Options](#treatment-options)
7. [Postprocessing Options](#postprocessing-options)
8. [Ensemble Options](#ensemble-options)
9. [Observations](#observations)

---

## Machine Settings
[machine]:      These options define the machine and environment where the simulation will run.

| Key           | Description                                                                                     | Example Value                                      |
|---------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `machine_name`| Name of the machine to use.                                                                     | `cades-baseline`                                 |
| `modelroot`   | Path to the root directory of the E3SM model.                                                   | `/gpfs/wolf2/cades/cli185/proj-shared/[user]/E3SM` |
| `inputdata`   | Path to the input data directory.                                                               | `/gpfs/wolf2/cades/cli185/world-shared/e3sm/inputdata` |
| `queue`       | Name of the job queue to use.                                                                   | `batch_ccsi`                                     |
| `caseroot`    | Path to the directory where cases will be created.                                              | `/gpfs/wolf2/cades/cli185/proj-shared/[user]/e3sm_cases`            |
| `runroot`     | Path to the directory where runs will be executed.                                              | `/gpfs/wolf2/cades/cli185/proj-shared/[user]/e3sm_run`              |
| `exeroot`     | Path to the directory where executables are stored.                                             | `/gpfs/wolf2/cades/cli185/proj-shared/[user]/[case]/bld`              |

---

## Simulation Options
[simulation]:  These options define the type of simulation and its configuration.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `runtype`      | Type of simulation to run. Options: `site`, `latlon_list`, `region`.                            | `site`                                           |
| `case_suffix`  | Suffix to append to the case name.                                                              | `experiment1`                                    |
| `sites`        | List of site names to simulate.                                                                 | `US-SPR`                                         |
| `sitegroup`    | Group of sites (e.g., AmeriFlux).                                                               | `AmeriFlux`                                      |
| `res`          | Resolution of the simulation.                                                                   | `hcru_hcru`                                      |
| `mettype`      | Type of meteorological forcing.                                                                 | `site`                                           |
| `metdir`       | Path to the meteorological data directory.                                                      | `%(inputdata)s/atm/datm7/[forcing_path]`  |
| `use_cpl_bypass` | Whether to use coupler bypass mode.                                                           | `True`                                           |
| `lat_bounds`   | Latitude bounds for regional simulations.                                                       | `[-90, 90]`                                      |
| `lon_bounds`   | Longitude bounds for regional simulations.                                                      | `[-180, 180]`                                    |
| `point_list_file` | Path to the file containing a list of latitude/longitude points for `latlon_list` runs.       | `points.txt`                                     |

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

---

## Case Options
[case_options]:  These options define additional case-specific settings. Anything that you would add to user_nl_elm may be added here to customize the case.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `use_nofire`   | Whether to disable fire modeling.                                                               | `.true.`                                         |
| `humhol`       | Whether to enable humhol (humification and holocene) modeling.                                  | `.true.`                                         |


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
| `frequency`    | Frequency of postprocessing output. Options: `daily`, `monthly`, `yearly`.                      | `daily`                                          |

---

## Ensemble Options
[ensemble]:  These options define settings for ensemble simulations.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `parm_list`    | Path to the parameter list file with parameter names, pft, and range.                                                                | `parm_list`                                      |
| `nsamples`     | Number of total ensemble samples.                                                                     | `480`                                            |
| `np_ensemble`  | Number of ensemble jobs to run in parallel.                                                               | `1000`                                            |

---

## Observations
[observations]:  These options define settings for observational data used in calibration.

| Key            | Description                                                                                     | Example Value                                      |
|----------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| `location`     | Path to the directory containing FLUXNET observational data.                                            | `/path/to/observations`                          |
| `variables`    | List of observational variables to use.                                                         | `'GPP','NPP'`                                    |
| `startyear`    | Start year for observational data.                                                              | `2007`                                           |
| `endyear`      | End year for observational data.                                                                | `2014`                                           |

---

