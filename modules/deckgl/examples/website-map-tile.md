# website/map-tile

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/map-tile/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>deck.gl Example</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {
      margin: 0;
      font-family: sans-serif;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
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

import React, {useState, useCallback} from 'react';
import {createRoot} from 'react-dom/client';

import {DeckGL} from '@deck.gl/react';
import {MapView} from '@deck.gl/core';
import {TileLayer} from '@deck.gl/geo-layers';
import {BitmapLayer, PathLayer} from '@deck.gl/layers';
import ZoomRangeWidget from './zoom-range-widget';

import type {Position, MapViewState} from '@deck.gl/core';
import type {TileLayerPickingInfo} from '@deck.gl/geo-layers';
import type {Device} from '@luma.gl/core';

const INITIAL_VIEW_STATE: MapViewState = {
  latitude: 47.65,
  longitude: 7,
  zoom: 4.5,
  maxZoom: 20,
  maxPitch: 89,
  bearing: 0
};

// Approximate bounding box of France [west, south, east, north]
const FRANCE_EXTENT = [-5.14, 41.33, 9.56, 51.09];

const COPYRIGHT_LICENSE_STYLE: React.CSSProperties = {
  position: 'absolute',
  right: 0,
  bottom: 0,
  backgroundColor: 'hsla(0,0%,100%,.5)',
  padding: '0 5px',
  font: '12px/20px Helvetica Neue,Arial,Helvetica,sans-serif'
};

const LINK_STYLE: React.CSSProperties = {
  textDecoration: 'none',
  color: 'rgba(0,0,0,.75)',
  cursor: 'grab'
};

function getTooltip({tile}: TileLayerPickingInfo) {
  if (tile) {
    const {x, y, z} = tile.index;
    return `tile: x: ${x}, y: ${y}, z: ${z}`;
  }
  return null;
}

export default function App({
  showBorder = false,
  onTilesLoad,
  onZoomChange,
  minZoom = 4,
  maxZoom = 7,
  visibleMinZoom,
  visibleMaxZoom = 7,
  zoomOffset = 0,
  useExtent = false,
  device
}: {
  showBorder?: boolean;
  onTilesLoad?: () => void;
  onZoomChange?: (zoom: number) => void;
  minZoom?: number;
  maxZoom?: number;
  visibleMinZoom?: number;
  visibleMaxZoom?: number;
  zoomOffset?: number;
  useExtent?: boolean;
  device?: Device;
}) {
  const [zoom, setZoom] = useState(INITIAL_VIEW_STATE.zoom);
  const onViewStateChange = useCallback(
    ({viewState}) => {
      setZoom(viewState.zoom);
      onZoomChange?.(viewState.zoom);
    },
    [onZoomChange]
  );

  const tileLayer = new TileLayer<ImageBitmap>({
    // https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames#Tile_servers
    data: ['https://tile.openstreetmap.org/{z}/{x}/{y}.png'],

    // Since these OSM tiles support HTTP/2, we can make many concurrent requests
    // and we aren't limited by the browser to a certain number per domain.
    maxRequests: 20,

    pickable: true,
    onViewportLoad: onTilesLoad,
    autoHighlight: showBorder,
    highlightColor: [60, 60, 60, 40],
    // https://wiki.openstreetmap.org/wiki/Zoom_levels
    minZoom,
    maxZoom,
    tileSize: 512,
    visibleMinZoom,
    visibleMaxZoom,
    zoomOffset,
    extent: useExtent ? FRANCE_EXTENT : undefined,
    renderSubLayers: props => {
      const [[west, south], [east, north]] = props.tile.boundingBox;
      const {data, ...otherProps} = props;

      return [
        new BitmapLayer(otherProps, {
          image: data,
          bounds: [west, south, east, north]
        }),
        showBorder &&
          new PathLayer<Position[]>({
            id: `${props.id}-border`,
            data: [
              [
                [west, north],
                [west, south],
                [east, south],
                [east, north],
                [west, north]
              ]
            ],
            getPath: d => d,
            getColor: [255, 0, 0],
            widthMinPixels: 4
          })
      ];
    }
  });

  return (
    <DeckGL
      device={device}
      layers={[tileLayer]}
      views={new MapView({repeat: true})}
      initialViewState={INITIAL_VIEW_STATE}
      controller={true}
      getTooltip={getTooltip}
      onViewStateChange={onViewStateChange}
    >
      <ZoomRangeWidget
        zoom={zoom}
        minZoom={minZoom}
        maxZoom={maxZoom}
        visibleMinZoom={visibleMinZoom}
        visibleMaxZoom={visibleMaxZoom}
      />
      <div style={COPYRIGHT_LICENSE_STYLE}>
        {'© '}
        <a style={LINK_STYLE} href="http://www.openstreetmap.org/copyright" target="blank">
          OpenStreetMap contributors
        </a>
      </div>
    </DeckGL>
  );
}

export function renderToDOM(container: HTMLDivElement) {
  createRoot(container).render(<App />);
}
```

## zoom-range-widget.tsx

```tsx
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

import React from 'react';

const RANGE_MAX = 20;

export default function ZoomRangeWidget({
  zoom,
  minZoom,
  maxZoom,
  visibleMinZoom,
  visibleMaxZoom
}: {
  zoom: number;
  minZoom: number;
  maxZoom: number;
  visibleMinZoom?: number;
  visibleMaxZoom?: number;
}) {
  const toPercent = (z: number) => (z / RANGE_MAX) * 100;
  const barHeight = 12;

  const fetchLeft = toPercent(minZoom);
  const fetchWidth = toPercent(maxZoom - minZoom);
  const visLeft = toPercent(visibleMinZoom ?? 0);
  const visWidth = toPercent((visibleMaxZoom ?? RANGE_MAX) - (visibleMinZoom ?? 0));
  const zoomPos = toPercent(Math.min(zoom, RANGE_MAX));

  return (
    <div
      style={{
        position: 'absolute',
        bottom: 24,
        left: 20,
        right: 20,
        fontFamily: 'Helvetica Neue, Arial, Helvetica, sans-serif',
        fontSize: 11,
        color: 'rgba(255,255,255,0.8)',
        pointerEvents: 'none'
      }}
    >
      <div style={{display: 'flex', justifyContent: 'flex-end', marginBottom: 6, gap: 8}}>
        <span
          style={{
            backgroundColor: '#0275ff',
            color: '#fff',
            padding: '2px 8px',
            borderRadius: 3,
            fontSize: 13,
            fontWeight: 500
          }}
        >
          Fetch {minZoom}-{maxZoom}
        </span>
        <span
          style={{
            backgroundColor: '#1a2b4a',
            color: '#fff',
            padding: '2px 8px',
            borderRadius: 3,
            fontSize: 13,
            fontWeight: 500
          }}
        >
          Visible {visibleMinZoom ?? 0}-{visibleMaxZoom ?? RANGE_MAX}
        </span>
      </div>
      <div style={{position: 'relative', height: barHeight + 4}}>
        {/* Track - horizontal line */}
        <div
          style={{
            position: 'absolute',
            top: 8 + barHeight / 2 - 1,
            left: 0,
            right: 0,
            height: 2,
            backgroundColor: 'rgba(180,180,180,0.9)'
          }}
        />
        {/* Visible range - dark blue fill behind */}
        <div
          style={{
            position: 'absolute',
            top: 8,
            left: `${visLeft}%`,
            width: `${visWidth}%`,
            height: barHeight,
            borderRadius: 3,
            backgroundColor: '#1a2b4a',
            border: '1px solid rgba(0,0,0,0.3)',
            boxSizing: 'border-box'
          }}
        />
        {/* Fetch range - individual zoom level segments (boundaries at x.5) */}
        {Array.from({length: maxZoom - minZoom + 1}, (_, i) => {
          const z = minZoom + i;
          const segLeft = toPercent(Math.max(z - 0.5, minZoom));
          const segRight = toPercent(Math.min(z + 0.5, maxZoom));
          const segWidth = segRight - segLeft;
          const isFirst = i === 0;
          const isLast = i === maxZoom - minZoom;
          return (
            <div
              key={z}
              style={{
                position: 'absolute',
                top: 8 + barHeight * 0.2,
                left: `${segLeft}%`,
                width: `${segWidth}%`,
                height: barHeight * 0.6,
                backgroundColor: z % 2 === 0 ? '#0275ff' : '#3d93ff',
                borderTop: '1px solid rgba(0,0,0,0.3)',
                borderBottom: '1px solid rgba(0,0,0,0.3)',
                borderLeft: isFirst ? '1px solid rgba(0,0,0,0.3)' : 'none',
                borderRight: isLast ? '1px solid rgba(0,0,0,0.3)' : 'none',
                borderRadius:
                  isFirst && isLast ? 2 : isFirst ? '2px 0 0 2px' : isLast ? '0 2px 2px 0' : 0,
                boxSizing: 'border-box'
              }}
            />
          );
        })}
        {/* Current zoom indicator */}
        <div
          style={{
            position: 'absolute',
            top: 4,
            left: `${zoomPos}%`,
            width: 2,
            height: barHeight + 8,
            backgroundColor: '#1a2b4a',
            transform: 'translateX(-1px)',
            borderRadius: 1,
            boxShadow: '0 0 0 1px #fff'
          }}
        />
      </div>
    </div>
  );
}
```
