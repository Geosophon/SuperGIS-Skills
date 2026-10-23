# website/image-tile

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/image-tile/index.html`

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
      background-color: black;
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

/* global fetch, DOMParser */
import React, {useState, useEffect} from 'react';
import {createRoot} from 'react-dom/client';

import {DeckGL} from '@deck.gl/react';
import type {Device} from '@luma.gl/core';
import {OrthographicView} from '@deck.gl/core';
import {TileLayer} from '@deck.gl/geo-layers';
import {BitmapLayer} from '@deck.gl/layers';
import {load} from '@loaders.gl/core';
import {clamp} from '@math.gl/core';

import type {OrthographicViewState} from '@deck.gl/core';
import type {TileLayerPickingInfo} from '@deck.gl/geo-layers';
import type {BitmapLayerPickingInfo} from '@deck.gl/layers';

const INITIAL_VIEW_STATE: OrthographicViewState = {
  target: [13000, 13000, 0],
  zoom: -7
};

const ROOT_URL =
  'https://raw.githubusercontent.com/visgl/deck.gl-data/master/website/image-tiles/moon.image';

function getTooltip({tile, bitmap}: TileLayerPickingInfo<ImageBitmap, BitmapLayerPickingInfo>) {
  if (tile && bitmap) {
    const {x, y, z} = tile.index;
    return `\
    tile: x: ${x}, y: ${y}, z: ${z}
    (${bitmap.pixel[0]},${bitmap.pixel[1]}) in ${bitmap.size.width}x${bitmap.size.height}`;
  }
  return null;
}

export default function App({
  device,
  autoHighlight = true,
  onTilesLoad
}: {
  device?: Device;
  autoHighlight?: boolean;
  onTilesLoad?: () => void;
}) {
  const [dimensions, setDimensions] = useState<{width: number; height: number; tileSize: number}>();

  useEffect(() => {
    const getMetaData = async () => {
      const dziSource = `${ROOT_URL}/moon.image.dzi`;
      const response = await fetch(dziSource);
      const xmlText = await response.text();
      const dziXML = new DOMParser().parseFromString(xmlText, 'text/xml');

      if (
        Number(
          dziXML.getElementsByTagName('Image')[0].attributes.getNamedItem('Overlap')?.value
        ) !== 0
      ) {
        // eslint-disable-next-line no-undef, no-console
        console.warn('Overlap parameter is nonzero and should be 0');
      }
      setDimensions({
        height: Number(
          dziXML.getElementsByTagName('Size')[0].attributes.getNamedItem('Height')?.value
        ),
        width: Number(
          dziXML.getElementsByTagName('Size')[0].attributes.getNamedItem('Width')?.value
        ),
        tileSize: Number(
          dziXML.getElementsByTagName('Image')[0].attributes.getNamedItem('TileSize')?.value
        )
      });
    };
    // eslint-disable-next-line @typescript-eslint/no-floating-promises
    getMetaData();
  }, []);

  const tileLayer =
    dimensions &&
    new TileLayer<ImageBitmap>({
      pickable: autoHighlight,
      tileSize: dimensions.tileSize,
      autoHighlight,
      highlightColor: [60, 60, 60, 100],
      minZoom: -7,
      maxZoom: 0,
      extent: [0, 0, dimensions.width, dimensions.height],
      getTileData: ({index}) => {
        const {x, y, z} = index;
        return load(
          `${ROOT_URL}/moon.image_files/${15 + z}/${x}_${y}.jpeg`
        ) as Promise<ImageBitmap>;
      },
      onViewportLoad: onTilesLoad,

      renderSubLayers: props => {
        const [[left, bottom], [right, top]] = props.tile.boundingBox;
        const {width, height} = dimensions;
        const {data, ...otherProps} = props;
        return new BitmapLayer(otherProps, {
          image: data,
          bounds: [
            clamp(left, 0, width),
            clamp(top, 0, height),
            clamp(right, 0, width),
            clamp(bottom, 0, height)
          ]
        });
      }
    });

  return (
    <DeckGL
      device={device}
      views={[new OrthographicView({id: 'ortho'})]}
      layers={[tileLayer]}
      initialViewState={INITIAL_VIEW_STATE}
      controller={true}
      getTooltip={getTooltip}
    />
  );
}

export function renderToDOM(container: HTMLDivElement) {
  createRoot(container).render(<App />);
}
```
