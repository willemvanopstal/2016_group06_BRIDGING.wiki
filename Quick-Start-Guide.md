## Download

You can download the latest release from the releases-tab on GitHub ( [click here](https://github.com/willemvanopstal/2016_group06_BRIDGING/releases) ). You basically need only the 'Bridging.zip' directory. The 'data.zip' directory is just for backup and checking out the prepared data.

## Installation

**Files** - [(YouTube Video)](https://www.youtube.com/watch?v=lv8h3nzirjw)
   
> 1. Extract the 'Bridging.zip' archive onto your computer (e.g. Desktop)
> 2. Deploy the plugin directory using the pb_tool or makefile
> 3. Browse to the QGIS plugins directory.
> 4. Check if the 'data'-folder is there with any contents.
> 5. If not, manually copy/paste the extracted 'data.zip' into the plugin folder.   
  
 
**QGIS** - [(YouTube Video)](https://www.youtube.com/watch?v=xpZtDsdXS74)
  
> 1. Open Quantum GIS
> 2. Go to your general options ( Settings > Options )
> 3. Suppress some pop-ups with digitizing ( Digitizing > Feature Creation )
> 4. Check the box ( 'Suppress attribute form pop-up after creation' )
> 5. Save these settings   

## Interface

**Introduction into the user interface** (video by clicking the image below)  

[![Bridging Quickstart](https://img.youtube.com/vi/b--Rmc99k5o/0.jpg)](https://www.youtube.com/watch?v=b--Rmc99k5o)

**Launch plugin and open project**

> 1. You can simply launch QGIS (2.14), reload the plugin and launch the plugin. If the installation was done correctly, everything you need automatically opens.
> 2. If not, you could manually point a working directory containing the data and QGIS-project. ( Settings-tab > Set Working Directory > Select City to open the project )  
> 3. You don't need andy additional QGIS panels or toolbars. You can close them to ensure a clean interface.

**Display settings**

> 0. Go to the 'Settings'-tab.
> 1. Here you can see the chart-legend and some basic settings.
> 2. Under Display-options, you can choose which base-data needs to be shown.
> 3. Simply check/uncheck the data you want to see.  
> 4. You don't need andy additional QGIS panels or toolbars. You can close them to ensure a clean interface.

**Loading an existing scenario**  

> 1. On the 'Scenario'-tab, pick a scenario from the combobox.
> 2. Click 'Load Existing' to load and activate the corresponding scenario.
> 3. You'll be redirected to the 'Bridges'-tab.
> 4. In the footer, the active scenario is indicated.

**Creating a new scenario**  

> 1. On the 'Scenario'-tab, enter a name for your new scenario.
> 2. Click 'Create New' to create, save, load and activate the new scenario.
> 3. You'll be redirected to the 'Bridges'-tab.
> 3. In the footer, the active scenario is indicated.

**Adding a new bridge to a scenario**

> 0. Go to the 'Bridges'-tab.
> 1. Make sure a scenario is activated by checking the footer.
> 2. Click 'Create New Bridge' to insert a new bridge.
> 3. Indicate the start- and endpoint of the bridge by clicking in the map.
> 4. Insert the bridge by right-clicking in the map.
> 5. If the attribute-form pops up, click 'OK'.
> 6. The bridge is successfully added and is shown in the bridge-list.
> 7. It has default properties. After adding the bridge, you can change properties and geometry.

**Changing bridge-properties**

> 0. Go to the 'Bridges'-tab.
> 1. Make sure a scenario is activated by checking the footer.
> 2. Select the bridge from the list you'd like to edit.
> 3. The existing properties are shown in the properties-box.
> 4. Change the properties using the two combo-boxes.
> 5. Save the properties by clicking 'Save Changes'
> 6. Changes are saved and new properties are shown in the bridge-list.

**Changing bridge-geometry**

> 0. ! When changing bridge-geometries, it's only possible to change all of them at once. You don't need to select a bridge.
> 1. Go to the 'Bridges'-tab.
> 2. Make sure a scenario is activated by checking the footer.
> 3. Click 'Change Bridge Geometries' to start editing.
> 4. Click a bridge in the map to highlight their start- and endpoints.
> 5. Drag the points to a new location.
> 6. When satisfied, click 'Save Bridge Geometry' to save your changes.

**Delete a bridge from a scenario**

> 0. Go to the 'Bridges'-tab.
> 1. Make sure a scenario is activated by checking the footer.
> 2. Select the bridge from the list you'd like to delete.
> 3. Click 'Delete' to delete the bridge from the scenario.

**Analyze a scenario**

> 0. Go to the 'Analysis'-tab.
> 1. Make sure a scenario is activated by checking the infobox. The amount of recognized bridges is also shown.
> 2. Click 'Start Analysis' to start the analysis.
> 3. It can take a while for the analysis to be done. You could follow the progress in the log-tab.
> 4. When completed, the summary-box is filled with the results.
> 5. After changing the scenario, a new analysis should be started.
> 6. You can find calculation-data in the workingdirectory (e.g.: \data\routes)

**Save analysis results**

> 0. Go to the 'Save Results'-tab.
> 1. Make sure an analysed scenario is activated by checking the infobox.
> 2. Choose a destination-file using the textbox, or browsebutton. The file should be a .txt-file.
> 3. Click 'Save .txt' to export the results.
> 4. After changing the scenario, a new analysis should be started and new results should be exported.