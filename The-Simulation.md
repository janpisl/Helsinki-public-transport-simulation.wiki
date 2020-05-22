# General description of the project
In general, the simulation tries to predict the effects of congestion to bus network along one day. The produced result shows the movement of each bus from the starting location to the end stop, so it can be easily visualized the locations where the congestation effects the most to the network.


![Simulation chart](https://user-images.githubusercontent.com/63808731/82662855-4734d300-9c37-11ea-93ec-941ef54df215.png)

# Data
## Agent initialization
The used initial data depends on the agent type.
### Public transport agents
For public transport agents the data is extracted from gtfs-package hosted by HSL. One call of data fetching functions collects the needed information for one calendar day (current day by default) into two separate dataframes: routes and schedules. Routes are collected from shapes.txt file of the package. For schedules three datatables are combined:
* trips.txt for daily timetable
* calendar.txt for defining on which dates the route is operated
* routes.txt for defining which vehicle type (tram, metro...) operates this route

Processed route dataframe contains only route geometries. Schedule dataframe contains departure times and [vehicle types](https://developers.google.com/transit/gtfs/reference/extended-route-types). The data can be connected by common shape id.


## Environment initialization

# Congestion model
The congestion model estimates the speed of congested traffic flow from time of day and traffic network density. The idea of tracking these variables is that the congestion is caused by commution traffic, and traffic must slow down in node locations where vehicles meet. The effects of different factors are multiplied together to form the overall estimate. The estimated congested speeds are basically used as a attribute of the environment.

## Time of day
The traffic status at different time of a day is modelled using the volume-to-capacity ratio changes along day. 
A problem of using time as input for modelling is the fact that time does not cause congestation but the interaction between vehicles. However, as the computation is done indirectly by estimating restricted speed from current volume to capacity status, the simulation could be changed relatively easily to take account the modelled traffic load instead of time (although this approach would still miss the direct interaction between agents). The actual mathematical functions used are represented in the figure below. The development of VC-ratio is inspired by model results described in one [OECD report](https://www.itf-oecd.org/sites/default/files/docs/shared-mobility-simulations-helsinki.pdf)(pp. 59, fig. 24).
![Effect of time](https://user-images.githubusercontent.com/63808731/82438281-744f7d00-9aa1-11ea-9a76-c7ed3322eb89.png)

## Traffic network density
For estimating traffic network density, the number of unique elements in digiroad dataset is used. One problem of this approach is that the intersections itself do not cause congestation, but the interaction between vehicles in them. The model does not make any difference if a vehicle is leaving or arriving an area with multiple intersections (many road segments), but the speed is restricted in both cases. The effect of the number of elements is represented in the figure below.
<p align="center">
<img src="https://user-images.githubusercontent.com/63808731/82440802-977c2b80-9aa5-11ea-99c8-8539fd44c0eb.png">
</p>


# Concept A



1. Make a series of 'travelability' vector layers (polygons (or raster))
    - buffer x meters around traffic lights
    - buffer x meters around bus stops along the route
    - buffer x meters around roads
    - buffer x meters around other vehicles? Maybe as a later feature
    - someting with congestions data?
2. Get vehicle current position (single point)
    - first position can be from real-time api
3. Make point-in-polygon check for the vehicle for each travelavility layer
    - eg. geopandas `geometry.iswithin(point, polygons)`
    - if travelability is a raster layer, check pixel value
    - get the travel slowness based on the travelability of the polygons that we are inside of
4. estimate travel distance within N unit of time.
5. get the route geometry (linestirng)
6. calculate next position given the current position and the route geometry
    - probably some "distance along line" function
7. Goto 3


