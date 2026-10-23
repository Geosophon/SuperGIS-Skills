# website/wms

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/wms/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>deck.gl Example</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {margin: 0; font-family: sans-serif; width: 100vw; height: 100vh; overflow: hidden;}
    .selected-feature-info {position: absolute; font-size: 12px; left: 4px; top: 4px; white-space: pre-wrap; background: #000; color: #fff; padding: 8px; box-shadow: 2px 2px 4px rgba(0,0,0,0.2);}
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

import React, {useState} from 'react';
import {createRoot} from 'react-dom/client';
import {DeckGL} from '@deck.gl/react';
import {_WMSLayer as WMSLayer} from '@deck.gl/geo-layers';

import type {MapViewState} from '@deck.gl/core';
import type {BitmapLayerPickingInfo} from '@deck.gl/layers';
import type {ImageSourceMetadata} from '@loaders.gl/loader-utils';
import type {Device} from '@luma.gl/core';

const INITIAL_VIEW_STATE: MapViewState = {
  longitude: -122.4,
  latitude: 37.74,
  zoom: 9,
  pitch: 0,
  bearing: 0
};

const CONTROLLER = {
  dragRotate: false,
  touchRotate: false,
  maxPitch: 85,
  minZoom: 1,
  maxZoom: 20
};

const SAMPLE_SERVICE = {
  serviceUrl: 'https://ows.terrestris.de/osm/service',
  layers: ['OSM-WMS']
};

// const SAMPLE_SERVICE = {
//   serviceUrl: 'https://geo.weather.gc.ca/geomet',
//   layers: ['GDPS.ETA_TT'],
// };

export default function App({
  serviceUrl = SAMPLE_SERVICE.serviceUrl,
  layers = SAMPLE_SERVICE.layers,
  initialViewState = INITIAL_VIEW_STATE,
  onMetadataLoad = console.log, // eslint-disable-line
  onMetadataLoadError = console.error, // eslint-disable-line
  device
}: {
  serviceUrl?: string;
  layers?: string[];
  initialViewState?: MapViewState;
  onMetadataLoad?: (metadata: ImageSourceMetadata) => void;
  onMetadataLoadError?: (error: Error) => void;
  device?: Device;
}) {
  const [selection, setSelection] = useState<{
    x: number;
    y: number;
    featureInfo: string;
  } | null>(null);

  const layer = new WMSLayer({
    data: serviceUrl,
    serviceType: 'wms',
    layers,
    pickable: true,

    onMetadataLoad,
    onMetadataLoadError,

    onClick: ({bitmap}: BitmapLayerPickingInfo) => {
      if (bitmap) {
        const x = bitmap.pixel[0];
        const y = bitmap.pixel[1];
        // eslint-disable-next-line @typescript-eslint/no-floating-promises
        layer.getFeatureInfoText(x, y).then(featureInfo => {
          setSelection({x, y, featureInfo});
        });
      }
    }
  });

  return (
    <>
      <DeckGL
        device={device}
        layers={[layer]}
        initialViewState={initialViewState}
        controller={CONTROLLER}
      />
      {selection && (
        <div
          className="selected-feature-info"
          style={{left: selection.x, top: selection.y}}
          onPointerLeave={() => setSelection(null)}
        >
          {selection.featureInfo}
        </div>
      )}
    </>
  );
}

export function renderToDOM(container: HTMLDivElement) {
  createRoot(container).render(<App />);
}
```
