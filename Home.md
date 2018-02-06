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
    attribution: 'Map data &copy; <a href="http://openstreetmap.org">OpenStreetMap</a> contributors',
    maxZoom: 19,
}).addTo(map);
```

A long line! That's because a `tileLayer` needs some pieces of information to work:
* The **URL** where to look for the tile images. Leaflet uses `{z}`, `{x}` and `{y}` as placeholders for the zoom level and x/y coordinates. Leaflet will then figure out what values to put there and load the correct tile image.
