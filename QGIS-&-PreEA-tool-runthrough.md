Notes on running through the PreEA tool based on the Malawi Workshop from November 2025

MP through:

* Ex001 - simple QGIS settings set-up

* Ex002 - merge divided roads - can't run as do not have access to ArcGIS plugin required to run 'merge divided roads'. May be a QGIS/coding option if this step is necessary?

* Ex003 - data preparation for the boundary files ( 2018 EA and national border) and OSM data (roads, water, rail). **Some of these pre-processing steps could be coded I would have thought, as just requires some simple filtering**
Total features for 2018 EAs = 18,779

* Ex004 - further data preparation and pre-processing. A lot of tasks were around editing road, water and rail OSM data to create the 'uncrossable boundaries' features, e.g. editing water course to follow satellite image, editing road network to capture roads missed from OSM). This looks to be reliant on user knowledge and interaction (though could there be a way to load in another more accurate layer and automate the process, though suspect still requires user knowledge to check). 

* Ex005 - intro to preEA tool - seems to run fine. Exercise 5.3 (Salima) - **different output to that given in the example, and log file different to the example shown also, despite using same parameters**

     * Log file does not run through iterations as shown in screenshot, and has some warning messages for feature ID 182
     * Total number of features in PreEA is 8 (example has 80)
     * Not to do with eliminating small areas
     * **Potential solution** by changing the parameter for the 'maximum population for output tracts'. In the example it says to put 3000, but the screenshot has it set to 300. Changing to 300 produced a similar output to the one given in the example, though not exact same (70 PreEAs instead of 80).
     * I don't think this is a big problem, as the guide says if you play around with parameter values then the output will change. It is just a bit confusing that inputting the same parameters and using the same data as the example is giving a different output...


* Ex006 - Eliminate small areas
     * **Error message when trying to run 'eliminate small errors' from the PreEA plugin**:
          * 2026-02-12T15:04:11     WARNING    Traceback (most recent call last):
              File "C:\Users/plummm/AppData/Roaming/QGIS/QGIS3\profiles\default/python/plugins\preea_processing\preea_processing.py", line 261, in procResultElim
              self.runAlg(EliminateEAs,uiParams,None,'preEA Eliminate',outputs)
              File "C:\Users/plummm/AppData/Roaming/QGIS/QGIS3\profiles\default/python/plugins\preea_processing\preea_processing.py", line 345, in runAlg
              preEAAlg.processAlgorithm()
              File "C:\Users/ajph/AppData/Roaming/QGIS/QGIS3\profiles\preEA/python/plugins\preea_processing\preea_processing_eliminate.py", line 165, in processAlgorithm
             UnboundLocalError: cannot access local variable 'holeids' where it is not associated with a value


The error is, during the eliminate small areas code, a script is called call preea_processing_eliminate.py, in which there is the variable 'holeids'. According to copilot, this is established when the input file has 'holes' in the data. If there are no holes in the input data, then 'holeids' is not created and the code continues to try and use it but fails.

One solution to debug is to edit the code in 'preea_processing_eliminate.py', however this file doesn't actually exist in my PreEA installation, but a .pyc file does (which I can't edit). There is then a solution to 'decompile' the .pyc into a .py file but I can't get this to work currently.

One other peculiarity is that in the QGIS error, the 'preea_processing_eliminate.py' file it is calling is in a user profile which does not exist on my machine ("C:/Users/ajph/..."). Which copilot diagnoses as the the user profile of someone who has worked on a package on their machine. So this may be the cause of the problem?


* Ex007 - Merge/split zones
     * A shorter exercise where the tutorial demonstrates areas where you would merge areas where the Household population was too small, or split areas where the Household population was too high. But these were very manual steps rather than a particular preEA tool

* Ex008 - preEA in rural areas
     * Again a shorter exercise with a lot of manual pre-processing/preparation of a rural area, without running the preEA tool as such

* Ex009 - apply preEA in rural area
     * Run through of the preEA tool for a rural Malawi region, a similar procedure to the urban area run in exercises 5 and 6. Still getting the same error for the 'eliminate small areas' tool

* Ex010 - Updating EAs
     * Was just a runthrough of the preEA and eliminate small areas tool for the Salima and Kasungu districts again

* Ex011 - enumeration effort tool
     * A straightforward run-through of calculating the enumeration effort matrices for EAs within the Kasungu district
