


# Concept A

**TODO** this train of thought is not complete..


1. Make a series of 'travelability' vector layers (polygons (or raster))
    - buffer x meters around traffic lights
    - buffer x meters around bus stops along the route
    - buffer x meters around roads
    - buffer x meters around other vehicles? Maybe as a later feature
    - someting with congestions data?
2. Get vehicle current posiotion
    - first position can be from real-time api
3. Make point-in-polygon check for the vehicle for each travelavility layer
    -(eg geopandas `geometry.iswithin(point, polygons)`
    - if travelability is a raster layer, check pixel value
    - get the travel slowness based on the travelability of the polygons that we are inside of
4. estimate travel distance within N unit of time.
5. get the route geometry (polyline)
6. calculate next position given the current position and the route geometry
    - probably some "distance along line" function
7. Goto 3


