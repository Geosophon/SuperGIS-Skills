# Add a directions interface to a map

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/mapbox-gl-directions.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Add a directions interface to a map

The [mapbox-gl-directions](https://github.com/mapbox/mapbox-gl-directions) plugin allows users to search for origin and destination addresses, providing turn-by-turn navigation instructions and displaying the route on a Mapbox GL JS map.

The plugin uses the [Mapbox Geocoding API](https://docs.mapbox.com/api/search/geocoding/) for search results and [Mapbox Directions API](https://docs.mapbox.com/api/navigation/directions/) to retrieve routing information.

> **Note: Mapbox API pricing**
> 
> The Mapbox Geocoding and Directions APIs are billed per request. Review the Geocoding API [pricing documentation](https://docs.mapbox.com/api/search/geocoding/#geocoding-api-pricing) and the Directions API [pricing documentation](https://docs.mapbox.com/api/navigation/directions/#directions-api-pricing) for more information.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Add a directions interface to a map</title>
<meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no">
<link href="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.css" rel="stylesheet">
<script src="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.js"></script>
<style>
body { margin: 0; padding: 0; }
#map { position: absolute; top: 0; bottom: 0; width: 100%; }
</style>
</head>
<body>
<script src="https://api.mapbox.com/mapbox-gl-js/plugins/mapbox-gl-directions/v4.3.2/mapbox-gl-directions.js"></script>
<link rel="stylesheet" href="https://api.mapbox.com/mapbox-gl-js/plugins/mapbox-gl-directions/v4.3.2/mapbox-gl-directions.css" type="text/css">
<div id="map"></div>

<script>
    const map = new mapboxgl.Map({
        // TO MAKE THE MAP APPEAR YOU MUST
        // ADD YOUR ACCESS TOKEN FROM
        // https://account.mapbox.com
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        container: 'map',
        // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
        style: 'mapbox://styles/mapbox/standard',
        center: [-79.4512, 43.6568],
        zoom: 13
    });

    map.addControl(
        new MapboxDirections({
            accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN'
        }),
        'top-left'
    );
</script>

</body>
</html>
```
