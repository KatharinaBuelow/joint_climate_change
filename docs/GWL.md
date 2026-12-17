# Global Warming levels

for CMIP6 : [Table](https://github.com/mathause/cmip_warming_levels/blob/main/warming_levels/cmip6/csv/cmip6_warming_levels_one_ens_1850_1900.csv)
for CMIP5 : [Table] (https://github.com/IPCC-WG1/Atlas/blob/main/warming-levels/CMIP5_Atlas_WarmingLevels.csv) and below:

We will follow the workflow from the c3s-atlas(https://ecmwf-projects.github.io/c3s-atlas/notebooks/GWLs.html)

And use the table
(https://github.com/ecmwf-projects/c3s-atlas/tree/main/auxiliar/GWLs)

To be consisten with the Atlas:

We use the GWL for 20 years and the refence period is 30 years 1981-2010.

Significance is calculated according to the atlas
see c3s_atlas/analysis.py 

**Change significance and model agreement (the function ending near line 197): the threshold is 1.645 * sqrt(2/years_count) * std (line 157). A change counts as significant where abs(change) exceeds it (line 159). The function then counts significant members per grid point and assigns categories 1, 2 or 3 from model agreement (lines 183-195).**
