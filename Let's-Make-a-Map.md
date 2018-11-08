# Hi! 👋 

Nice to meet you! Today, we will learn how to make a web map using free and open tools and data! All you need to get started is a computer, an internet connection and some basic web skills. When you're done, you'll have made something like this:

![FINISHED MAP](https://user-images.githubusercontent.com/120452/35892857-82a1d12a-0b68-11e8-8ad0-99736757bb3a.gif)

*Before you start*: To be successful in this workshop, you should know that a web page consists of HTML, Javascript and CSS, and have a basic understanding of these things. [W3Schools](https://www.w3schools.com/) can help you refresh that knowledge. 

If you feel that you need more background on geo things like layers, map data, coordinates, projections, geospatial file formats and much more, have a look at some of these great resources:

* [MapSchool](http://mapschool.io)
* [A Crash Course in Map-Making](http://maptime.io/pittsburgh/presentations/ndoch2015/)
* [MapTime](http://maptime.io/lessons-resources/)

HAVE FUN! -- *Martijn*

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

This line of JavaScript initializes a new variable `map` and assign it a new instance of a Leaflet map object (`L.map`) that is connected to your `map_container` element.

# Style 🎨 the map container

`<div>` elements don't have any size by default. In order to make our map visible, we need to give the element at least a height. We need to add a small CSS section to our page to do this. Let's also give it a border.

```html
<style type="text/css">
    #map_container {
        height: 600px;
        border: 1px solid black;
    }
</style>
```

# Adding a base layer to your map 🗺 

Our map is still empty. Let's change that.

First, we need a **base map layer**. We will use one from [MapStack](http://mapstack.stamen.com/), a nifty free tool that lets you design your own map layers. 

Leaflet loads map layers as small square images called tiles. Stitched together, the tiles form a seamless map. All Leaflet needs to know is the URL of the tile source. It will then figure out which tile image to load for each location and zoom level.

![tiles](https://github.com/mvexel/makeyourfirstmap/blob/master/wiki-assets/tiles.jpg?raw=true)

For our first map layer, we will use tiles we [created in MapStack](http://mapstack.stamen.com/edit.html#terrain[invert=1,bright=-10,sat=0,tint=$550066@100,comp=color-burn]/11/37.7384/-122.5065), using a Leaflet `tileLayer`. Add this to your bottom JavaScript section, just below the `var map...` line:

```
L.tileLayer('http://c.sm.mapstack.stamen.com/(terrain,$fff[difference],$000[@10],$fff[hsl-saturation],$550066[hsl-color])[color-burn]/{z}/{x}/{y}.png', {
    attribution: 'Map data &copy; <a href="http://openstreetmap.org">OpenStreetMap</a> contributors. Tiles from Stamen MapStack.',
    maxZoom: 19,
}).addTo(map);
```

A long line! That's because a `tileLayer` needs some pieces of information to work:

* The **URL** where to look for the tile images. Leaflet uses `{z}`, `{x}` and `{y}` as placeholders for the zoom level and x/y coordinates. Leaflet will then figure out what values to put there and load the correct tile image. 
* Layer **properties**. These are technically optional and the map will load without them. To use OpenStreetMap maps, we do however need to provide *attribution*, and it's also nice to attribute Stamen for using their MapStack. We also set the maximum zoom level, so that users won't be able to zoom in to where there are no tiles.

Second, we need to tell our map what location to show when we first load it. To do that, add the following line to your code, right below `var map = ....`:

```
map.setView([40.7393, -111.8542], 15);
```

Our map already looks pretty nifty! but still a little empty.

![](https://user-images.githubusercontent.com/120452/35889575-5ecd3a1e-0b59-11e8-97c9-65a6ac453737.png)

# Adding 🚌 stops

Let's add a useful information layer to our map! Leaflet lets us work with GeoJSON files. GeoJSON is a common file format for exchanging geospatial data. 

We will add the locations of some UTA bus stops to our map. We have a [small GeoJSON file containing that information](https://github.com/mvexel/makeyourfirstmap/blob/master/geojson/bus-stops-slc.geojson).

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
L.geoJson(bus_stops_geojson).addTo(map);
```

As you can see, we can now simply use our newly created `bus_stops_geojson` Javascript variable to feed our GeoJSON into the layer.

Let's reload the page.

![](https://user-images.githubusercontent.com/120452/35890382-d254eb82-0b5c-11e8-9458-5a46c2c72680.png)

Ta-da!

# Bonus: Nicer markers 🖼 

A pretty map deserves pretty symbols. The generic-looking marker icon Leaflet gives us is not so great. Wouldn't it be much nicer to have, for example, a bus icon in a color that complements our map design? Like [this one](https://github.com/mvexel/makeyourfirstmap/blob/master/images/bus_icon.png)?

![](https://github.com/mvexel/makeyourfirstmap/blob/master/images/bus_icon.png)

We can tell Leaflet to use any image we want as a marker icon. We just need to define an `Icon` and tell the GeoJSON layer to use it. 

To define the `Icon`, we include this code **above** the GeoJSON layer.

```
// Define a Leaflet Icon for our bus
var busIcon = L.icon({
    iconUrl: 'images/bus_icon.png',
});
```

Then we need to tell the GeoJSON layer to use it, instead of the default marker symbol. Replace your GeoJSON layer code with this:

```
L.geoJson(bus_stops_geojson, {
    pointToLayer: function(feature, latlng) {
        var marker = L.marker(latlng, {icon: busIcon});
        marker.bindPopup(feature.properties.StopName);
        return marker;
    }
}).addTo(map);
```

We pass a `pointToLayer` function as an option to the GeoJSON layer. This function tells the layer how to transform the GeoJSON data to a map layer. Here, we tell it to use our new icon, and also to use the field `StopName` from the GeoJSON to display when our users click the icon:

![](https://user-images.githubusercontent.com/120452/35890810-78d44218-0b5e-11e8-9536-158923e1aeee.png)

NICE!

That's it for now -- I hope you had fun! Please send your comments and questions to me at m@rtijn.org - thanks!

Some ideas for next steps:
* [Learn QGIS](http://www.qgistutorials.com/en/), the open source GIS software. One of the most important desktop tools to know if you want to work with geodata.
* [More Leaflet tutorials](http://leafletjs.com/examples.html).
* [Many plugins](http://leafletjs.com/plugins.html) exist to enhance the functionality of Leaflet further.


```
<!DOCTYPE html>
<html>
<head>
    <title>Let's Make A Map!</title>
</head>
<!-- Include Leaflet style and JavaScript files -->
<link rel="stylesheet" href="leaflet.css"></style>
<script src="leaflet.js"></script>
<!-- End Leaflet includes -->
<style type="text/css">
    #map_container {
        height: 600px;
        border: 1px solid black;
    }
</style>
<body>
<h1>Salt Lake City Bus Stops</h1>
<!-- This is the div that will contain our map -->
<div id="map_container"></div>
<script type="text/javascript">
    // Initialize a new Leaflet Map object
    var map = new L.map("map_container");
    map.setView([40.7393, -111.8542], 15); 
    // Add a tile layer to the map
    L.tileLayer('http://c.sm.mapstack.stamen.com/(terrain,$fff[difference],$000[@10],$fff[hsl-saturation],$550066[hsl-color])[color-burn]/{z}/{x}/{y}.png', {
            attribution: 'Map data &copy; <a href="http://openstreetmap.org">OpenStreetMap</a> contributors. Tiles from Stamen MapStack.',
            maxZoom: 19,
        }).addTo(map);
</script>
</body>
</html>
```