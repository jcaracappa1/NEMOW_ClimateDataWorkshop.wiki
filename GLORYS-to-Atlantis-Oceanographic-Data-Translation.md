# Part 1: GLORYS oceanic climate change projections using delta method downscaling

## Purpose:
Use a “delta method” to produce high-resolution oceanographic projections for multiple physical and biogeochemical variables, by translating coarse Earth System Model (ESM) outputs onto a higher resolution GLobal Ocean ReanalYsis and Simulation (GLORYS) grid. The GLORYS model is an ocean reanalysis, and does not provide projections. Hence, the general idea is to calculate the difference between ESM projections and a historical long-term mean (i.e., an ESM climatology), then apply those differences (the “delta”s) to the historical GLORYS climatology. In other words, we apply the changes from the projected ESMs to the GLORYS climatology to produce high-resolution projections.
This method has five major steps:
1.	Calculate an ESM climatology on the ESM grid for each variable
2.	Calculate an ESM delta (future minus ESM climatology)
3.	Calculate a GLORYS climatology on the GLORYS grid
4.	Convert the ESM delta to the GLORYS grid
5.	Add the converted deltas to a GLORYS climatology
R scripts are in the `scripts` directory of atlantisserver05. The R scripts use command line calls to access the Climate Data Operators (https://code.mpimet.mpg.de/projects/cdo/)

## Variables:

Currently, there are 8 variables that are common to the 3 ESMs (IPSL, GFDL, and Hadley) and GLORYS. See `GLORYS_and_ESMs_information.xlsx` in this directory:
●	Biogeochemical variables (annual resolution in the ESMs, monthly resolution in the GLORYS data): Dissolved silicate (si), dissolved oxygen (o2), nitrate (no3)
●	 Physical variables (monthly resolution the ESMs and GLORYS): Sea water potential temperature (thetao), sea water salinity (so), eastward sea water velocity (uo), northward sea water velocity (vo), sea surface height above the geoid (zos)
It is important that variable units be checked for consistency between models. For example, values for no3, o2, and si are in mol/m3 in the ESMs, and mmol/m3 in GLORYS, so a conversion needs to be made.

## Historical reference period

The “historical” time period is 1976-2005 for the ESMs and 1993-2018 for GLORYS. However to align timelines for the two oceanographic products, we append the projected years 2006 to 2018 to each historial ESM run, then choose the same years as GLORYS (1993-2018) for the calculation of both the ESM and GLORYS climatologies. Therefore, the climatology used for calculation of delta values is 1993-2018, and then the delta-method projections are made both forwards and backwards, resulting in a timeseries from 1976-2100—125 years of projected data. 
By legacy convention, our California Current Atlantis model starts in 2013.

## 1. ESM Climatology
Script: calc_esm_deltas.R
Append the years 2006:2018 to the 1976-2005 baseline for each ESM. Climatology is then calculated on the years 1993-2018, to match with the historical GLORYS period. 
For each variable, calculate the long-term mean across the entire dataset, for each grid point (latitude/longitude/depth). Calculate a monthly mean for monthly-modelled variables or single mean for annually-modelled variables. 

## 2. ESM deltas

Script: calc_esm_deltas.R
Calculated in the same command as step 1. Subtract the ESM climatology from each projected future year to produce a timeseries of delta values for each variable.Option: for chlorophyll, calculate a proportional rather than an additive delta. Divide each projected year by the climatology to obtain a “proportional delta”.

## 3. GLORYS climatology

Script: calc_glorys_climatology.R
Calculated in the same manner as in Step 1, for the entire GLORYS timeseries. Result is a monthly climatology for each GLORYS variable.

## 4. Grid conversion

Script: warp_esm_deltas_glorys_grid.R
Warp ESM deltas onto the GLORYS grid structure, to match the GLORYS lat/lon/depth slices. Each GCM grid is slightly different, but all are warped to the GLORYS grid using the same method. Distance-weighted interpolation from the four nearest neighbors is used for the horizontal grid conversion (CDO operator –remapbil), and linear interpolation for depth layers (CDO operator –intlevel).

## 5. Calculate final output

Script: add_esm_deltas_glorys_climatology.R
Add the grid-warped ESM deltas for each variable from Step 4 to the GLORYS climatology from Step 3 to create final converted datasets (for chlorophyll, we multiply). The final outputs for each variable are split into separate netCDF files for each year to prevent enormously unwieldy files.
Currently, all final outputs from Step 5, as well as warped ESM deltas from Step 4, are in the ‘delta_method’ folder. Files are named as:
“[ESM]_glorys_[variable]_[year].nc”
Examples:
“IPSL-CM5A-MR_glorys_zos_2035.nc” contains the final output for sea surface height, based on the IPSL GCM, for the year 2035. The file has one variable (`zos_glor`) with grid dimensions latitude, longitude, and 12 time steps (1 for each month of 2035).
 “GFDL-ESM2M_glorys_thetao_2095.nc” contains the final output for sea water temperature, based on the GFDL GCM, for the year 2095. The file has one variable (`thetao`) with grid dimensions latitude, longitude, and 12 time steps (1 for each month of 2095).



