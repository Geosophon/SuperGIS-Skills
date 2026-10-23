# website/carto-sql

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/carto-sql/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>deck.gl Example</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href='https://unpkg.com/maplibre-gl@3.6.0/dist/maplibre-gl.css' rel='stylesheet' />
  <style>
    body {margin: 0; font-family: sans-serif; width: 100vw; height: 100vh; overflow: hidden;}
  </style>
</head>
<body>
<div id="app"></div>
</body>
<script type="module">
  import {renderToDOM} from './app.tsx';
  renderToDOM(document.getElementById('app'));
</script>
</html>
```

## app.tsx

```tsx
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

import React, {useState, useCallback} from 'react';
import {createRoot} from 'react-dom/client';
import {Map} from 'react-map-gl/maplibre';
import {DeckGL} from '@deck.gl/react';
import type {Device} from '@luma.gl/core';
import {LinearInterpolator, PickingInfo} from '@deck.gl/core';
import {colorBins, H3TileLayer} from '@deck.gl/carto';
import {h3QuerySource} from '@carto/api-client';
import {TooltipContent} from '@deck.gl/core/dist/lib/tooltip';

const INITIAL_VIEW_STATE = {
  latitude: 35.7368521,
  longitude: -85.9936065,
  zoom: 5,
  pitch: 60,
  bearing: -60
};

const globalOptions = {
  accessToken:
    'YOUR_TOKEN',

  connectionName: 'carto_dw'
};
const transitionInterpolator = new LinearInterpolator();

export default function App({
  device,
  urbanity = 'any',
  tourism = 0,
  mapStyle = 'https://basemaps.cartocdn.com/gl/dark-matter-gl-style/style.json'
}: {
  device?: Device;
  urbanity?: string;
  tourism?: number;
  mapStyle?: string;
}) {
  const [viewState, updateViewState] = useState<Record<string, any>>(INITIAL_VIEW_STATE);

  const rotateCamera = useCallback(() => {
    updateViewState(v => ({
      ...v,
      bearing: v.bearing + 30,
      transitionDuration: 30000,
      transitionInterpolator,
      onTransitionEnd: rotateCamera
    }));
  }, []);

  const data = h3QuerySource({
    ...globalOptions,
    sqlQuery: `
      SELECT h3, population, urbanity 
      FROM carto-demo-data.demo_tables.derived_spatialfeatures_usa_h3res8_v1_yearly_v2 
      WHERE 
        (@urbanity = 'any' OR urbanity = @urbanity)
        AND tourism >= @tourism`,
    aggregationExp: 'SUM(population) as pop',
    aggregationResLevel: 5,
    queryParameters: {urbanity, tourism}
  });

  const layers = [
    new H3TileLayer({
      id: 'carto-layer',
      data,
      // @ts-ignore
      getFillColor: colorBins({
        attr: 'pop',
        domain: [0, 10, 100, 1000, 10000, 50000, 100000],
        colors: 'PinkYl'
      }),
      pickable: true,
      filled: true,
      extruded: true,
      elevationScale: 0.5,
      getElevation: d => d.properties.pop,
      // transitions: {
      //   getElevation: {duration: 1000, enter: () => [0]},
      //   getFillColor: {duration: 1000}
      // },
      loadOptions: {
        // TODO use workers once v9.alpha packages available
        worker: true
      }
    })
  ];

  const getTooltip = ({object}: PickingInfo): TooltipContent => {
    if (!object) return null;
    const population = object.properties.pop;
    return `Population: ${Math.round(population)}`;
  };

  return (
    <DeckGL
      device={device}
      controller={true}
      viewState={viewState}
      layers={layers}
      getTooltip={getTooltip}
      onLoad={rotateCamera}
      onViewStateChange={v => updateViewState(v.viewState)}
    >
      <Map reuseMaps mapStyle={mapStyle} />
    </DeckGL>
  );
}

export function renderToDOM(container) {
  createRoot(container).render(<App />);
}
```
