


# Concept A

**TODO** this train of thought is not complete..

1. **Data management**: produce data file (geojson) with 1 vector layer
    - Line geometry
    - each line feature is a bus route
2. Select a route the routes layer
3. Get bus stop on the selected route
4. Get bus current location on the route
    - get input coords of bus stop and but
    - densify route geometry
    - shapely.ops.snap the bus and bus stop to the route road data
1. Associate necessary speed/congestion/ect data to densified route points 
1. calculate the travel
