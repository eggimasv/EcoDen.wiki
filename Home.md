This short manual helps you to install and run EcoDen with ArcGIS.

**System Requirements:** You need to have installed Python 2.7 and a running arcpy library from ArcGIS. EcoDen was developped for Python Version 2.7 and ArcGIS 10.2. In case later versions are used, adaptations might be necessary. Everything was developped with Swiss metric coordinates. Adaptations need to be made for other metric or non-metric coordinate systems.

# Step 1: Download all Files 
- Download all python files and the ArcToolbox from: https://github.com/eggimasv/SNIP  
- Store all files in a local folder and change the paths in the EcoDen.py file accordingly.
(e.g pythonScriptPath = "../FolderWithPythonScripts/")

# Step 2: arcpy library
Make sure you have installed the arcpy library from ESRI (e.g. by installing ArcGIS). You may need to run the EcoDen.py within arcgis in order to make sure all libraries are correctly loaded.
 
# Step 3: Prepare GIS Data if you want manual calibration
Before running EcoDen you need to calculate the distance weighting factor of a given street network if you don't want to use a given distance weighing factor. You need to read out your street network Shapefile with help of the python script "street_calibration.py" into the correct format (two resulting .txt files). Adapt paths accordingly.

An example roadnetwork dataset is provided where all needed table attributes are given:

**Street Network (Single Part Line Shape)**
* LENGTH (Length of the road segment)
* START_X (X coordinate of road segment start.)
* END_X (X coordinate of road segment end)
* START_Y (Y coordinate of road segment start)
* END_Y (Y coordinate of road segment end)
	
The coordinates of the segment points can e.g. be found with the “split Line at vertices” tool in ArcGIS. We recommend to generalize the street network to reduce the number of nodes.

# Step 4: Set up model and parameters
You need to decide how the model should be run and which costs should be calculated (evacuation, service, repair). You can further decide between switching on and off the sensitivity analysis. Follow instructions in the script.