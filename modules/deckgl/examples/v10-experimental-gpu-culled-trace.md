# v10-experimental/gpu-culled-trace

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/gpu-culled-trace/index.html`

## 页面

```html
<!doctype html>
<script type="module">
  import {createGPUCulledTraceDeck} from './app.ts';
  createGPUCulledTraceDeck(undefined, {deviceType: 'webgpu'});
</script>
<body style="margin:0;background:#030712">
  <div style="position:fixed;top:12px;left:12px;z-index:10;padding:8px 10px;border-radius:6px;background:#fffffff0;font:13px sans-serif">
    WebGPU · 25K spans · drag/scroll to inspect
  </div>
  <div style="position:fixed;right:12px;top:12px;z-index:10;width:min(420px,calc(100vw - 24px));max-height:calc(100vh - 24px);overflow:auto">
    <div id="arrow-example-panel-host" data-example-panel-host=""></div>
  </div>
</body>
```

## app-ui.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {PickingInfo} from '@deck.gl/core';
import {ArrowExamplePanelManager} from '../shared/arrow/arrow-example-panels';
import {makeHtmlCustomPanel} from '../shared/example-panels';
import type {GPUTraceCullingStats} from './gpu-trace-culling-effect';
import {getTraceRow, type makeDeckTraceData} from './trace-data';

type TraceData = ReturnType<typeof makeDeckTraceData>;

/** Owns the explanatory panels and tooltip for the GPU-culled trace example. */
export class GPUCulledTraceUserInterface {
  readonly panelManager: ArrowExamplePanelManager;

  private readonly traceData: TraceData;
  private statsElement: HTMLElement | null = null;
  private cullingStats: GPUTraceCullingStats;

  constructor(traceData: TraceData, initialStats: GPUTraceCullingStats) {
    this.traceData = traceData;
    this.cullingStats = initialStats;
    this.panelManager = new ArrowExamplePanelManager({
      descriptionHtml:
        '<p style="margin:0;line-height:1.45">One WebGPU command graph culls trace blocks and row-indexed Arrow glyph records before deck.gl draws both layers indirectly.</p>',
      settingsPanel: () =>
        makeHtmlCustomPanel({
          id: 'gpu-culled-trace-culling',
          title: 'Culling',
          html: '<div data-gpu-trace-culling-stats></div>',
          onRender: root => {
            this.statsElement = root.querySelector('[data-gpu-trace-culling-stats]');
            renderCullingStats(this.statsElement, this.cullingStats);
            return () => {
              this.statsElement = null;
            };
          }
        })
    });
    this.panelManager.setTableEntries([
      {id: 'gpu-trace-text', label: 'Trace text', kind: 'source', table: traceData.textTable}
    ]);
  }

  mount(): void {
    this.panelManager.mount();
  }

  finalize(): void {
    this.panelManager.finalize();
  }

  updateCullingStats(stats: GPUTraceCullingStats): void {
    this.cullingStats = stats;
    renderCullingStats(this.statsElement, stats);
  }

  getTooltip(info: PickingInfo): {html: string} | null {
    const row = getTraceRow(this.traceData, info.index);
    if (!row) return null;
    return {
      html: `<div><strong>${escapeHtml(row.name)}</strong></div>
        <div>group: ${row.group}</div>
        <div>start: ${row.start.toFixed(3)}</div>
        <div>duration: ${row.duration.toFixed(3)}</div>
        <div>lane: ${row.lane}</div>`
    };
  }
}

function renderCullingStats(element: HTMLElement | null, stats: GPUTraceCullingStats): void {
  if (!element) return;
  const glyphCounts = stats.totalGlyphs
    ? `${formatCount(stats.visibleGlyphs)} / ${formatCount(stats.totalGlyphs)}`
    : escapeHtml(stats.labelStatus);
  element.innerHTML = `<div style="display:grid;grid-template-columns:1fr auto;gap:5px 16px;font:12px/1.45 system-ui,sans-serif;font-variant-numeric:tabular-nums">
    <span>Visible blocks</span><strong>${formatCount(stats.visibleBlocks)} / ${formatCount(stats.totalBlocks)}</strong>
    <span>Outside view</span><strong>${formatCount(stats.outsideBlocks)}</strong>
    <span>Too small (&lt;1 px)</span><strong>${formatCount(stats.smallBlocks)}</strong>
    <span>Visible glyphs</span><strong>${glyphCounts}</strong>
    <span>Graph nodes</span><strong>${stats.graphNodeCount}</strong>
    <span>CPU graph encode</span><strong>${stats.encodeTimeMilliseconds.toFixed(2)} ms</strong>
    <span>Logical scratch</span><strong>${formatBytes(stats.logicalTransientBytes)}</strong>
    <span>Physical scratch</span><strong>${formatBytes(stats.physicalTransientBytes)}</strong>
    <span>Transient reuse</span><strong>${stats.transientReusePercentage.toFixed(0)}%</strong>
  </div>`;
}

function escapeHtml(value: string): string {
  return value.replace(/[&<>"']/g, character => {
    const entities: Record<string, string> = {
      '&': '&amp;',
      '<': '&lt;',
      '>': '&gt;',
      '"': '&quot;',
      "'": '&#039;'
    };
    return entities[character]!;
  });
}

function formatCount(value: number): string {
  return new Intl.NumberFormat('en-US', {notation: 'compact', maximumFractionDigits: 1}).format(
    value
  );
}

function formatBytes(value: number): string {
  if (value < 1024) return `${value} B`;
  if (value < 1024 * 1024) return `${(value / 1024).toFixed(1)} KiB`;
  return `${(value / 1024 / 1024).toFixed(1)} MiB`;
}
```

## app.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {OrthographicView, type ViewStateChangeParameters} from '@deck.gl/core';
import {buildSdfFontAtlas} from '@luma.gl/text';
import {ArrowDeck} from '../arrow-deck';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {GPUCulledArrowTextLayer} from './gpu-culled-arrow-text-layer';
import {GPUCulledTraceLayer} from './gpu-culled-trace-layer';
import {GPUTraceCullingEffect, type GPUTraceCullingStats} from './gpu-trace-culling-effect';
import {GPUCulledTraceUserInterface} from './app-ui';
import {makeDeckTraceData} from './trace-data';

const TRACE_ROW_COUNT = 25_000;
const TRACE_LANE_WINDOW = 72;
let fontAtlas: ReturnType<typeof buildSdfFontAtlas> | undefined;

type TraceViewState = {
  target: [number, number, number];
  zoom: number;
};

/** Creates the WebGPU-only deck.gl trace viewer. */
export function createGPUCulledTraceDeck(
  parent?: HTMLDivElement,
  options: DeckExampleDeviceOptions = {}
) {
  const traceData = makeDeckTraceData(TRACE_ROW_COUNT);
  let cullingEffect: GPUTraceCullingEffect | null = null;
  let animationFrame = 0;
  let lastAnimationTime = 0;
  let autoScroll = true;
  let viewState: TraceViewState = {target: [150, TRACE_LANE_WINDOW / 2, 0], zoom: 0};
  let cullingStats: GPUTraceCullingStats = {
    totalBlocks: traceData.count,
    visibleBlocks: 0,
    outsideBlocks: 0,
    smallBlocks: 0,
    totalGlyphs: 0,
    visibleGlyphs: 0,
    encodeTimeMilliseconds: 0,
    graphNodeCount: 0,
    logicalTransientBytes: 0,
    physicalTransientBytes: 0,
    transientReusePercentage: 0,
    labelStatus: 'Waiting for label layer'
  };
  const userInterface = new GPUCulledTraceUserInterface(traceData, cullingStats);
  userInterface.mount();

  let deck: ArrowDeck<OrthographicView>;
  deck = new ArrowDeck({
    parent,
    ...getDeckExampleProps({...options, deviceType: 'webgpu'}),
    views: new OrthographicView({id: 'main'}),
    viewState,
    controller: {
      dragPan: true,
      scrollZoom: {smooth: true, speed: 0.02},
      doubleClickZoom: true,
      touchZoom: true
    },
    layers: [],
    effects: [],
    getTooltip: info => userInterface.getTooltip(info),
    onViewStateChange: ({viewState: nextViewState}: ViewStateChangeParameters) => {
      viewState = nextViewState as TraceViewState;
      autoScroll = false;
      deck.setProps({viewState});
    },
    onLoad: ({deck: loadedDeck, device}) => {
      if (device.type !== 'webgpu') throw new Error('GPU-culled deck trace requires WebGPU');
      cullingEffect = new GPUTraceCullingEffect(device, traceData, {
        onStats: stats => {
          cullingStats = stats;
          userInterface.updateCullingStats(stats);
        }
      });
      const resources = cullingEffect.resources;
      const textLayer = new GPUCulledArrowTextLayer({
        id: 'gpu-culled-trace-labels',
        data: traceData.textTable,
        pickable: true,
        fontAtlas: getFontAtlas(),
        model: 'storage-row-indexed',
        positions: 'positions',
        texts: 'texts',
        clipRects: 'clipRects',
        angles: null,
        sizes: null,
        pixelOffsets: null,
        textAnchors: null,
        alignmentBaselines: null,
        color: [245, 248, 255, 255],
        size: 24,
        pixelOffset: [2, 0],
        textAnchor: 'start',
        alignmentBaseline: 'center',
        contentAlignHorizontal: 'start',
        contentAlignVertical: 'none',
        contentCutoffPixels: [0, 0],
        onDataError: error => cullingEffect?.setLabelError(error)
      });
      cullingEffect.setTextLayer(textLayer);
      loadedDeck.setProps({
        effects: [cullingEffect],
        layers: [
          new GPUCulledTraceLayer({
            id: 'gpu-culled-trace-blocks',
            data: [],
            pickable: true,
            spans: resources.spans,
            visibleIds: resources.visibleIds,
            viewUniforms: resources.viewUniforms,
            drawCommands: resources.blockDrawCommands
          }),
          textLayer
        ]
      });
    },
    onFinalize: () => {
      cancelAnimationFrame(animationFrame);
      userInterface.finalize();
    }
  });

  const animate = (time: number): void => {
    const labelsArePreparing = cullingEffect && cullingStats.totalGlyphs === 0;
    if (
      cullingEffect &&
      (autoScroll || labelsArePreparing) &&
      time - lastAnimationTime >= 1000 / 30
    ) {
      lastAnimationTime = time;
      if (autoScroll) {
        viewState = {
          ...viewState,
          target: [150 + ((time * 0.025) % 1000), viewState.target[1], 0]
        };
        deck.setProps({viewState});
      }
      deck.redraw('trace animation');
    }
    animationFrame = requestAnimationFrame(animate);
  };
  animationFrame = requestAnimationFrame(animate);
  return deck;
}

function getFontAtlas(): ReturnType<typeof buildSdfFontAtlas> {
  fontAtlas ??= buildSdfFontAtlas({
    characterSet: ' abcdefghijklmnopqrstuvwxyz0123456789-μé',
    fontFamily: 'Monaco, Menlo, monospace',
    fontWeight: '600',
    fontSize: 48,
    buffer: 5,
    radius: 10
  });
  return fontAtlas;
}
```

## gpu-culled-arrow-text-layer.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {ArrowTextLayer, type ArrowTextLayerProps} from '@deck.gl-community/arrow-layers';
import type {ArrowTextRenderer} from '@luma.gl/arrow';
import {Buffer, type RenderPass} from '@luma.gl/core';
import {Model} from '@luma.gl/engine';
import {DrawCommandBuffer} from '@luma.gl/gpgpu/gpu-core';
import type {TextStorageModel} from '@luma.gl/text/experimental';

export type GPUCulledTextDraw = {
  selectedGlyphRecords: Buffer;
  drawCommands: DrawCommandBuffer;
};

export type GPUCulledTextSource = {
  glyphRecords: Buffer;
  glyphCount: number;
  recordWordLength: number;
};

export type GPUCulledTextPreparation = {
  source: GPUCulledTextSource | null;
  status: string;
};

/** Example-local Arrow text layer that replaces the normal glyph draw with GPU-selected records. */
export class GPUCulledArrowTextLayer extends ArrowTextLayer {
  static override layerName = 'GPUCulledArrowTextLayer';
  private culledDraw: GPUCulledTextDraw | null = null;

  setCulledDraw(culledDraw: GPUCulledTextDraw | null): void {
    this.culledDraw = culledDraw;
  }

  getSelectionPreparation(): GPUCulledTextPreparation {
    const renderer = this.getRendererOrNull();
    if (!renderer) return {source: null, status: 'Preparing Arrow text renderer'};
    if (renderer.resolvedModel !== 'storage-row-indexed') {
      return {
        source: null,
        status: `GPU row-indexed text unavailable (resolved ${renderer.resolvedModel})`
      };
    }
    const model = renderer.model as TextStorageModel;
    const renderBatch = model.storageState.renderBatches[0];
    if (!renderBatch) return {source: null, status: 'Expanding Arrow glyph records on the GPU'};
    if (model.storageState.renderBatches.length !== 1) {
      return {source: null, status: 'Multiple text batches are not supported by this example'};
    }
    return {
      source: {
        glyphRecords: renderBatch.compactGlyphVertexData,
        glyphCount: renderBatch.glyphCount,
        recordWordLength: 3
      },
      status: 'Ready'
    };
  }

  protected override drawTextRenderer(renderer: ArrowTextRenderer, renderPass: RenderPass): void {
    if (!this.culledDraw || renderer.resolvedModel !== 'storage-row-indexed') return;
    const model = renderer.model;
    model.setAttributes({compactGlyphVertexData: this.culledDraw.selectedGlyphRecords});
    model.setInstanceCount(0);
    if (Model.prototype.draw.call(model, renderPass)) {
      this.culledDraw.drawCommands.draw(renderPass, 0);
    }
  }
}

export type GPUCulledArrowTextLayerProps = ArrowTextLayerProps;
```

## gpu-culled-trace-layer.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {Layer, type LayerContext, type LayerProps, type PickingInfo} from '@deck.gl/core';
import {Buffer, type RenderPass} from '@luma.gl/core';
import {Model} from '@luma.gl/engine';
import {DrawCommandBuffer} from '@luma.gl/gpgpu/gpu-core';

export type GPUCulledTraceLayerProps = LayerProps & {
  spans: Buffer;
  visibleIds: Buffer;
  viewUniforms: Buffer;
  drawCommands: DrawCommandBuffer;
};

type GPUCulledTraceLayerState = {model: Model | null; renderUniforms: Buffer | null};

const TRACE_BLEND_PARAMETERS = {
  depthWriteEnabled: false,
  blend: true,
  blendColorOperation: 'add',
  blendAlphaOperation: 'add',
  blendColorSrcFactor: 'src-alpha',
  blendColorDstFactor: 'one-minus-src-alpha',
  blendAlphaSrcFactor: 'one',
  blendAlphaDstFactor: 'one-minus-src-alpha'
} as const;

const TRACE_LAYER_WGSL = /* wgsl */ `
struct TraceSpan {
  start: f32,
  duration: f32,
  lane: u32,
  group: u32,
};

struct ViewUniforms { timeMin: f32, timeMax: f32, laneMin: f32, laneMax: f32 };
struct RenderUniforms { pickingActive: f32, opacity: f32, _padding: vec2<f32> };

@group(0) @binding(auto) var<storage, read> spans: array<TraceSpan>;
@group(0) @binding(auto) var<storage, read> visibleIds: array<u32>;
@group(0) @binding(auto) var<uniform> viewUniforms: ViewUniforms;
@group(0) @binding(auto) var<uniform> renderUniforms: RenderUniforms;

struct VertexOutput {
  @builtin(position) position: vec4<f32>,
  @location(0) color: vec4<f32>,
  @location(1) @interpolate(flat) pickingColor: vec3<f32>,
};

fn getCorner(vertexIndex: u32) -> vec2<f32> {
  let corners = array<vec2<f32>, 6>(
    vec2<f32>(0.0, 0.08), vec2<f32>(1.0, 0.08), vec2<f32>(0.0, 0.92),
    vec2<f32>(0.0, 0.92), vec2<f32>(1.0, 0.08), vec2<f32>(1.0, 0.92)
  );
  return corners[vertexIndex];
}

fn getGroupColor(group: u32) -> vec3<f32> {
  let colors = array<vec3<f32>, 3>(
    vec3<f32>(0.30, 0.78, 1.00),
    vec3<f32>(0.74, 0.46, 1.00),
    vec3<f32>(1.00, 0.63, 0.22)
  );
  return colors[min(group, 2u)];
}

fn encodePickingColor(rowIndex: u32) -> vec3<f32> {
  let colorIndex = rowIndex + 1u;
  return vec3<f32>(
    f32(colorIndex % 256u),
    f32((colorIndex / 256u) % 256u),
    f32((colorIndex / 65536u) % 256u)
  ) / 255.0;
}

@vertex fn vertexMain(
  @builtin(vertex_index) vertexIndex: u32,
  @builtin(instance_index) instanceIndex: u32
) -> VertexOutput {
  let rowIndex = visibleIds[instanceIndex];
  let span = spans[rowIndex];
  let corner = getCorner(vertexIndex);
  let worldPosition = vec2<f32>(
    span.start + span.duration * corner.x,
    f32(span.lane) + corner.y
  );
  let viewSize = max(
    vec2<f32>(viewUniforms.timeMax - viewUniforms.timeMin, viewUniforms.laneMax - viewUniforms.laneMin),
    vec2<f32>(0.0001)
  );
  let normalized = (worldPosition - vec2<f32>(viewUniforms.timeMin, viewUniforms.laneMin)) / viewSize;
  var output: VertexOutput;
  output.position = vec4<f32>(normalized.x * 2.0 - 1.0, 1.0 - normalized.y * 2.0, 0.0, 1.0);
  output.color = vec4<f32>(getGroupColor(span.group), 0.92);
  output.pickingColor = encodePickingColor(rowIndex);
  return output;
}

@fragment fn fragmentMain(input: VertexOutput) -> @location(0) vec4<f32> {
  if (renderUniforms.pickingActive > 0.5) {
    return vec4<f32>(input.pickingColor, 1.0);
  }
  return vec4<f32>(input.color.rgb, input.color.a * renderUniforms.opacity);
}`;

/** WebGPU-only deck layer that replays a GPU-written indirect span draw. */
export class GPUCulledTraceLayer extends Layer<GPUCulledTraceLayerProps> {
  static override layerName = 'GPUCulledTraceLayer';
  static override defaultProps = {parameters: TRACE_BLEND_PARAMETERS};

  override getAttributeManager() {
    return null;
  }

  override setShaderModuleProps(): void {}

  override initializeState({device}: LayerContext): void {
    if (device.type !== 'webgpu') throw new Error('GPUCulledTraceLayer requires WebGPU');
    const renderUniforms = device.createBuffer({
      id: `${this.id}-render-uniforms`,
      byteLength: 16,
      usage: Buffer.UNIFORM | Buffer.COPY_DST
    });
    const model = new Model(device, {
      id: `${this.id}-model`,
      source: TRACE_LAYER_WGSL,
      topology: 'triangle-list',
      isInstanced: true,
      vertexCount: 6,
      instanceCount: 0,
      bufferLayout: [],
      bindings: {
        spans: this.props.spans,
        visibleIds: this.props.visibleIds,
        viewUniforms: this.props.viewUniforms,
        renderUniforms
      },
      parameters: TRACE_BLEND_PARAMETERS
    });
    this.setState({model, renderUniforms} satisfies GPUCulledTraceLayerState);
  }

  override getModels(): Model[] {
    const model = (this.state as GPUCulledTraceLayerState).model;
    return model ? [model] : [];
  }

  override draw({
    renderPass,
    shaderModuleProps
  }: {
    renderPass: RenderPass;
    shaderModuleProps?: {picking?: {isActive?: number}};
  }): void {
    const {model, renderUniforms} = this.state as GPUCulledTraceLayerState;
    if (!model || !renderUniforms) return;
    renderUniforms.write(
      new Float32Array([shaderModuleProps?.picking?.isActive ?? 0, this.props.opacity ?? 1, 0, 0])
    );
    model.setInstanceCount(0);
    if (model.draw(renderPass)) this.props.drawCommands.draw(renderPass, 0);
  }

  override getPickingInfo({info}: {info: PickingInfo}): PickingInfo {
    return info;
  }

  override finalizeState(context: LayerContext): void {
    const state = this.state as GPUCulledTraceLayerState;
    state.model?.destroy();
    state.renderUniforms?.destroy();
    this.setState({model: null, renderUniforms: null} satisfies GPUCulledTraceLayerState);
    super.finalizeState(context);
  }
}
```

## gpu-trace-culling-effect.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {Effect, EffectContext} from '@deck.gl/core';
import {Buffer, type Device} from '@luma.gl/core';
import {Computation} from '@luma.gl/engine';
import {
  DrawCommandBuffer,
  GPUCommandGraph,
  GPUCompaction,
  GPUTextSelection,
  type CompiledGPUCommandGraph
} from '@luma.gl/gpgpu/gpu-core';
import type {DeckTraceData} from './trace-data';
import {GPUCulledArrowTextLayer, type GPUCulledTextSource} from './gpu-culled-arrow-text-layer';

const UINT32_BYTE_LENGTH = Uint32Array.BYTES_PER_ELEMENT;
const MINIMUM_BLOCK_PIXELS = 1;

type EffectResources = {
  spans: Buffer;
  visibleIds: Buffer;
  rowFlags: Buffer;
  cullingCounts: Buffer;
  viewUniforms: Buffer;
  blockDrawCommands: DrawCommandBuffer;
};

type TextSelectionResources = {
  source: GPUCulledTextSource;
  selectedGlyphIds: Buffer;
  selectedGlyphRecords: Buffer;
  drawCommands: DrawCommandBuffer;
};

export type GPUTraceCullingStats = {
  totalBlocks: number;
  visibleBlocks: number;
  outsideBlocks: number;
  smallBlocks: number;
  totalGlyphs: number;
  visibleGlyphs: number;
  encodeTimeMilliseconds: number;
  graphNodeCount: number;
  logicalTransientBytes: number;
  physicalTransientBytes: number;
  transientReusePercentage: number;
  labelStatus: string;
};

/** Coordinates one culling graph shared by the deck block and Arrow label layers. */
export class GPUTraceCullingEffect implements Effect {
  readonly id = 'gpu-trace-culling-effect';
  readonly props = {};
  readonly useInPicking = true;
  readonly resources: EffectResources;

  private readonly device: Device;
  private readonly count: number;
  private compiled: CompiledGPUCommandGraph<void> | null = null;
  private textSelection: TextSelectionResources | null = null;
  private textLayer: GPUCulledArrowTextLayer | null = null;
  private labelStatus = 'Waiting for label layer';
  private readonly onStats?: (stats: GPUTraceCullingStats) => void;
  private visibleBlocks = 0;
  private outsideBlocks = 0;
  private smallBlocks = 0;
  private visibleGlyphs = 0;
  private encodeTimeMilliseconds = 0;
  private frameIndex = 0;
  private statsReadPending = false;
  private isFinalized = false;

  constructor(
    device: Device,
    data: DeckTraceData,
    options: {onStats?: (stats: GPUTraceCullingStats) => void} = {}
  ) {
    if (device.type !== 'webgpu') throw new Error('GPUTraceCullingEffect requires WebGPU');
    this.device = device;
    this.count = data.count;
    this.onStats = options.onStats;
    this.resources = {
      spans: device.createBuffer({
        id: 'deck-gpu-trace-spans',
        data: data.spans,
        usage: Buffer.STORAGE | Buffer.COPY_DST
      }),
      visibleIds: device.createBuffer({
        id: 'deck-gpu-trace-visible-ids',
        byteLength: data.count * UINT32_BYTE_LENGTH,
        usage: Buffer.STORAGE | Buffer.COPY_SRC
      }),
      rowFlags: device.createBuffer({
        id: 'deck-gpu-trace-row-flags',
        byteLength: data.count * UINT32_BYTE_LENGTH,
        usage: Buffer.STORAGE | Buffer.COPY_SRC
      }),
      cullingCounts: device.createBuffer({
        id: 'deck-gpu-trace-culling-counts',
        byteLength: UINT32_BYTE_LENGTH * 2,
        usage: Buffer.STORAGE | Buffer.COPY_DST | Buffer.COPY_SRC
      }),
      viewUniforms: device.createBuffer({
        id: 'deck-gpu-trace-view-uniforms',
        byteLength: 32,
        usage: Buffer.UNIFORM | Buffer.COPY_DST
      }),
      blockDrawCommands: new DrawCommandBuffer(device, {
        id: 'deck-gpu-trace-block-draw',
        type: 'draw',
        commands: [{vertexCount: 6, instanceCount: 0}]
      })
    };
    this.rebuildGraph();
  }

  setup(_context: EffectContext): void {}

  setTextLayer(textLayer: GPUCulledArrowTextLayer): void {
    this.textLayer = textLayer;
    this.labelStatus = 'Preparing Arrow text renderer';
    this.publishStats();
  }

  setLabelError(error: unknown): void {
    this.labelStatus = error instanceof Error ? error.message : String(error);
    this.publishStats();
  }

  preRender(opts: Parameters<Effect['preRender']>[0]): void {
    const viewport = opts.viewports[0];
    if (!viewport) return;
    const topLeft = viewport.unproject([0, 0]);
    const bottomRight = viewport.unproject([viewport.width, viewport.height]);
    const timeMinimum = Math.min(topLeft[0]!, bottomRight[0]!);
    const timeMaximum = Math.max(topLeft[0]!, bottomRight[0]!);
    const laneMinimum = Math.min(topLeft[1]!, bottomRight[1]!);
    const laneMaximum = Math.max(topLeft[1]!, bottomRight[1]!);
    this.resources.viewUniforms.write(
      new Float32Array([
        timeMinimum,
        timeMaximum,
        laneMinimum,
        laneMaximum,
        (timeMaximum - timeMinimum) / viewport.width,
        (laneMaximum - laneMinimum) / viewport.height,
        MINIMUM_BLOCK_PIXELS,
        0
      ])
    );

    const textLayer = this.textLayer;
    const preparation = textLayer?.getSelectionPreparation();
    const source = preparation?.source ?? null;
    this.labelStatus = preparation?.status ?? this.labelStatus;
    if (source && source.glyphRecords !== this.textSelection?.source.glyphRecords) {
      this.createTextSelection(source);
    }
    textLayer?.setCulledDraw(
      this.textSelection
        ? {
            selectedGlyphRecords: this.textSelection.selectedGlyphRecords,
            drawCommands: this.textSelection.drawCommands
          }
        : null
    );

    const encodeStart = performance.now();
    this.resources.cullingCounts.write(new Uint32Array(2));
    this.compiled?.encode(this.device.commandEncoder, {parameters: undefined});
    this.encodeTimeMilliseconds = performance.now() - encodeStart;
    this.frameIndex++;
    if (this.frameIndex % 30 === 0) void this.sampleStats();
  }

  cleanup(_context: EffectContext): void {
    if (this.isFinalized) return;
    this.isFinalized = true;
    this.compiled?.destroy();
    this.destroyTextSelection();
    this.resources.blockDrawCommands.destroy();
    this.resources.spans.destroy();
    this.resources.visibleIds.destroy();
    this.resources.rowFlags.destroy();
    this.resources.cullingCounts.destroy();
    this.resources.viewUniforms.destroy();
    this.textLayer = null;
  }

  private createTextSelection(source: GPUCulledTextSource): void {
    this.destroyTextSelection();
    const recordByteLength = source.recordWordLength * UINT32_BYTE_LENGTH;
    this.textSelection = {
      source,
      selectedGlyphIds: this.device.createBuffer({
        id: 'deck-gpu-trace-selected-glyph-ids',
        byteLength: Math.max(source.glyphCount * UINT32_BYTE_LENGTH, UINT32_BYTE_LENGTH),
        usage: Buffer.STORAGE | Buffer.COPY_SRC
      }),
      selectedGlyphRecords: this.device.createBuffer({
        id: 'deck-gpu-trace-selected-glyph-records',
        byteLength: Math.max(source.glyphCount * recordByteLength, recordByteLength),
        usage: Buffer.STORAGE | Buffer.VERTEX | Buffer.COPY_SRC
      }),
      drawCommands: new DrawCommandBuffer(this.device, {
        id: 'deck-gpu-trace-label-draw',
        type: 'draw',
        commands: [{vertexCount: 6, instanceCount: 0}]
      })
    };
    this.rebuildGraph();
  }

  private rebuildGraph(): void {
    this.compiled?.destroy();
    const graph = new GPUCommandGraph<void>(this.device, {id: 'deck-gpu-trace-graph'});
    const spans = importBuffer(graph, 'spans', this.resources.spans);
    const visibleIds = importBuffer(graph, 'visible-ids', this.resources.visibleIds);
    const rowFlags = importBuffer(graph, 'row-flags', this.resources.rowFlags);
    const cullingCounts = importBuffer(graph, 'culling-counts', this.resources.cullingCounts);
    const viewUniforms = importBuffer(graph, 'view-uniforms', this.resources.viewUniforms);
    const blockCommands = importBuffer(
      graph,
      'block-draw-commands',
      this.resources.blockDrawCommands.buffer
    );
    const sourceIdsBuffer = graph.createTransientBuffer({
      id: 'source-ids',
      byteLength: this.count * UINT32_BYTE_LENGTH,
      usage: Buffer.STORAGE
    });
    const sourceIds = graph.createDataView(sourceIdsBuffer, {
      format: 'uint32',
      length: this.count
    });
    const rowFlagView = graph.createDataView(rowFlags, {format: 'uint32', length: this.count});
    const visibleIdView = graph.createDataView(visibleIds, {
      format: 'uint32',
      length: this.count
    });
    const blockCount = graph.createDataView(blockCommands, {
      format: 'uint32',
      length: 1,
      byteOffset: this.resources.blockDrawCommands.getInstanceCountByteOffset(0)
    });

    addVisibilityPass(graph, {
      count: this.count,
      spans,
      viewUniforms,
      sourceIds,
      rowFlags: rowFlagView,
      cullingCounts
    });
    graph.add(
      new GPUCompaction({
        id: 'visible-block-compaction',
        input: sourceIds,
        flags: rowFlagView,
        output: visibleIdView,
        count: blockCount
      })
    );

    if (this.textSelection) {
      const {source, selectedGlyphIds, selectedGlyphRecords, drawCommands} = this.textSelection;
      const glyphRecords = importBuffer(graph, 'glyph-records', source.glyphRecords);
      const selectedIds = importBuffer(graph, 'selected-glyph-ids', selectedGlyphIds);
      const selectedRecords = importBuffer(graph, 'selected-glyph-records', selectedGlyphRecords);
      const textCommands = importBuffer(graph, 'text-draw-commands', drawCommands.buffer);
      const glyphRows = graph.createDataView(glyphRecords, {
        format: 'uint32',
        length: source.glyphCount,
        byteOffset: UINT32_BYTE_LENGTH * 2,
        byteStride: source.recordWordLength * UINT32_BYTE_LENGTH
      });
      graph.add(
        new GPUTextSelection({
          id: 'visible-text-selection',
          glyphRows,
          rowFlags: rowFlagView,
          output: graph.createDataView(selectedIds, {
            format: 'uint32',
            length: source.glyphCount
          }),
          count: graph.createDataView(textCommands, {
            format: 'uint32',
            length: 1,
            byteOffset: drawCommands.getInstanceCountByteOffset(0)
          }),
          sourceRecords: graph.createDataView(glyphRecords, {
            format: 'uint32',
            length: source.glyphCount * source.recordWordLength
          }),
          outputRecords: graph.createDataView(selectedRecords, {
            format: 'uint32',
            length: source.glyphCount * source.recordWordLength
          }),
          recordWordLength: source.recordWordLength
        })
      );
    }
    this.compiled = graph.compile();
    this.publishStats();
  }

  private async sampleStats(): Promise<void> {
    if (this.statsReadPending || this.isFinalized) return;
    this.statsReadPending = true;
    const textSelection = this.textSelection;
    try {
      const blockBytes = await this.resources.blockDrawCommands.buffer.readAsync(
        this.resources.blockDrawCommands.getInstanceCountByteOffset(0),
        UINT32_BYTE_LENGTH
      );
      if (this.isFinalized) return;
      this.visibleBlocks = new Uint32Array(blockBytes.buffer, blockBytes.byteOffset, 1)[0]!;
      const cullingCountBytes = await this.resources.cullingCounts.readAsync(
        0,
        UINT32_BYTE_LENGTH * 2
      );
      if (this.isFinalized) return;
      const cullingCounts = new Uint32Array(
        cullingCountBytes.buffer,
        cullingCountBytes.byteOffset,
        2
      );
      this.outsideBlocks = cullingCounts[0]!;
      this.smallBlocks = cullingCounts[1]!;
      if (textSelection) {
        const glyphBytes = await textSelection.drawCommands.buffer.readAsync(
          textSelection.drawCommands.getInstanceCountByteOffset(0),
          UINT32_BYTE_LENGTH
        );
        if (this.textSelection === textSelection) {
          this.visibleGlyphs = new Uint32Array(glyphBytes.buffer, glyphBytes.byteOffset, 1)[0]!;
        }
      }
      if (!this.isFinalized) this.publishStats();
    } catch {
      // Optional diagnostics can become unavailable after device loss or resource teardown.
    } finally {
      this.statsReadPending = false;
    }
  }

  private publishStats(): void {
    const graphStats = this.compiled?.stats;
    this.onStats?.({
      totalBlocks: this.count,
      visibleBlocks: this.visibleBlocks,
      outsideBlocks: this.outsideBlocks,
      smallBlocks: this.smallBlocks,
      totalGlyphs: this.textSelection?.source.glyphCount ?? 0,
      visibleGlyphs: this.visibleGlyphs,
      encodeTimeMilliseconds: this.encodeTimeMilliseconds,
      graphNodeCount: graphStats?.nodeOrder.length ?? 0,
      logicalTransientBytes: graphStats?.logicalTransientBytes ?? 0,
      physicalTransientBytes: graphStats?.physicalTransientBytes ?? 0,
      transientReusePercentage: graphStats?.reusePercentage ?? 0,
      labelStatus: this.labelStatus
    });
  }

  private destroyTextSelection(): void {
    if (!this.textSelection) return;
    this.textSelection.selectedGlyphIds.destroy();
    this.textSelection.selectedGlyphRecords.destroy();
    this.textSelection.drawCommands.destroy();
    this.textSelection = null;
  }
}

function importBuffer<Parameters>(graph: GPUCommandGraph<Parameters>, id: string, buffer: Buffer) {
  return graph.importBuffer({id, byteLength: buffer.byteLength, usage: buffer.usage}, buffer);
}

function addVisibilityPass(
  graph: GPUCommandGraph<void>,
  props: {
    count: number;
    spans: ReturnType<typeof importBuffer>;
    viewUniforms: ReturnType<typeof importBuffer>;
    sourceIds: ReturnType<GPUCommandGraph<void>['createDataView']>;
    rowFlags: ReturnType<GPUCommandGraph<void>['createDataView']>;
    cullingCounts: ReturnType<typeof importBuffer>;
  }
): void {
  const source = /* wgsl */ `
struct TraceSpan { start: f32, duration: f32, lane: u32, group: u32 };
struct ViewUniforms {
  timeMin: f32,
  timeMax: f32,
  laneMin: f32,
  laneMax: f32,
  timeUnitsPerPixel: f32,
  laneUnitsPerPixel: f32,
  minimumBlockPixels: f32,
  padding: f32
};
struct CullingCounts { outside: atomic<u32>, tooSmall: atomic<u32> };
const SPAN_COUNT: u32 = ${props.count}u;
@group(0) @binding(0) var<storage, read> spans: array<TraceSpan>;
@group(0) @binding(1) var<uniform> viewUniforms: ViewUniforms;
@group(0) @binding(2) var<storage, read_write> sourceIds: array<u32>;
@group(0) @binding(3) var<storage, read_write> rowFlags: array<u32>;
@group(0) @binding(4) var<storage, read_write> cullingCounts: CullingCounts;
@compute @workgroup_size(256) fn main(@builtin(global_invocation_id) globalId: vec3<u32>) {
  let rowIndex = globalId.x;
  if (rowIndex >= SPAN_COUNT) { return; }
  let span = spans[rowIndex];
  let timeVisible = span.start + span.duration >= viewUniforms.timeMin &&
    span.start <= viewUniforms.timeMax;
  let lane = f32(span.lane);
  let laneVisible = lane + 1.0 >= viewUniforms.laneMin && lane <= viewUniforms.laneMax;
  let largeEnough = span.duration >=
      viewUniforms.timeUnitsPerPixel * viewUniforms.minimumBlockPixels &&
    1.0 >= viewUniforms.laneUnitsPerPixel * viewUniforms.minimumBlockPixels;
  let insideView = timeVisible && laneVisible;
  if (!insideView) {
    atomicAdd(&cullingCounts.outside, 1u);
  } else if (!largeEnough) {
    atomicAdd(&cullingCounts.tooSmall, 1u);
  }
  sourceIds[rowIndex] = rowIndex;
  rowFlags[rowIndex] = select(0u, 1u, insideView && largeEnough);
}`;
  graph.addComputePass({
    id: 'trace-visibility',
    resources: [
      {buffer: props.spans, usage: 'storage-read'},
      {buffer: props.viewUniforms, usage: 'uniform'},
      {buffer: props.sourceIds, usage: 'storage-write'},
      {buffer: props.rowFlags, usage: 'storage-write'},
      {buffer: props.cullingCounts, usage: 'storage-write'}
    ],
    compile: ({device}) => {
      const computation = new Computation(device, {
        id: 'trace-visibility',
        source,
        shaderLayout: {
          bindings: [
            {name: 'spans', type: 'storage', group: 0, location: 0},
            {name: 'viewUniforms', type: 'uniform', group: 0, location: 1},
            {name: 'sourceIds', type: 'storage', group: 0, location: 2},
            {name: 'rowFlags', type: 'storage', group: 0, location: 3},
            {name: 'cullingCounts', type: 'storage', group: 0, location: 4}
          ]
        }
      });
      return {
        encode: ({computePass, getBuffer}) => {
          computation.setBindings({
            spans: getBuffer(props.spans),
            viewUniforms: getBuffer(props.viewUniforms),
            sourceIds: getBuffer(props.sourceIds),
            rowFlags: getBuffer(props.rowFlags),
            cullingCounts: getBuffer(props.cullingCounts)
          });
          computation.dispatch(computePass, Math.ceil(props.count / 256));
        },
        destroy: () => computation.destroy()
      };
    }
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
  id: 'deck/gpu-culled-trace',
  mobileMode: 'reduced',
  mobileProfile: 'large-data',
  requirements: {backends: ['webgpu']}
} satisfies ExampleSupportDefinition;

export default exampleSupport;
```

## trace-data.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {makeArrowFixedSizeListVector} from '@luma.gl/arrow';
import * as arrow from 'apache-arrow';
import {
  makeTraceGroups,
  TRACE_GROUPS,
  TRACE_SPAN_RECORD_WORD_LENGTH,
  type TraceGroupName
} from '../../experimental/gpu-trace-viewer/trace-data';

export type DeckTraceData = {
  count: number;
  spans: Uint32Array;
  textTable: arrow.Table;
  names: string[];
};

/** Builds one globally indexed span table shared by blocks, labels, and picking. */
export function makeDeckTraceData(count: number): DeckTraceData {
  const groups = makeTraceGroups(count);
  const spans = new Uint32Array(count * 4);
  const positions = new Float32Array(count * 2);
  const clipRects = new Float32Array(count * 4);
  const names = new Array<string>(count);
  const spanFloats = new Float32Array(spans.buffer);
  let rowIndex = 0;

  for (const group of groups) {
    const groupFloats = new Float32Array(
      group.data.buffer,
      group.data.byteOffset,
      group.data.length
    );
    for (let groupRowIndex = 0; groupRowIndex < group.count; groupRowIndex++, rowIndex++) {
      const sourceWordOffset = groupRowIndex * TRACE_SPAN_RECORD_WORD_LENGTH;
      const destinationWordOffset = rowIndex * 4;
      const start = groupFloats[sourceWordOffset]!;
      const duration = groupFloats[sourceWordOffset + 1]!;
      const lane = group.data[sourceWordOffset + 2]!;
      spanFloats[destinationWordOffset] = start;
      spanFloats[destinationWordOffset + 1] = duration;
      spans[destinationWordOffset + 2] = lane;
      spans[destinationWordOffset + 3] = group.groupIndex;
      positions[rowIndex * 2] = start;
      positions[rowIndex * 2 + 1] = lane + 0.5;
      clipRects[destinationWordOffset] = 0;
      clipRects[destinationWordOffset + 1] = -0.5;
      clipRects[destinationWordOffset + 2] = duration;
      clipRects[destinationWordOffset + 3] = 1;
      names[rowIndex] = makeTraceName(group.name, rowIndex);
    }
  }

  return {
    count,
    spans,
    names,
    textTable: new arrow.Table({
      positions: makeArrowFixedSizeListVector(new arrow.Float32(), 2, positions),
      texts: arrow.vectorFromArray(names, new arrow.Utf8()),
      clipRects: makeArrowFixedSizeListVector(new arrow.Float32(), 4, clipRects)
    })
  };
}

export function getTraceRow(
  data: DeckTraceData,
  rowIndex: number
): {
  name: string;
  group: TraceGroupName;
  start: number;
  duration: number;
  lane: number;
} | null {
  if (rowIndex < 0 || rowIndex >= data.count) return null;
  const wordOffset = rowIndex * 4;
  const floats = new Float32Array(data.spans.buffer, data.spans.byteOffset, data.spans.length);
  return {
    name: data.names[rowIndex]!,
    group: TRACE_GROUPS[data.spans[wordOffset + 3]!]!,
    start: floats[wordOffset]!,
    duration: floats[wordOffset + 1]!,
    lane: data.spans[wordOffset + 2]!
  };
}

function makeTraceName(group: TraceGroupName, rowIndex: number): string {
  const prefix = group === 'compute' ? 'μtask' : group === 'network' ? 'café' : 'parse';
  return `${group} ${prefix}-${String(rowIndex).padStart(6, '0')}`;
}
```

## vite.config.ts

```ts
export {default} from '../vite.config';
```
