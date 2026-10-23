# website/google-3d-tiles

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/google-3d-tiles/index.html`

## 页面

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
        <title>google-3d-tiles-example</title>
        <style>
            body {
                font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
                font-size: 13px;
                -webkit-font-smoothing: antialiased;
                margin: 0;
                padding: 0;
                overflow: hidden;
            }
            #app {
                width: 100vw;
                height: 100vh;
            }
            .deck-tooltip {
                white-space: nowrap;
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

import React, {useState, useMemo, useCallback} from 'react';
import {scaleLinear} from 'd3-scale';
import {createRoot} from 'react-dom/client';
import {DeckGL} from '@deck.gl/react';
import {MapView, _GlobeView as GlobeView, TerrainController} from '@deck.gl/core';
import {GeoJsonLayer} from '@deck.gl/layers';
import {Tile3DLayer} from '@deck.gl/geo-layers';
import {DataFilterExtension, _TerrainExtension as TerrainExtension} from '@deck.gl/extensions';

const GOOGLE_MAPS_API_KEY = process.env.GoogleMapsAPIKey; // eslint-disable-line
const TILESET_URL = 'https://tile.googleapis.com/v1/3dtiles/root.json';

export const COLORS = [
  [254, 235, 226],
  [251, 180, 185],
  [247, 104, 161],
  [197, 27, 138],
  [122, 1, 119]
];

const colorScale = scaleLinear().clamp(true).domain([0, 50, 100, 200, 300]).range(COLORS);

const INITIAL_VIEW_STATE = {
  latitude: 50.089,
  longitude: 14.42,
  zoom: 16,
  minZoom: 0,
  maxZoom: 24,
  bearing: 0,
  pitch: 0
};

const BUILDING_DATA =
  'https://raw.githubusercontent.com/visgl/deck.gl-data/master/examples/google-3d-tiles/buildings.geojson';

function getTooltip({object}) {
  return (
    object?.properties && {
      html: `\
    <div><b>Distance to nearest tree</b></div>
    <div>${object.properties.distance_to_nearest_tree}</div>
    `
    }
  );
}

/**
 * @param {{
 *   device?: import('@luma.gl/core').Device,
 *   data?: string,
 *   distance?: number,
 *   opacity?: number,
 *   globeView?: boolean
 * }} props
 */
export default function App({
  device,
  data = TILESET_URL,
  distance = 0,
  opacity = 0.2,
  globeView = false
}) {
  const [credits, setCredits] = useState('');
  const [viewState, setViewState] = useState(INITIAL_VIEW_STATE);
  const onViewStateChange = useCallback(({viewState: vs}) => setViewState(vs), []);

  const onTraversalComplete = selectedTiles => {
    const uniqueCredits = new Set();
    selectedTiles.forEach(tile => {
      const {copyright} = tile.content.gltf.asset;
      copyright.split(';').forEach(uniqueCredits.add, uniqueCredits);
    });
    setCredits([...uniqueCredits].join('; '));
    return selectedTiles;
  };

  const layers = [
    new Tile3DLayer({
      id: 'google-3d-tiles',
      data: TILESET_URL,
      loadOptions: {
        fetch: {headers: {'X-GOOG-API-KEY': GOOGLE_MAPS_API_KEY}},
        tileset: {
          maximumScreenSpaceError: 20,
          maximumMemoryUsage: 512,
          memoryAdjustedScreenSpaceError: true,
          onTraversalComplete
        }
      },
      pickable: '3d',
      operation: 'terrain+draw'
    }),
    new GeoJsonLayer({
      id: 'buildings',
      data: BUILDING_DATA,
      extensions: [new DataFilterExtension({filterSize: 1}), new TerrainExtension()],
      stroked: false,
      filled: true,
      getFillColor: ({properties}) => colorScale(properties.distance_to_nearest_tree),
      opacity,
      getFilterValue: f => f.properties.distance_to_nearest_tree,
      filterRange: [distance, 500],
      pickable: true
    })
  ];

  const view = useMemo(
    () =>
      globeView
        ? new GlobeView({id: 'view', controller: true})
        : new MapView({
            id: 'view',
            controller: {type: TerrainController, touchRotate: true, inertia: 500}
          }),
    [globeView]
  );

  return (
    <div>
      <DeckGL
        device={device}
        key={globeView ? 'globe' : 'map'}
        style={{backgroundColor: '#061714'}}
        views={view}
        viewState={viewState}
        onViewStateChange={onViewStateChange}
        layers={layers}
        getTooltip={getTooltip}
      />
      <div
        style={{position: 'absolute', left: '8px', bottom: '4px', color: 'white', fontSize: '10px'}}
      >
        {credits}
      </div>
    </div>
  );
}

export function renderToDOM(container) {
  createRoot(container).render(<App />);
}
```

## vite.config.js

```js
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

export default {
  define: {
    'process.env.GoogleMapsAPIKey': JSON.stringify(process.env.GoogleMapsAPIKey)
  }
};
```
