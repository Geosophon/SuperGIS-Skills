# hash-routing

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/hash-routing.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Hash routing</title>
    <meta property="og:description" content="Keep the viewport state in the url with hash routing." />
    <meta property="og:category" content="Camera & Animation" />
    <meta property="og:created" content="2025-06-25" />
    <meta charset='utf-8'>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel='stylesheet' href='../../dist/maplibre-gl.css' />

    <style>
        body { margin: 0; padding: 0; }
        html, body, #map { height: 100%; }
        #urlHash {
            position: fixed;
            left: 0;
            top: 0;
            height: 30px;
            background-color: white;
            display: flex;
            align-items: center;
            border-radius: 10px;
            padding: 0 10px;
            margin: 10px;
            border: 1px solid #888;
        }
    </style>
</head>
<body>
<div id="map"></div>
<span id="urlHash"></span>
<script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

    const map = new maplibregl.Map({
        container: 'map',
        hash: true, // <- Enable hash routing
        style: 'https://demotiles.maplibre.org/style.json',
        center: [0, 0],
        zoom: 1,
        maplibreLogo: true
    });

    // Set an interval to update the url hash in a map overlay
    const urlHash = document.getElementById('urlHash');
    setInterval(() => {
        urlHash.textContent = `URL hash: ${window.location.hash}`;
    }, 100);

</script>
</body>
</html>
```
