# gallery/column-layer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/gallery/src/column-layer.html`

## 页面

```html
<html>
  <head>
    <title>deck.gl ColumnLayer Example</title>

    <script src="https://unpkg.com/deck.gl@^9.0.0/dist.min.js"></script>
    <script src='https://unpkg.com/maplibre-gl@3.6.0/dist/maplibre-gl.js'></script>

    <link href='https://unpkg.com/maplibre-gl@3.6.0/dist/maplibre-gl.css' rel='stylesheet' />
    <style type="text/css">
      body {
        width: 100vw;
        height: 100vh;
        margin: 0;
      }
    </style>
  </head>

  <body></body>

  <script type="text/javascript">
    const {DeckGL, ColumnLayer} = deck;
    new DeckGL({
      mapStyle: 'https://tiles.openfreemap.org/styles/dark',
      initialViewState: {
        longitude: -122.4,
        latitude: 37.74,
        zoom: 10,
        maxZoom: 15,
        pitch: 30
      },
      controller: true,
      layers: [
        new ColumnLayer({
          id: 'column',
          data:
            'https://raw.githubusercontent.com/visgl/deck.gl-data/master/website/hexagons.json',
          diskResolution: 12,
          radius: 250,
          elevationScale: 5000,
          getPosition: d => d.centroid,
          getFillColor: d => [48, 128, d.value * 255, 255],
          getElevation: d => d.value
        })
      ]
    });
  </script>
</html>
```
