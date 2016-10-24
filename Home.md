## CRIV_app installation: 

Criv is based on the Python language, version 2.7. To install Python 2.7 : [https://www.python.org/](https://www.python.org/)

Download CRIV_app as a zip archive or clone it with git.

Criv depends on Gmsh (mesh creation) and Sutra (flow model). You need to place the two executables in the ./bin directory of the CRIV_app directory depending on your Operating System (Microsoft, macOS, Linux).

The executables and source codes can be found at following locations:
**SUTRA**: 
[http://water.usgs.gov/nrp/gwsoftware/sutra.html] (http://water.usgs.gov/nrp/gwsoftware/sutra.html)

**Gmsh**: 
[http://geuz.org/gmsh/#Download](http://geuz.org/gmsh/#Download)

## Using CRIV

You first need to set your input parameters in the ``./model/user_param.txt`` text file as follow: 

`cell_thickness[L] 30 
cell_width[L] 10 
river_width[L] 5 
river_depth[L] 0.5
bank_angle[°] 45 
riverbed_thickness[L] 1 
anisotropy[-] 0.6 
aquifer_hydraulic_conductivity[L/T] 5e-04 
riverbed_hydraulic_conductivity[L/T] 5e-04 
maximum_gw-sw_head_gradient[%] 2 
SD_cell_thickness[L] 1 
SD_cell_width[L] 10
SD_river_width[L] 1
SD_river_depth[L] 1  
SD_bank_angle[°] 1  
SD_riverbed_thickness[L] 3
SD_anisotropy[-] 2 
SD_aquifer_hydraulic_conductivity[L/T] 5
SD_reverbed_hydraulic_conductivity[L/T] 5 `

To launch the app you need to open a python terminal in the ``CrivApp/model/`` directory

Now you can use the different functions of CRIV_app by copy/pasting the commands from ``CrivApp/execut.py`` in the Python terminal. 

