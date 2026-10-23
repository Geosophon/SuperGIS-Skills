# check-if-webgl-is-supported

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/check-if-webgl-is-supported.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Check if WebGL is supported</title>
    <meta property="og:description" content="Check for WebGL browser support." />
    <meta property="og:category" content="Getting Started" />
    <meta property="og:created" content="2025-06-25" />
    <meta charset='utf-8'>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel='stylesheet' href='../../dist/maplibre-gl.css' />

    <style>
        body { margin: 0; padding: 0; }
        html, body, #map { height: 100%; }
    </style>
</head>
<body>
<div id="map"></div>

<script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

    let map;
    try {
        map = new maplibregl.Map({
            container: 'map',
            style: 'https://demotiles.maplibre.org/style.json',
            center: [-74.5, 40],
            zoom: 2
        });
    } catch (error) {
        if (error instanceof maplibregl.GPUInitializationError) {
            // You can also display the error message in the UI
            // This does not have to be an alert..
            alert(error.message);
        } else {
            throw error;
        }
    }
    // Recreating the context after it was lost and restored can also fail;
    // that failure arrives through the error event since the map already exists.
    map?.on('error', (e) => {
        if (e.error instanceof maplibregl.GPUInitializationError) {
            alert(e.error.message);
            return;
        }
        // Don't forget to log the error to the console
        // We won't log it for you if you handle it
        console.error(e.error);
    });
</script>
</body>
</html>
```
