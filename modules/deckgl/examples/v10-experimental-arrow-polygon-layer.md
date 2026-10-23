# v10-experimental/arrow-polygon-layer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/arrow-polygon-layer/index.html`

## 页面

```html
<!doctype html>
<script type="module">
  import {createArrowPolygonLayerDeck} from './app.ts';
  import {resolveDeckExampleDeviceType} from '../deck-example-device.ts';
  const deviceSelect = document.querySelector('#deck-device');
  deviceSelect.value = await resolveDeckExampleDeviceType(
    new URLSearchParams(location.search).get('backend')
  );
  let example = createArrowPolygonLayerDeck(undefined, {deviceType: deviceSelect.value});
  deviceSelect.addEventListener('change', () => {
    example.finalize();
    example = createArrowPolygonLayerDeck(undefined, {deviceType: deviceSelect.value});
  });
</script>
<body style="margin: 0; font: 14px system-ui, sans-serif;">
  <label style="position: fixed; top: 12px; left: 12px; z-index: 10; padding: 8px 10px; background: white; font: 14px sans-serif;">
    Device
    <select id="deck-device">
      <option value="webgpu">WebGPU</option>
      <option value="webgl">WebGL2</option>
    </select>
  </label>
  <aside style="position: fixed; top: 64px; right: 12px; z-index: 10; width: min(520px, calc(100vw - 24px)); max-height: calc(100vh - 76px); overflow: auto; padding: 12px; box-sizing: border-box; background: white; border: 1px solid #ddd; border-radius: 8px;">
    <div id="arrow-example-panel-host" data-example-panel-host=""></div>
  </aside>
</body>
```

## app.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {OrthographicView, type OrthographicViewState} from '@deck.gl/core';
import {ArrowPolygonLayer, type ArrowLayerPickingInfo} from '@deck.gl-community/arrow-layers';
import {
  ArrowPolygonDataSource,
  type ArrowPolygonDataSourceUpdate
} from '../shared/arrow/arrow-polygons/arrow-polygon-data-source';
import {ArrowDeck} from '../arrow-deck';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {getArrowLayerTooltip} from '../arrow-layer-tooltip';

/** Creates the standalone or website-hosted Deck polygon-layer example. */
export function createArrowPolygonLayerDeck(
  parent?: HTMLDivElement,
  options: DeckExampleDeviceOptions = {}
) {
  let activeUpdate: ArrowPolygonDataSourceUpdate | null = null;
  let animationSeconds = 0;
  let camera: OrthographicViewState = {target: [0, 0, 0], zoom: 9};
  let previousTarget: [number, number] = [0, 0];
  let lastAnimationMilliseconds: number | null = null;

  const deck = new ArrowDeck<OrthographicView>({
    parent,
    ...getDeckExampleProps(options),
    views: new OrthographicView({id: 'main', controller: true}),
    initialViewState: camera,
    onViewStateChange: ({viewState}) => {
      camera = viewState;
      deck.setProps({viewState: camera});
    },
    getTooltip: getArrowLayerTooltip,
    layers: [],
    onLoad: ({device}) => dataSource.initialize(device),
    onBeforeRender: ({deck}) => {
      const timeMilliseconds = performance.now();
      if (lastAnimationMilliseconds !== null) {
        animationSeconds += Math.max(timeMilliseconds - lastAnimationMilliseconds, 0) / 1000;
      }
      lastAnimationMilliseconds = timeMilliseconds;
      if (activeUpdate) {
        const target = getPolygonScrollCenter(activeUpdate, animationSeconds);
        camera = {
          ...camera,
          target: [
            camera.target![0] + (target[0] - previousTarget[0]),
            camera.target![1] + (target[1] - previousTarget[1]),
            camera.target![2] ?? 0
          ]
        };
        previousTarget = target;
        deck.setProps({viewState: camera});
      }
    },
    onFinalize: () => dataSource.finalize()
  });
  const dataSource = new ArrowPolygonDataSource({
    onDataUpdated: update => {
      const isFirstUpdate = activeUpdate === null;
      activeUpdate = update;
      if (isFirstUpdate) {
        animationSeconds = 0;
        lastAnimationMilliseconds = null;
      }
      previousTarget = getPolygonScrollCenter(update, animationSeconds);
      if (isFirstUpdate) camera = {target: [...previousTarget, 0], zoom: 9};
      deck.setProps({
        viewState: camera,
        layers: [makeArrowPolygonLayer(update, dataSource)]
      });
    },
    onRendererPropsUpdated: rendererProps => {
      if (activeUpdate) {
        activeUpdate = {...activeUpdate, ...rendererProps};
        deck.setProps({layers: [makeArrowPolygonLayer(activeUpdate, dataSource)]});
      }
    },
    preferStorage: true,
    inputMode: 'stream',
    showInputModeControl: false
  });
  return deck;
}

function getPolygonScrollCenter(
  update: ArrowPolygonDataSourceUpdate,
  animationSeconds: number
): [number, number] {
  const {startCenter, endCenter, scrollDurationSeconds} = update.viewState;
  const cycleDurationSeconds = scrollDurationSeconds * 2;
  const cyclePosition =
    cycleDurationSeconds > 0 ? (animationSeconds % cycleDurationSeconds) / cycleDurationSeconds : 0;
  const scrollProgress = cyclePosition <= 0.5 ? cyclePosition * 2 : (1 - cyclePosition) * 2;
  const progress = scrollProgress * scrollProgress * (3 - 2 * scrollProgress);
  return [
    startCenter[0] + (endCenter[0] - startCenter[0]) * progress,
    startCenter[1] + (endCenter[1] - startCenter[1]) * progress
  ];
}

function makeArrowPolygonLayer(
  dataSourceUpdate: ArrowPolygonDataSourceUpdate,
  dataSource: ArrowPolygonDataSource
): ArrowPolygonLayer {
  return new ArrowPolygonLayer({
    id: 'arrow-polygons',
    pickable: true,
    model: dataSourceUpdate.model ?? 'attribute',
    data: dataSourceUpdate.data,
    polygons: 'polygons',
    color:
      dataSourceUpdate.colors === null
        ? [0, 96, 255, 255]
        : {source: 'colors', nullValue: [0, 96, 255, 255]},
    tessellated: dataSourceUpdate.tessellated,
    center: dataSourceUpdate.center,
    scale: dataSourceUpdate.scale,
    onHover: (info: ArrowLayerPickingInfo) => {
      dataSource.setPickedRow(info.arrow?.batchIndex ?? null, info.index ?? null);
    },
    ...dataSourceUpdate.layerProps
  });
}
```

## mobile-support.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {ExampleSupportDefinition} from '../shared/example-support';

const exampleSupport = {
  id: 'deck/arrow-polygon-layer',
  mobileMode: 'reduced',
  mobileProfile: 'dense',
  requirements: {backends: ['webgpu', 'webgl2']}
} satisfies ExampleSupportDefinition;

export default exampleSupport;
```

## vite.config.ts

```ts
export {default} from '../vite.config';
```
