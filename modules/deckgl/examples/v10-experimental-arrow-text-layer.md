# v10-experimental/arrow-text-layer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/arrow-text-layer/index.html`

## 页面

```html
<!doctype html>
<script type="module">
  import {createArrowTextLayerDeck} from './app.ts';
  import {resolveDeckExampleDeviceType} from '../deck-example-device.ts';
  const deviceSelect = document.querySelector('#deck-device');
  deviceSelect.value = await resolveDeckExampleDeviceType(
    new URLSearchParams(location.search).get('backend')
  );
  let example = createArrowTextLayerDeck(undefined, {deviceType: deviceSelect.value});
  deviceSelect.addEventListener('change', () => {
    example.finalize();
    example = createArrowTextLayerDeck(undefined, {deviceType: deviceSelect.value});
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

import {Deck, OrthographicView, type OrthographicViewState} from '@deck.gl/core';
import {ArrowTextLayer} from '@deck.gl-community/arrow-layers';
import {buildSdfFontAtlas, type FontAtlas} from '@luma.gl/text';
import {ArrowDeck} from '../arrow-deck';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {getArrowLayerTooltip} from '../arrow-layer-tooltip';
import {LABEL_FIELD_WIDTH} from '../shared/arrow/arrow-text-2d/arrow-text-data';
import {ArrowTextDataSource, type ArrowTextDataSourceUpdate} from './arrow-text-data-source';

let fontAtlas: FontAtlas | undefined;

function getFontAtlas(): FontAtlas {
  fontAtlas ??= buildSdfFontAtlas({
    characterSet: ' ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789/-',
    fontFamily: 'Monaco, Menlo, monospace',
    fontWeight: '600',
    fontSize: 64,
    buffer: 6,
    radius: 12
  });
  return fontAtlas;
}
const CAMERA_PAN_SPEED_X = 72;
const CAMERA_PAN_SPEED_Y = 56;

/** Creates the standalone or website-hosted Deck text-layer example. */
export function createArrowTextLayerDeck(
  parent?: HTMLDivElement,
  options: DeckExampleDeviceOptions = {}
) {
  let activeUpdate: ArrowTextDataSourceUpdate | null = null;
  let animationSeconds = 0;
  let camera: OrthographicViewState = {target: [0, 0, 0], zoom: 0};
  let previousTarget: [number, number] = [0, 0];
  let lastAnimationMilliseconds: number | null = null;

  const deck = new ArrowDeck<OrthographicView>({
    parent,
    ...getDeckExampleProps(options),
    views: new OrthographicView({id: 'main'}),
    initialViewState: {target: [0, 0], zoom: 0},
    controller: true,
    onViewStateChange: ({viewState}) => {
      camera = viewState;
      deck.setProps({viewState: camera});
    },
    getTooltip: getArrowLayerTooltip,
    layers: [],
    onLoad: ({device}) => dataSource.initialize(device),
    onBeforeRender: ({deck}) => {
      const timeMilliseconds = performance.now();
      if (lastAnimationMilliseconds !== null && activeUpdate?.animate) {
        animationSeconds += Math.max(timeMilliseconds - lastAnimationMilliseconds, 0) / 1000;
      }
      lastAnimationMilliseconds = timeMilliseconds;
      if (activeUpdate?.animate) {
        const target = getTextCameraTarget(activeUpdate.labelFieldHeight, animationSeconds);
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

  const dataSource = new ArrowTextDataSource({
    onDataUpdated: (update: ArrowTextDataSourceUpdate) => {
      activeUpdate = update;
      animationSeconds = 0;
      previousTarget = getTextCameraTarget(update.labelFieldHeight, 0);
      lastAnimationMilliseconds = null;
      setTextLayer(deck, update);
    }
  });

  return deck;
}

function setTextLayer(deck: Deck<OrthographicView>, dataSource: ArrowTextDataSourceUpdate): void {
  deck.setProps({
    layers: [
      new ArrowTextLayer({
        id: 'arrow-text',
        pickable: true,
        fontAtlas: getFontAtlas(),
        model: dataSource.model ?? 'auto',
        data: dataSource.asyncIterator,
        positions: 'positions',
        texts: 'texts',
        clipRects: dataSource.clipRects === null ? null : 'clipRects',
        color: dataSource.colorColumn
          ? {source: 'colors', nullValue: [199, 219, 245, 255]}
          : [199, 219, 245, 255],
        angles: dataSource.angles === null ? null : 'angles',
        sizes: dataSource.sizes === null ? null : 'sizes',
        pixelOffsets: null,
        angle: 0,
        size: 32,
        ...dataSource.layerProps
      })
    ]
  });
}

function getTextCameraTarget(labelFieldHeight: number, animationSeconds: number): [number, number] {
  const cameraOffsetAmplitudeX = LABEL_FIELD_WIDTH * 0.43;
  const cameraOffsetAmplitudeY = labelFieldHeight * 0.38;
  return [
    Math.sin(animationSeconds * (CAMERA_PAN_SPEED_X / cameraOffsetAmplitudeX)) *
      cameraOffsetAmplitudeX,
    Math.cos(animationSeconds * (CAMERA_PAN_SPEED_Y / cameraOffsetAmplitudeY)) *
      cameraOffsetAmplitudeY
  ];
}
```

## arrow-text-data-source.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {SettingsSchema} from '@deck.gl-community/panels';
import type {ArrowTextLayerProps} from '@deck.gl-community/arrow-layers';
import type {Device} from '@luma.gl/core';
import * as arrow from 'apache-arrow';
import {
  createStreamingRecordBatchIterator,
  LABEL_COLUMN_COUNT,
  LABEL_ROW_SPACING,
  makeStreamingArrowTextSourceAsync,
  STREAMING_TEXT_BATCH_COUNT,
  TEXT_DATASETS,
  type TextColorKind,
  type TextRowCountKind,
  type TextSourceKind
} from '../shared/arrow/arrow-text-2d/arrow-text-data';
import {DeckArrowSourcePanel} from '../arrow-example-source-panel';

type TextColumnKind = 'constant' | 'column';
type TextClipKind = 'none' | 'column';

type ArrowTextDataSourceState = Record<string, unknown> & {
  rowCountKind: TextRowCountKind;
  sourceKind: TextSourceKind;
  colorKind: TextColorKind;
  sizeKind: TextColumnKind;
  angleKind: TextColumnKind;
  clipKind: TextClipKind;
  animate: boolean;
  modelKind: 'attribute' | 'storage';
};

export type ArrowTextDataSourceUpdate = {
  asyncIterator: AsyncIterable<arrow.RecordBatch>;
  model: ArrowTextLayerProps['model'];
  clipRects: ArrowTextLayerProps['clipRects'];
  colorColumn: boolean;
  angles: ArrowTextLayerProps['angles'];
  sizes: ArrowTextLayerProps['sizes'];
  animate: boolean;
  labelFieldHeight: number;
  layerProps: Pick<ArrowTextLayerProps, 'onDataBatch'>;
};

export type ArrowTextDataSourceProps = {
  onDataUpdated: (update: ArrowTextDataSourceUpdate) => void;
};

/** Owns data selection and the shared Arrow panels for the deck text example. */
export class ArrowTextDataSource {
  private state: ArrowTextDataSourceState = {
    rowCountKind: '10k',
    sourceKind: 'utf8',
    colorKind: 'constant',
    sizeKind: 'constant',
    angleKind: 'constant',
    clipKind: 'column',
    animate: true,
    modelKind: 'storage'
  };
  private panel: DeckArrowSourcePanel<ArrowTextDataSourceState> | null = null;
  private supportsStorage = false;
  private readonly onDataUpdated: ArrowTextDataSourceProps['onDataUpdated'];
  private sourceVersion = 0;
  private isFinalized = false;
  private activeUpdate: ArrowTextDataSourceUpdate | null = null;

  constructor({onDataUpdated}: ArrowTextDataSourceProps) {
    this.onDataUpdated = onDataUpdated;
  }

  initialize(device: Device): void {
    const supportsStorage = device.type === 'webgpu';
    this.supportsStorage = supportsStorage;
    if (!supportsStorage) this.state.modelKind = 'attribute';
    this.panel = new DeckArrowSourcePanel({
      id: 'deck-arrow-text',
      description:
        'Arrow UTF-8 or dictionary strings and style columns stream progressively from an async iterable of RecordBatch values.',
      schema: makeArrowTextDataSourceSchema(supportsStorage, this.state.colorKind),
      initialState: this.state,
      onSettingsChange: state => {
        if (state.colorKind === 'character-colors' && state.modelKind === 'storage') {
          state = {...state, modelKind: 'attribute'};
        }
        const animationOnly = Object.keys(state).every(
          key => key === 'animate' || state[key] === this.state[key]
        );
        this.state = state;
        this.panel?.setSettings(
          makeArrowTextDataSourceSchema(this.supportsStorage, state.colorKind),
          state
        );
        if (animationOnly) {
          if (this.activeUpdate) {
            this.activeUpdate = {...this.activeUpdate, animate: state.animate};
            this.onDataUpdated(this.activeUpdate);
          }
        } else {
          void this.emitDataSource();
        }
      }
    });
    this.panel.initialize();
    void this.emitDataSource();
  }

  finalize(): void {
    if (this.isFinalized) return;
    this.isFinalized = true;
    this.sourceVersion++;
    this.panel?.finalize();
  }

  private async emitDataSource(): Promise<void> {
    const panel = this.panel;
    if (!panel) return;
    const sourceVersion = ++this.sourceVersion;
    const datasetKey = `${this.state.rowCountKind}${
      this.state.sourceKind === 'dictionary' ? '-dict' : ''
    }` as keyof typeof TEXT_DATASETS;
    const dataset = TEXT_DATASETS[datasetKey];
    const styleColumns = {
      clipRects: this.state.clipKind === 'column',
      angles: this.state.angleKind === 'column',
      sizes: this.state.sizeKind === 'column'
    };
    const recordBatches = (
      await makeStreamingArrowTextSourceAsync(dataset, this.state.colorKind, styleColumns)
    ).recordBatches;
    if (this.isFinalized || sourceVersion !== this.sourceVersion) {
      return;
    }

    const tableStream = panel.beginTableStream(recordBatches);
    this.activeUpdate = {
      asyncIterator: createStreamingRecordBatchIterator(recordBatches),
      model: this.state.modelKind,
      colorColumn: this.state.colorKind !== 'constant',
      sizes: this.state.sizeKind === 'constant' ? null : undefined,
      angles: this.state.angleKind === 'constant' ? null : undefined,
      clipRects: this.state.clipKind === 'none' ? null : undefined,
      animate: this.state.animate,
      labelFieldHeight: (dataset.labelCount / LABEL_COLUMN_COUNT) * LABEL_ROW_SPACING,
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

function makeArrowTextDataSourceSchema(
  supportsStorage: boolean,
  colorKind: TextColorKind
): SettingsSchema {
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
              {label: '10K texts', value: '10k'},
              {label: '100K texts', value: '100k'},
              {label: '1M texts', value: '1m'}
            ]
          },
          {
            name: 'sourceKind',
            label: 'Text',
            type: 'select',
            persist: 'none',
            options: [
              {label: 'Utf8 strings', value: 'utf8'},
              {label: 'Dictionary<Utf8>', value: 'dictionary'}
            ]
          },
          {
            name: 'colorKind',
            label: 'Colors',
            type: 'select',
            persist: 'none',
            options: [
              {label: 'Constant', value: 'constant'},
              {label: 'Row colors', value: 'string-colors'},
              {label: 'Character colors', value: 'character-colors'}
            ]
          },
          {
            name: 'sizeKind',
            label: 'Sizes',
            type: 'select',
            persist: 'none',
            options: [
              {label: 'Constant', value: 'constant'},
              {label: 'Row size column', value: 'column'}
            ]
          },
          {
            name: 'angleKind',
            label: 'Angles',
            type: 'select',
            persist: 'none',
            options: [
              {label: 'Constant', value: 'constant'},
              {label: 'Row angle column', value: 'column'}
            ]
          },
          {
            name: 'clipKind',
            label: 'Clip rects',
            type: 'select',
            persist: 'none',
            options: [
              {label: 'None', value: 'none'},
              {label: 'Row clip column', value: 'column'}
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
              ...(supportsStorage && colorKind !== 'character-colors'
                ? [{label: 'Storage (WebGPU)', value: 'storage'}]
                : []),
              {label: 'Attribute', value: 'attribute'}
            ]
          }
        ]
      }
    ]
  };
}

export const DECK_TEXT_STREAMING_BATCH_COUNT = STREAMING_TEXT_BATCH_COUNT;
```

## mobile-support.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {ExampleSupportDefinition} from '../shared/example-support';

const exampleSupport = {
  id: 'deck/arrow-text-layer',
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
