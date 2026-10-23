# website/collision-filter

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/collision-filter/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>deck.gl Example</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {margin: 0; font-family: sans-serif; width: 100vw; height: 100vh; overflow: hidden; background: #111;}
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

/* global fetch */
import React, {useEffect, useMemo, useState} from 'react';
import {createRoot} from 'react-dom/client';
import {Map} from 'react-map-gl/maplibre';
import {DeckGL} from '@deck.gl/react';
import type {Device} from '@luma.gl/core';
import {GeoJsonLayer, TextLayer} from '@deck.gl/layers';
import {CollisionFilterExtension, CollisionFilterExtensionProps} from '@deck.gl/extensions';
import {calculateLabels, Label} from './calculate-labels';

import type {Position, MapViewState} from '@deck.gl/core';
import type {FeatureCollection, Geometry} from 'geojson';

const DATA_URL =
  'https://raw.githubusercontent.com/visgl/deck.gl-data/master/examples/collision-filter/ne_10_roads.json';

const INITIAL_VIEW_STATE: MapViewState = {
  longitude: -100,
  latitude: 24,
  zoom: 5,
  minZoom: 5,
  maxZoom: 12
};

type RoadProperties = {
  name: string;
  scalerank: number;
};

export default function App({
  device,
  mapStyle = 'https://tiles.openfreemap.org/styles/dark',
  sizeScale = 10,
  collisionEnabled = true,
  pointSpacing = 5
}: {
  device?: Device;
  mapStyle?: string;
  sizeScale?: number;
  collisionEnabled?: boolean;
  pointSpacing?: number;
}) {
  const [roads, setRoads] = useState<FeatureCollection<Geometry, RoadProperties>>();

  useEffect(() => {
    // eslint-disable-next-line @typescript-eslint/no-floating-promises
    fetch(DATA_URL)
      .then(resp => resp.json())
      .then(setRoads);
  }, []);

  const roadLabels = useMemo(
    () => calculateLabels(roads, d => d.name !== null, pointSpacing),
    [roads, pointSpacing]
  );

  const layers = [
    new GeoJsonLayer({
      id: 'roads-outline',
      data: roads,
      getLineWidth: f => f.properties.scalerank + 2,
      lineWidthScale: 40,
      lineWidthMinPixels: 3,
      getLineColor: [0, 173, 230]
    }),
    new GeoJsonLayer({
      id: 'roads',
      data: roads,
      getLineWidth: f => f.properties.scalerank,
      lineWidthScale: 40,
      lineWidthMinPixels: 1,
      parameters: {depthCompare: 'always'},
      getLineColor: [255, 255, 255]
    }),
    new TextLayer<Label<RoadProperties>, CollisionFilterExtensionProps>({
      id: 'labels',
      data: roadLabels,
      getColor: [0, 0, 0],
      getBackgroundColor: [255, 255, 255],
      getBorderColor: [0, 173, 230],
      getBorderWidth: 1,
      getPosition: d => d.position as Position,
      getText: d => d.parent.name,
      getSize: d => Math.max(d.parent.scalerank * 2, 10),
      getAngle: d => d.angle,
      billboard: false,
      background: true,
      backgroundPadding: [4, 1],
      characterSet: 'auto',
      fontFamily: 'monospace',

      // CollisionFilterExtension props
      collisionEnabled,
      getCollisionPriority: d => d.priority,
      collisionTestProps: {sizeScale},
      extensions: [new CollisionFilterExtension()]
    })
  ];

  return (
    <DeckGL device={device} layers={layers} initialViewState={INITIAL_VIEW_STATE} controller={true}>
      <Map reuseMaps mapStyle={mapStyle} />
    </DeckGL>
  );
}

export function renderToDOM(container: HTMLDivElement) {
  createRoot(container).render(<App />);
}
```

## calculate-labels.ts

```ts
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

import {geomEach, along, rhumbBearing, length, lineString, booleanEqual} from '@turf/turf';
import type {FeatureCollection, Geometry, Feature, LineString} from 'geojson';

export type Label<FeatureProperties> = {
  position: number[];
  priority: number;
  angle: number;
  parent: FeatureProperties;
};

/* Utility to add rotated labels along lines and assign collision priorities */
export function calculateLabels<FeatureProperties>(
  geojson: FeatureCollection<Geometry, FeatureProperties> | undefined,
  filter: (properties: FeatureProperties) => boolean,
  pointSpacing: number
): Label<FeatureProperties>[] {
  if (!geojson) return [];

  const result: Label<FeatureProperties>[] = [];

  function addLabelsAlongLineString(
    coordinates: LineString['coordinates'],
    properties: FeatureProperties
  ) {
    // Add labels to minimize overlaps, pick odd values from each level
    //        1       <- depth 1
    //    1   2   3   <- depth 2
    //  1 2 3 4 5 6 7 <- depth 3
    const feature = lineString(coordinates, properties);
    const lineLength = Math.floor(length(feature));
    let delta = lineLength / 2; // Spacing between points at level
    let depth = 1;
    while (delta > pointSpacing) {
      for (let i = 1; i < 2 ** depth; i += 2) {
        const label = getLabelAtPoint(feature, lineLength, i * delta, 100 - depth); // Top levels have highest priority
        if (label) {
          result.push(label);
        }
      }
      depth++;
      delta /= 2;
    }
  }

  // @ts-ignore turf type FeatureCollection is not compatible with geojson type
  geomEach(geojson, (geometry: Geometry, i, properties: FeatureProperties) => {
    if (!filter(properties)) return;

    switch (geometry.type) {
      case 'LineString':
        addLabelsAlongLineString(geometry.coordinates, properties);
        break;

      case 'MultiLineString':
        for (const coordinates of geometry.coordinates) {
          addLabelsAlongLineString(coordinates, properties);
        }
        break;

      default:
      // ignore
    }
  });

  return result;
}

function getLabelAtPoint<FeatureProperties>(
  line: Feature<LineString, FeatureProperties>,
  lineLength: number,
  dAlong: number,
  priority: number
): Label<FeatureProperties> {
  const offset = dAlong + 1 < lineLength ? 1 : -1;
  const point = along(line, dAlong);
  const nextPoint = along(line, dAlong + offset);
  if (booleanEqual(point, nextPoint)) return null;

  let angle = 90 - rhumbBearing(point, nextPoint);
  if (Math.abs(angle) > 90) angle += 180;

  return {
    position: point.geometry.coordinates,
    priority,
    angle,
    parent: line.properties
  };
}
```
