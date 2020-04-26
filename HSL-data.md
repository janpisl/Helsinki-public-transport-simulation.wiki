# HSL data
A listing of all available open data is given in: [https://www.hsl.fi/en/opendata](https://www.hsl.fi/en/opendata).
## Transportation network data
Practically all the information of the transportation network is collected into a single set of tables. This format seems to be widely used around the world and is also used for providing data to Google Maps.

### Availability
Zip-package [here](http://dev.hsl.fi/gtfs/hsl.zip). Updated daily, each update covers next three months. Alternatively the information can be accessed through [Digitransit API](https://digitransit.fi/en/developers/), which may be easier as it can handle exeptions and we do not have to care that much about pre-processing.

### Data format description
Available in [GTFS](https://developers.google.com/transit/gtfs/)-format. The downloadable file is basically zip-package containing csv-tables describing the information. [API documentation](https://digitransit.fi/en/developers/).

## Stops & Routes
HSL provides separately datasets containing locations of stops and geometries of routes. These are most probably not useful as the same information is available in the more complete set described above.

### Availability
Can be downloaded in multiple formats (e.g. csv, shp, geoJSON...) directly from HSL site, or accessed through data API (CSV, Helsinki Region Infoshare).

### Data format description
These are only available in Finnish. The fields in stop data (points) contain
* Stop ids
* Stop locations
* Stop names
* What kind of vehicle (bus/tram/etc.) uses this stop

And the route data (shapes of the routes) contains as attributes
* Route number
* The direction of the route (from/to Helsinki/East)
* What kind of vehicle uses this route

I did not completely describe the available data fields, but listed some points I considered to be relevant. There is also separate stop dataset where the stops are grouped by the routes those use them. None of these datasets contain any information of the schedules.

## Other potential datasets
* [Passenger boardings](https://public-transport-hslhrt.opendata.arcgis.com/datasets/hsln-nousijam%C3%A4%C3%A4r%C3%A4t) (could be used for estimating the delay caused by people hopping on and off)
