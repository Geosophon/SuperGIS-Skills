# disable-scroll-zoom

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/disable-scroll-zoom.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Disable scroll zoom</title>
    <meta property="og:description" content="Prevent scroll from zooming a map." />
    <meta property="og:category" content="Controls & Gestures" />
    <meta property="og:created" content="2023-06-27" />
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

    const map = new maplibregl.Map({
        container: 'map', // container id
        style: 'https://demotiles.maplibre.org/style.json', // style URL
        center: [-122.65, 45.52], // starting position
        zoom: 3 // starting zoom
    });

    // disable map zoom when using scroll
    map.scrollZoom.disable();
</script>
</body>
</html>
```
