Due to time-restraints on the project, not every part of the concept could be incorporated in the prototype. Also, the prototype has some bugs we simply could not solve within this timeframe.  
This section briefly discusses improvements which can be done in the future development of the project. A lot of the improvements are already discusses in the section it belongs to.

## Future Functionalities

**Analysis**  
There's a lot to improve for the analysis. This is not covered in this section but in the "[Future Analysis](https://github.com/willemvanopstal/2016_group06_BRIDGING/wiki/5.2-Analysis-(future))"-section.

**Editing POIs**  
Which ideally will give the option of adding or removing POIs or changing its priority attribute. Thus changing its weight in the accessibility analysis. If functionality embedded, a benchmark for the accessibility should be conducted each time its changed.  

**No go zones**  
Which ideally will prevent the user from setting up a bridge in a location wherein an area which it is not suitable for construction. In the current version, Bridging only gives a virtual representation of this locations, but it is still allowed to place a bridge in there. 

Also, the nogo-areas should be taken into account during connecting the bridge (scenario-layer) to the existing road network. In a future stage, this connection would not be from endpoint to endpoint in a straight line, but is set up around a nogo-area.

**Report**  
The current version lacks a position of the bridges in the output. This should be an easy fix and will be implemented within the next release.  
Next to that, ideally the output would result in a .pdf file. This pdf-file then contains some basic info, but also a terrain image of the bridges and an Google Streetview view on the location of the bridge. This will enhance the result also for artists involved in the process. The location and setting is then clear to assess the creative oppurtunities.  

**Validate input**  
In the current release, input is not validated extensively since it's not part of the MVP. In future releases extended validation should be done. This is the case for simple input like numeric values, but also bridge-placing in a nogo-area. User should get a text-hint or pop-up if input is incorrect.  

## Just some thoughts

* We'd like to add a progress bar for the analysis so the user knows something is happening in the background.
* Implement the attribute wheel
* Analyse construction area
* Analyse the amount of affected residents
* Take into account the priority of POIs
* Show bottlenecks in existing situation
* Implement terrain-image of the bridges into the output