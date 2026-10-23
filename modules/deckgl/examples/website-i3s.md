# website/i3s

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/i3s/index.html`

## 页面

```html
<!doctype html>
<html>
  <head>
    <meta charset='UTF-8' />
    <title>i3s-example</title>
    <link rel="stylesheet" href="https://js.arcgis.com/4.16/esri/themes/light/main.css"/>
    <style>
      body {
        font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
        font-size: 13px;
        -webkit-font-smoothing: antialiased;
        margin:0;
        padding:0;
        overflow:hidden;
      }
      #app {
        width: 100vw;
        height: 100vh;
      }
    </style>
  </head>
  <body>
    <div id="app"></div>
  </body>
  <script type="module">
    import {renderToDOM} from './app.jsx';
    renderToDOM(document.getElementById('app'));
  </script>
</html>
```

## app.jsx

```jsx
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

import React from 'react';
import {createRoot} from 'react-dom/client';
import {Map} from 'react-map-gl/maplibre';
import {DeckGL} from '@deck.gl/react';
import {I3SLoader} from '@loaders.gl/i3s';
import {Tile3DLayer} from '@deck.gl/geo-layers';

const TILESET_URL =
  'https://tiles.arcgis.com/tiles/z2tnIkrLQ2BRzr6P/arcgis/rest/services/SanFrancisco_Bldgs/SceneServer/layers/0';

const INITIAL_VIEW_STATE = {
  latitude: 37.78,
  longitude: -122.4,
  zoom: 15.5,
  pitch: 30,
  minZoom: 14,
  maxZoom: 20
};

/**
 * @param {{
 *   device?: import('@luma.gl/core').Device,
 *   data?: string,
 *   mapStyle?: string
 * }} props
 */
export default function App({
  device,
  data = TILESET_URL,
  mapStyle = 'https://tiles.openfreemap.org/styles/dark'
}) {
  const layers = [
    new Tile3DLayer({
      id: 'tile-3d-layer',
      data,
      loaders: [I3SLoader],
      loadOptions: {
        // v9 TODO use compressed textures again
        i3s: {useCompressedTextures: false}
      }
    })
  ];

  return (
    <div>
      <DeckGL
        device={device}
        style={{backgroundColor: '#061714'}}
        initialViewState={INITIAL_VIEW_STATE}
        controller={true}
        layers={layers}
      >
        <Map reuseMaps mapStyle={mapStyle} />
      </DeckGL>
    </div>
  );
}

export function renderToDOM(container) {
  createRoot(container).render(<App />);
}
```
