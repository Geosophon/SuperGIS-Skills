# change-the-default-position-for-attribution

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/change-the-default-position-for-attribution.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Change the default position for attribution</title>
    <meta property="og:description" content="Place attribution in the top-left position when initializing a map." />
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

    const map = new maplibregl.Map({
        container: 'map',
        style: 'https://demotiles.maplibre.org/style.json',
        center: [-77.04, 38.907],
        zoom: 2,
        attributionControl: false
    });
    map.addControl(new maplibregl.AttributionControl(), 'top-left');
</script>
</body>
</html>
```
