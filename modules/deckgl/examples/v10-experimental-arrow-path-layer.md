# v10-experimental/arrow-path-layer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/arrow-path-layer/index.html`

## 页面

```html
<!doctype html>
<script type="module">
  import {createArrowPathLayerDeck} from './app.ts';
  import {resolveDeckExampleDeviceType} from '../deck-example-device.ts';
  const deviceSelect = document.querySelector('#deck-device');
  deviceSelect.value = await resolveDeckExampleDeviceType(
    new URLSearchParams(location.search).get('backend')
  );
  let example = createArrowPathLayerDeck(undefined, {deviceType: deviceSelect.value});
  deviceSelect.addEventListener('change', () => {
    example.finalize();
    example = createArrowPathLayerDeck(undefined, {deviceType: deviceSelect.value});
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

import {Deck, OrthographicView} from '@deck.gl/core';
import {ArrowPathLayer, type ArrowPathLayerProps} from '@deck.gl-community/arrow-layers';
import {ArrowDeck} from '../arrow-deck';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {getArrowLayerTooltip} from '../arrow-layer-tooltip';
import {ArrowPathDataSource, type ArrowPathDataSourceUpdate} from './arrow-path-data-source';
import {MEASURE_SWEEP_DURATION} from '../shared/arrow/arrow-lines/arrow-line-data';

const PATH_COLOR: ArrowPathLayerProps['color'] = [199, 219, 245, 235];
const PATH_COLOR_COLUMN: ArrowPathLayerProps['color'] = {
  source: 'colors',
  nullValue: [199, 219, 245, 235]
};
const PATH_WIDTH_COLUMN: ArrowPathLayerProps['width'] = {source: 'widths', nullValue: 0.0035};

/** Creates the standalone or website-hosted Deck path-layer example. */
export function createArrowPathLayerDeck(
  parent?: HTMLDivElement,
  options: DeckExampleDeviceOptions = {}
) {
  let activeUpdate: ArrowPathDataSourceUpdate | null = null;
  let previousFrameMilliseconds: number | null = null;
  let currentTime = 0;

  const deck = new ArrowDeck({
    parent,
    ...getDeckExampleProps(options),
    views: new OrthographicView({id: 'main'}),
    initialViewState: {target: [0, 0], zoom: 8},
    controller: true,
    getTooltip: getArrowLayerTooltip,
    layers: [],
    onLoad: ({device}) => dataSource.initialize(device),
    onBeforeRender: ({deck}) => {
      const update = activeUpdate;
      if (update?.animate && update.temporalEnabled) {
        const timeMilliseconds = performance.now();
        const elapsedSeconds =
          (timeMilliseconds - (previousFrameMilliseconds ?? timeMilliseconds)) / 1000;
        previousFrameMilliseconds = timeMilliseconds;
        currentTime = (currentTime + elapsedSeconds * 0.24) % MEASURE_SWEEP_DURATION;
        setPathLayer(deck, update, currentTime);
      }
    },
    onFinalize: () => dataSource.finalize()
  });

  const dataSource = new ArrowPathDataSource({
    onDataUpdated: (update: ArrowPathDataSourceUpdate) => {
      if (update.asyncIterator !== activeUpdate?.asyncIterator) {
        currentTime = update.currentTime;
      }
      activeUpdate = update;
      previousFrameMilliseconds = null;
      setPathLayer(deck, update, currentTime);
    }
  });

  return deck;
}

function setPathLayer(
  deck: Deck<OrthographicView>,
  dataSource: ArrowPathDataSourceUpdate,
  currentTime: number | undefined
): void {
  deck.setProps({
    layers: [
      new ArrowPathLayer({
        id: 'arrow-paths',
        pickable: true,
        model: dataSource.model ?? 'auto',
        data: dataSource.asyncIterator,
        paths: 'paths',
        color: dataSource.colorColumn ? PATH_COLOR_COLUMN : PATH_COLOR,
        width: dataSource.widthColumn ? PATH_WIDTH_COLUMN : 0.0035,
        currentTime,
        trailLength: dataSource.trailLength,
        temporalEnabled: dataSource.temporalEnabled,
        ...dataSource.layerProps
      })
    ]
  });
}
```

## arrow-path-data-source.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {SettingsSchema} from '@deck.gl-community/panels';
import type {ArrowPathLayerProps} from '@deck.gl-community/arrow-layers';
import type {Device} from '@luma.gl/core';
import * as arrow from 'apache-arrow';
import {
  createStreamingPathRecordBatchIterator,
  makeArrowLineRecordBatches,
  makeArrowLineSourceData,
  MEASURE_SWEEP_DURATION,
  PATH_DATASETS,
  STREAMING_PATH_BATCH_COUNT,
  STREAMING_PATH_ROWS_PER_CHUNK,
  TEMPORAL_MILLISECONDS_PER_MEASURE_UNIT,
  TEMPORAL_TRAIL_LENGTH_MILLISECONDS,
  type ArrowLineColorKind,
  type ArrowLineCoordinateKind,
  type ArrowLineRowCountKind,
  type ArrowLineTimeKind
} from '../shared/arrow/arrow-lines/arrow-line-data';
import {DeckArrowSourcePanel} from '../arrow-example-source-panel';

type PathWidthKind = 'constant' | 'row-widths';

type ArrowPathDataSourceState = Record<string, unknown> & {
  rowCountKind: ArrowLineRowCountKind;
  coordinateKind: Exclude<ArrowLineCoordinateKind, 'dense-union'>;
  colorKind: ArrowLineColorKind;
  widthKind: PathWidthKind;
  timeKind: ArrowLineTimeKind;
  animate: boolean;
  modelKind: 'attribute' | 'storage';
};

export type ArrowPathDataSourceUpdate = {
  asyncIterator: AsyncIterable<arrow.RecordBatch>;
  model: ArrowPathLayerProps['model'];
  colorColumn: boolean;
  widthColumn: boolean;
  currentTime: number;
  trailLength: number;
  temporalEnabled: boolean;
  animate: boolean;
  layerProps: Pick<ArrowPathLayerProps, 'onDataBatch'>;
};

export type ArrowPathDataSourceProps = {
  onDataUpdated: (update: ArrowPathDataSourceUpdate) => void;
};

/** Owns data selection and the shared Arrow panels for the deck path example. */
export class ArrowPathDataSource {
  private state: ArrowPathDataSourceState = {
    rowCountKind: '240-stream',
    coordinateKind: 'float32',
    colorKind: 'row-colors',
    widthKind: 'row-widths',
    timeKind: 'none',
    animate: true,
    modelKind: 'storage'
  };
  private panel: DeckArrowSourcePanel<ArrowPathDataSourceState> | null = null;
  private readonly onDataUpdated: ArrowPathDataSourceProps['onDataUpdated'];
  private isFinalized = false;
  private activeUpdate: ArrowPathDataSourceUpdate | null = null;

  constructor({onDataUpdated}: ArrowPathDataSourceProps) {
    this.onDataUpdated = onDataUpdated;
  }

  initialize(device: Device): void {
    const supportsStorage = device.type === 'webgpu';
    if (!supportsStorage) this.state.modelKind = 'attribute';
    this.panel = new DeckArrowSourcePanel({
      id: 'deck-arrow-paths',
      description:
        'Variable-length Arrow paths stream progressively from an async iterable of RecordBatch values while preserving source batch boundaries.',
      schema: makeArrowPathDataSourceSchema(supportsStorage),
      initialState: this.state,
      onSettingsChange: state => {
        const animationOnly = Object.keys(state).every(
          key => key === 'animate' || state[key] === this.state[key]
        );
        this.state = state;
        if (animationOnly && this.activeUpdate) {
          this.activeUpdate = {...this.activeUpdate, animate: state.animate};
          this.onDataUpdated(this.activeUpdate);
        } else {
          this.emitDataSource();
        }
      }
    });
    this.panel.initialize();
    this.emitDataSource();
  }

  finalize(): void {
    if (this.isFinalized) return;
    this.isFinalized = true;
    this.panel?.finalize();
  }

  private emitDataSource(): void {
    const panel = this.panel;
    if (!panel) return;
    const datasetKind = this.state.rowCountKind === '240-stream' ? '240' : '2400';
    const sourceData = makeArrowLineSourceData(
      PATH_DATASETS[datasetKind],
      'lines',
      this.state.coordinateKind,
      this.state.colorKind,
      this.state.timeKind,
      STREAMING_PATH_ROWS_PER_CHUNK
    );
    const recordBatches = makeArrowLineRecordBatches(sourceData).slice(
      0,
      STREAMING_PATH_BATCH_COUNT
    );
    const tableStream = panel.beginTableStream(recordBatches);
    this.activeUpdate = {
      asyncIterator: createStreamingPathRecordBatchIterator(recordBatches),
      model: this.state.modelKind,
      currentTime: this.state.animate ? MEASURE_SWEEP_DURATION * 0.25 : MEASURE_SWEEP_DURATION,
      trailLength: TEMPORAL_TRAIL_LENGTH_MILLISECONDS / TEMPORAL_MILLISECONDS_PER_MEASURE_UNIT,
      temporalEnabled: this.state.timeKind === 'xyzm',
      animate: this.state.animate,
      colorColumn: this.state.colorKind !== 'none',
      widthColumn: this.state.widthKind !== 'constant',
      layerProps: {
        onDataBatch: update => {
          if (!this.isFinalized) {
            tableStream.setLoadedBatchCount(update.loadedBatchCount);
          }
        }
      }
    };
    this.onDataUpdated(this.activeUpdate);
  }
}

function makeArrowPathDataSourceSchema(supportsStorage: boolean): SettingsSchema {
  return {
    title: 'Settings',
    sections: [
      {
        id: 'data',
        name: 'Data',
        initiallyCollapsed: false,
        settings: [
          {
            name: 'rowCountKind',
            label: 'Rows',
            type: 'select',
            persist: 'none',
            options: [
              {label: PATH_DATASETS['240'].label, value: '240-stream'},
              {label: PATH_DATASETS['2400'].label, value: '2400-stream'}
            ]
          },
          {
            name: 'coordinateKind',
            label: 'Coordinates',
            type: 'select',
            persist: 'none',
            options: [
              {label: 'Float32 XY(ZM)', value: 'float32'},
              {label: 'Float64 XY(ZM)', value: 'float64'}
            ]
          },
          {
            name: 'colorKind',
            label: 'Colors',
            type: 'select',
            persist: 'none',
            options: [
              {label: 'Constant', value: 'none'},
              {label: 'Row colors', value: 'row-colors'},
              {label: 'Vertex colors', value: 'vertex-colors'}
            ]
          },
          {
            name: 'widthKind',
            label: 'Widths',
            type: 'select',
            persist: 'none',
            options: [
              {label: 'Constant', value: 'constant'},
              {label: 'Row widths', value: 'row-widths'}
            ]
          },
          {
            name: 'timeKind',
            label: 'Time',
            type: 'select',
            persist: 'none',
            options: [
              {label: 'None', value: 'none'},
              {label: 'XYZM coordinate', value: 'xyzm'}
            ]
          },
          {
            name: 'animate',
            label: 'Animate',
            type: 'boolean',
            persist: 'none'
          }
        ]
      },
      {
        id: 'renderer',
        name: 'Renderer',
        initiallyCollapsed: false,
        settings: [
          {
            name: 'modelKind',
            label: 'Model',
            type: 'select',
            persist: 'none',
            options: [
              ...(supportsStorage ? [{label: 'Storage (WebGPU)', value: 'storage'}] : []),
              {label: 'Attribute', value: 'attribute'}
            ]
          }
        ]
      }
    ]
  };
}
```

## mobile-support.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {ExampleSupportDefinition} from '../shared/example-support';

const exampleSupport = {
  id: 'deck/arrow-path-layer',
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
