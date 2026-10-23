# v10-experimental/pattern-fills

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/pattern-fills/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <!-- luma-example-support -->
  <meta name="luma-example-id" content="deck/pattern-fills" />
  <meta name="luma-example-backends" content="webgpu,webgl2" />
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
  <title>Riverfront patterns · luma.gl</title>
</head>
<body>
  <div id="scene" aria-label="Interactive patterned riverfront"></div>
  <aside class="luma-example-infobox luma-example-infobox--overlay">
    <p class="eyebrow">luma.gl + deck.gl</p><h1>Riverfront patterns</h1>
    <section class="control-card"><h2>Scene</h2>
      <label>Renderer<select id="backend"><option value="webgpu">WebGPU</option><option value="webgl">WebGL2</option></select></label>
      <label class="toggle"><input id="enabled" type="checkbox" checked /> Pattern fill</label>
    </section>
    <section class="control-card"><h2>Surface</h2>
      <label>Pattern<select id="pattern"><option value="hatch">Hatch</option><option value="crosshatch">Crosshatch</option><option value="dots">Dots</option></select></label>
      <label>Spacing (m)<input id="spacing" type="range" min="1" max="24" step="0.5" value="8" /></label>
      <label>Ink width<input id="width" type="range" min="0" max="1" step="0.01" value="0.2" /></label>
      <label>Angle<input id="angle" type="range" min="-90" max="90" step="1" value="45" /></label>
    </section>
    <output id="selection" class="selection" aria-live="polite">Click a building to inspect</output>
    <p class="hint" id="status">Patterns stay attached to the surface.<br />Drag to move · Scroll to zoom<br />Shift + drag to orbit</p>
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
import type {PatternFillProps} from '@luma.gl/shadertools';
import {makeCityFeatures, CITY_ORIGIN} from '../river-district-data';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {RIVERFRONT_VIEW_LIMITS} from '../riverfront-view';
import {BuildingMeshLayer} from './building-layer';

export function createPatternScene(parent: HTMLDivElement, options: DeckExampleDeviceOptions = {}) {
  const features = makeCityFeatures().filter(feature => feature.kind === 'building');
  const surroundings = makeCityFeatures().filter(feature => feature.kind !== 'building');
  let pattern: PatternFillProps = {pattern: 'hatch', spacing: 8, width: 0.2, angle: Math.PI / 4};
  let enabled = true;
  let resolveReady: () => void;
  let rejectReady: (error: Error) => void;
  const ready = new Promise<void>((resolve, reject) => {
    resolveReady = resolve;
    rejectReady = reject;
  });
  const diagnostics = {frames: 0, backend: '', error: '', selected: '', finalized: false};
  const deck = new Deck({
    parent,
    ...getDeckExampleProps(options),
    views: new MapView({controller: true}),
    initialViewState: {
      ...RIVERFRONT_VIEW_LIMITS,
      longitude: CITY_ORIGIN[0],
      latitude: CITY_ORIGIN[1],
      zoom: 15.6,
      pitch: 52,
      bearing: -28
    },
    layers: [],
    onDeviceInitialized: device => {
      diagnostics.backend = device.type;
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
      parent.dispatchEvent(new Event('pattern-selection'));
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
          pattern: {width: 0},
          coordinateSystem: 'meter-offsets',
          coordinateOrigin: CITY_ORIGIN
        }),
        new BuildingMeshLayer({
          id: 'buildings',
          features,
          data: features,
          pattern: {...pattern, width: enabled ? pattern.width : 0},
          pickable: true,
          coordinateSystem: 'meter-offsets',
          coordinateOrigin: CITY_ORIGIN
        })
      ]
    });
  }
  return {
    deck,
    features,
    diagnostics,
    ready,
    setPattern(next: PatternFillProps) {
      pattern = {...pattern, ...next};
      updateLayers();
    },
    setEnabled(value: boolean) {
      enabled = value;
      updateLayers();
    },
    rebuildLayers: updateLayers,
    finalize() {
      if (diagnostics.finalized) return;
      diagnostics.finalized = true;
      deck.finalize();
    }
  };
}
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
import {patternFill, type PatternFillProps} from '@luma.gl/shadertools';
import {makeCityMesh, type CityFeature} from '../river-district-data';

type BuildingMeshLayerProps = LayerProps & {
  features: readonly CityFeature[];
  pattern: PatternFillProps;
};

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
          modules: [project32, picking, patternFill]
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
    this.state.model?.shaderInputs.setProps({patternFill: this.props.pattern});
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
  @location(2) coordinates: vec2<f32>,
};
@vertex fn vertexMain(
  @location(0) position: vec3<f32>, @location(1) normal: vec3<f32>,
  @location(2) color: vec3<f32>, @location(3) featureIndex: f32
) -> CityVertex {
  var output: CityVertex;
  output.position = project_position_to_clipspace(position, vec3<f32>(0.0), vec3<f32>(0.0));
  output.color = color * (0.45 + 0.55 * max(dot(normal, normalize(vec3<f32>(-0.5, -0.3, 0.8))), 0.0));
  output.pickingColor = picking_getPickingColorFromIndex(u32(featureIndex));
  output.coordinates = position.xy;
  if (abs(normal.x) > 0.5) { output.coordinates = position.yz; }
  else if (abs(normal.y) > 0.5) { output.coordinates = position.xz; }
  return output;
}
@fragment fn fragmentMain(input: CityVertex) -> @location(0) vec4<f32> {
  let coverage = patternFill_getCoverage(input.coordinates);
  if (picking.isActive > 0.5) {
    if (picking_isColorZero(input.pickingColor)) { discard; }
    return vec4<f32>(input.pickingColor, 1.0);
  }
  var color = mix(input.color, input.color * 0.18, coverage);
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
out vec2 patternCoordinates;
void main() {
  patternCoordinates = position.xy;
  if (abs(normal.x) > 0.5) patternCoordinates = position.yz;
  else if (abs(normal.y) > 0.5) patternCoordinates = position.xz;
  geometry.worldPosition = position;
  geometry.pickingColor = picking_getPickingColorFromIndex(featureIndex);
  gl_Position = project_position_to_clipspace(position, vec3(0.0), vec3(0.0));
  DECKGL_FILTER_GL_POSITION(gl_Position, geometry);
  float light = 0.45 + 0.55 * max(dot(normal, normalize(vec3(-0.5, -0.3, 0.8))), 0.0);
  vertexColor = vec4(color * light, layer.opacity);
  DECKGL_FILTER_COLOR(vertexColor, geometry);
}
`;
const FRAGMENT_SHADER = /* glsl */ `#version 300 es
precision highp float;
in vec4 vertexColor;
in vec2 patternCoordinates;
out vec4 fragColor;
void main() {
  float coverage = patternFill_getCoverage(patternCoordinates);
  fragColor = vec4(mix(vertexColor.rgb, vertexColor.rgb * 0.18, coverage), vertexColor.a);
  DECKGL_FILTER_COLOR(fragColor, geometry);
}
`;
```

## main.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {createPatternScene} from './app';
import {resolveDeckExampleDeviceType} from '../deck-example-device';
import type {PatternFillProps} from '@luma.gl/shadertools';

declare global {
  interface Window {
    patternScene: ReturnType<typeof createPatternScene>;
  }
}
const parent = document.querySelector<HTMLDivElement>('#scene')!;
const backend = document.querySelector<HTMLSelectElement>('#backend')!;
const deviceType = await resolveDeckExampleDeviceType(
  new URLSearchParams(location.search).get('backend')
);
backend.value = deviceType;
const scene = createPatternScene(parent, {
  deviceType
});
window.patternScene = scene;
backend.addEventListener('change', () => {
  location.search = `?backend=${backend.value}`;
});
const enabled = document.querySelector<HTMLInputElement>('#enabled')!;
enabled.addEventListener('change', () => scene.setEnabled(enabled.checked));
const pattern = document.querySelector<HTMLSelectElement>('#pattern')!;
pattern.addEventListener('change', () => {
  const kind = pattern.value;
  if (kind === 'hatch' || kind === 'crosshatch' || kind === 'dots')
    scene.setPattern({pattern: kind});
});
for (const property of ['spacing', 'width', 'angle'] as const) {
  const input = document.querySelector<HTMLInputElement>(`#${property}`)!;
  input.addEventListener('input', () => {
    const value = Number(input.value) * (property === 'angle' ? Math.PI / 180 : 1);
    const next: PatternFillProps = {[property]: value};
    scene.setPattern(next);
  });
}
parent.addEventListener('pattern-selection', () => {
  document.querySelector('#selection')!.textContent =
    scene.diagnostics.selected || 'Click a building to inspect';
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
  id: 'deck/pattern-fills',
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
