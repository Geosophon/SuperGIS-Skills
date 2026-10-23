# website/orthographic

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/orthographic/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>deck.gl Example</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {margin: 0; font-family: sans-serif; width: 100vw; height: 100vh; overflow: hidden; background: #222;}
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

import React from 'react';
import {useMemo} from 'react';
import {createRoot} from 'react-dom/client';
import {OrthographicView, FilterContext} from '@deck.gl/core';
import {TextLayer, PathLayer} from '@deck.gl/layers';
import {SimpleMeshLayer} from '@deck.gl/mesh-layers';
import {DeckGL} from '@deck.gl/react';
import type {Device} from '@luma.gl/core';
import {Matrix4} from '@math.gl/core';
import {scaleLinear} from 'd3-scale';
import {minIndex, maxIndex} from 'd3-array';
import {sortData} from './sort-data';
import {ScrollbarWidget} from '@deck.gl/widgets';
import '@deck.gl/widgets/stylesheet.css';

import type {MeshAttributes} from '@loaders.gl/schema';
import type {Color, Position, OrthographicViewState, PickingInfo} from '@deck.gl/core';

// Data source
const DATA_URL =
  'https://raw.githubusercontent.com/visgl/deck.gl-data/master/examples/ghcn/ghcn-annual.json';

const CHART_WIDTH = 300;
const CHART_HEIGHT = 500;
const SPACING = 60;
const ROW_SIZE = 25;

const borderMesh: MeshAttributes = {
  positions: {
    value: new Float32Array([0, 0, 0, 1, 0, 0, 1, 1, 0, 0, 1, 0, 0, 0, 0]),
    size: 3
  }
};

export type Station = {
  id: string;
  country: string;
  name: string;
  longitude: number;
  latitude: number;
  altitude: number;
  meanTemp: [year: number, temperature: number][];
};

export type StationGroup = {
  name: string;
  stations: Station[];
};

const xScale = scaleLinear()
  .domain([1880, 2020]) // year
  .range([0, CHART_WIDTH]);
const xTicks = [1900, 2000];
const yScale = scaleLinear()
  .domain([-60, 35]) // temperature
  .range([CHART_HEIGHT, 0]);
const yTicks = [-60, -30, 0, 30];
export const colorScale = scaleLinear<Color>()
  .domain([-60, -10, 30]) // temperature
  .range([
    [80, 160, 225],
    [0, 80, 80],
    [255, 80, 80]
  ]);

function getPlotOffset(plotIndex: number): [number, number, number] {
  const y = Math.floor(plotIndex / ROW_SIZE);
  const x = plotIndex % ROW_SIZE;
  return [x * (CHART_WIDTH + SPACING), y * (CHART_HEIGHT + SPACING), 0];
}

function getTooltip({object}: PickingInfo<Station>) {
  if (!object) return null;

  const {meanTemp, name, country, latitude, altitude} = object;
  const minYear = meanTemp[minIndex(meanTemp, d => d[1])];
  const maxYear = meanTemp[maxIndex(meanTemp, d => d[1])];

  return `\
  ${name}
  ${country}
  Latitude: ${Math.abs(latitude)}°${latitude >= 0 ? 'N' : 'S'}
  Altitude: ${altitude === null ? 'N/A' : altitude}
  Lowest: ${minYear[1]}°C in ${minYear[0]}
  Highest: ${maxYear[1]}°C in ${maxYear[0]}
  `;
}

function layerFilter({viewport, layer}: FilterContext) {
  const {plotIndex} = layer.props as any;
  if (Number.isFinite(plotIndex)) {
    const [x, y] = getPlotOffset(plotIndex);
    const [l, t] = viewport.project([x, y]);
    const [r, b] = viewport.project([x + CHART_WIDTH, y + CHART_HEIGHT]);
    if (l >= viewport.width || t >= viewport.height || r <= 0 || b <= 0) {
      return false;
    }
  }
  return true;
}

export default function App({
  device,
  data,
  groupBy = 'Country'
}: {
  device?: Device;
  data?: Station[];
  groupBy?: 'Country' | 'Latitude';
}) {
  const plots: StationGroup[] = useMemo(() => sortData(data, groupBy), [data, groupBy]);

  const contentBounds = useMemo(() => {
    if (!plots.length) return null;

    return [
      [0, 0],
      [
        Math.min(plots.length, ROW_SIZE) * (CHART_WIDTH + SPACING),
        Math.ceil(plots.length / ROW_SIZE) * (CHART_HEIGHT + SPACING)
      ]
    ];
  }, [plots.length]);

  const initialViewState: OrthographicViewState = {
    target: [0, 0, 0],
    zoom: -1,
    minZoom: -2,
    maxZoom: 2
  };

  const yLabels = useMemo(
    () =>
      plots.flatMap((_, i) => {
        return yTicks.map(y => ({plotIndex: i, y}));
      }),
    [plots.length]
  );
  const xLabels = useMemo(
    () =>
      plots.flatMap((_, i) => {
        return xTicks.map(x => ({plotIndex: i, x}));
      }),
    [plots.length]
  );

  const layers = [
    plots.map(
      (slice: StationGroup, i: number) =>
        new PathLayer<Station, {plotIndex: number}>({
          id: slice.name,
          plotIndex: i,
          data: slice.stations,
          modelMatrix: new Matrix4().translate(getPlotOffset(i)),
          getPath: d => d.meanTemp.map(p => [xScale(p[0]), yScale(p[1])] as Position),
          getColor: d => d.meanTemp.map(p => colorScale(p[1])),
          getWidth: 1,
          widthMinPixels: 1,
          widthMaxPixels: 2,
          opacity: 0.6,
          pickable: true,
          autoHighlight: true,
          highlightColor: [255, 200, 0, 255]
        })
    ),
    new SimpleMeshLayer<StationGroup>({
      id: 'border',
      data: plots,
      mesh: borderMesh,
      getPosition: (d, {index}) => getPlotOffset(index),
      getScale: [CHART_WIDTH, CHART_HEIGHT, 1],
      getColor: [255, 255, 255],
      wireframe: true
    }),
    new TextLayer<{plotIndex: number; y: number}>({
      id: 'y-labels',
      data: yLabels,
      getPosition: d => {
        const offset = getPlotOffset(d.plotIndex);
        return [-4 + offset[0], yScale(d.y) + offset[1]];
      },
      getText: d => String(d.y),
      getColor: [160, 160, 160],
      getSize: 14,
      sizeUnits: 'meters',
      sizeMaxPixels: 28,
      getTextAnchor: 'end'
    }),
    new TextLayer<{plotIndex: number; x: number}>({
      id: 'x-labels',
      data: xLabels,
      getPosition: d => {
        const offset = getPlotOffset(d.plotIndex);
        return [xScale(d.x) + offset[0], CHART_HEIGHT + offset[1] + 4];
      },
      getText: d => String(d.x),
      getColor: [160, 160, 160],
      getSize: 14,
      sizeUnits: 'meters',
      sizeMaxPixels: 28,
      getAlignmentBaseline: 'top'
    }),
    new TextLayer<StationGroup>({
      id: 'title',
      data: plots,
      getPosition: (d, {index}) => getPlotOffset(index),
      getText: d => d.name,
      getSize: 16,
      sizeUnits: 'meters',
      sizeMaxPixels: 32,
      wordBreak: 'break-word',
      maxWidth: CHART_WIDTH * 4,
      getTextAnchor: 'start',
      getAlignmentBaseline: 'bottom',
      getColor: [255, 255, 255]
    })
  ];

  return (
    <DeckGL
      device={device}
      views={new OrthographicView()}
      initialViewState={initialViewState}
      controller={{
        maxBounds: contentBounds,
        maxBoundsPadding: {left: '10%', top: '10%', right: '10%', bottom: '10%'},
        rubberBand: true
      }}
      layers={layers}
      layerFilter={layerFilter}
      getTooltip={getTooltip}
      widgets={[
        new ScrollbarWidget({
          id: 'horizontal',
          placement: 'bottom-right',
          orientation: 'horizontal'
        }),
        new ScrollbarWidget({
          id: 'vertical',
          placement: 'bottom-right',
          orientation: 'vertical'
        })
      ]}
    />
  );
}

export async function renderToDOM(container: HTMLDivElement) {
  const root = createRoot(container);
  root.render(<App />);

  /* global fetch */
  const resp = await fetch(DATA_URL);
  const data = await resp.json();
  root.render(<App data={data} />);
}
```

## sort-data.ts

```ts
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

import type {Station, StationGroup} from './app';

export function sortData(data: Station[], groupBy: 'Country' | 'Latitude'): StationGroup[] {
  if (!data) return [];

  switch (groupBy) {
    case 'Country': {
      const dataByCountry: {[country: string]: StationGroup} = {};
      for (const station of data) {
        const country = (dataByCountry[station.country] = dataByCountry[station.country] || {
          name: station.country,
          stations: []
        });
        country.stations.push(station);
      }
      return Object.values(dataByCountry).sort((d1, d2) => (d1.name < d2.name ? -1 : 1));
    }

    case 'Latitude': {
      const dataByLat: StationGroup[] = Array.from({length: 12}, (_, i) => ({
        name: `${-90 + i * 15}°/${-75 + i * 15}°`,
        stations: []
      }));
      for (const station of data) {
        const index = Math.floor((station.latitude + 90) / 15);
        dataByLat[index].stations.push(station);
      }
      return dataByLat;
    }

    default:
      throw new Error('Unknown groupBy mode');
  }
}
```
