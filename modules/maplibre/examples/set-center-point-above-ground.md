# set-center-point-above-ground

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/set-center-point-above-ground.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Set center point above ground</title>
  <meta property="og:description" content="Set the center point above ground level." />
  <meta property="og:category" content="Camera & Animation" />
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
      style: {
        version: 8,
        sources: {
            openfreemap: {
                url: `https://tiles.openfreemap.org/planet`,
                type: 'vector',
            }
        },
        layers: [
            {
              'id': '3d-buildings',
              'source': 'openfreemap',
              'source-layer': 'building',
              'type': 'fill-extrusion',
              'minzoom': 13,
              'filter': ['!=', ['get', 'hide_3d'], true],
              'paint': {
                  'fill-extrusion-color': [
                      'interpolate',
                      ['linear'],
                      ['coalesce', ['get', 'render_height'], 0], 0, 'lightgray', 200, 'royalblue', 400, 'lightblue'
                  ],
                  'fill-extrusion-height': [
                      'interpolate',
                      ['linear'],
                      ['zoom'],
                      13,
                      0,
                      14,
                      ['coalesce', ['get', 'render_height'], 0]
                  ],
                  'fill-extrusion-base': [
                      'interpolate',
                      ['linear'],
                      ['zoom'],
                      13,
                      0,
                      14,
                      ['coalesce', ['get', 'render_min_height'], 0]
                  ]
              }
          }
        ]
      },
      center: [-74.01318, 40.713],
      minZoom: 13,
      zoom: 15.5,
      pitch: 85,
      bearing: -17.6,
      container: 'map',
      canvasContextAttributes: {antialias: true},
      centerClampedToGround: false,
      elevation: 541,
      maxPitch: 105
  });
</script>
</body>
</html>
```
