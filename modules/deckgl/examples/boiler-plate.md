# gallery/boiler-plate

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/gallery/src/boiler-plate.html`

## 页面

```html
<html>
  <head>
    <title>Get Started with deck.gl and Mapbox</title>
    <script src="https://unpkg.com/deck.gl@^9.0.0/dist.min.js"></script>
    <script src='https://unpkg.com/maplibre-gl@3.6.0/dist/maplibre-gl.js'></script>
    <link href='https://unpkg.com/maplibre-gl@3.6.0/dist/maplibre-gl.css' rel='stylesheet' />    
  </head>

  <body style="margin:0; width: 100vw; height: 100vh;"></body>

  <script type="text/javascript">

    const {DeckGL, ScatterplotLayer, TextLayer} = deck;

    new DeckGL({
      mapStyle: 'https://tiles.openfreemap.org/styles/positron',
      initialViewState: {
        longitude: -122.45,
        latitude: 37.78,
        zoom: 11,
        maxZoom: 16
      },
      controller: true,
      layers: [
        new ScatterplotLayer({
          data: [
            {position: [-122.402, 37.79], color: [255, 0, 0], radius: 1000}
          ],
          getPosition: d => d.position,
          getFillColor: d => d.color,
          getRadius: d => d.radius,
          opacity: 0.3
        }),
        new TextLayer({
          data: [
            {position: [-122.402, 37.79], text: 'Hello World'}
          ],
          getPosition: d => d.position,
          getText: d => d.text
        })
      ]
    });

  </script>
</html>
```
