![Simulation chart](https://user-images.githubusercontent.com/63808731/81852495-ca816500-9563-11ea-94d7-c454207d5478.png)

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
A problem of using time as input for modelling is the fact that time does not cause congestation but the interaction between vehicles. However, as the computation is done using 
![Effect of time](https://user-images.githubusercontent.com/63808731/82438281-744f7d00-9aa1-11ea-9a76-c7ed3322eb89.png)

## Traffic network density
![Effect of network density](https://user-images.githubusercontent.com/63808731/82440802-977c2b80-9aa5-11ea-99c8-8539fd44c0eb.png)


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


