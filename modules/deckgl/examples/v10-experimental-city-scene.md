# v10-experimental/city-scene

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/city-scene/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
  <head>
    <!-- luma-example-support -->
    <meta name="luma-example-id" content="deck/city-scene" />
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
    <title>Riverfront Water · luma.gl</title>
    <link rel="icon" href="data:," />
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <div id="city" aria-label="Interactive three-dimensional river district"></div>
    <aside class="luma-example-infobox luma-example-infobox--overlay">
      <p class="eyebrow">luma.gl + deck.gl</p>
      <h1>Riverfront Water</h1>
      <section class="control-card">
        <h2>Scene</h2>
        <label>View <select id="camera"><option value="district">District</option><option value="overhead">Overhead</option><option value="waterfront">Waterfront</option></select></label>
        <label>Renderer <select id="backend"><option value="webgpu">WebGPU</option><option value="webgl">WebGL2</option></select></label>
        <label class="toggle"><input id="buildings" type="checkbox" checked /> Show buildings</label>
        <label>Building edges <select id="edge-style"><option value="none">None</option><option value="solid">Solid</option><option value="pencil">Pencil</option></select></label>
        <label>Edge width <input id="edge-width" type="range" min="0.5" max="5" step="0.1" value="2.2" disabled /></label>
      </section>
      <section class="control-card">
        <h2>Water</h2>
        <label class="toggle"><input id="water" type="checkbox" checked /> Animated water</label>
        <label class="toggle"><input id="reflections" type="checkbox" checked /> Scene reflections</label>
        <label>Reflections <select id="reflection-quality"><option value="fast">Fast</option><option value="balanced" selected>Balanced</option><option value="detailed">Detailed</option></select></label>
        <label>Reflection view <select id="reflection-view" title="Coverage: blue marks material fallback; gold marks stronger scene reflection confidence."><option value="0">Final image</option><option value="1">Scene reflections</option><option value="2">Reflection coverage</option><option value="3">Material fallback</option></select></label>
        <label>Style <select id="water-style"><option value="river">River</option><option value="classic">Classic</option></select></label>
        <label>Water tint <select id="water-preset"><option value="teal">River teal</option><option value="slate">Slate grey</option><option value="deep-blue">Deep blue</option><option value="custom">Custom color</option></select></label>
        <label>Custom tint <input id="water-color" type="color" value="#0b4252" /></label>
        <label>Ripples <input id="strength" type="range" min="0" max="1" step="0.05" value="0.55" /></label>
        <button id="playback" type="button">Pause waves</button>
      </section>
      <output id="status" aria-live="polite">Preparing the district…</output>
      <output class="selection" id="selection" aria-live="polite">Click a building or the river</output>
      <p class="hint">Drag to move · Scroll to zoom<br />Shift + drag to orbit</p>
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

import {Deck, MapView, type MapViewState} from '@deck.gl/core';
import {SceneBufferEffect, SketchEdgeLayer, WaterSurfaceLayer} from '@deck.gl-community/gpu-layers';
import type {Buffer} from '@luma.gl/core';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {RIVERFRONT_VIEW_LIMITS} from '../riverfront-view';
import {
  CITY_ORIGIN,
  makeCityFeatures,
  makeCityMesh,
  type CityFeature
} from '../river-district-data';
import {RiverDistrictLayer} from '../river-district-layer';
import {makeBuildings, makeEdges} from '../river-district-edges';
import type {SSRQuality} from '@luma.gl/effects';
import {RiverReflectionEffect} from './river-reflection-effect';

export const CAMERA_PRESETS = {
  district: {
    longitude: CITY_ORIGIN[0],
    latitude: CITY_ORIGIN[1],
    zoom: 15.6,
    pitch: 52,
    bearing: -28
  },
  overhead: {longitude: CITY_ORIGIN[0], latitude: CITY_ORIGIN[1], zoom: 15.5, pitch: 0, bearing: 0},
  waterfront: {
    longitude: CITY_ORIGIN[0],
    latitude: CITY_ORIGIN[1],
    zoom: 16.3,
    pitch: 68,
    bearing: 15
  }
} satisfies Record<string, MapViewState>;

export type BuildingEdgeStyle = 'none' | 'solid' | 'pencil';

export type CityScene = ReturnType<typeof createCityScene>;

/** Owns the example's Deck instance; Deck owns the device, frame loop, and mesh-layer lifecycle. */
export function createCityScene(parent: HTMLDivElement, options: DeckExampleDeviceOptions = {}) {
  const features = makeCityFeatures();
  const buildings = makeBuildings();
  const edgeVertices = makeEdges(buildings);
  const diagnostics = {
    frames: 0,
    backend: '',
    selected: '',
    finalized: false,
    error: '',
    timeSeconds: 0,
    waterEnabled: true,
    buildingsVisible: true,
    edgeStyle: 'none' as BuildingEdgeStyle,
    waterStyle: 'river' as 'classic' | 'river',
    reflectionsEnabled: true,
    reflectionQuality: 'balanced' as SSRQuality,
    playing: true
  };
  const ready = Promise.withResolvers<void>();
  let activeFeatures = features;
  let dryFeatures = features.filter(feature => feature.kind !== 'water');
  let waterPositions: Buffer | null = null;
  let edgeSegments: Buffer | null = null;
  let edgeWidth = 2.2;
  let waveStrength = 0.55;
  let waterColor: [number, number, number] = [11 / 255, 66 / 255, 82 / 255];
  let riverReflectionEffect: RiverReflectionEffect | null = null;
  let lastFrameTime: number | null = null;
  const waterFeatures = features.filter(feature => feature.kind === 'water');
  const riverFeature = waterFeatures[0];
  const flowDirection: [number, number] =
    riverFeature && Math.abs(riverFeature.size[0]) > Math.abs(riverFeature.size[1])
      ? [1, 0]
      : [0, 1];
  const waterMesh = makeCityMesh(waterFeatures);
  const waterVertices = new Float32Array((waterMesh.length / 10) * 3);
  for (
    let sourceIndex = 0, targetIndex = 0;
    sourceIndex < waterMesh.length;
    sourceIndex += 10, targetIndex += 3
  ) {
    waterVertices.set(waterMesh.subarray(sourceIndex, sourceIndex + 3), targetIndex);
  }
  let viewState: MapViewState = {...RIVERFRONT_VIEW_LIMITS, ...CAMERA_PRESETS.district};
  const deck = new Deck<MapView>({
    parent,
    ...getDeckExampleProps(options),
    views: new MapView({id: 'city', controller: true}),
    viewState,
    onViewStateChange: ({viewState: nextViewState}) => {
      viewState = nextViewState;
      deck.setProps({viewState});
    },
    layers: [],
    _animate: true,
    onLoad: () => {
      updateLayers();
      ready.resolve();
    },
    onDeviceInitialized: device => {
      diagnostics.backend = device.type;
      waterPositions = device.createBuffer({id: 'river-positions', data: waterVertices});
      edgeSegments = device.createBuffer({id: 'city-building-edges', data: edgeVertices});
      if (device.type === 'webgpu') {
        riverReflectionEffect = new RiverReflectionEffect(
          new SceneBufferEffect({
            id: 'city-scene-buffers',
            colorFormat: 'rgba8unorm',
            getLayerOptions: layer =>
              layer instanceof RiverDistrictLayer || layer instanceof WaterSurfaceLayer
                ? {mode: 'opaque', surfaceBuffer: true}
                : layer instanceof SketchEdgeLayer
                  ? {mode: 'transparent'}
                  : null
          })
        );
        updateEffects();
      } else {
        diagnostics.reflectionsEnabled = false;
      }
    },
    onBeforeRender: () => {
      const now = performance.now();
      if (diagnostics.playing && diagnostics.waterEnabled) {
        if (lastFrameTime !== null)
          diagnostics.timeSeconds += Math.min(now - lastFrameTime, 100) / 1000;
        lastFrameTime = now;
      }
    },
    onAfterRender: () => {
      diagnostics.frames++;
      updateAnimation();
    },
    onError: error => {
      diagnostics.error = error.message;
      ready.reject(error);
      parent.dispatchEvent(new CustomEvent('city-error', {detail: error.message}));
    },
    getTooltip: ({object}: {object?: CityFeature}) =>
      object ? `${object.name} · ${object.kind}` : null,
    onClick: ({object}: {object?: CityFeature}) => {
      diagnostics.selected = object?.name ?? '';
      parent.dispatchEvent(new CustomEvent('city-selection', {detail: diagnostics.selected}));
    }
  });

  function updateLayers() {
    riverReflectionEffect?.resetHistory();
    const mesh = new RiverDistrictLayer({
      id: 'city-mesh',
      features: diagnostics.waterEnabled ? dryFeatures : activeFeatures,
      pickable: true,
      autoHighlight: true,
      highlightColor: [255, 196, 92, 160],
      coordinateSystem: 'meter-offsets',
      coordinateOrigin: CITY_ORIGIN
    });
    const water =
      diagnostics.waterEnabled && waterPositions
        ? new WaterSurfaceLayer({
            id: 'river-water',
            data: waterFeatures,
            positions: waterPositions,
            vertexCount: waterVertices.length / 3,
            coordinateOrigin: CITY_ORIGIN,
            pickable: true,
            autoHighlight: true,
            highlightColor: [255, 196, 92, 160],
            style: diagnostics.waterStyle,
            flowDirection,
            time: () => diagnostics.timeSeconds,
            material: {
              baseColor: diagnostics.waterStyle === 'river' ? waterColor : [0.045, 0.26, 0.32],
              fresnelColor:
                diagnostics.waterStyle === 'river'
                  ? (waterColor.map(channel => Math.min(channel + 0.48, 1)) as [
                      number,
                      number,
                      number
                    ])
                  : [0.7, 0.87, 0.92],
              normalStrength: waveStrength,
              coordinateScale: [0.22, 0.22],
              waveASpeed: 1.1,
              waveBSpeed: -0.7,
              specularIntensity: 0.8
            }
          })
        : null;
    deck.setProps({
      layers: [
        mesh,
        water,
        diagnostics.buildingsVisible && diagnostics.edgeStyle !== 'none' && edgeSegments
          ? new SketchEdgeLayer({
              id: 'city-building-edges',
              segments: edgeSegments,
              segmentCount: edgeVertices.length / 8,
              data: buildings,
              coordinateOrigin: CITY_ORIGIN,
              pickable: true,
              style: {
                width: edgeWidth,
                sketch: diagnostics.edgeStyle === 'pencil' ? 1 : 0,
                jitter: 0.85,
                variation: 0.65,
                grain: 0.6,
                extension: diagnostics.edgeStyle === 'pencil' ? 4 : 0
              }
            })
          : null
      ],
      _animate: shouldAnimate()
    });
  }

  function shouldAnimate(): boolean {
    return (
      diagnostics.waterEnabled &&
      (diagnostics.playing ||
        Boolean(diagnostics.reflectionsEnabled && riverReflectionEffect?.needsRedraw))
    );
  }

  function updateAnimation(): void {
    const animate = shouldAnimate();
    if (deck.props._animate !== animate) deck.setProps({_animate: animate});
  }

  function updateEffects() {
    deck.setProps({
      effects:
        diagnostics.reflectionsEnabled && riverReflectionEffect
          ? [riverReflectionEffect.capture, riverReflectionEffect]
          : [],
      _animate: shouldAnimate()
    });
  }

  return {
    deck,
    ready: ready.promise,
    diagnostics,
    features,
    setCamera(preset: keyof typeof CAMERA_PRESETS) {
      riverReflectionEffect?.resetHistory();
      viewState = {...RIVERFRONT_VIEW_LIMITS, ...CAMERA_PRESETS[preset]};
      deck.setProps({
        viewState,
        _animate: shouldAnimate()
      });
    },
    setEdgeStyle(style: BuildingEdgeStyle) {
      diagnostics.edgeStyle = style;
      updateLayers();
    },
    setEdgeWidth(width: number) {
      edgeWidth = width;
      updateLayers();
    },
    setBuildingsVisible(visible: boolean) {
      diagnostics.buildingsVisible = visible;
      activeFeatures = visible ? features : features.filter(feature => feature.kind !== 'building');
      dryFeatures = activeFeatures.filter(feature => feature.kind !== 'water');
      updateLayers();
    },
    setWaterEnabled(enabled: boolean) {
      diagnostics.waterEnabled = enabled;
      lastFrameTime = null;
      updateLayers();
    },
    setWaterStyle(style: 'classic' | 'river') {
      diagnostics.waterStyle = style;
      updateLayers();
    },
    setReflectionsEnabled(enabled: boolean) {
      diagnostics.reflectionsEnabled = enabled && Boolean(riverReflectionEffect);
      updateEffects();
    },
    setReflectionQuality(quality: SSRQuality) {
      diagnostics.reflectionQuality = quality;
      riverReflectionEffect?.setQuality(quality);
      deck.redraw('reflection quality changed');
    },
    setReflectionDebugMode(mode: number) {
      if (riverReflectionEffect) riverReflectionEffect.debugMode = mode;
      deck.redraw('reflection debug view');
    },
    setWaterColor(color: [number, number, number]) {
      waterColor = color;
      updateLayers();
    },
    setPlaying(playing: boolean) {
      diagnostics.playing = playing;
      lastFrameTime = null;
      if (!playing) riverReflectionEffect?.requestConvergence();
      updateAnimation();
    },
    setTime(timeSeconds: number) {
      riverReflectionEffect?.resetHistory();
      diagnostics.playing = false;
      diagnostics.timeSeconds = timeSeconds;
      lastFrameTime = null;
      deck.setProps({_animate: false});
      deck.redraw('water time changed');
    },
    setWaveStrength(strength: number) {
      waveStrength = strength;
      updateLayers();
    },
    getFeatureScreenPosition(name: string): number[] | null {
      const layer = deck.props.layers?.find(candidate => candidate instanceof RiverDistrictLayer);
      const feature = activeFeatures.find(candidate => candidate.name === name);
      if (!(layer instanceof RiverDistrictLayer) || !feature) return null;
      return layer.project([
        feature.center[0],
        feature.center[1],
        feature.center[2] + feature.size[2]
      ]);
    },
    finalize() {
      if (diagnostics.finalized) return;
      diagnostics.finalized = true;
      deck.finalize();
      waterPositions?.destroy();
      waterPositions = null;
      edgeSegments?.destroy();
      edgeSegments = null;
    }
  };
}
```

## city-data.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

export type CityFeature = {
  name: string;
  kind: 'building' | 'water' | 'ground' | 'bridge' | 'park';
  center: [number, number, number];
  size: [number, number, number];
  color: [number, number, number];
};

/** All geometry is expressed in local east/north/up meters around this origin. */
export const CITY_ORIGIN: [number, number, number] = [-74.006, 40.7128, 0];

/** A fictional river district, generated without network requests or random state. */
export function makeCityFeatures(): CityFeature[] {
  const features: CityFeature[] = [
    {
      name: 'District',
      kind: 'ground',
      center: [0, 0, -3],
      size: [1050, 1250, 2],
      color: [0.17, 0.23, 0.27]
    },
    {
      name: 'River',
      kind: 'water',
      center: [0, 0, 0],
      size: [170, 1250, 0],
      color: [0.08, 0.39, 0.48]
    },
    {
      name: 'North bridge',
      kind: 'bridge',
      center: [0, 275, 8],
      size: [240, 30, 5],
      color: [0.69, 0.76, 0.74]
    },
    {
      name: 'South bridge',
      kind: 'bridge',
      center: [0, -265, 8],
      size: [240, 30, 5],
      color: [0.69, 0.76, 0.74]
    }
  ];
  for (const side of [-1, 1]) {
    for (let row = 0; row < 8; row++) {
      for (let column = 0; column < 3; column++) {
        const center: [number, number, number] = [side * (150 + column * 125), row * 135 - 470, 0];
        if ((row + column * 2) % 7 === 0) {
          features.push({
            name: `Riverside garden ${features.length}`,
            kind: 'park',
            center,
            size: [78, 85, 1],
            color: [0.25, 0.43, 0.35]
          });
        } else {
          const height = 25 + ((row * 17 + column * 31 + (side + 1) * 11) % 100);
          features.push({
            name: `${side < 0 ? 'West' : 'East'} ${row + 1}.${column + 1}`,
            kind: 'building',
            center,
            size: [65 + column * 5, 72, height],
            color: column === 0 ? [0.83, 0.76, 0.61] : [0.61, 0.71, 0.73]
          });
        }
      }
    }
  }
  return features;
}

/** Interleaved position, normal, RGB color, and stable feature index for each triangle vertex. */
export function makeCityMesh(features: readonly CityFeature[]): Float32Array {
  const vertices: number[] = [];
  features.forEach((feature, featureIndex) => {
    const [centerEast, centerNorth, base] = feature.center;
    const [width, depth, height] = feature.size;
    const west = centerEast - width / 2;
    const east = centerEast + width / 2;
    const south = centerNorth - depth / 2;
    const north = centerNorth + depth / 2;
    const roof = base + height;
    appendFace(
      [
        [west, south, roof],
        [east, south, roof],
        [east, north, roof],
        [west, north, roof]
      ],
      [0, 0, 1]
    );
    if (height > 0) {
      appendFace(
        [
          [west, south, base],
          [east, south, base],
          [east, south, roof],
          [west, south, roof]
        ],
        [0, -1, 0]
      );
      appendFace(
        [
          [east, south, base],
          [east, north, base],
          [east, north, roof],
          [east, south, roof]
        ],
        [1, 0, 0]
      );
      appendFace(
        [
          [east, north, base],
          [west, north, base],
          [west, north, roof],
          [east, north, roof]
        ],
        [0, 1, 0]
      );
      appendFace(
        [
          [west, north, base],
          [west, south, base],
          [west, south, roof],
          [west, north, roof]
        ],
        [-1, 0, 0]
      );
    }
    function appendFace(corners: number[][], normal: number[]) {
      for (const cornerIndex of [0, 1, 2, 0, 2, 3]) {
        vertices.push(...corners[cornerIndex], ...normal, ...feature.color, featureIndex);
      }
    }
  });
  return new Float32Array(vertices);
}
```

## city-mesh-layer.ts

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
import {makeCityMesh, type CityFeature} from './city-data';

type CityMeshLayerProps = LayerProps & {features: readonly CityFeature[]};

/** Example-owned mesh adapter; Deck supplies projection, picking uniforms, and the render pass. */
export class CityMeshLayer extends Layer<CityMeshLayerProps> {
  static override layerName = 'CityMeshLayer';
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

import {createCityScene, type CityScene} from './app';
import {resolveDeckExampleDeviceType} from '../deck-example-device';

declare global {
  interface Window {
    cityScene: CityScene;
  }
}

const parent = document.querySelector<HTMLDivElement>('#city');
const status = document.querySelector<HTMLOutputElement>('#status');
const selection = document.querySelector<HTMLOutputElement>('#selection');
const backend = document.querySelector<HTMLSelectElement>('#backend');
const camera = document.querySelector<HTMLSelectElement>('#camera');
const buildings = document.querySelector<HTMLInputElement>('#buildings');
const edgeStyle = document.querySelector<HTMLSelectElement>('#edge-style');
const edgeWidth = document.querySelector<HTMLInputElement>('#edge-width');
const water = document.querySelector<HTMLInputElement>('#water');
const reflectionQuality = document.querySelector<HTMLSelectElement>('#reflection-quality');
const reflections = document.querySelector<HTMLInputElement>('#reflections');
const reflectionView = document.querySelector<HTMLSelectElement>('#reflection-view');
const waterStyle = document.querySelector<HTMLSelectElement>('#water-style');
const waterPreset = document.querySelector<HTMLSelectElement>('#water-preset');
const waterColor = document.querySelector<HTMLInputElement>('#water-color');
const strength = document.querySelector<HTMLInputElement>('#strength');
const playback = document.querySelector<HTMLButtonElement>('#playback');
if (
  !parent ||
  !status ||
  !selection ||
  !backend ||
  !camera ||
  !buildings ||
  !edgeStyle ||
  !edgeWidth ||
  !water ||
  !reflections ||
  !reflectionQuality ||
  !reflectionView ||
  !waterStyle ||
  !waterPreset ||
  !waterColor ||
  !strength ||
  !playback
) {
  throw new Error('Missing city scene controls');
}
const cityParent = parent;
const cityStatus = status;
const citySelection = selection;
const cameraControl = camera;
const buildingsControl = buildings;
const backendControl = backend;
const edgeStyleControl = edgeStyle;
const edgeWidthControl = edgeWidth;
const waterControl = water;
const reflectionsControl = reflections;
const reflectionQualityControl = reflectionQuality;
const reflectionViewControl = reflectionView;
const waterStyleControl = waterStyle;
const waterPresetControl = waterPreset;
const waterColorControl = waterColor;
const strengthControl = strength;
const playbackControl = playback;
let scene: CityScene;
let controlsInitialized = false;
let backendResolved = false;

const WATER_COLOR_PRESETS = {
  teal: '#0b4252',
  slate: '#67747a',
  'deep-blue': '#205875'
} as const;

function parseColor(color: string): [number, number, number] {
  return [
    Number.parseInt(color.slice(1, 3), 16) / 255,
    Number.parseInt(color.slice(3, 5), 16) / 255,
    Number.parseInt(color.slice(5, 7), 16) / 255
  ];
}

function captureSceneSettings() {
  return {
    camera: cameraControl.value,
    buildings: buildingsControl.checked,
    edgeStyle: edgeStyleControl.value,
    edgeWidth: edgeWidthControl.value,
    water: waterControl.checked,
    reflections: reflectionsControl.checked,
    reflectionQuality: reflectionQualityControl.value,
    reflectionView: reflectionViewControl.value,
    waterStyle: waterStyleControl.value,
    waterPreset: waterPresetControl.value,
    waterColor: waterColorControl.value,
    strength: strengthControl.value,
    playing: scene.diagnostics.playing
  };
}

function restoreSceneSettings(settings: ReturnType<typeof captureSceneSettings>) {
  cameraControl.value = settings.camera;
  buildingsControl.checked = settings.buildings;
  edgeStyleControl.value = settings.edgeStyle;
  edgeWidthControl.value = settings.edgeWidth;
  waterControl.checked = settings.water;
  reflectionsControl.checked = settings.reflections && !reflectionsControl.disabled;
  reflectionQualityControl.value = settings.reflectionQuality;
  reflectionViewControl.value = settings.reflectionView;
  waterStyleControl.value = settings.waterStyle;
  waterPresetControl.value = settings.waterPreset;
  waterColorControl.value = settings.waterColor;
  strengthControl.value = settings.strength;
  playbackControl.textContent = settings.playing ? 'Pause waves' : 'Play waves';
  edgeWidthControl.disabled = settings.edgeStyle === 'none';
  reflectionQualityControl.disabled = !reflectionsControl.checked;
  reflectionViewControl.disabled = !reflectionsControl.checked;
  scene.setCamera(
    settings.camera === 'overhead' || settings.camera === 'waterfront'
      ? settings.camera
      : 'district'
  );
  scene.setBuildingsVisible(settings.buildings);
  scene.setEdgeStyle(
    settings.edgeStyle === 'solid' || settings.edgeStyle === 'pencil' ? settings.edgeStyle : 'none'
  );
  scene.setEdgeWidth(Number(settings.edgeWidth));
  scene.setWaterEnabled(settings.water);
  scene.setReflectionsEnabled(reflectionsControl.checked);
  scene.setReflectionQuality(
    settings.reflectionQuality === 'fast' || settings.reflectionQuality === 'detailed'
      ? settings.reflectionQuality
      : 'balanced'
  );
  scene.setReflectionDebugMode(Number(settings.reflectionView));
  scene.setWaterStyle(settings.waterStyle === 'classic' ? 'classic' : 'river');
  scene.setWaterColor(parseColor(settings.waterColor));
  scene.setWaveStrength(Number(settings.strength));
  scene.setPlaying(settings.playing);
}

async function startScene(settings: ReturnType<typeof captureSceneSettings> | null = null) {
  if (pageHidden) return;
  scene?.finalize();
  document.body.dataset['ready'] = 'false';
  cityStatus.value = 'Preparing the district…';
  const deviceType = backendControl.value === 'webgl' ? 'webgl' : 'webgpu';
  scene = createCityScene(cityParent, {deviceType});
  const startingScene = scene;
  window.cityScene = scene;
  initializeControls();
  try {
    await startingScene.ready;
    if (pageHidden || scene !== startingScene) return;
    cameraControl.value = 'district';
    buildingsControl.checked = true;
    edgeStyleControl.value = 'none';
    edgeWidthControl.value = '2.2';
    edgeWidthControl.disabled = true;
    waterControl.checked = true;
    reflectionsControl.disabled = scene.diagnostics.backend !== 'webgpu';
    reflectionsControl.checked = !reflectionsControl.disabled;
    reflectionsControl.title = reflectionsControl.disabled
      ? 'Scene reflections require WebGPU'
      : '';
    reflectionQualityControl.disabled = reflectionsControl.disabled;
    reflectionQualityControl.value = 'balanced';
    reflectionViewControl.value = '0';
    reflectionViewControl.disabled = reflectionsControl.disabled;
    waterStyleControl.value = 'river';
    waterPresetControl.value = 'teal';
    waterColorControl.value = '#0b4252';
    strengthControl.value = '0.55';
    playbackControl.textContent = 'Pause waves';
    if (settings) restoreSceneSettings(settings);
    cityStatus.value = `${scene.features.filter(feature => feature.kind === 'building').length} buildings · local fixture`;
    document.body.dataset['ready'] = 'true';
  } catch (error) {
    if (pageHidden || scene !== startingScene) return;
    cityStatus.value = error instanceof Error ? error.message : String(error);
    document.body.dataset['ready'] = 'error';
  }
}
let pageHidden = false;
let savedSettings: ReturnType<typeof captureSceneSettings> | null = null;
window.addEventListener('pagehide', () => {
  if (document.body.dataset['ready'] === 'true') savedSettings = captureSceneSettings();
  pageHidden = true;
  scene?.finalize();
});
window.addEventListener('pageshow', () => {
  if (!pageHidden) return;
  pageHidden = false;
  if (backendResolved) void startScene(savedSettings);
});
backend.value = await resolveDeckExampleDeviceType(
  new URLSearchParams(location.search).get('backend')
);
backendResolved = true;
if (!pageHidden) void startScene(savedSettings);

function initializeControls() {
  if (controlsInitialized) return;
  controlsInitialized = true;
  backendControl.addEventListener('change', () => {
    savedSettings = null;
    void startScene();
  });
  cameraControl.addEventListener('change', () => {
    const value = cameraControl.value;
    scene.setCamera(value === 'overhead' || value === 'waterfront' ? value : 'district');
  });
  buildingsControl.addEventListener('change', () =>
    scene.setBuildingsVisible(buildingsControl.checked)
  );
  edgeStyleControl.addEventListener('change', () => {
    const style = edgeStyleControl.value;
    scene.setEdgeStyle(style === 'solid' || style === 'pencil' ? style : 'none');
    edgeWidthControl.disabled = style === 'none';
  });
  edgeWidthControl.addEventListener('input', () =>
    scene.setEdgeWidth(Number(edgeWidthControl.value))
  );
  waterControl.addEventListener('change', () => scene.setWaterEnabled(waterControl.checked));
  reflectionsControl.addEventListener('change', () => {
    scene.setReflectionsEnabled(reflectionsControl.checked);
    reflectionQualityControl.disabled = !reflectionsControl.checked;
    reflectionViewControl.disabled = !reflectionsControl.checked;
  });
  reflectionViewControl.addEventListener('change', () =>
    scene.setReflectionDebugMode(Number(reflectionViewControl.value))
  );
  reflectionQualityControl.addEventListener('change', () => {
    const quality = reflectionQualityControl.value;
    scene.setReflectionQuality(quality === 'fast' || quality === 'detailed' ? quality : 'balanced');
  });
  waterStyleControl.addEventListener('change', () =>
    scene.setWaterStyle(waterStyleControl.value === 'classic' ? 'classic' : 'river')
  );
  waterPresetControl.addEventListener('change', () => {
    const preset = waterPresetControl.value as keyof typeof WATER_COLOR_PRESETS;
    if (!(preset in WATER_COLOR_PRESETS)) return;
    waterColorControl.value = WATER_COLOR_PRESETS[preset];
    scene.setWaterColor(parseColor(waterColorControl.value));
  });
  waterColorControl.addEventListener('input', () => {
    waterPresetControl.value = 'custom';
    scene.setWaterColor(parseColor(waterColorControl.value));
  });
  strengthControl.addEventListener('input', () =>
    scene.setWaveStrength(Number(strengthControl.value))
  );
  playbackControl.addEventListener('click', () => {
    scene.setPlaying(!scene.diagnostics.playing);
    playbackControl.textContent = scene.diagnostics.playing ? 'Pause waves' : 'Play waves';
  });
  cityParent.addEventListener('city-selection', () => {
    citySelection.value = scene.diagnostics.selected || 'Click a building or the river';
  });
  cityParent.addEventListener('city-error', () => {
    cityStatus.value = scene.diagnostics.error;
    document.body.dataset['ready'] = 'error';
  });
}
```

## mobile-support.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {ExampleSupportDefinition} from '../shared/example-support';

export default {
  id: 'deck/city-scene',
  mobileMode: 'full',
  mobileProfile: 'standard',
  requirements: {backends: ['webgpu', 'webgl2']}
} satisfies ExampleSupportDefinition;
```

## river-reflection-effect.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {
  Effect,
  EffectContext,
  PostRenderOptions,
  PreRenderOptions,
  Viewport
} from '@deck.gl/core';
import type {Device, Framebuffer, Texture} from '@luma.gl/core';
import {BackgroundTextureModel, ShaderPassRenderer} from '@luma.gl/engine';
import type {CompositeShaderPass} from '@luma.gl/shadertools';
import {createSSRCompositeShaderPass, SSR_QUALITY_PRESETS, type SSRQuality} from '@luma.gl/effects';
import {Matrix4} from '@math.gl/core';
import type {SceneBufferEffect} from '@deck.gl-community/gpu-layers';

export type RiverReflectionPassUniforms = Record<string, Record<string, unknown>>;

export type RiverReflectionPassOptions = {
  beforeReflection?: CompositeShaderPass[];
  afterReflection?: CompositeShaderPass[];
  getUniforms?: (viewport: Viewport) => RiverReflectionPassUniforms;
};

/** Final reflection composite consuming the shared capture for this single-view fixture. */
export class RiverReflectionEffect implements Effect {
  readonly id: string;
  readonly props = {};
  readonly useInPicking = false;
  frameCount = 0;
  debugMode = 0;
  historyFrames = 0;
  quality: SSRQuality = 'balanced';
  private stableFrames = 0;
  private previousViewProjection: Matrix4 | null = null;
  private previousView: Matrix4 | null = null;
  private previousInverseProjection: Matrix4 | null = null;
  private device: Device | null = null;
  private renderer: ShaderPassRenderer | null = null;
  private capturedColor: Texture | null = null;
  private presenter: BackgroundTextureModel | null = null;

  constructor(
    readonly capture: SceneBufferEffect,
    id = 'city-river-reflections',
    private reflectionIntensity = 1.5,
    private passOptions: RiverReflectionPassOptions = {}
  ) {
    this.id = id;
  }

  setup({device}: EffectContext): void {
    this.device = device;
    this.renderer = this.createRenderer(device);
  }

  setQuality(quality: SSRQuality): void {
    if (quality === this.quality) return;
    this.quality = quality;
    this.resetHistory();
    this.renderer?.destroy();
    this.presenter?.destroy();
    this.presenter = null;
    this.capturedColor = null;
    this.renderer = this.device ? this.createRenderer(this.device) : null;
  }

  /** Bound idle accumulation so the initial sample contributes less than one percent. */
  get settlingFrameCount(): number {
    return (
      1 + Math.ceil(Math.log(0.01) / Math.log(SSR_QUALITY_PRESETS[this.quality].historyWeight))
    );
  }

  get needsRedraw(): boolean {
    return Boolean(this.renderer) && this.stableFrames < this.settlingFrameCount;
  }

  requestConvergence(): void {
    this.stableFrames = 0;
  }

  setReflectionIntensity(value: number): void {
    this.reflectionIntensity = value;
    this.resetHistory();
  }

  private createRenderer(device: Device): ShaderPassRenderer {
    return new ShaderPassRenderer(device, {
      shaderPasses: [
        ...(this.passOptions.beforeReflection ?? []),
        createSSRCompositeShaderPass({reprojection: 'camera', quality: this.quality}),
        ...(this.passOptions.afterReflection ?? [])
      ],
      colorFormat: 'rgba16float',
      flipY: true
    });
  }

  preRender(_options: PreRenderOptions): void {}

  postRender(options: PostRenderOptions): Framebuffer {
    const device = this.device!;
    const renderer = this.renderer!;
    const viewport = options.viewports[0];
    if (!viewport) return options.inputBuffer;
    const frame = this.capture.getFrame(viewport.id);
    if (!frame) return options.inputBuffer;
    const {buffer} = frame;
    const {width, height} = buffer;
    if (this.capturedColor !== buffer.colorTexture) {
      this.capturedColor = buffer.colorTexture;
      renderer.resize([width, height]);
      this.resetHistory();
    }
    const commandEncoder = device.commandEncoder;
    const viewRect: [number, number, number, number] = [0, 0, width, height];

    // Deck stores OpenGL clip depth and normalizes view distances by viewport size.
    // The shared SSR tracer expects WebGPU clip depth and metre-sized view positions.
    const viewMatrix = viewport.viewMatrix;
    const viewUnitsPerMeter =
      viewport.distanceScales.unitsPerMeter[2] *
      Math.hypot(viewMatrix[8], viewMatrix[9], viewMatrix[10]);
    const projectionMatrix = new Matrix4([1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0.5, 0, 0, 0, 0.5, 1])
      .multiplyRight(viewport.projectionMatrix)
      .scale(viewUnitsPerMeter);
    const inverseProjectionMatrix = new Matrix4(projectionMatrix).invert();
    const clipDepthConversion = new Matrix4([1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0.5, 0, 0, 0, 0.5, 1]);
    const viewProjection = new Matrix4(clipDepthConversion).multiplyRight(
      viewport.viewProjectionMatrix
    );
    if (
      this.previousViewProjection &&
      viewProjection.some((value, index) => value !== this.previousViewProjection![index])
    ) {
      this.requestConvergence();
    }
    const currentClipToPreviousClip = this.previousViewProjection
      ? new Matrix4(this.previousViewProjection).multiplyRight(new Matrix4(viewProjection).invert())
      : new Matrix4();
    // Large camera changes have little overlapping history. Reset instead of leaving stale radiance.
    if (
      currentClipToPreviousClip.some(
        (value, index) => Math.abs(value - (index % 5 === 0 ? 1 : 0)) > 0.5
      )
    ) {
      this.resetHistory();
    }
    const outputTexture = renderer.renderToTexture({
      sourceTexture: buffer.colorTexture,
      bindings: {depthTexture: buffer.depthTexture, normalTexture: buffer.normalRoughnessTexture},
      uniforms: {
        ...this.passOptions.getUniforms?.(viewport),
        ssrTrace: {
          projectionMatrix,
          inverseProjectionMatrix,
          intensity: this.reflectionIntensity,
          maxDistance: 450,
          thickness: 1.5,
          maxRoughness: 0.8,
          frameIndex: this.historyFrames
        },
        ssrCameraTemporal: {
          currentClipToPreviousClip,
          currentViewToPreviousView: this.previousView
            ? new Matrix4(this.previousView).multiplyRight(new Matrix4(viewMatrix).invert())
            : new Matrix4(),
          previousInverseProjectionMatrix:
            this.previousInverseProjection ?? inverseProjectionMatrix,
          ...(this.historyFrames ? {} : {historyWeight: 0}),
          depthThreshold: 0.01,
          normalThreshold: 0.96
        },
        ssrSpatial: {inverseProjectionMatrix},
        ssrComposite: {
          inverseProjectionMatrix,
          strength: this.debugMode === 3 ? 0 : 1,
          debugMode: this.debugMode === 3 ? 0 : this.debugMode
        }
      }
    });
    if (!outputTexture) return options.inputBuffer;
    this.frameCount++;
    this.historyFrames++;
    this.stableFrames++;
    this.previousViewProjection = viewProjection;
    this.previousView = new Matrix4(viewMatrix);
    this.previousInverseProjection = inverseProjectionMatrix;
    this.presenter ??= new BackgroundTextureModel(device, {
      id: 'city-reflection-presenter',
      backgroundTexture: outputTexture,
      flipY: true
    });
    this.presenter.setProps({backgroundTexture: outputTexture});
    this.presenter.predraw(commandEncoder);
    // This example installs one final postprocess effect. Single-canvas Deck does not
    // pass a target here, so resolve the current canvas explicitly.
    const outputFramebuffer = options.target ?? device.getCanvasContext().getCurrentFramebuffer();
    const compositePass = commandEncoder.beginRenderPass({
      id: 'city-reflection-composite',
      framebuffer: outputFramebuffer,
      parameters: {viewport: viewRect},
      clearColor: false,
      clearDepth: false
    });
    this.presenter.draw(compositePass);
    compositePass.end();
    // This Deck version submits its WebGPU layer pass before postRender runs.
    // Submit the final effect here so the current canvas texture is presented this frame.
    device.submit();
    return outputFramebuffer;
  }

  resetHistory(): void {
    this.renderer?.resetHistory();
    this.historyFrames = 0;
    this.requestConvergence();
    this.previousViewProjection = null;
    this.previousView = null;
    this.previousInverseProjection = null;
  }

  cleanup(): void {
    this.resetHistory();
    this.renderer?.destroy();
    this.presenter?.destroy();
    this.capturedColor = null;
    this.renderer = null;
    this.presenter = null;
    this.device = null;
  }
}
```

## vite.config.ts

```ts
export {default} from '../vite.config';
```
