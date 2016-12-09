## Motivation of use

The city of Rotterdam is planning on hosting the World Expo 2025. For now, the city is divided by the river Maas into two main sides: North and South. This is causing a significant division between the World Expo (mainly on the southern part) and other important points of interest like public transport hubs, heritage and culture (mainly on the northern part).  
  
Therefore, the city council is considering the build of a new bridge connection. An urban planner is asked to come up with a few proposals for the location of this new bridge. In conjunction with the different stakeholders (also the creative designer of the bridge), this location is optimized and finally decided on.


***


## Use Case

Rem Koolhaas has been appointed by the city council of Rotterdam to lead the entire connectivity project around the World Expo 2025. Rotterdam choose him for his background in Rotterdam, creativity and experience in large outstanding projects; exactly what they want for the World Expo. Although he delivers excellent work, he's also known for his little stubbornness. If it's to him, he'd just pick the prettiest place for a huge lightened bridge and put it there.  
  
And that's exactly why he has to work with different stakeholders from different scenes. A project this big involves a  lot of money which is intended as an investment for different purposes, and not solely as an art-project.





## Technical Use Case

![usecasediagram](https://lh5.googleusercontent.com/9WIhRu7Q-pgLUyy3J4I8fJeQBi4Pw5A1MlhuMT1bwcBW4OpkiDbIVBlEZCFE-7nEsXyWr2nal8gl8FM=w950-h923-rw)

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



***

***
