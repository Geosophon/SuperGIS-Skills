# v10-experimental/scene-buffers

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/scene-buffers/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <!-- luma-example-support -->
  <meta name="luma-example-id" content="deck/scene-buffers" />
  <meta name="luma-example-backends" content="webgpu" />
  <meta name="luma-example-mobile" content="full" />
  <meta name="luma-example-mobile-profile" content="standard" />
  <script type="module" data-luma-example-support-bootstrap>
    import {installStandaloneExampleSupport} from '../shared/example-support.ts';
    const exampleSupport = await installStandaloneExampleSupport();
    if (!exampleSupport.supported) {
      document.querySelectorAll('script[type="module"]:not([data-luma-example-support-bootstrap])').forEach(script => script.remove());
    }
  </script>
  <!-- /luma-example-support -->
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <link rel="icon" href="data:," />
  <link rel="stylesheet" href="./style.css" />
  <title>Riverfront Selection Outline · luma.gl</title>
</head>
<body>
  <div id="scene" aria-label="Interactive Riverfront Selection Outline"></div>
  <aside class="luma-example-infobox luma-example-infobox--overlay">
    <p class="eyebrow">luma.gl + deck.gl</p><h1>Riverfront Selection Outline</h1>
    <section class="control-card"><h2>Scene</h2>
      <label>Renderer<select id="backend" aria-label="Renderer"><option value="webgpu">WebGPU</option></select></label>
      <label>View<select id="mode"><option value="scene">Final image</option><option value="normals">Surface normals</option><option value="depth">Depth</option><option value="selection">Selected building</option><option value="previous">Previous frame</option></select></label>
      <label class="toggle"><input id="glass" type="checkbox" checked /> Glass pavilion</label>
    </section>
    <section class="control-card"><h2>Light and edges</h2>
      <label class="toggle"><input id="bloom" type="checkbox" checked /> Bloom</label>
      <label>Glow strength<input id="strength" type="range" min="0" max="2" step="0.05" value="0.5" /></label>
      <label class="toggle"><input id="edges" type="checkbox" /> Surface edges</label>
      <label class="toggle"><input id="selection" type="checkbox" checked /> Selection outline</label>
    </section>
    <section class="control-card"><h2>History</h2>
      <button id="reset-history" type="button">Reset previous frame</button>
      <p class="hint">Previous frame shows the last rendered view. Move the camera to compare.</p>
    </section>
    <output id="selected" class="selection" aria-live="polite">East 4.1</output>
    <p class="hint" id="status">Click a building to highlight it.<br />Drag to move · Scroll to zoom<br />Shift + drag to orbit · WebGPU</p>
  </aside>
  <script type="module" src="./main.ts"></script>
</body>
</html>
```

## app.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors
import {Deck, MapView} from '@deck.gl/core';
import {SceneBufferEffect} from '@deck.gl-community/gpu-layers';
import {CITY_ORIGIN, makeCityFeatures, type CityFeature} from '../river-district-data';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {RIVERFRONT_VIEW_LIMITS} from '../riverfront-view';
import {RiverDistrictLayer} from '../river-district-layer';
import {BufferPreviewEffect, type BufferPreviewMode} from './buffer-preview-effect';

export function createBufferScene(parent: HTMLDivElement, options: DeckExampleDeviceOptions = {}) {
  const features = makeCityFeatures();
  const context = features.filter(feature => feature.kind !== 'building');
  const buildings = features.filter(feature => feature.kind === 'building');
  const lights: CityFeature[] = buildings.map((feature, index) => ({
    name: `${feature.name} beacon`,
    kind: 'building',
    center: [feature.center[0], feature.center[1], feature.size[2] + 1],
    size: [6, 6, 5],
    color: index % 2 ? [6, 1.8, 0.3] : [0.3, 3, 6]
  }));
  const glass: CityFeature[] = [
    {
      name: 'Glass pavilion',
      kind: 'building',
      center: [315, 125, 0],
      size: [90, 90, 125],
      color: [0.12, 0.8, 1]
    }
  ];
  let selected = 'East 4.1';
  let showGlass = true;
  const capture = new SceneBufferEffect({
    history: true,
    selection: true,
    getLayerOptions: layer => ({
      mode: layer.id === 'glass' ? 'transparent' : 'opaque',
      surfaceBuffer: layer.id !== 'glass',
      selected: layer.id === 'selected'
    })
  });
  const preview = new BufferPreviewEffect(capture);
  let resolveReady: () => void;
  let rejectReady: (error: Error) => void;
  const ready = new Promise<void>((resolve, reject) => {
    resolveReady = resolve;
    rejectReady = reject;
  });
  const diagnostics = {frames: 0, error: '', selected, finalized: false};
  const deviceProps = getDeckExampleProps(options);
  const deck = new Deck({
    parent,
    ...deviceProps,
    deviceProps: {...deviceProps.deviceProps, createCanvasContext: {alphaMode: 'opaque'}},
    views: new MapView({id: 'main', controller: true}),
    initialViewState: {
      ...RIVERFRONT_VIEW_LIMITS,
      longitude: CITY_ORIGIN[0],
      latitude: CITY_ORIGIN[1],
      zoom: 15.6,
      pitch: 52,
      bearing: -28
    },
    effects: [capture, preview],
    layers: [],
    onLoad: () => {
      updateLayers();
      resolveReady();
    },
    onAfterRender: () => {
      diagnostics.frames++;
    },
    onError: error => {
      diagnostics.error ||= error.message;
      rejectReady(error);
    },
    onClick: info => {
      if (
        info.object?.kind === 'building' &&
        !info.object.name.includes('beacon') &&
        info.object.name !== 'Glass pavilion'
      ) {
        selected = info.object.name;
        diagnostics.selected = selected;
        updateLayers();
        parent.dispatchEvent(new Event('buffer-selection'));
      }
    },
    getTooltip: info => info.object?.name || null
  });
  function updateLayers() {
    const coordinates = {
      coordinateSystem: 'meter-offsets',
      coordinateOrigin: CITY_ORIGIN,
      roughness: 0.7
    };
    const selectedFeatures = buildings.filter(feature => feature.name === selected);
    const otherBuildings = buildings.filter(feature => feature.name !== selected);
    deck.setProps({
      layers: [
        new RiverDistrictLayer({
          id: 'context',
          features: context,
          data: context,
          pickable: true,
          ...coordinates
        }),
        new RiverDistrictLayer({
          id: 'buildings',
          features: otherBuildings,
          data: otherBuildings,
          pickable: true,
          ...coordinates
        }),
        new RiverDistrictLayer({
          id: 'selected',
          features: selectedFeatures,
          data: selectedFeatures,
          pickable: true,
          ...coordinates
        }),
        new RiverDistrictLayer({id: 'lights', features: lights, data: lights, ...coordinates}),
        new RiverDistrictLayer({
          id: 'glass',
          features: glass,
          data: glass,
          opacity: 0.35,
          visible: showGlass,
          pickable: true,
          parameters: {
            blend: true,
            blendColorOperation: 'add',
            blendAlphaOperation: 'add',
            blendColorSrcFactor: 'src-alpha',
            blendColorDstFactor: 'one-minus-src-alpha',
            blendAlphaSrcFactor: 'one',
            blendAlphaDstFactor: 'one-minus-src-alpha',
            depthWriteEnabled: false
          },
          ...coordinates
        })
      ]
    });
  }
  return {
    deck,
    capture,
    preview,
    ready,
    diagnostics,
    buildings,
    setMode(mode: BufferPreviewMode) {
      preview.mode = mode;
      deck.redraw('scene-buffer controls');
    },
    setBloom(value: boolean) {
      preview.bloom = value;
      deck.redraw('scene-buffer controls');
    },
    setEdges(value: boolean) {
      preview.edges = value;
      deck.redraw('scene-buffer controls');
    },
    setSelection(value: boolean) {
      preview.selection = value;
      deck.redraw('scene-buffer controls');
    },
    setStrength(value: number) {
      preview.strength = value;
      deck.redraw('scene-buffer controls');
    },
    setGlass(value: boolean) {
      showGlass = value;
      updateLayers();
    },
    resetHistory() {
      capture.resetHistory();
      deck.redraw('scene-buffer controls');
    },
    finalize() {
      if (diagnostics.finalized) return;
      diagnostics.finalized = true;
      deck.finalize();
    }
  };
}
```

## buffer-preview-effect.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors
import type {Effect, EffectContext, PostRenderOptions, PreRenderOptions} from '@deck.gl/core';
import type {Framebuffer} from '@luma.gl/core';
import {
  createBloomCompositeShaderPass,
  createOutlineCompositeShaderPass,
  selectionOutline,
  toneMapping
} from '@luma.gl/effects';
import {ShaderPassEffect, type SceneBufferEffect} from '@deck.gl-community/gpu-layers';
import type {ShaderPass} from '@luma.gl/shadertools';

export type BufferPreviewMode = 'scene' | 'normals' | 'depth' | 'selection' | 'previous';
/** Example-owned final composite. The fixture explicitly includes all its scene layers in capture. */
export class BufferPreviewEffect implements Effect {
  readonly id = 'buffer-preview';
  readonly props = {};
  readonly useInPicking = false;
  mode: BufferPreviewMode = 'scene';
  bloom = true;
  edges = false;
  selection = true;
  strength = 0.5;
  private renderer?: ShaderPassEffect;
  private debugRenderer?: ShaderPassEffect;
  constructor(readonly capture: SceneBufferEffect) {}
  setup(context: EffectContext): void {
    this.renderer = new ShaderPassEffect({
      id: this.id,
      colorFormat: 'rgba16float',
      flipY: true,
      shaderPasses: [
        createBloomCompositeShaderPass({
          quality: 'medium',
          radius: 6,
          threshold: 1.1,
          intensity: 0.5,
          downsample: 'render'
        }),
        createOutlineCompositeShaderPass({normalSource: 'normal-texture'}),
        selectionOutline,
        toneMapping
      ]
    });
    this.debugRenderer = new ShaderPassEffect({
      id: this.id,
      colorFormat: 'rgba16float',
      flipY: true,
      shaderPasses: [bufferPreview]
    });
    this.renderer.setup(context);
    this.debugRenderer.setup(context);
  }
  preRender(_options: PreRenderOptions): void {}
  postRender(options: PostRenderOptions): Framebuffer {
    const frame = this.capture.getFrame('main');
    if (!frame || !this.renderer || !this.debugRenderer) return options.inputBuffer;
    const buffer = this.mode === 'previous' ? frame.previousBuffer || frame.buffer : frame.buffer;
    const sourceTexture = buffer.colorTexture;
    const renderer =
      this.mode === 'scene' || this.mode === 'previous' ? this.renderer : this.debugRenderer;
    return renderer.render(options, {
      sourceTexture,
      bindings: {
        depthTexture: buffer.depthTexture,
        normalTexture: buffer.normalRoughnessTexture,
        selectionTexture: buffer.getExtraColorTexture('selection')
      },
      uniforms: {
        bloomComposite: {intensity: this.bloom ? this.strength : 0},
        screenSpaceOutline: {
          color: [0.02, 0.04, 0.08, this.edges ? 0.8 : 0],
          thickness: 1.4,
          depthThreshold: 0.003,
          normalThreshold: 0.18
        },
        selectionOutline: {thickness: this.selection ? 2 : 0},
        toneMapping: {exposure: 1.25},
        bufferPreview: {mode: this.mode === 'normals' ? 1 : this.mode === 'depth' ? 2 : 3}
      }
    });
  }
  cleanup(): void {
    this.renderer?.cleanup();
    this.debugRenderer?.cleanup();
    this.renderer = undefined;
    this.debugRenderer = undefined;
  }
}
const bufferPreview = {
  name: 'bufferPreview',
  source: /* wgsl */ `
struct bufferPreviewUniforms { mode: i32, };
@group(0) @binding(auto) var<uniform> bufferPreview: bufferPreviewUniforms;
@group(0) @binding(auto) var depthTexture: texture_depth_2d;
@group(0) @binding(auto) var normalTexture: texture_2d<f32>;
@group(0) @binding(auto) var selectionTexture: texture_2d<f32>;
fn bufferPreview_sampleColor(sourceTexture: texture_2d<f32>, sourceTextureSampler: sampler,
  sourceSize: vec2<f32>, texCoord: vec2<f32>) -> vec4<f32> {
  let dimensions = vec2<i32>(textureDimensions(depthTexture));
  let coordinate = clamp(vec2<i32>(texCoord * vec2<f32>(dimensions)), vec2<i32>(0), dimensions - vec2<i32>(1));
  let depth = textureLoad(depthTexture, coordinate, 0);
  if (bufferPreview.mode == 1) {
    if (depth >= 1.0) { return vec4<f32>(0.02, 0.04, 0.06, 1.0); }
    return vec4<f32>(textureLoad(normalTexture, coordinate, 0).rgb, 1.0);
  }
  if (bufferPreview.mode == 2) { return vec4<f32>(vec3<f32>(1.0 - pow(depth, 30.0)), 1.0); }
  return vec4<f32>(vec3<f32>(textureLoad(selectionTexture, coordinate, 0).r), 1.0);
}
`,
  bindingLayout: [
    {name: 'depthTexture', group: 0},
    {name: 'normalTexture', group: 0},
    {name: 'selectionTexture', group: 0}
  ],
  uniformTypes: {mode: 'i32'},
  defaultUniforms: {mode: 1},
  passes: [{sampler: true}]
} as const satisfies ShaderPass;
```

## main.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors
import {createBufferScene} from './app';
declare global {
  interface Window {
    bufferScene: ReturnType<typeof createBufferScene>;
  }
}
const parent = document.querySelector<HTMLDivElement>('#scene')!;
const scene = createBufferScene(parent);
window.bufferScene = scene;
const mode = document.querySelector<HTMLSelectElement>('#mode')!;
mode.addEventListener('change', () => {
  const value = mode.value;
  if (
    value === 'scene' ||
    value === 'normals' ||
    value === 'depth' ||
    value === 'selection' ||
    value === 'previous'
  )
    scene.setMode(value);
});
for (const [id, update] of [
  ['bloom', scene.setBloom],
  ['edges', scene.setEdges],
  ['selection', scene.setSelection],
  ['glass', scene.setGlass]
] as const) {
  const input = document.querySelector<HTMLInputElement>(`#${id}`)!;
  input.addEventListener('change', () => update(input.checked));
}
const strength = document.querySelector<HTMLInputElement>('#strength')!;
strength.addEventListener('input', () => scene.setStrength(Number(strength.value)));
document.querySelector('#reset-history')!.addEventListener('click', () => scene.resetHistory());
parent.addEventListener('buffer-selection', () => {
  document.querySelector('#selected')!.textContent = scene.diagnostics.selected;
});
scene.ready
  .then(() => {
    document.body.dataset['ready'] = 'true';
  })
  .catch(error => {
    document.querySelector('#status')!.textContent = error.message;
  });
window.addEventListener('pagehide', () => scene.finalize());
```

## mobile-support.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors
import type {ExampleSupportDefinition} from '../shared/example-support';
const exampleSupport = {
  id: 'deck/scene-buffers',
  mobileMode: 'full',
  mobileProfile: 'standard',
  requirements: {backends: ['webgpu']}
} satisfies ExampleSupportDefinition;
export default exampleSupport;
```

## vite.config.ts

```ts
export {default} from '../vite.config';
```
