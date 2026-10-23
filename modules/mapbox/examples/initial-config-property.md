# Configure the Basemap during Map Initialization

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/initial-config-property.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Configure the Basemap during Map Initialization

> **Note (new): Upgrade to Mapbox GL JS v3**
> 
> This feature is available in Mapbox GL JS v3. Learn how to migrate in our [migrate to v3 guide](https://docs.mapbox.com/mapbox-gl-js/guides/migrate/)

The [Mapbox Standard Style](https://docs.mapbox.com/map-styles/guides/standard-styles/) exposes configuration properties that control the look and feel of the basemap, including lighting (such as `dawn`, `day`, `dusk`, `night`) and the visibility of labels such as POIs, transit, places, and roads. This example shows how to pass these options via the `config` property of the `style` object when instantiating the `Map`, so the map renders with the desired appearance from the first frame — no extra API calls needed.

> **Note: Explore all Standard Style configuration properties**
> 
> Explore all configuration options and see how they affect the map's appearance in the [Standard Style Playground](https://docs.mapbox.com/playground/standard-style/).

To learn more about the full set of available options, see the [Mapbox Standard Style documentation](https://docs.mapbox.com/map-styles/guides/standard-styles/).

Configuration properties can also be updated after the map has loaded. See the [Configure the basemap at Runtime](https://docs.mapbox.com/mapbox-gl-js/example/set-config-property/) example to learn how to use [`setConfigProperty`](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#setconfigproperty) to change these values dynamically in response to user interaction.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Configure the Basemap during Map Initialization</title>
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
        zoom: 16.2,
        pitch: 75,
        bearing: -170,
        center: [-122.395, 37.792],
        style: 'mapbox://styles/mapbox/standard', // Use the Mapbox Standard style
        config: {
            // Initial configuration for the Mapbox Standard style set above. By default, its ID is `basemap`.
            basemap: {
                // Here, we're disabling all of the 3D layers such as landmarks, trees, and 3D extrusions.
                show3dObjects: false
            }
        }
    });
</script>

</body>
</html>
```
