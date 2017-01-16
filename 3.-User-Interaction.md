## System Usability
As stated earlier, the tool is used in an interactive session and is more of an assessing tool than a predictive tool. Meaning, the involved stakeholders make the decision on the initial location with their ‘human powers’ and the system assesses the different considerations afterwards. This way, the system really enhances the human thinking and yields the best results. There are simply more factors to the planning which a computer cannot solve.  
The system is handled by a trained urban planner with a minor background in GIS environments. The tool will be running on a normal desktop PC or laptop (keyboard and mouse) in conjunction with a widely used GIS package. 


The tool is interactive which allows the users to setup virtual bridges anywhere on an existing map of Rotterdam (or any other city). This is done using two mouse clicks (start and end) and the user can attach some basic properties to it. When satisfied, the user can add another bridge, assess this single scenario or compare all created scenarios.
![usecasediagram](http://library.willemvanopstal.nl/wp-content/uploads/2016/12/UseCaseDiagram.png)

Assessment can thus be done separately for each layer, or done for every scenario by comparing those. In both situations, this assessment contains only costs, accessibility and noise-impact. Actual assessment is discussed in the next part of this document.
For the accessibility part, the main focus for this project is the World Expo with its different POI’s. Main POI’s are known and assumed to be available in a GIS layer. Also new POI’s can be created live in the session. In future, also general accessibility can be assessed, but is not within the scope of this project.

The three other considerations - heritage, creative opportunities and ground types - are handled in the bridge-locating phase. Heritage and ground types would simply result in go / no-go areas which are highlighted during the locating. A location with sufficient creative opportunities is handled by the humans themselves involved in the interactive session.

After the total comparison, the best scenario is pinpointed. Though, extensive civil engineering is yet to be done. Also because the start-and endpoints may actually not be at the right place or not all relevant aspects are incorporated.


## Mockup of interface  

_Complete interface is built using QtDesigner 4.8.5_   

**General remarks** - 
As a startingpoint for the design of the interface, we had two main points; No training in QGIS should be needed, and the layout shouldn't be extracting for the participants. Therefore, the plugin is designed as a standalone application. There's no need to use embedded GIS tools whatsoever, everything what's need to be done can be done within the Bridging interface. For example, even the layers panel is hidden in the interface. Also, it is important attention goes out to the meeting and its discussions, not the application. We kept the interface and the map clean. For a new participant, it can be overwhelming to see the functionalities of the plugin. That's why we split up the separate and distinguishable actions into different tabs. We also enabled and disabled certain groupboxes at certain times to guide the user more into the right direction.   
Special attention has been paid to display the interface correctly across different screens and platforms. Every item is embedded in a QtLayout.

![Overview](http://homepage.tudelft.nl/1a7r3/Overview.PNG)  
<iframe width="560" height="315" src="https://www.youtube.com/embed/b--Rmc99k5o" frameborder="0" allowfullscreen></iframe>

*****

The scenario-tab is left clean for a quick start of the project. There's not too much choice and buttonlabels indicate properly what they do. The activated scenario is indicated in the (hidden) layers panel and in the footer of every tab.  

![Scenarios](http://homepage.tudelft.nl/1a7r3/ScenarioTab.PNG)  

*****

The bridges-tab contains all information about the bridges within a given scenario. Ideally, this part was the same as for the POI-tab, but due to programming issues, this was simply not possible. We found a great solution, fitting each seperate function in a distinguishable groupbox.   

![Bridges](http://homepage.tudelft.nl/1a7r3/BridgesTab.PNG)

*******

The power of the analysis-tab is probably behind the one-button interface. If the user don't know what to do, the only thing he can do is click to start the analysis. There is some general info about the active scenario, and when analysis is finished, it shows the summarry of the result in an enabled groupbox. In a future release, it would also be possible to change analysis parameters and to display the results visually.  
One big miss in this screen is a progressbar. There was simply no good option for it, but over all; no space on the older Macbook since they use other resolutions.   

![Analysis](http://homepage.tudelft.nl/1a7r3/AnalysisTab.PNG)

*****
To not disturb the analysis-tab, saving the results is done on another location. It could be on the same tab below the results, but we found out the space on a slightly older Macbook was not sufficient for displaying that. It's not bad the saving has to be done on a different tab, probably there would be created a lot of scenarios just for testing a certain location. Saving all results would be time- and memoryconsuming. Saving is done using a standard folderbrowser and save button.    

![Save](http://homepage.tudelft.nl/1a7r3/SaveTab.PNG)

****

Under the settings-tab, the user can find some basic settings as well as the chart legend. Display options speak for themselves. The setup box contains the path to the working directory. Default it is set to the data folder in `\.qgis2\Bridging\data\Rotterdam` but the user can edit it manually using the browsebutton. This path finally leads to the project files and QGIS project. The 'Select City' button would select the working directry and opens the projectfiles and QGIS project immediately.  

![Settings](http://homepage.tudelft.nl/1a7r3/SettingsTab.PNG)

*****

When the user won't get what they'd expected, they can check the log-tab. When some actions are done by the system, it will be displayed here and can be used for debugging.  


![Log](http://homepage.tudelft.nl/1a7r3/LogTab.PNG)