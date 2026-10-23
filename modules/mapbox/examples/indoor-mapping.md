# Enable indoor maps in the Mapbox Standard Style

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/indoor-mapping.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Enable indoor maps in the Mapbox Standard Style

This example shows how to enable indoor map features in the Mapbox Standard Style. The Mapbox Standard Style includes indoor mapping for supported venues, which allows users to view and navigate indoor spaces such as airports.

Enabling indoor maps requires two steps:

1.  Enable indoor mapping in the Mapbox Standard Style by setting the [`showIndoor`](https://docs.mapbox.com/map-styles/reference/standard/#configuration-properties) configuration property to `true`.
2.  Add the `IndoorControl()` to your map, which presents the map's indoor floors and allows users to switch between them. This control will only appear when the map is zoomed in to a supported indoor venue.

To learn more about indoor mapping, including adding your own indoor venues, see to the [indoor mapping guide](https://docs.mapbox.com/mapbox-gl-js/guides/indoor/).

> **Note (warning): Experimental feature**
> 
> Indoor mapping is an experimental feature. APIs may change in future releases.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Enable indoor maps in the Mapbox Standard Style</title>
<meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no">
<link href="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.css" rel="stylesheet">
<script src="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.js"></script>
<style>
body { margin: 0; padding: 0; }
#map { position: absolute; top: 0; bottom: 0; width: 100%; }
</style>
</head>
<body>
<div id="map"></div>
<script>
    const map = new mapboxgl.Map({
        // TO MAKE THE MAP APPEAR YOU MUST
        // ADD YOUR ACCESS TOKEN FROM
        // https://account.mapbox.com
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        container: 'map',
        zoom: 16.5,
        center: [-73.78162, 40.64236],
        pitch: 50,
        bearing: -15,
        style: 'mapbox://styles/mapbox/standard',
        config: {
            basemap: {
                showIndoor: true
            }
        }
    });

    // Add the indoor floor selector UI
    map.addControl(new mapboxgl.IndoorControl());

    // Add navigation controls (optional)
    map.addControl(new mapboxgl.NavigationControl());
</script>

</body>
</html>
```
