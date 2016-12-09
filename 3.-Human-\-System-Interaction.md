## Goals
* Provides the users a map-oriented (visual) way to interact with the system by manually suggesting the location of the new bridge.
* Reduces errors while making a decision and increases speed in order to support a ‘good decision making’.
* Logical and intuitive at the same time.
* warnings heads-up

## Sketches


## Mockup


## Use Case

![usecasediagram](http://library.willemvanopstal.nl/wp-content/uploads/2016/12/UseCaseDiagram.png)

The decision is made in an interactive session with most of the stakeholders around the table. The system is handled by a trained urban planner with a minor background in GIS environments. The plugin will be running on a normal desktop pc or laptop (keyboard and mouse) in conjunction with a widely used GIS package.

**Considerations**
* Costs (bridge, additional infrastructure, shipping delays)
* Accessibility between POI’s
* Noise impact
* Heritage
* Creative opportunities
* Ground types

As stated earlier, the tool is used in an interactive session and is more of an assessing tool than a predictive tool. Meaning, the involved stakeholders make the decision on the initial location with their ‘human powers’ and the system assesses the different considerations afterwards. This way, the system really enhances the human thinking and yields the best results. There are simply more factors to the planning which a computer cannot solve.

The tool is interactive which allows the users to setup virtual bridges anywhere on an existing map of Rotterdam (or any other city). This is done using two mouse clicks (start and end) and the user can attach some basic properties to it. When satisfied, the user can add another bridge, assess this single scenario or compare all created scenarios.


Assessment can thus be done separately for each layer, or done for every scenario by comparing those. In both situations, this assessment contains only costs, accessibility and noise-impact. Actual assessment is discussed in the next part of this document.
For the accessibility part, the main focus for this project is the World Expo with its different POI’s. Main POI’s are known and assumed to be available in a GIS layer. Also new POI’s can be created live in the session. In future, also general accessibility can be assessed, but is not within the scope of this project.

The three other considerations - heritage, creative opportunities and ground types - are handled in the bridge-locating phase. Heritage and ground types would simply result in go / no-go areas which are highlighted during the locating. A location with sufficient creative opportunities is handled by the humans themselves involved in the interactive session.

After the total comparison, the best scenario is pinpointed. Though, extensive civil engineering is yet to be done. Also because the start-and endpoints may actually not be at the right place or not all relevant aspects are incorporated.