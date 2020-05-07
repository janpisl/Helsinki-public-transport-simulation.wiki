## Geometry

At the moment, test routes' geometry that we are able to fetch into a geojson file looks like this:

{"type":"LineString","coordinates":[[25.012595,60.250195],[25.012631,60.250222],[25.012634,60.250302],[25.012296,60.250457],[25.012029,60.250603],[25.011354,60.25094],...}

Coordinates are in the format [longitude, latitude].
It is enough to visualize routes geometry.

## Geometry + timestamps

To be able to **dynamically visualize routes via KeplerGL functionality** we need to output agents' movements in the following format:

{"type":"Feature","geometry":{"type":"LineString","coordinates":[[145.0965,-37.9688,121.92,1567557180],[145.0938,-37.9596,213.36,1567557200],[145.0831,-37.9574,327.66,1567557220],[145.0749,-37.9642,426.72,1567557240],[145.0738,-37.9734,548.64,1567557260],[145.0769,-37.9829,640.08,1567557280],[145.0812,-37.9934,693.42,1567557300],...}

The format as follows: **[longitude, latitude, elevation, timestamp]. ** ([source](https://tools.ietf.org/html/rfc7946#section-3.1.1))

Elevation can be set to zero (assumed at the moment).

## Number of agents

One GeoJSON file can contain **any number of agents**:

e.g.

--- {"type":"Feature","geometry":{"type":"LineString","coordinates":[[145.0965,-37.9688,121.92,1567557180],[145.0938,-37.9596,213.36,1567557200],[145.0831,-37.957...}

--- {"type":"Feature","geometry":{"type":"LineString","coordinates":[[145.0995,-37.977,83.82,1567559980],[145.0952,-37.9728,190.5,1567560000],[145.0906,-37.9695,274.32,1567560020],...}

--- {"type":"Feature","geometry":{"type":"LineString","coordinates":[[152.7055,-26.2365,342.9,1567555200],[152.698,-26.2401,312.42,1567555220],[152.6927,-26.2462,320.04,1567555240],...}

--- ...

## Road network visualization

For visualization of routes that get traveled by agents, we can use the same GeoJSON file. No need for separate road geometry files.

**However**, if we want to visualize the whole road network (e.g. fetched from Digiroad), a separate road network file is required. 

At the moment, a clipped Digiroad data (for a part of Helsinki) is tested for visualization purposes. 