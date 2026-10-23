# website/point-cloud

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/point-cloud/index.html`

## 页面

```html
<!doctype html>
<html>
  <head>
    <meta charset='UTF-8' />
    <title>point-cloud-example</title>
    <style>
      body {
        font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
        font-size: 13px;
        -webkit-font-smoothing: antialiased;
        margin:0;
        padding:0;
        overflow:hidden;
        background:#ecdbce;
      }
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

/* eslint-disable no-unused-vars */
import React, {useState, useEffect, useCallback} from 'react';
import {createRoot} from 'react-dom/client';
import {DeckGL} from '@deck.gl/react';
import {OrbitView, LinearInterpolator} from '@deck.gl/core';
import {PointCloudLayer} from '@deck.gl/layers';

import {LASLoader} from '@loaders.gl/las';
import type {OrbitViewState, Widget} from '@deck.gl/core';
import {Device} from '@luma.gl/core';

// TODO - export from loaders?
type LASMesh = (typeof LASLoader)['dataType'];

// Data source: kaarta.com
const LAZ_SAMPLE =
  'https://raw.githubusercontent.com/visgl/deck.gl-data/master/examples/point-cloud-laz/indoor.0.1.laz';

const INITIAL_VIEW_STATE: OrbitViewState = {
  target: [0, 0, 0],
  rotationX: 0,
  rotationOrbit: 0,
  minZoom: 0,
  maxZoom: 10,
  zoom: 1
};

const transitionInterpolator = new LinearInterpolator(['rotationOrbit']);

export default function App({
  onLoad,
  device,
  widgets
}: {
  onLoad?: (data: {count: number; progress: number}) => void;
  device?: Device;
  widgets?: Widget[];
}) {
  const [viewState, updateViewState] = useState<OrbitViewState>(INITIAL_VIEW_STATE);
  const [boundingBox, setBoundingBox] = useState<[number[], number[]] | null>(null);

  useEffect(() => {
    if (!boundingBox) {
      return;
    }
    const rotateCamera = () => {
      updateViewState(v => ({
        ...v,
        rotationOrbit: v.rotationOrbit! + 120,
        transitionDuration: 2400,
        transitionInterpolator,
        onTransitionEnd: rotateCamera
      }));
    };
    rotateCamera();
  }, [boundingBox]);

  const onDataLoad = useCallback((data: any) => {
    const header = (data as LASMesh).header!;
    const pos = (data as LASMesh).attributes.POSITION;
    // TODO: (kaapp) webgpu won't allow us to just downgrade
    // to Float32 and not supply the low value as webgl so kindly did.
    const f64Pos = new Float64Array(pos.value.length);
    for (let i = 0; i < pos.value.length; i++) {
      f64Pos[i] = pos.value[i];
    }
    (data as LASMesh).attributes.POSITION.value = f64Pos;
    if (header.boundingBox) {
      const [min, max] = header.boundingBox;
      updateViewState({
        ...INITIAL_VIEW_STATE,
        target: [(min[0] + max[0]) / 2, (min[1] + max[1]) / 2, (min[2] + max[2]) / 2]
      });
      setBoundingBox(header.boundingBox);
    }

    if (onLoad) {
      onLoad({count: header.vertexCount, progress: 1});
    }
  }, []);

  const layers = [
    new PointCloudLayer<LASMesh>({
      id: 'laz-point-cloud-layer',
      data: LAZ_SAMPLE,
      onDataLoad,
      getNormal: [0, 1, 0],
      getColor: [255, 255, 255],
      opacity: 0.5,
      pointSize: 0.5,
      // Additional format support can be added here
      loaders: [LASLoader],
      // TODO (kaapp) currently webgpu requirement to ensure instanceColors are supplied
      pickable: true
    })
  ];

  return (
    <DeckGL
      device={device}
      views={new OrbitView({orbitAxis: 'Y', fovy: 50})}
      initialViewState={viewState}
      controller={{
        maxBounds: boundingBox
      }}
      layers={layers}
      widgets={widgets}
    />
  );
}

export function renderToDOM(container: HTMLDivElement) {
  createRoot(container).render(<App />);
}
```
