# Geoprocessing toolboxes

1. <a href="#clearing-operations">Clearing Operations</a>**
1. <a href="#distance-to-assets">Distance to Assets</a>**
1. <a href="#geonames">Geonames</a>**
1. <a href="#incident-analysis">Incident Analysis</a>**
1. <a href="#military-aspects-of-terrain">Military Aspects of Terrain</a>
1. <a href="#military-aspects-of-weather">Military Aspects of Weather</a>
1. <a href="#sun-position-analysis">Sun Position Analysis</a>**

\** Part of the September 2017 Release


<a name="clearing-operations" />

### Clearing Operations

| Toolbox               | Tool             | Tool Summary                                                               | Model Tool | Script Tool  |
|-----------------------|------------------|--------------------------------------------------------------------------------|------------|--------------|
|ClearingOperations.tbx |                  |                                                                                |            |              |
|                       | Canvas Area GRG  | A Python geoprocessing script for creating gridded reference graphics          | No         | Yes          |
|                       | Number Features  | A Python geoprocessing script for systematically numbering points              | No         | Yes          |   
|                       | Point Target GRG | A Python geoprocessing script for creating targeted gridded reference graphics | No         | Yes          |   

|  Tool           | Test         | ArcMap     | ArcGIS Pro | GitHub Issue | Notes |
|-----------------|--------------|------------|------------|--------------|-------|
|Canvas Area GRG  |              |            |            |              |       |
|                 | TBD   |      |      | [#530](https://github.com/Esri/solutions-geoprocessing-toolbox/issues/530)  |  |
|Number Features  |              |            |            |          |       |
|                 | TBD |            |            | [#530](https://github.com/Esri/solutions-geoprocessing-toolbox/issues/530)  |       |
|Point Target GRG |              |            |            |   |       |
|                 | TBD |            |            | [#530](https://github.com/Esri/solutions-geoprocessing-toolbox/issues/530)  |   | |

<a name="distance-to-assets" />

### Distance to Assets

| Toolbox               | Tool             |Tool Summary                                                               | Model Tool | Script Tool  |
|-----------------------|------------------|--------------------------------------------------------------------------------|------------|--------------|
|Distance To Assets.tbx |                  |                                                                                |            |              |
|                       | Geocode Assets and Bases  | Using the World Geocoding Service from ArcGIS Online or a local address locator (geocoder), the model geocodes input tables of assets and bases. </br>You must be logged in to an ArcGIS Online Organization account in order to use the World Geocoding Service to geocode tables.          | Yes        | No          |
|                       | Copy Geocoded Locations  | When you geocode tables of addresses some features may not get matched. The Geocode Assets and Bases tool copies any such records into the AssetsNotGeocoded and BasesNotGeocoded feature classes. You can manually rematch any unmatched features and copy or append them into your AssetsGeocoded and BasesGeocoded feature classes. After you have invested time in manually matching addresses, the next step is to make a clean back-up (or “Gold”) copy of your data. Having this copy will preserve the investment you made in geocoding and re-matching the addresses. You can use these feature classes for other analyses later.              | Yes        | No           |   
|                       | Route from Assets to Bases Local Network | Calculates the distance from each asset to its base using the "Closest Facility" tool.  The tool makes a network analysis layer and sets its analysis properties. A closest facility analysis layer is useful for determining the best route between a set of origin points and destination points based on a specified network cost. This tool repeats this analysis for each base, selecting a single base and all of its associated assets using the "Base" field values for the closest facility analysis (this is necessary to correctly route assets that are related to one base but closer to another). | Yes         | No          |   
|                       | Route from Assets to Bases ArcGIS Online | Calculates the distance from each asset to its base using the "Closest Facility" tool.  The tool makes a network analysis layer and sets its analysis properties. A closest facility analysis layer is useful for determining the best route between a set of origin points and destination points based on a specified network cost. This tool repeats this analysis for each base, selecting a single base and all of its associated assets using the "Base" field values for the closest facility analysis (this is necessary to correctly route assets that are related to one base but closer to another).| Yes         | No          |
|                       | Summarize Results | This tool summarizes the route data generated by the Route from Assets to Bases tools. For each base, the tool calculates the total length of all of the routes from assets belonging to the base to that base. It also merges all of the route feature classes for all of the bases into a single merged routes feature class. | Yes         | No          |

|  Tool           | Test         | ArcMap     | ArcGIS Pro | GitHub Issue | Notes |
|-----------------|--------------|------------|------------|--------------|-------|
|Geocode Assets and Bases |              |            |            |              |       |
|                 | TBD   |    |     | [#528](https://github.com/Esri/solutions-geoprocessing-toolbox/issues/528) |  |
|Copy Geocoded Locations |              |            |            |              |       |
|                 | TBD |            |            |  [#528](https://github.com/Esri/solutions-geoprocessing-toolbox/issues/528) |       |
|Route from Assets to Bases Local Network |              |            |            |   |       |
|                 | TBD |            |            | [#528](https://github.com/Esri/solutions-geoprocessing-toolbox/issues/528)  |       |
|Route from Assets to Bases ArcGIS Online |              |            |            |   |       |
|                 | TBD |            |            |  [#528](https://github.com/Esri/solutions-geoprocessing-toolbox/issues/528) |       |
|Summarize Results |              |            |            |   |       |
|                 | TBD |            |            |  [#528](https://github.com/Esri/solutions-geoprocessing-toolbox/issues/528) |       | |


<a name="geonames" />

### Geonames

<a name="incident-analysis" />

### Incident Analysis

<a name="military-aspects-of-terrain" />

### Military Aspects of Terrain

<a name="military-aspects-of-weather" />

### Military Aspects of Weather

<a name="sun-position-analysis" />

### Sun Position Analysis
