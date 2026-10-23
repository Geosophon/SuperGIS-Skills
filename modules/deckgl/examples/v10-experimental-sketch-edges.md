# v10-experimental/sketch-edges

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/sketch-edges/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8" /><link rel="icon" href="data:," /><meta name="viewport" content="width=device-width, initial-scale=1" /><title>Riverfront outlines · luma.gl</title>
<link rel="stylesheet" href="./style.css" /></head>
<body><div id="scene" aria-label="Interactive architectural sketch"></div><aside class="luma-example-infobox luma-example-infobox--overlay"><p class="eyebrow">luma.gl + deck.gl</p><h1>Riverfront outlines</h1>
<section class="control-card"><h2>Scene</h2><label>Renderer<select id="backend"><option value="webgpu">WebGPU</option><option value="webgl">WebGL2</option></select></label><label>Ground<select id="ground"><option value="light">Light streets</option><option value="dark">Dark streets</option></select></label><label class="toggle"><input id="fills" type="checkbox" /> Building faces</label><label class="toggle"><input id="context" type="checkbox" checked /> Surroundings</label><label class="toggle"><input id="edges" type="checkbox" checked /> Edges</label></section>
<section class="control-card"><h2>Edges</h2><label>Geometry<select id="edge-mode"><option value="architectural">Architectural</option><option value="triangles">Triangle mesh</option></select></label><label>Crease angle<input id="angle" type="range" min="0" max="120" step="1" value="30" /></label></section>
<section class="control-card"><h2>Stroke</h2><label>Style<select id="style"><option value="sketch">Charcoal</option><option value="solid">Solid</option></select></label><label>Width<input id="width" type="range" min="1" max="6" step="0.1" value="3.1" /></label><label>Wobble<input id="jitter" type="range" min="0" max="3" step="0.05" value="0.65" /></label><label>Grain<input id="grain" type="range" min="0" max="0.9" step="0.05" value="0.9" /></label><label>Extension<input id="extension" type="range" min="0" max="15" step="1" value="5" /></label></section>
<output id="edge-count" aria-live="polite"></output><p class="hint" id="status">Drag to move · Scroll to zoom<br />Shift + drag to orbit · Click to inspect</p></aside><script type="module" src="./main.ts"></script></body></html>
```

## app.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {Deck, MapView} from '@deck.gl/core';
import {SketchEdgeLayer} from '@deck.gl-community/gpu-layers';
import type {Buffer} from '@luma.gl/core';
import type {MakeEdgeGeometryOptions} from '@luma.gl/engine';
import {makeCityFeatures, type CityFeature} from '../river-district-data';
import type {SketchStrokeProps} from '@luma.gl/shadertools';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {RIVERFRONT_VIEW_LIMITS} from '../riverfront-view';
import {BuildingMeshLayer} from './building-layer';
import {makeBuildings, makeEdges, ORIGIN} from './building-data';

type GroundTone = 'light' | 'dark';

export function createSketchScene(parent: HTMLDivElement, options: DeckExampleDeviceOptions = {}) {
  const features = makeBuildings().map(feature => {
    const tone = (feature.color[0] + feature.color[1] + feature.color[2]) / 3;
    return {...feature, color: [tone * 0.96, tone * 0.94, tone * 0.9] as [number, number, number]};
  });
  const districtFeatures = makeCityFeatures().filter(feature => feature.kind !== 'building');
  let groundTone: GroundTone = 'light';
  let surroundings = makeSurroundings(groundTone);
  let edgeOptions: MakeEdgeGeometryOptions = {angleThreshold: 30};
  let edgeData = makeEdges(features, edgeOptions);
  let resolveReady: () => void;
  let rejectReady: (error: Error) => void;
  const ready = new Promise<void>((resolve, reject) => {
    resolveReady = resolve;
    rejectReady = reject;
  });
  const diagnostics = {
    frames: 0,
    backend: '',
    error: '',
    selected: '',
    finalized: false,
    edgeCount: edgeData.length / 8
  };
  let segments: Buffer | null = null;
  let style: SketchStrokeProps = {
    width: 3.1,
    jitter: 0.65,
    grain: 0.9,
    variation: 0.45,
    extension: 5
  };
  let edgesVisible = true;
  let fillsVisible = false;
  let contextVisible = true;
  const deck = new Deck({
    parent,
    ...getDeckExampleProps(options),
    views: new MapView({controller: true}),
    initialViewState: {
      ...RIVERFRONT_VIEW_LIMITS,
      longitude: ORIGIN[0],
      latitude: ORIGIN[1],
      zoom: 15.6,
      pitch: 52,
      bearing: -28
    },
    layers: [],
    onDeviceInitialized: device => {
      diagnostics.backend = device.type;
      segments = device.createBuffer({id: 'building-edges', data: edgeData});
    },
    onLoad: () => {
      updateLayers();
      resolveReady();
    },
    onAfterRender: () => {
      diagnostics.frames++;
    },
    onError: error => {
      diagnostics.error = error.message;
      rejectReady(error);
    },
    onClick: info => {
      diagnostics.selected = info.object?.name || '';
    },
    getTooltip: info => info.object?.name || null
  });
  function updateLayers() {
    deck.setProps({
      layers: [
        new BuildingMeshLayer({
          id: 'surroundings',
          features: surroundings,
          data: surroundings,
          visible: contextVisible,
          coordinateSystem: 'meter-offsets',
          coordinateOrigin: ORIGIN
        }),
        new BuildingMeshLayer({
          id: 'buildings',
          features,
          data: features,
          pickable: true,
          opacity: 0.34,
          visible: fillsVisible,
          coordinateSystem: 'meter-offsets',
          coordinateOrigin: ORIGIN
        }),
        edgesVisible &&
          segments &&
          new SketchEdgeLayer({
            id: 'sketch-edges',
            segments,
            segmentCount: edgeData.length / 8,
            data: features,
            color: [48, 44, 40, 255],
            style,
            visible: edgesVisible,
            coordinateOrigin: ORIGIN,
            pickable: true
          })
      ]
    });
  }
  return {
    deck,
    features,
    diagnostics,
    ready,
    get segments() {
      return segments;
    },
    setStyle(next: SketchStrokeProps) {
      style = {...style, ...next};
      updateLayers();
    },
    setEdgeOptions(next: MakeEdgeGeometryOptions) {
      edgeOptions = {...edgeOptions, ...next};
      if (!segments) return;
      edgeData = makeEdges(features, edgeOptions);
      diagnostics.edgeCount = edgeData.length / 8;
      const previous = segments;
      segments = previous.device.createBuffer({id: 'building-edges', data: edgeData});
      updateLayers();
      previous.destroy();
    },
    setContextVisible(visible: boolean) {
      contextVisible = visible;
      updateLayers();
    },
    setGroundTone(nextGroundTone: GroundTone) {
      if (groundTone === nextGroundTone) return;
      groundTone = nextGroundTone;
      surroundings = makeSurroundings(groundTone);
      updateLayers();
    },
    setEdgesVisible(visible: boolean) {
      edgesVisible = visible;
      updateLayers();
    },
    setFillsVisible(visible: boolean) {
      fillsVisible = visible;
      updateLayers();
    },
    rebuildLayers() {
      updateLayers();
    },
    finalize() {
      if (diagnostics.finalized) return;
      diagnostics.finalized = true;
      deck.finalize();
      segments?.destroy();
      segments = null;
    }
  };

  function makeSurroundings(tone: GroundTone): CityFeature[] {
    const groundColor: [number, number, number] =
      tone === 'light' ? [0.78, 0.77, 0.73] : [0.17, 0.23, 0.27];
    return districtFeatures.map(feature =>
      feature.kind === 'ground' ? {...feature, color: groundColor} : feature
    );
  }
}
```

## building-data.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

export {makeBuildings, makeEdges, ORIGIN, type BuildingFeature} from '../river-district-edges';
```

## building-layer.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {
  Layer,
  picking,
  project32,
  type LayerContext,
  type LayerProps,
  type PickingInfo,
  type UpdateParameters
} from '@deck.gl/core';
import type {Buffer, RenderPass} from '@luma.gl/core';
import {Model} from '@luma.gl/engine';
import {makeCityMesh, type CityFeature} from '../river-district-data';

type BuildingMeshLayerProps = LayerProps & {features: readonly CityFeature[]};

/** Example-owned mesh adapter; Deck supplies projection, picking uniforms, and the render pass. */
export class BuildingMeshLayer extends Layer<BuildingMeshLayerProps> {
  static override layerName = 'BuildingMeshLayer';
  declare state: {model?: Model; vertices?: Buffer};

  override getAttributeManager() {
    return null;
  }
  override initializeState(): void {}

  override updateState({props, oldProps}: UpdateParameters<this>): void {
    if (this.state.model && props.features === oldProps.features) return;
    this.destroyMesh();
    const mesh = makeCityMesh(props.features);
    const vertices = this.context.device.createBuffer({data: mesh});
    try {
      const model = new Model(this.context.device, {
        ...this.getShaders({
          source: SOURCE,
          vs: VERTEX_SHADER,
          fs: FRAGMENT_SHADER,
          modules: [project32, picking]
        }),
        id: `${this.id}-mesh`,
        topology: 'triangle-list',
        vertexCount: mesh.length / 10,
        bufferLayout: [
          {
            name: 'vertices',
            byteStride: 40,
            attributes: [
              {attribute: 'position', format: 'float32x3', byteOffset: 0},
              {attribute: 'normal', format: 'float32x3', byteOffset: 12},
              {attribute: 'color', format: 'float32x3', byteOffset: 24},
              {attribute: 'featureIndex', format: 'float32', byteOffset: 36}
            ]
          }
        ],
        attributes: {vertices},
        parameters: {depthCompare: 'less-equal', depthWriteEnabled: true, cullMode: 'none'}
      });
      this.setState({model, vertices});
    } catch (error) {
      vertices.destroy();
      throw error;
    }
  }

  override getModels(): Model[] {
    return this.state.model ? [this.state.model] : [];
  }
  override draw({renderPass}: {renderPass: RenderPass}): void {
    this.state.model?.draw(renderPass);
  }
  override getPickingInfo({info}: {info: PickingInfo}): PickingInfo {
    info.object = this.props.features[info.index];
    return info;
  }
  override finalizeState(context: LayerContext): void {
    this.destroyMesh();
    super.finalizeState(context);
  }
  private destroyMesh(): void {
    this.state.model?.destroy();
    this.state.vertices?.destroy();
    this.setState({model: undefined, vertices: undefined});
  }
}

const SOURCE = /* wgsl */ `
struct CityVertex {
  @builtin(position) position: vec4<f32>,
  @location(0) color: vec3<f32>,
  @location(1) @interpolate(flat) pickingColor: vec3<f32>,
  @location(2) worldPosition: vec3<f32>,
};
@vertex fn vertexMain(
  @location(0) position: vec3<f32>, @location(1) normal: vec3<f32>,
  @location(2) color: vec3<f32>, @location(3) featureIndex: f32
) -> CityVertex {
  var output: CityVertex;
  output.position = project_position_to_clipspace(position, vec3<f32>(0.0), vec3<f32>(0.0));
  output.color = color * (0.45 + 0.55 * max(dot(normal, normalize(vec3<f32>(-0.5, -0.3, 0.8))), 0.0));
  output.pickingColor = picking_getPickingColorFromIndex(u32(featureIndex));
  output.worldPosition = position;
  return output;
}
fn buildingMottleNoise(coordinate: vec2<f32>) -> f32 {
  let cell = floor(coordinate);
  var fraction = fract(coordinate);
  fraction = fraction * fraction * (vec2<f32>(3.0) - 2.0 * fraction);
  let first = fract(sin(dot(cell, vec2<f32>(127.1, 311.7))) * 43758.5453);
  let second = fract(sin(dot(cell + vec2<f32>(1.0, 0.0), vec2<f32>(127.1, 311.7))) * 43758.5453);
  let third = fract(sin(dot(cell + vec2<f32>(0.0, 1.0), vec2<f32>(127.1, 311.7))) * 43758.5453);
  let fourth = fract(sin(dot(cell + vec2<f32>(1.0, 1.0), vec2<f32>(127.1, 311.7))) * 43758.5453);
  return mix(mix(first, second, fraction.x), mix(third, fourth, fraction.x), fraction.y);
}
@fragment fn fragmentMain(input: CityVertex) -> @location(0) vec4<f32> {
  if (picking.isActive > 0.5) {
    if (picking_isColorZero(input.pickingColor)) { discard; }
    return vec4<f32>(input.pickingColor, 1.0);
  }
  let mottle = buildingMottleNoise(input.worldPosition.xy * 0.12) * 0.55 +
    buildingMottleNoise(input.worldPosition.xz * 0.12) * 0.25 +
    buildingMottleNoise(input.worldPosition.yz * 0.12) * 0.2;
  var color = input.color * (0.84 + mottle * 0.22);
  if (picking.isHighlightActive > 0.5 && distance(input.pickingColor, picking_normalizeColor(picking.highlightedObjectColor)) < 0.00001) {
    color = mix(color, picking.highlightColor.rgb, picking.highlightColor.a);
  }
  return vec4<f32>(color, layer.opacity);
}
`;

const VERTEX_SHADER = /* glsl */ `#version 300 es
in vec3 position;
in vec3 normal;
in vec3 color;
in float featureIndex;
out vec4 vertexColor;
out vec3 worldPosition;
void main() {
  geometry.worldPosition = position;
  geometry.pickingColor = picking_getPickingColorFromIndex(featureIndex);
  gl_Position = project_position_to_clipspace(position, vec3(0.0), vec3(0.0));
  DECKGL_FILTER_GL_POSITION(gl_Position, geometry);
  worldPosition = position;
  float light = 0.45 + 0.55 * max(dot(normal, normalize(vec3(-0.5, -0.3, 0.8))), 0.0);
  vertexColor = vec4(color * light, layer.opacity);
  DECKGL_FILTER_COLOR(vertexColor, geometry);
}
`;
const FRAGMENT_SHADER = /* glsl */ `#version 300 es
precision highp float;
in vec4 vertexColor;
in vec3 worldPosition;
out vec4 fragColor;
float buildingMottleNoise(vec2 coordinate) {
  vec2 cell = floor(coordinate);
  vec2 fraction = fract(coordinate);
  fraction = fraction * fraction * (3.0 - 2.0 * fraction);
  float first = fract(sin(dot(cell, vec2(127.1, 311.7))) * 43758.5453);
  float second = fract(sin(dot(cell + vec2(1.0, 0.0), vec2(127.1, 311.7))) * 43758.5453);
  float third = fract(sin(dot(cell + vec2(0.0, 1.0), vec2(127.1, 311.7))) * 43758.5453);
  float fourth = fract(sin(dot(cell + vec2(1.0, 1.0), vec2(127.1, 311.7))) * 43758.5453);
  return mix(mix(first, second, fraction.x), mix(third, fourth, fraction.x), fraction.y);
}
void main() {
  float mottle = buildingMottleNoise(worldPosition.xy * 0.12) * 0.55 +
    buildingMottleNoise(worldPosition.xz * 0.12) * 0.25 +
    buildingMottleNoise(worldPosition.yz * 0.12) * 0.2;
  fragColor = vec4(vertexColor.rgb * (0.84 + mottle * 0.22), vertexColor.a);
  DECKGL_FILTER_COLOR(fragColor, geometry);
}
`;
```

## main.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors
import {createSketchScene} from './app';
import {resolveDeckExampleDeviceType} from '../deck-example-device';

declare global {
  interface Window {
    sketchScene: ReturnType<typeof createSketchScene>;
  }
}
const parent = document.querySelector<HTMLDivElement>('#scene')!;
const backend = document.querySelector<HTMLSelectElement>('#backend')!;
const deviceType = await resolveDeckExampleDeviceType(
  new URLSearchParams(location.search).get('backend')
);
backend.value = deviceType;
const scene = createSketchScene(parent, {
  deviceType
});
window.sketchScene = scene;
backend.addEventListener('change', () => {
  location.search = `?backend=${backend.value}`;
});
const style = document.querySelector<HTMLSelectElement>('#style')!;
style.addEventListener('change', () => {
  scene.setStyle({sketch: style.value === 'sketch' ? 1 : 0});
});
for (const property of ['width', 'jitter', 'grain', 'extension'] as const) {
  const input = document.querySelector<HTMLInputElement>(`#${property}`)!;
  input.addEventListener('input', () => scene.setStyle({[property]: Number(input.value)}));
}
const edges = document.querySelector<HTMLInputElement>('#edges')!;
edges.addEventListener('change', () => scene.setEdgesVisible(edges.checked));
const fills = document.querySelector<HTMLInputElement>('#fills')!;
fills.addEventListener('change', () => scene.setFillsVisible(fills.checked));
const context = document.querySelector<HTMLInputElement>('#context')!;
context.addEventListener('change', () => scene.setContextVisible(context.checked));
const ground = document.querySelector<HTMLSelectElement>('#ground')!;
ground.addEventListener('change', () => scene.setGroundTone(ground.value as 'light' | 'dark'));
const edgeMode = document.querySelector<HTMLSelectElement>('#edge-mode')!;
edgeMode.addEventListener('change', () => {
  scene.setEdgeOptions({includeCoplanarEdges: edgeMode.value === 'triangles'});
  updateSummary();
});
const angle = document.querySelector<HTMLInputElement>('#angle')!;
angle.addEventListener('input', () => {
  scene.setEdgeOptions({angleThreshold: Number(angle.value)});
  updateSummary();
});
function updateSummary() {
  document.querySelector('#edge-count')!.textContent =
    `${scene.features.length} buildings · ${scene.diagnostics.edgeCount} edges`;
}
scene.ready
  .then(() => {
    document.body.dataset['ready'] = 'true';
    updateSummary();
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
  id: 'deck/sketch-edges',
  mobileMode: 'full',
  mobileProfile: 'standard',
  requirements: {backends: ['webgpu', 'webgl2']}
} satisfies ExampleSupportDefinition;
export default exampleSupport;
```

## vite.config.ts

```ts
export {default} from '../vite.config';
```
