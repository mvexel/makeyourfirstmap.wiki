# Setting up 👶 

* Create a folder for your project
* Get [Leaflet](http://leafletjs.com/download.html) 🍃 
* Unzip 🤐 the Leaflet download
* Copy `images/`, `leaflet.js` and `leaflet.css` to your project folder
* Create a file `index.html` in your project folder

```
<!DOCTYPE html>
<html>
<head>
    <title>Let's Make A Map!</title>
</head>
<body>
<h1>Salt Lake City Bus Stops</h1>
<div id="map_container"></div>
</body>
</html>
```
Your folder should now look something like this: 
![](https://user-images.githubusercontent.com/120452/35888170-0f967faa-0b54-11e8-8ff9-7855b2813a15.png)

# Add Leaflet to your page 🍃 

Next, we need to include the CSS (styles) and JavaScript to our page to enable Leaflet. Add this to your `head` section:

```
<link rel="stylesheet" href="leaflet.css"></style>
<script src="leaflet.js"></script>
```

The page also needs a place for the map to live. Leaflet needs a `<div>` element for this. It has to have an `id` so that Leaflet knows how to find it.

Add this to your `body`:

`<div id="map_container"></div>`

Finally, we need to wake Leaflet up and connect it to your `<div>`. Add the following bit of JavaScript to the end of your page, just before `</body>`:

```JavaScript
<script type="text/javascript">
    var map = new L.map("map_container");
</script>
```

This line of JavaScript initializes a new variable `map` and assign it a new instance of a Leaflet map object (`L.map`).

# Style 🎨 the map container

`<div>` elements don't have any size by default. In order to make our map visible, we need to give the element at least a height. We need to add a small CSS section to our page to do this:

```html
<style type="text/css">
    #map_container {
        height: 600px;
    }
</style>
```

# Adding a base layer to your map 🗺 

Our map is still empty. Let's change that. We need to do two things: tell the map what location to show when we first load it, and add a at least one map layer to show.

To define the initial location, add the following line to your code, right below `var map = ....`:

```
map.setView([40.7393, -111.8542], 15);
```

For our first map layer, we will use the tiles we created in MapStack, using a Leaflet `tileLayer`. Add this to your bottom JavaScript section, just below the `var map...` line:

```
L.tileLayer('http://c.sm.mapstack.stamen.com/(terrain,$fff[difference],$000[@10],$fff[hsl-saturation],$550066[hsl-color])[color-burn]/{z}/{x}/{y}.png', {
    attribution: 'Map data &copy; <a href="http://openstreetmap.org">OpenStreetMap</a> contributors. Tiles from Stamen MapStack.',
    maxZoom: 19,
}).addTo(map);
```

A long line! That's because a `tileLayer` needs some pieces of information to work:

* The **URL** where to look for the tile images. Leaflet uses `{z}`, `{x}` and `{y}` as placeholders for the zoom level and x/y coordinates. Leaflet will then figure out what values to put there and load the correct tile image.
* Layer **properties**. These are technically optional and the map will load without them. To use OpenStreetMap maps, we do however need to provide *attribution*, and it's also nice to attribute Stamen for using their MapStack. We also set the maximum zoom level, so that users won't be able to zoom in to where there are no tiles.

Our map already looks pretty nifty! but still a little empty.

![](https://user-images.githubusercontent.com/120452/35889575-5ecd3a1e-0b59-11e8-97c9-65a6ac453737.png)

# Adding 🚌stops

Let's add a useful information layer to our map! Leaflet lets us work with GeoJSON files. GeoJSON is a common file format for exchanging geospatial data. 

Let's add the locations of some UTA bus stops to our map. We have a [small GeoJSON file containing that information](https://github.com/mvexel/makeyourfirstmap/blob/master/geojson/bus-stops-slc.geojson).

Leaflet cannot load GeoJSON files directly. A simple trick is to 'wrap' your GeoJSON in a Javascript variable. That way, we can read the GeoJSON by referring to that variable.

Create a new file `bus_stops_slc.js` in your project folder:

```
var bus_stops_geojson = [PASTE GEOJSON HERE]
```

We need to include this file in our page. Add this line right below your Leaflet file includes:

```
<script src="bus_stops_slc.js"></script>
```

Finally, we add the GeoJSON as a layer to our Leaflet map! Add this to your page, right underneath where you defined your `tileLayer`:

``` 
    // Add the GeoJSON layer
    L.geoJson(bus_stops_geojson, {
        // pointToLayer defines how a point in our data file
        // shows up on our map
        pointToLayer: function(feature, latlng) {
            // we want it to show up as a marker, using our bus icon
            var marker = L.marker(latlng, {icon: busIcon});
            // and when we click on it, it should show the stop name
            marker.bindPopup(feature.properties.StopName);
            return marker;
        }
    }).addTo(map);
```


# Bonus: Nicer markers 🖼 