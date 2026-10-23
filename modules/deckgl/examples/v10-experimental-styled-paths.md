# v10-experimental/styled-paths

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/styled-paths/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <!-- luma-example-support -->
  <meta name="luma-example-id" content="deck/styled-paths" />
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
  <title>Riverfront routes · luma.gl</title>
</head>
<body>
  <div id="scene" aria-label="Interactive riverfront routes"></div>
  <aside class="luma-example-infobox luma-example-infobox--overlay">
    <p class="eyebrow">luma.gl + deck.gl</p><h1>Riverfront routes</h1>
    <section class="control-card"><h2>Scene</h2>
      <label>Renderer<select id="backend"><option value="webgpu">WebGPU</option><option value="webgl">WebGL2</option></select></label>
      <label>Style<select id="appearance"><option value="plain">Plain</option><option value="sketch">Pencil</option><option value="glow">Glow</option></select></label>
      <label>Grain<input id="grain" type="range" min="0" max="1" step="0.05" value="0.6" disabled /></label>
      <label>Glow<input id="glowIntensity" type="range" min="0" max="2" step="0.05" value="0.8" disabled /></label>
      <label class="toggle"><input id="enabled" type="checkbox" checked /> Dashed routes</label>
    </section>
    <section class="control-card"><h2>Stroke geometry</h2>
      <label>Width (m)<input id="width" type="range" min="2" max="22" step="1" value="9" /></label>
      <label>End cap<select id="cap"><option value="butt">Butt</option><option value="square">Square</option><option value="round" selected>Round</option></select></label>
      <label>Join<select id="join"><option value="miter">Miter</option><option value="bevel">Bevel</option><option value="round" selected>Round</option></select></label>
      <label>Miter limit<input id="miterLimit" type="range" min="1" max="8" step="0.25" value="3" /></label>
    </section>
    <section class="control-card"><h2>Dashes</h2>
      <label>Length (m)<input id="dashLength" type="range" min="1" max="60" step="1" value="25" /></label>
      <label>Gap (m)<input id="gapLength" type="range" min="0" max="40" step="1" value="14" /></label>
      <label>Phase (m)<input id="offset" type="range" min="-60" max="60" step="1" value="10" /></label>
    </section>
    <output id="selection" class="selection" aria-live="polite">Click a route to inspect</output>
    <p class="hint" id="status">Caps shape the path ends. Dashes follow its length.<br />Drag to move · Scroll to zoom<br />Shift + drag to orbit</p>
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
import type {StrokeGeometryOptions} from '@luma.gl/engine';
import type {PathDashProps} from '@luma.gl/shadertools';
import {CITY_ORIGIN, makeCityFeatures} from '../river-district-data';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {RIVERFRONT_VIEW_LIMITS} from '../riverfront-view';
import {BuildingMeshLayer} from './building-layer';
import {
  StrokeMeshLayer,
  getStrokeParameters,
  type Route,
  type StrokeAppearance
} from './stroke-layer';
import {ROUTES} from './routes';

export function createStrokeScene(parent: HTMLDivElement, options: DeckExampleDeviceOptions = {}) {
  const features = makeCityFeatures();
  const darkFeatures: typeof features = features.map(feature => ({
    ...feature,
    color: [feature.color[0] * 0.12, feature.color[1] * 0.17, feature.color[2] * 0.24]
  }));
  let appearance: StrokeAppearance = 'plain';
  let grain = 0.6;
  let glowIntensity = 0.8;
  let routes: readonly Route[] = ROUTES;
  let geometryOptions: StrokeGeometryOptions = {
    width: 9,
    cap: 'round',
    join: 'round',
    miterLimit: 3
  };
  let dash: PathDashProps = {dashLength: 25, gapLength: 14, offset: 10};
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
      diagnostics.error ||= error.message;
      parent.dispatchEvent(new Event('stroke-error'));
      rejectReady(error);
    },
    onClick: info => {
      diagnostics.selected = info.object?.name || '';
      parent.dispatchEvent(new Event('stroke-selection'));
    },
    getTooltip: info => info.object?.name || null
  });
  function updateLayers() {
    const coordinates = {
      coordinateSystem: 'meter-offsets',
      coordinateOrigin: CITY_ORIGIN
    };
    parent.style.backgroundColor = appearance === 'glow' ? '#08101b' : '#e6e2d9';
    const activeFeatures = appearance === 'glow' ? darkFeatures : features;
    deck.setProps({
      layers: [
        new BuildingMeshLayer({
          id: 'district',
          features: activeFeatures,
          data: activeFeatures,
          pickable: true,
          ...coordinates
        }),
        new StrokeMeshLayer({
          id: 'routes',
          routes,
          data: routes,
          appearance,
          parameters: getStrokeParameters(appearance),
          grain,
          glowIntensity,
          geometryOptions,
          dash: {...dash, gapLength: enabled ? dash.gapLength : 0},
          pickable: true,
          ...coordinates
        })
      ]
    });
  }
  return {
    deck,
    ready,
    diagnostics,
    routes: ROUTES,
    setGeometryOptions(next: StrokeGeometryOptions) {
      geometryOptions = {...geometryOptions, ...next};
      updateLayers();
    },
    setDash(next: PathDashProps) {
      dash = {...dash, ...next};
      updateLayers();
    },
    setAppearance(value: StrokeAppearance) {
      appearance = value;
      updateLayers();
    },
    setGrain(value: number) {
      grain = value;
      updateLayers();
    },
    setGlowIntensity(value: number) {
      glowIntensity = value;
      updateLayers();
    },
    setRoutes(value: readonly Route[]) {
      routes = value;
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
};
@vertex fn vertexMain(
  @location(0) position: vec3<f32>, @location(1) normal: vec3<f32>,
  @location(2) color: vec3<f32>, @location(3) featureIndex: f32
) -> CityVertex {
  var output: CityVertex;
  output.position = project_position_to_clipspace(position, vec3<f32>(0.0), vec3<f32>(0.0));
  output.color = color * (0.45 + 0.55 * max(dot(normal, normalize(vec3<f32>(-0.5, -0.3, 0.8))), 0.0));
  output.pickingColor = picking_getPickingColorFromIndex(u32(featureIndex));
  return output;
}
@fragment fn fragmentMain(input: CityVertex) -> @location(0) vec4<f32> {
  if (picking.isActive > 0.5) {
    if (picking_isColorZero(input.pickingColor)) { discard; }
    return vec4<f32>(input.pickingColor, 1.0);
  }
  var color = input.color;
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
void main() {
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
out vec4 fragColor;
void main() {
  fragColor = vertexColor;
  DECKGL_FILTER_COLOR(fragColor, geometry);
}
`;
```

## main.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors
import {createStrokeScene} from './app';
import {resolveDeckExampleDeviceType} from '../deck-example-device';
declare global {
  interface Window {
    strokeScene: ReturnType<typeof createStrokeScene>;
  }
}
const parent = document.querySelector<HTMLDivElement>('#scene')!;
const backend = document.querySelector<HTMLSelectElement>('#backend')!;
const deviceType = await resolveDeckExampleDeviceType(
  new URLSearchParams(location.search).get('backend')
);
backend.value = deviceType;
const scene = createStrokeScene(parent, {
  deviceType
});
window.strokeScene = scene;
backend.addEventListener('change', () => {
  location.search = `?backend=${backend.value}`;
});
const appearance = document.querySelector<HTMLSelectElement>('#appearance')!;
const grain = document.querySelector<HTMLInputElement>('#grain')!;
const glowIntensity = document.querySelector<HTMLInputElement>('#glowIntensity')!;
appearance.addEventListener('change', () => {
  const style = appearance.value;
  scene.setAppearance(style === 'sketch' || style === 'glow' ? style : 'plain');
  grain.disabled = style !== 'sketch';
  glowIntensity.disabled = style !== 'glow';
});
grain.addEventListener('input', () => scene.setGrain(Number(grain.value)));
glowIntensity.addEventListener('input', () => scene.setGlowIntensity(Number(glowIntensity.value)));
const enabled = document.querySelector<HTMLInputElement>('#enabled')!;
enabled.addEventListener('change', () => scene.setEnabled(enabled.checked));
const cap = document.querySelector<HTMLSelectElement>('#cap')!;
cap.addEventListener('change', () => {
  const value = cap.value;
  if (value === 'butt' || value === 'square' || value === 'round')
    scene.setGeometryOptions({cap: value});
});
const join = document.querySelector<HTMLSelectElement>('#join')!;
join.addEventListener('change', () => {
  const value = join.value;
  if (value === 'miter' || value === 'bevel' || value === 'round')
    scene.setGeometryOptions({join: value});
});
for (const property of ['width', 'miterLimit'] as const) {
  const input = document.querySelector<HTMLInputElement>(`#${property}`)!;
  input.addEventListener('input', () =>
    scene.setGeometryOptions({[property]: Number(input.value)})
  );
}
for (const property of ['dashLength', 'gapLength', 'offset'] as const) {
  const input = document.querySelector<HTMLInputElement>(`#${property}`)!;
  input.addEventListener('input', () => scene.setDash({[property]: Number(input.value)}));
}
parent.addEventListener('stroke-error', () => {
  document.querySelector('#status')!.textContent = scene.diagnostics.error;
  document.body.dataset['ready'] = 'error';
});
parent.addEventListener('stroke-selection', () => {
  document.querySelector('#selection')!.textContent =
    scene.diagnostics.selected || 'Click a route to inspect';
});
scene.ready
  .then(() => {
    if (scene.diagnostics.error) throw new Error(scene.diagnostics.error);
    document.body.dataset['ready'] = 'true';
  })
  .catch(error => {
    document.querySelector('#status')!.textContent = error.message;
    document.body.dataset['ready'] = 'error';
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
  id: 'deck/styled-paths',
  mobileMode: 'full',
  mobileProfile: 'standard',
  requirements: {backends: ['webgpu', 'webgl2']}
} satisfies ExampleSupportDefinition;
export default exampleSupport;
```

## routes.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors
import type {Route} from './stroke-layer';

/** Fictional routes in local east/north/up metres, following the river district streets. */
export const ROUTES: Route[] = [
  {
    name: 'West promenade',
    color: [1, 0.64, 0.25],
    path: [
      [-185, -555, 2],
      [-175, -390, 2],
      [-184, -270, 2],
      [-175, -120, 2],
      [-180, 105, 2],
      [-170, 290, 2],
      [-190, 430, 2],
      [-175, 555, 2]
    ]
  },
  {
    name: 'East promenade',
    color: [0.3, 0.85, 1],
    path: [
      [185, -555, 2],
      [175, -390, 2],
      [184, -270, 2],
      [175, -120, 2],
      [180, 105, 2],
      [170, 290, 2],
      [190, 430, 2],
      [175, 555, 2]
    ]
  },
  {
    name: 'South crossing',
    color: [1, 0.46, 0.4],
    path: [
      [-330, -265, 2],
      [-170, -265, 2],
      [-120, -265, 14],
      [120, -265, 14],
      [170, -265, 2],
      [330, -265, 2]
    ]
  },
  {
    name: 'North crossing',
    color: [0.77, 0.64, 1],
    path: [
      [-330, 275, 2],
      [-170, 275, 2],
      [-120, 275, 14],
      [120, 275, 14],
      [170, 275, 2],
      [330, 275, 2]
    ]
  },
  {
    name: 'Garden loop',
    color: [0.6, 1, 0.59],
    closed: true,
    path: [
      [-154, -502, 2],
      [-90, -502, 2],
      [-90, -438, 2],
      [-154, -438, 2]
    ]
  },
  {
    name: 'Garden approach',
    color: [0.6, 1, 0.59],
    path: [
      [-275, -550, 2],
      [-220, -550, 2],
      [-220, -520, 2],
      [-175, -520, 2],
      [-154, -485, 2]
    ]
  }
];
```

## stroke-layer.ts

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
import {
  Model,
  makeStrokeGeometry,
  type StrokeGeometryOptions,
  type StrokePosition
} from '@luma.gl/engine';
import {
  pathDash,
  pointGlow,
  sketchStroke,
  type PathDashProps,
  type ShaderModule
} from '@luma.gl/shadertools';

export type StrokeAppearance = 'plain' | 'sketch' | 'glow';
export type Route = {
  name: string;
  path: readonly StrokePosition[];
  color: [number, number, number];
  closed?: boolean;
  /** Stable feature seed. Defaults to a hash of the name, independent of array order. */
  seed?: number;
};
type StrokeMeshLayerProps = LayerProps & {
  routes: readonly Route[];
  geometryOptions: StrokeGeometryOptions;
  dash: PathDashProps;
  appearance: StrokeAppearance;
  grain: number;
  glowIntensity: number;
};

const strokeStyle = {
  name: 'strokeStyle',
  bindingLayout: [{name: 'strokeStyle', group: 3}],
  source: `struct StrokeStyleUniforms {
  width: f32,
  appearance: f32,
  cap: f32,
  intensity: f32,
};
@group(3) @binding(auto) var<uniform> strokeStyle: StrokeStyleUniforms;`,
  fs: `layout(std140) uniform strokeStyleUniforms {
  float width;
  float appearance;
  float cap;
  float intensity;
} strokeStyle;`,
  uniformTypes: {width: 'f32', appearance: 'f32', cap: 'f32', intensity: 'f32'},
  defaultUniforms: {width: 1, appearance: 0, cap: 0, intensity: 1}
} as const satisfies ShaderModule;

const STROKE_PARAMETERS = {
  depthCompare: 'less-equal',
  depthWriteEnabled: false,
  cullMode: 'none',
  blend: true,
  blendColorOperation: 'add',
  blendColorSrcFactor: 'src-alpha',
  blendColorDstFactor: 'one-minus-src-alpha',
  blendAlphaOperation: 'add',
  blendAlphaSrcFactor: 'one',
  blendAlphaDstFactor: 'one-minus-src-alpha'
} as const;
const GLOW_PARAMETERS = {
  ...STROKE_PARAMETERS,
  blendColorSrcFactor: 'one',
  blendColorDstFactor: 'one',
  blendAlphaSrcFactor: 'zero',
  blendAlphaDstFactor: 'one'
} as const;

/** Deck's WebGL render pass and the model must agree on the additive blend state. */
export function getStrokeParameters(appearance: StrokeAppearance) {
  return appearance === 'glow' ? GLOW_PARAMETERS : STROKE_PARAMETERS;
}

/** Local world-unit strokes composing shared dash, pencil, and glow shaders. */
export class StrokeMeshLayer extends Layer<StrokeMeshLayerProps> {
  static override layerName = 'StrokeMeshLayer';
  declare state: {model?: Model; vertices?: Buffer};
  override getAttributeManager() {
    return null;
  }
  override initializeState(): void {}
  override updateState({props, oldProps}: UpdateParameters<this>): void {
    if (
      this.state.model &&
      props.routes === oldProps.routes &&
      props.geometryOptions === oldProps.geometryOptions &&
      props.appearance === oldProps.appearance
    )
      return;
    this.destroyMesh();
    const mesh: number[] = [];
    const width = props.geometryOptions.width ?? 1;
    const envelopeScale = props.appearance === 'glow' ? 4 : props.appearance === 'sketch' ? 2 : 1;
    props.routes.forEach((route, featureIndex) => {
      const path = route.path.filter(
        (position, index) =>
          index === 0 ||
          position[0] !== route.path[index - 1][0] ||
          position[1] !== route.path[index - 1][1]
      );
      if (
        route.closed &&
        path.length > 1 &&
        path[0][0] === path.at(-1)![0] &&
        path[0][1] === path.at(-1)![1]
      )
        path.pop();
      const closed = Boolean(route.closed && path.length > 2);
      let length = 0;
      for (let index = 1; index < path.length + Number(closed); index++) {
        const current = path[index % path.length];
        const previous = path[index - 1];
        length += Math.hypot(current[0] - previous[0], current[1] - previous[1]);
      }
      let seed = 2166136261;
      for (const character of route.name)
        seed = Math.imul(seed ^ character.charCodeAt(0), 16777619);
      seed = route.seed ?? (seed >>> 0) % 1024;
      const geometry = makeStrokeGeometry(path, {
        ...props.geometryOptions,
        width: width * envelopeScale,
        closed
      });
      const positions = geometry.attributes['POSITION']!.value;
      const coordinates = geometry.attributes['TEXCOORD_0']!.value;
      for (let index = 0; index < positions.length / 3; index++) {
        mesh.push(
          positions[index * 3],
          positions[index * 3 + 1],
          positions[index * 3 + 2],
          coordinates[index * 2],
          coordinates[index * 2 + 1],
          ...route.color,
          featureIndex,
          length,
          seed,
          Number(closed)
        );
      }
    });
    const vertices = this.context.device.createBuffer({
      data: mesh.length ? new Float32Array(mesh) : new Float32Array(12)
    });
    try {
      const model = new Model(this.context.device, {
        ...this.getShaders({
          source: SOURCE,
          vs: VERTEX_SHADER,
          fs: FRAGMENT_SHADER,
          modules: [project32, picking, pathDash, sketchStroke, pointGlow, strokeStyle]
        }),
        id: `${this.id}-mesh`,
        topology: 'triangle-list',
        vertexCount: mesh.length / 12,
        bufferLayout: [
          {
            name: 'vertices',
            byteStride: 48,
            attributes: [
              {attribute: 'position', format: 'float32x3', byteOffset: 0},
              {attribute: 'coordinates', format: 'float32x2', byteOffset: 12},
              {attribute: 'color', format: 'float32x3', byteOffset: 20},
              {attribute: 'pathInformation', format: 'float32x4', byteOffset: 32}
            ]
          }
        ],
        attributes: {vertices},
        parameters: getStrokeParameters(props.appearance)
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
    const width = this.props.geometryOptions.width ?? 1;
    const cap = this.props.geometryOptions.cap ?? 'butt';
    this.state.model?.shaderInputs.setProps({
      pathDash: this.props.dash,
      sketchStroke: {
        width,
        jitter: width * 0.12,
        variation: 0.35,
        grain: this.props.grain,
        // The cap-distance coordinate supplies endpoint coverage for the reserved mesh.
        extension: width,
        minimumAntialias: 0,
        sketch: 1
      },
      pointGlow: {coreRadius: 0.14, coreIntensity: 0.7, haloIntensity: 0.6, falloff: 5},
      strokeStyle: {
        width,
        appearance:
          this.props.appearance === 'glow' ? 2 : this.props.appearance === 'sketch' ? 1 : 0,
        cap: cap === 'round' ? 2 : cap === 'square' ? 1 : 0,
        intensity: this.props.glowIntensity
      }
    });
    this.state.model?.draw(renderPass);
  }
  override getPickingInfo({info}: {info: PickingInfo}): PickingInfo {
    info.object = this.props.routes[info.index];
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
struct StrokeVertex {
  @builtin(position) position: vec4<f32>,
  @location(0) color: vec3<f32>,
  @location(1) @interpolate(flat) pickingColor: vec3<f32>,
  @location(2) coordinates: vec2<f32>,
  @location(3) @interpolate(flat) pathInformation: vec3<f32>,
};
@vertex fn vertexMain(@location(0) position: vec3<f32>, @location(1) coordinates: vec2<f32>,
  @location(2) color: vec3<f32>, @location(3) pathInformation: vec4<f32>) -> StrokeVertex {
  var output: StrokeVertex;
  output.position = project_position_to_clipspace(position, vec3<f32>(0.0), vec3<f32>(0.0));
  output.color = color;
  output.pickingColor = picking_getPickingColorFromIndex(u32(pathInformation.x));
  output.coordinates = coordinates;
  output.pathInformation = pathInformation.yzw;
  return output;
}
@fragment fn fragmentMain(input: StrokeVertex) -> @location(0) vec4<f32> {
  let pathLength = max(input.pathInformation.x, 0.0001);
  let endDistance = select(max(max(-input.coordinates.x, input.coordinates.x - pathLength), 0.0), 0.0, input.pathInformation.z > 0.5);
  var across = input.coordinates.y;
  if (strokeStyle.cap > 1.5) {
    across = select(-1.0, 1.0, across >= 0.0) * length(vec2<f32>(endDistance, across));
  } else if (strokeStyle.cap > 0.5) {
    across = select(-1.0, 1.0, across >= 0.0) * max(endDistance, abs(across));
  }
  var coverage = pathDash_getCoverage(input.coordinates.x);
  let pencil = sketchStroke_getCoverage(vec2<f32>(clamp(input.coordinates.x / pathLength, 0.0, 1.0), across), pathLength, input.pathInformation.y);
  if (strokeStyle.appearance > 0.5 && strokeStyle.appearance < 1.5) { coverage *= pencil; }
  let radiance = pointGlow_getColor(vec2<f32>(0.0, across / max(strokeStyle.width * 2.0, 0.0001)), input.color) * coverage * layer.opacity * strokeStyle.intensity;
  if (coverage <= 0.01 || layer.opacity <= 0.0 || (strokeStyle.appearance > 1.5 && strokeStyle.intensity <= 0.0)) { discard; }
  if (picking.isActive > 0.5) {
    if (strokeStyle.appearance > 1.5 && abs(across) > strokeStyle.width * 0.5) { discard; }
    if (picking_isColorZero(input.pickingColor)) { discard; }
    return vec4<f32>(input.pickingColor, 1.0);
  }
  var color = select(input.color, radiance, strokeStyle.appearance > 1.5);
  if (picking.isHighlightActive > 0.5 && distance(input.pickingColor, picking_normalizeColor(picking.highlightedObjectColor)) < 0.00001) {
    let energy = select(1.0, max(max(color.r, color.g), color.b), strokeStyle.appearance > 1.5);
    color = mix(color, picking.highlightColor.rgb * energy, picking.highlightColor.a);
  }
  return vec4<f32>(color, select(coverage * layer.opacity, 0.0, strokeStyle.appearance > 1.5));
}
`;
const VERTEX_SHADER = /* glsl */ `#version 300 es
in vec3 position;
in vec2 coordinates;
in vec3 color;
in vec4 pathInformation;
out vec4 vertexColor;
out vec2 strokeCoordinates;
flat out vec3 strokePathInformation;
void main() {
  geometry.worldPosition = position;
  geometry.pickingColor = picking_getPickingColorFromIndex(pathInformation.x);
  gl_Position = project_position_to_clipspace(position, vec3(0.0), vec3(0.0));
  DECKGL_FILTER_GL_POSITION(gl_Position, geometry);
  vertexColor = vec4(color, layer.opacity);
  strokeCoordinates = coordinates;
  strokePathInformation = pathInformation.yzw;
  DECKGL_FILTER_COLOR(vertexColor, geometry);
}
`;
const FRAGMENT_SHADER = /* glsl */ `#version 300 es
precision highp float;
in vec4 vertexColor;
in vec2 strokeCoordinates;
flat in vec3 strokePathInformation;
out vec4 fragColor;
void main() {
  float pathLength = max(strokePathInformation.x, 0.0001);
  float endDistance = strokePathInformation.z > 0.5 ? 0.0 : max(max(-strokeCoordinates.x, strokeCoordinates.x - pathLength), 0.0);
  float across = strokeCoordinates.y;
  if (strokeStyle.cap > 1.5) across = (across >= 0.0 ? 1.0 : -1.0) * length(vec2(endDistance, across));
  else if (strokeStyle.cap > 0.5) across = (across >= 0.0 ? 1.0 : -1.0) * max(endDistance, abs(across));
  float coverage = pathDash_getCoverage(strokeCoordinates.x);
  float pencil = sketchStroke_getCoverage(vec2(clamp(strokeCoordinates.x / pathLength, 0.0, 1.0), across), pathLength, strokePathInformation.y);
  if (strokeStyle.appearance > 0.5 && strokeStyle.appearance < 1.5) coverage *= pencil;
  vec3 radiance = pointGlow_getColor(vec2(0.0, across / max(strokeStyle.width * 2.0, 0.0001)), vertexColor.rgb) * coverage * vertexColor.a * strokeStyle.intensity;
  if (coverage <= 0.01 || vertexColor.a <= 0.0 || (strokeStyle.appearance > 1.5 && strokeStyle.intensity <= 0.0)) discard;
  if (picking.isActive > 0.5 && strokeStyle.appearance > 1.5 && abs(across) > strokeStyle.width * 0.5) discard;
  if (strokeStyle.appearance > 1.5) {
    float energy = max(max(radiance.r, radiance.g), radiance.b);
    fragColor = vec4(radiance / max(energy, 0.0001), 1.0);
    DECKGL_FILTER_COLOR(fragColor, geometry);
    if (picking.isActive < 0.5) fragColor = vec4(fragColor.rgb * energy, 0.0);
  } else {
    fragColor = vec4(vertexColor.rgb, vertexColor.a * coverage);
    DECKGL_FILTER_COLOR(fragColor, geometry);
  }
}
`;
```

## vite.config.ts

```ts
export {default} from '../vite.config';
```
