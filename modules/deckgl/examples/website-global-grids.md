# website/global-grids

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/global-grids/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>deck.gl Example</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body, body > div {margin: 0; width: 100vw; height: 100vh; overflow: hidden;font-family: sans-serif;}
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

import React, {useEffect, useMemo, useState} from 'react';
import 'maplibre-gl/dist/maplibre-gl.css';
import {Map, useControl} from 'react-map-gl/maplibre';
import {MapLibreOverlay as DeckOverlay} from '@deck.gl/maplibre';
import {
  GeohashLayer,
  H3HexagonLayer,
  H3HexagonLayerProps,
  QuadkeyLayer,
  S2Layer,
  A5Layer
} from '@deck.gl/geo-layers';
import {DataFilterExtension} from '@deck.gl/extensions';
import type {Device} from '@luma.gl/core';
import {log, type GlobeViewState} from '@deck.gl/core';
import {filterGridCells, normalizeGridCells, type GridCell} from './grid-data';
import {LANDCOVER_LEGEND} from './landcover-palette';

import {createRoot} from 'react-dom/client';
import {parse} from '@loaders.gl/core';
import {CSVLoader} from '@loaders.gl/csv';

const INITIAL_VIEW_STATE: GlobeViewState = {longitude: 0, latitude: 0, zoom: 2};
type GridSystem = 'a5' | 'geohash' | 'h3' | 's2' | 'quadkey';

const DATA_URL = 'https://raw.githubusercontent.com/visgl/deck.gl-data/master/website/';
const EMPTY_GRID_CELLS: GridCell[] = [];

export default function App({
  device,
  gridSystem,
  landcoverLegend
}: {
  device?: Device;
  gridSystem: GridSystem;
  landcoverLegend?: any[];
}) {
  const isWebGPU = device?.type === 'webgpu';
  const [loaded, setLoaded] = useState<GridSystem[]>([gridSystem]);
  const [resolvedGridData, setResolvedGridData] = useState<Partial<Record<GridSystem, GridCell[]>>>(
    {}
  );
  if (!loaded.includes(gridSystem)) {
    setLoaded([...loaded, gridSystem]);
  }

  // Use legend state to determine which landcover types are visible
  const activeLegend = landcoverLegend || LANDCOVER_LEGEND;
  const filterCategories = useMemo(
    () =>
      activeLegend
        .map((item, index) => (item.selected !== false ? index : null))
        .filter((index): index is number => index !== null),
    [activeLegend]
  );

  useEffect(() => {
    if (!isWebGPU) {
      return undefined;
    }

    const pendingSystems = loaded.filter(system => !resolvedGridData[system]);
    if (pendingSystems.length === 0) {
      return undefined;
    }

    const abortController = new AbortController();

    Promise.all(
      pendingSystems.map(async system => {
        const response = await fetch(`${DATA_URL}landcover-${system}.csv`, {
          signal: abortController.signal
        });
        if (!response.ok) {
          throw new Error(`Failed to load ${system} grid data: ${response.status}`);
        }

        const table = await parse(await response.text(), CSVLoader, {
          csv: {shape: 'object-row-table', dynamicTyping: false}
        });
        if (table.shape !== 'object-row-table') {
          throw new Error(`Expected ${system} grid data to contain object rows`);
        }

        return [system, normalizeGridCells(table)] as const;
      })
    )
      .then(results => {
        if (!abortController.signal.aborted) {
          setResolvedGridData(previous => ({...previous, ...Object.fromEntries(results)}));
        }
      })
      .catch(error => {
        if (!abortController.signal.aborted) {
          log.error('Failed to load global grid data', error)();
        }
      });

    return () => abortController.abort();
  }, [isWebGPU, loaded, resolvedGridData]);

  const filteredGridData = useMemo(
    () =>
      Object.fromEntries(
        loaded.flatMap(system => {
          const cells = resolvedGridData[system];
          return cells ? [[system, filterGridCells(cells, filterCategories)]] : [];
        })
      ) as Partial<Record<GridSystem, GridCell[]>>,
    [filterCategories, loaded, resolvedGridData]
  );

  const getGridData = (system: GridSystem): string | GridCell[] =>
    isWebGPU ? filteredGridData[system] || EMPTY_GRID_CELLS : `${DATA_URL}landcover-${system}.csv`;

  const commonLayerProps = {
    opacity: 0.8,
    filled: true,
    getFillColor: (d: GridCell) => LANDCOVER_LEGEND[d.value].color || [0, 0, 0],
    ...(isWebGPU
      ? {}
      : {
          getFilterCategory: (cell: GridCell) => cell.value,
          filterCategories,
          extensions: [new DataFilterExtension({categorySize: 1})]
        }),
    extruded: true,
    getElevation: 50000,
    beforeId: 'waterway_line_label',
    loaders: [CSVLoader],
    loadOptions: {csv: {shape: 'object-row-table', header: true, dynamicTyping: false}}
  } as Omit<H3HexagonLayerProps<GridCell>, 'data' | 'id'> & {beforeId: string};

  const layers = [
    loaded.includes('a5') &&
      new A5Layer<GridCell>({
        id: 'a5-layer',
        data: getGridData('a5'),
        visible: gridSystem === 'a5',
        getPentagon: (d: GridCell) => d.id,
        ...commonLayerProps
      }),
    loaded.includes('geohash') &&
      new GeohashLayer<GridCell>({
        id: 'geohash-layer',
        data: getGridData('geohash'),
        visible: gridSystem === 'geohash',
        getGeohash: (d: GridCell) => d.id,
        ...commonLayerProps
      }),
    loaded.includes('h3') &&
      new H3HexagonLayer<GridCell>({
        id: 'h3-layer',
        data: getGridData('h3'),
        visible: gridSystem === 'h3',
        getHexagon: (d: GridCell) => d.id,
        ...commonLayerProps
      }),
    loaded.includes('quadkey') &&
      new QuadkeyLayer<GridCell>({
        id: 'quadkey-layer',
        data: getGridData('quadkey'),
        visible: gridSystem === 'quadkey',
        getQuadkey: (d: GridCell) => d.id,
        ...commonLayerProps
      }),
    loaded.includes('s2') &&
      new S2Layer<GridCell>({
        id: 's2-layer',
        data: getGridData('s2'),
        visible: gridSystem === 's2',
        getS2Token: (d: GridCell) => d.id,
        ...commonLayerProps
      })
  ];

  return (
    <div
      style={{
        position: 'absolute',
        height: '100%',
        width: '100%',
        top: 0,
        left: 0,
        background: 'linear-gradient(0, #000, #223)'
      }}
    >
      <Map
        reuseMaps
        projection="globe"
        id="map"
        initialViewState={INITIAL_VIEW_STATE}
        mapStyle="https://tiles.openfreemap.org/styles/positron"
        dragRotate={false}
        maxPitch={0}
      >
        <DeckGLOverlay key={device?.type} device={device} layers={layers} interleaved={!isWebGPU} />
      </Map>
    </div>
  );
}

export async function renderToDOM(container: HTMLDivElement) {
  const root = createRoot(container);
  root.render(<App gridSystem="h3" />);
}

function DeckGLOverlay(props) {
  const overlay = useControl(() => new DeckOverlay(props));
  overlay.setProps(props);
  return null;
}
```

## grid-data.ts

```ts
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

export type GridCell = {id: string; value: number};

type GridData = Record<string, unknown>[] | {data: Record<string, unknown>[]};

export function normalizeGridCells(gridData: GridData): GridCell[] {
  const cells = Array.isArray(gridData) ? gridData : gridData.data;

  return cells.map(cell => ({id: String(cell.id), value: Number(cell.value)}));
}

export function filterGridCells(
  cells: readonly GridCell[],
  filterCategories: readonly number[]
): GridCell[] {
  return cells.filter(cell => filterCategories.includes(cell.value));
}
```

## landcover-palette.ts

```ts
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

import type {Color} from '@deck.gl/core';

export const LANDCOVER_LEGEND = [
  {color: [230, 0, 0], label: 'Urban', selected: true},
  {color: [0, 140, 74], label: 'Evergreen Needleleaf', selected: true},
  {color: [178, 178, 115], label: 'Grasslands', selected: true},
  {color: [0, 200, 76], label: 'Evergreen Broadleaf', selected: true},
  {color: [230, 210, 178], label: 'Croplands', selected: true},
  {color: [178, 211, 156], label: 'Deciduous Needleleaf', selected: true},
  {color: [74, 140, 140], label: 'Wetlands', selected: true},
  {color: [126, 201, 126], label: 'Deciduous Broadleaf', selected: true},
  {color: [178, 178, 178], label: 'Cropland', selected: true},
  {color: [178, 178, 115], label: 'Mixed Forests', selected: true},
  {color: [230, 230, 74], label: 'Savannas', selected: true},
  {color: [178, 140, 74], label: 'Woody Savannas', selected: true},
  {color: [210, 178, 115], label: 'Open Shrublands', selected: true},
  {color: [230, 230, 178], label: 'Closed Shrublands', selected: true},
  {color: [44, 44, 138], label: 'Water', selected: true},
  {color: [230, 230, 230], label: 'Snow and Ice', selected: true},
  {color: [178, 140, 140], label: 'Barren', selected: true}
] as {color: Color; label: string; selected: boolean}[];
```
