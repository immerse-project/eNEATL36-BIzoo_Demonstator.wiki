###  1. Retrieve emodnet bathymetry

- *1: Download emodnet tiles (emodnet 2018 was used for BIZoo, but this should be similar with newer emodnet versions) => https://emodnet.ec.europa.eu/en*

- *2: A tool to merge emodnet tiles is available on the IMMERSE github: https://github.com/immerse-project/eNEATL36-BIzoo_Demonstator/tree/main/SCRIPTS/TOOLS/BATHY/MERGE_EMODNET

Step 1 : interpolate tiles on the full emodnet grid with 1_interp_tiles_on_full_emodnet.sh

Step 2 : merge tiles with 2_merge_tiles_2018.py

- *At this point, you should have a netcdf file with the emodnet bathymetry bathy_emodnet_on_EMODNET_2018.nc*
***
###  2. Create the parent domain_cfg.nc file

NEMO4.X versions now need a file domain_cfg.nc that contains the coordinates of the configuration. The first step is to create it for the parent configuration only (e.g: eNEATL36)
- *use the DOMAINCFG tool in  NEMODIR/tools/DOMAINcfg, compiled without key_agrif*

***
###  3. Create AGRIF_FixedGrids.in file


The AGRIF_FixedGrids.in file contains the information about the position of the nest in the parent grid. The file should contain at least three lines (for 1 zoom, and more if there is several nests) such as (for the BIZoo nest) :
```
    1
    220 1073 350 1245 3 3 3
    0
```
The first line indicates the number of zooms (1). The second line contains the starting and ending indices in both directions on the root grid (imin=220 imax=1073 jmin=350 jmax=1245) followed by the space and time refinement factors (3 3 3). The last line is the number of child grid nested in the refined region (0). A more complex example with telescoping grids can be found below and in the AGRIF_DEMO reference configuration directory.

***
###  4. First creation of the domain_cfg.nc files for both parent and child grids

- *First, Compile the DOMAINCFG tool with the cpp key 'key_agrif'* added in cpp_DOMAINcfg.fcm file
- *Then, run the DOMAINCFG tool:* 

To run the tool with agrif, you should have one namelist per grid: in our case, one namelist 'namelist_cfg' for the parent grid, and another one 1_namelist_cfg for the child grid

 - *To do this, a tool is available "NEMODIR/tools/DOMAINcfg" : make_namelist.py, the tool creates both namelists.*
 
 - *Then, you need to update some parameters of the namelist. One of the most important is nn_bathy=2 in &namdom if you want the bathymetry to be generated from an external bathymetry dataset such as emodnet, nn_bathy=1 if you already have the bathymetry file on the nest grid and nn_bathy=3 otherwise. In our case, with emodnet, you should have (in &namdom):*
``` 
ln_read_cfg = .false.   !  Read from a domain_cfg file
nn_bathy    =    2      ! = 0 compute analyticaly
                        ! = 1 read the bathymetry file
                        ! = 2 compute from external bathymetry (should be on a regular grid)
                        ! = 3 compute from parent (if "key_agrif")
cn_topo = 'emodNET_2018.nc' ! Name of the bathymetry file 
cn_bath = 'bathymetry' ! Name of the bathymetry variable in cn_topo
cn_lon = 'lon' ! Name of longitude in cn_topo
cn_lat = 'lat' ! Name of latitude in cn_topo
```
- finally, run the domain cfg tool (a script is available here :https://github.com/immerse-project/eNEATL36-BIzoo_Demonstator/blob/main/SCRIPTS/DOMAINcfg/run_domain_cfg_eNEATL36_AGRIF_emodNET2018_finaldomain_corrected_with_FES2014.sub)

***
