# Play map locations as a slideshow

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/playback-locations.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Play map locations as a slideshow

This example autoplays through a series of locations in New York City.

It uses a variable to define a collection of locations, each with a title, description, center, and other properties. Then it defines an automatic playback function and uses that function with [`flyTo`](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#flyto) to autoplay through locations on the map and update the descriptive overlay.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Play map locations as a slideshow</title>
<meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no">
<link href="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.css" rel="stylesheet">
<script src="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.js"></script>
<style>
body { margin: 0; padding: 0; }
#map { position: absolute; top: 0; bottom: 0; width: 100%; }
</style>
</head>
<body>
<style>
    .map-overlay-container {
        position: absolute;
        width: 25%;
        top: 0;
        left: 0;
        padding: 10px;
        z-index: 1;
    }

    .map-overlay {
        font:
            12px/20px 'Helvetica Neue',
            Arial,
            Helvetica,
            sans-serif;
        background-color: #fff;
        border-radius: 3px;
        padding: 10px;
        box-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
    }

    .map-overlay h2,
    .map-overlay p {
        margin: 0 0 10px;
    }
</style>

<div id="map"></div>

<div class="map-overlay-container">
    <div class="map-overlay">
        <h2 id="location-title"></h2>
        <p id="location-description"></p>
        <small>Text credit:
            <a target="_blank" href="http://www.nycgo.com/neighborhoods">nycgo.com</a></small>
    </div>
</div>

<script>
    const map = new mapboxgl.Map({
        // TO MAKE THE MAP APPEAR YOU MUST
        // ADD YOUR ACCESS TOKEN FROM
        // https://account.mapbox.com
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        container: 'map',
        // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
        style: 'mapbox://styles/mapbox/standard',
        center: [-74.0315, 40.6989],
        maxZoom: 16,
        minZoom: 9,
        zoom: 9.68
    });

    const title = document.getElementById('location-title');
    const description = document.getElementById('location-description');

    const locations = [
        {
            'id': '2',
            'title': 'The Bronx',
            'description':
                "This is where hip-hop was born, where the Yankees became a dynasty and where you can find New York City's leading zoo and botanical garden.",
            'camera': {
                center: [-73.8709, 40.8255],
                zoom: 12.21,
                pitch: 50
            }
        },
        {
            'id': '3',
            'title': 'Brooklyn',
            'description':
                "No matter how hip it looks on TV, NYC's most populous borough is best experienced in person. Read on to find out about live music, Prospect Park, Nets basketball and more.",
            'camera': {
                center: [-73.9499, 40.626],
                bearing: -8.9,
                zoom: 11.68
            }
        },
        {
            'id': '1',
            'title': 'Manhattan',
            'description':
                'Even if you think you know Manhattan—its world-class museums, fine dining and unforgettable views—the borough always has something new and exciting in store.',
            'camera': {
                center: [-74.007, 40.7437],
                bearing: 25.3,
                zoom: 11.5
            }
        },
        {
            'id': '4',
            'title': 'Queens',
            'description':
                "Taste food from around the globe, watch Mets baseball and US Open tennis, see cutting-edge art and more in one of the world's most diverse places.",
            'camera': {
                center: [-73.8432, 40.6923],
                bearing: 36,
                zoom: 11.37
            }
        },
        {
            'id': '5',
            'title': 'Staten Island',
            'description':
                'Take a free ferry ride to an island getaway filled with historic architecture, stunning views, gardens and many family-friendly attractions.',
            'camera': {
                center: [-74.1991, 40.5441],
                bearing: 28.4,
                zoom: 11.64
            }
        },
        {
            'title': 'Boroughs of new york',
            'description':
                'New York City is made up of five boroughs: the Bronx, Brooklyn, Manhattan, Queens and Staten Island. Each one has enough attractions—and enough personality—to be a city all its own.',
            'camera': {
                center: [-74.0315, 40.6989],
                zoom: 9.68,
                bearing: 0,
                pitch: 0
            }
        }
    ];

    function highlightBorough(code) {
        // Only show the polygon feature that corresponds to `borocode` in the data.
        map.setFilter('highlight', ['==', 'borocode', code]);
    }

    function playback(index) {
        title.textContent = locations[index].title;
        description.textContent = locations[index].description;

        highlightBorough(locations[index].id ? locations[index].id : '');

        // Animate the map position based on camera properties.
        map.flyTo(locations[index].camera);

        map.once('moveend', () => {
            // Duration the slide is on screen after interaction.
            window.setTimeout(() => {
                // Increment index, looping back to the first after the last location.
                index = (index + 1) % locations.length;
                playback(index);
            }, 3000); // After callback, show the location for 3 seconds.
        });
    }

    // Display the last title/description first.
    title.textContent = locations[locations.length - 1].title;
    description.textContent = locations[locations.length - 1].description;

    map.on('load', () => {
        map.addSource('boroughs', {
            'type': 'vector',
            'url': 'mapbox://mapbox.8ibmsn6u'
        });
        map.addLayer({
            'id': 'highlight',
            'type': 'fill',
            'source': 'boroughs',
            'source-layer': 'original',
            'paint': {
                'fill-color': '#fd6b50',
                'fill-opacity': 0.25
            },
            'filter': ['==', 'borocode', ''],
            'slot': 'bottom'
        });

        // Start the playback animation for each borough.
        playback(0);
    });
</script>

</body>
</html>
```
