# v10-experimental/globe-clouds

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/globe-clouds/index.html`

## 页面

```html
<!doctype html>
<html lang="en"><head>
  <!-- luma-example-support -->
  <meta name="luma-example-id" content="deck/globe-clouds" />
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
  <meta charset="utf-8" /><meta name="viewport" content="width=device-width, initial-scale=1" />
  <link rel="icon" href="data:," /><link rel="stylesheet" href="./style.css" />
  <title>Globe weather · luma.gl</title>
</head><body>
  <div id="scene" aria-label="Interactive globe with cloud cover"></div>
  <aside class="luma-example-infobox luma-example-infobox--overlay">
    <p class="eyebrow">luma.gl + deck.gl</p><h1>Globe weather</h1>
    <section class="control-card"><h2>Scene</h2>
      <label>Device<select id="backend" aria-label="Device"><option value="webgpu">WebGPU</option><option value="webgl">WebGL2</option></select></label>
      <label class="toggle">Sun<input id="sun" type="checkbox" checked /></label>
      <label class="toggle">Moon<input id="moon" type="checkbox" checked /></label>
      <label class="toggle">Stars<input id="stars" type="checkbox" checked /></label>
      <div class="sky-actions"><button id="center" type="button">Center</button><button id="look-sun" type="button">Sun</button><button id="look-moon" type="button">Moon</button></div>
      <label class="toggle">Clouds<input id="clouds" type="checkbox" checked /></label>
      <label class="toggle">Animate<input id="animate" type="checkbox" checked /></label>
    </section>
    <section class="control-card"><h2>Cloud cover</h2>
      <label>Coverage<input id="cover" type="range" min="0" max="1" step="0.01" value="0.45" /></label>
      <label>Cloud size<input id="scale" type="range" min="300" max="1800" step="25" value="900" /></label>
      <label>Drift speed<input id="drift" type="range" min="0" max="3" step="0.05" value="1" /></label>
      <label>UTC hour<input id="sunlight" type="range" min="0" max="24" step="0.1" value="13" /></label>
    </section>
    <output id="status" class="selection" aria-live="polite">Preparing the globe…</output>
    <p class="hint">Procedural clouds with accelerated drift.<br />Drag to orbit · Scroll to zoom<br />Sun and moon follow 4 October 2026 UTC</p>
  </aside><script type="module" src="./main.ts"></script>
</body></html>
```

## app.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {Deck, _GlobeView, type MapViewState} from '@deck.gl/core';
import {SkyLayer} from '@deck.gl-community/gpu-layers';
import {DynamicTexture, loadImageBitmap} from '@luma.gl/engine';
import {
  createSkyObserver,
  getSunPosition,
  getMoonPosition,
  getMoonIllumination,
  getMoonLight,
  getSkyDirection,
  skyDirectionToGlobe
} from '@math.gl/sun';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {EarthLayer} from './earth-layer';
import earthImage from '../shared/showcase/globe/earth.jpg';

export function createGlobeCloudScene(
  parent: HTMLDivElement,
  options: DeckExampleDeviceOptions = {}
) {
  const settings = {
    clouds: true,
    animate: true,
    cover: 0.45,
    scale: 900,
    drift: 1,
    sunlight: 13,
    sun: true,
    moon: true,
    stars: true
  };
  const diagnostics = {frames: 0, time: 0, backend: '', error: '', finalized: false};
  const ready = Promise.withResolvers<void>();
  const observer = createSkyObserver({longitude: 20, latitude: 20});
  const date = Date.UTC(2026, 9, 4);
  const getTimestamp = () => date + settings.sunlight * 3600000;
  const initialViewState = {
    longitude: 20,
    latitude: 20,
    zoom: 1.4,
    minZoom: -1.5,
    maxZoom: 8,
    maxPitch: 120,
    pitch: 0,
    bearing: 0
  };
  let earthTexture: DynamicTexture | undefined;
  let lastTimestamp = 0;
  let initialized = false;
  const deviceProps = getDeckExampleProps(options);
  const highDynamicRange =
    (options.device?.type ?? options.deviceType ?? 'webgpu') === 'webgpu' &&
    window.matchMedia('(dynamic-range: high)').matches;
  let viewState: MapViewState = initialViewState;
  const deck = new Deck<_GlobeView>({
    parent,
    ...deviceProps,
    deviceProps: {
      ...deviceProps.deviceProps,
      createCanvasContext: highDynamicRange
        ? {
            colorFormat: 'rgba16float',
            colorSpace: 'display-p3',
            toneMapping: 'extended',
            alphaMode: 'opaque'
          }
        : {alphaMode: 'opaque'}
    },
    views: new _GlobeView({id: 'globe', controller: true}),
    viewState,
    onViewStateChange: ({viewState: nextViewState}) => {
      viewState = nextViewState;
      deck.setProps({viewState});
    },
    layers: [],
    _animate: true,
    onDeviceInitialized: device => {
      diagnostics.backend = device.type;
      earthTexture = new DynamicTexture(device, {
        id: 'globe-earth-texture',
        data: loadImageBitmap(earthImage),
        sampler: {
          minFilter: 'linear',
          magFilter: 'linear',
          addressModeU: 'repeat',
          addressModeV: 'clamp-to-edge'
        }
      });
      earthTexture.ready
        .then(() => {
          if (diagnostics.finalized) return;
          initialized = true;
          updateLayers();
        })
        .catch(reportError);
    },
    onBeforeRender: () => {
      const timestamp = performance.now();
      const elapsed = lastTimestamp ? Math.min((timestamp - lastTimestamp) / 1000, 0.1) : 0;
      lastTimestamp = timestamp;
      if (settings.animate) diagnostics.time += elapsed;
      if (initialized && settings.animate) updateLayers();
    },
    onAfterRender: () => {
      diagnostics.frames++;
      if (initialized) ready.resolve();
    },
    onError: reportError
  });
  function reportError(error: Error): void {
    diagnostics.error = error.message;
    ready.reject(error);
  }
  function updateLayers(): void {
    if (!earthTexture?.isReady || diagnostics.finalized) return;
    const timestamp = getTimestamp();
    const position = getSunPosition(timestamp, observer.latitude, observer.longitude);
    const sunDirection = skyDirectionToGlobe(
      getSkyDirection(position.altitude, position.azimuth),
      observer
    );
    const moon = getMoonPosition(timestamp, observer.latitude, observer.longitude);
    const illumination = getMoonIllumination(timestamp);
    const moonDirection = skyDirectionToGlobe(
      getSkyDirection(moon.altitude, moon.azimuth),
      observer
    );
    // Evaluate a zenith reference; each surface normal determines its own lunar horizon.
    const moonlight = getMoonLight(Math.PI / 2, {
      phaseAngle: Math.acos(2 * illumination.fraction - 1),
      distance: moon.distance
    });
    deck.setProps({
      layers: [
        new EarthLayer({
          id: 'earth',
          texture: earthTexture.texture,
          sunDirection,
          moonDirection,
          moonColor: [moonlight.color[0] * 0.7, moonlight.color[1] * 0.82, moonlight.color[2]],
          moonIntensity: moonlight.intensity * 0.18
        }),
        new SkyLayer({
          id: 'sky',
          timestamp,
          observer,
          time: diagnostics.time,
          atmosphere: false,
          sun: settings.sun && {radiusPixels: 14, radiance: 8, color: [255, 220, 18, 255]},
          moon: settings.moon && {radiusPixels: 18},
          stars: settings.stars && {brightness: 2},
          clouds: settings.clouds && {
            cover: settings.cover,
            scale: settings.scale * 1000,
            // Accelerated drift makes orbital-scale cloud movement visible during a preview.
            velocity: [22000 * settings.drift, 5000 * settings.drift]
          }
        })
      ]
    });
  }
  return {
    deck,
    settings,
    diagnostics,
    ready: ready.promise,
    setClouds(value: boolean) {
      settings.clouds = value;
      updateLayers();
    },
    setAnimate(value: boolean) {
      settings.animate = value;
      lastTimestamp = 0;
      deck.setProps({_animate: value});
    },
    setCover(value: number) {
      settings.cover = value;
      updateLayers();
    },
    setScale(value: number) {
      settings.scale = value;
      updateLayers();
    },
    setDrift(value: number) {
      settings.drift = value;
      updateLayers();
    },
    setSunlight(value: number) {
      settings.sunlight = value;
      updateLayers();
    },
    setSun(value: boolean) {
      settings.sun = value;
      updateLayers();
    },
    setMoon(value: boolean) {
      settings.moon = value;
      updateLayers();
    },
    setStars(value: boolean) {
      settings.stars = value;
      updateLayers();
    },
    lookAtBody(body: 'sun' | 'moon') {
      const position =
        body === 'sun'
          ? getSunPosition(getTimestamp(), observer.latitude, observer.longitude)
          : getMoonPosition(getTimestamp(), observer.latitude, observer.longitude);
      const direction = skyDirectionToGlobe(
        getSkyDirection(position.altitude, position.azimuth),
        observer
      );
      const longitude = (Math.atan2(direction[0], -direction[1]) * 180) / Math.PI;
      const latitude = (Math.asin(direction[2]) * 180) / Math.PI;
      // Keep the planet small and offset the body from its silhouette instead of hiding it behind Earth.
      viewState = {
        ...initialViewState,
        longitude: longitude + 198,
        latitude: -latitude,
        zoom: -1.2
      };
      deck.setProps({viewState});
    },
    centerView() {
      viewState = {...initialViewState};
      deck.setProps({viewState});
    },
    finalize() {
      if (diagnostics.finalized) return;
      diagnostics.finalized = true;
      deck.finalize();
      earthTexture?.destroy();
    }
  };
}
```

## assets.d.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

declare module '*.jpg' {
  const imageUrl: string;
  export default imageUrl;
}
```

## earth-layer.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {Layer, picking, _GlobeViewport, type LayerContext, type LayerProps} from '@deck.gl/core';
import {getGlobeCloudViewUniforms} from '@deck.gl-community/gpu-layers';
import type {RenderPass, Texture} from '@luma.gl/core';
import {Model, SphereGeometry} from '@luma.gl/engine';
import type {ShaderModule} from '@luma.gl/shadertools';
import type {NumberArray3} from '@math.gl/core';

const earthScene = {
  name: 'earthScene',
  uniformTypes: {
    viewProjectionMatrix: 'mat4x4<f32>',
    sunDirection: 'vec3<f32>',
    moonDirection: 'vec3<f32>',
    moonColor: 'vec3<f32>',
    moonIntensity: 'f32',
    camera: 'vec3<f32>'
  },
  source: `struct earthSceneUniforms {
    viewProjectionMatrix: mat4x4f,
    sunDirection: vec3f,
    moonDirection: vec3f,
    moonColor: vec3f,
    moonIntensity: f32,
    camera: vec3f,
  };
    @group(3) @binding(auto) var<uniform> earthScene: earthSceneUniforms;
    @group(3) @binding(auto) var earthTexture: texture_2d<f32>;
    @group(3) @binding(auto) var earthSampler: sampler;`,
  vs: `layout(std140) uniform earthSceneUniforms {
    mat4 viewProjectionMatrix;
    vec3 sunDirection;
    vec3 moonDirection;
    vec3 moonColor;
    float moonIntensity;
    vec3 camera;
  } earthScene;`,
  fs: `layout(std140) uniform earthSceneUniforms {
    mat4 viewProjectionMatrix;
    vec3 sunDirection;
    vec3 moonDirection;
    vec3 moonColor;
    float moonIntensity;
    vec3 camera;
  } earthScene;
    uniform sampler2D earthTexture;`
} as const satisfies ShaderModule;

type EarthLayerProps = LayerProps & {
  texture: Texture;
  sunDirection: NumberArray3;
  moonDirection: NumberArray3;
  moonColor: NumberArray3;
  moonIntensity: number;
};

/** Example-owned surface; the cloud layer also works with other GlobeView terrain layers. */
export class EarthLayer extends Layer<EarthLayerProps> {
  static override layerName = 'EarthLayer';
  static override defaultProps = {
    parameters: {depthCompare: 'less-equal', depthWriteEnabled: true, cullMode: 'none'}
  };
  declare state: {model: Model};
  override getAttributeManager() {
    return null;
  }
  override initializeState({device}: LayerContext): void {
    this.setState({
      model: new Model(device, {
        ...this.getShaders({
          source: SOURCE,
          vs: VERTEX_SHADER,
          fs: FRAGMENT_SHADER,
          modules: [picking, earthScene]
        }),
        id: `${this.id}-surface`,
        geometry: new SphereGeometry({nlat: 96, nlong: 192}),
        bufferLayout: [{name: 'positions', format: 'float32x3'}],
        parameters: {depthCompare: 'less-equal', depthWriteEnabled: true, cullMode: 'none'}
      })
    });
  }
  override getModels(): Model[] {
    return this.state.model ? [this.state.model] : [];
  }
  override draw({renderPass}: {renderPass: RenderPass}): void {
    const viewport = this.context.viewport;
    if (!(viewport instanceof _GlobeViewport)) return;
    const view = getGlobeCloudViewUniforms(viewport);
    this.state.model.shaderInputs.setProps({
      earthScene: {
        viewProjectionMatrix: view.viewProjectionMatrix,
        sunDirection: this.props.sunDirection,
        moonDirection: this.props.moonDirection,
        moonColor: this.props.moonColor,
        moonIntensity: this.props.moonIntensity,
        camera: view.camera
      }
    });
    this.state.model.setBindings({
      earthTexture: this.props.texture,
      ...(this.context.device.type === 'webgpu' ? {earthSampler: this.props.texture.sampler} : {})
    });
    this.state.model.draw(renderPass);
  }
  override finalizeState(context: LayerContext): void {
    this.state.model?.destroy();
    super.finalizeState(context);
  }
}

const SOURCE = /* wgsl */ `
struct EarthVertex {
  @builtin(position) position: vec4f,
  @location(0) normal: vec3f,
};
@vertex fn vertexMain(@location(0) positions: vec3f) -> EarthVertex {
  let position = vec3f(-positions.z, positions.x, positions.y);
  var output: EarthVertex;
  output.normal = position;
  output.position = earthScene.viewProjectionMatrix * vec4f(position, 1.0);
  output.position.z = (output.position.z + output.position.w) * 0.5;
  return output;
}
@fragment fn fragmentMain(input: EarthVertex) -> @location(0) vec4f {
  if (picking.isActive > 0.5) { discard; }
  let normal = normalize(input.normal);
  // The sphere transform reverses winding; reject its far side consistently on both backends.
  if (dot(normal, earthScene.camera - input.normal) <= 0.0) { discard; }
  let coordinates = vec2f(atan2(normal.x, -normal.y) / 6.28318530718 + 0.5, 0.5 - asin(normal.z) / 3.14159265359);
  let surface = textureSample(earthTexture, earthSampler, coordinates).rgb;
  let sunlight = max(dot(normal, normalize(earthScene.sunDirection)), 0.0);
  let moonlight = max(dot(normal, normalize(earthScene.moonDirection)), 0.0) * earthScene.moonIntensity;
  let night = 1.0 - smoothstep(0.0, 0.15, sunlight);
  return vec4f(surface * (vec3f(0.035 + sunlight * 0.965) + earthScene.moonColor * moonlight * night), 1.0);
}`;
const VERTEX_SHADER = /* glsl */ `#version 300 es
in vec3 positions; out vec3 normal;
void main() {
  normal = vec3(-positions.z, positions.x, positions.y);
  gl_Position = earthScene.viewProjectionMatrix * vec4(normal, 1.0);
}`;
const FRAGMENT_SHADER = /* glsl */ `#version 300 es
precision highp float;
in vec3 normal; out vec4 fragColor;
void main() {
  if (picking.isActive > 0.5) discard;
  vec3 direction = normalize(normal);
  if (dot(direction, earthScene.camera - normal) <= 0.0) discard;
  vec2 coordinates = vec2(atan(direction.x, -direction.y) / 6.28318530718 + 0.5, 0.5 - asin(direction.z) / 3.14159265359);
  float sunlight = max(dot(direction, normalize(earthScene.sunDirection)), 0.0);
  float moonlight = max(dot(direction, normalize(earthScene.moonDirection)), 0.0) * earthScene.moonIntensity;
  float night = 1.0 - smoothstep(0.0, 0.15, sunlight);
  fragColor = vec4(texture(earthTexture, coordinates).rgb * (vec3(0.035 + sunlight * 0.965) + earthScene.moonColor * moonlight * night), 1.0);
}`;
```

## main.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {createGlobeCloudScene} from './app';
import {resolveDeckExampleDeviceType} from '../deck-example-device';

declare global {
  interface Window {
    globeCloudScene: ReturnType<typeof createGlobeCloudScene>;
  }
}
const backend = document.querySelector<HTMLSelectElement>('#backend')!;
const status = document.querySelector<HTMLOutputElement>('#status')!;
const deviceType = await resolveDeckExampleDeviceType(
  new URLSearchParams(location.search).get('backend')
);
backend.value = deviceType;
backend.addEventListener('change', () => {
  location.search = `?backend=${backend.value}`;
});
const scene = createGlobeCloudScene(document.querySelector<HTMLDivElement>('#scene')!, {
  deviceType
});
window.globeCloudScene = scene;
for (const [identifier, setter] of [
  ['clouds', scene.setClouds],
  ['sun', scene.setSun],
  ['moon', scene.setMoon],
  ['stars', scene.setStars],
  ['animate', scene.setAnimate]
] as const) {
  const input = document.querySelector<HTMLInputElement>(`#${identifier}`)!;
  input.addEventListener('change', () => setter(input.checked));
}
for (const [identifier, setter] of [
  ['cover', scene.setCover],
  ['scale', scene.setScale],
  ['drift', scene.setDrift],
  ['sunlight', scene.setSunlight]
] as const) {
  const input = document.querySelector<HTMLInputElement>(`#${identifier}`)!;
  input.addEventListener('input', () => setter(Number(input.value)));
}
document
  .querySelector<HTMLButtonElement>('#center')!
  .addEventListener('click', () => scene.centerView());
for (const body of ['sun', 'moon'] as const) {
  document
    .querySelector<HTMLButtonElement>(`#look-${body}`)!
    .addEventListener('click', () => scene.lookAtBody(body));
}
scene.ready
  .then(() => {
    document.body.dataset['ready'] = 'true';
    status.value = `Astronomy sky and cloud cover · ${scene.diagnostics.backend === 'webgpu' ? 'WebGPU' : 'WebGL2'}`;
  })
  .catch(error => {
    document.body.dataset['ready'] = 'error';
    status.value = error instanceof Error ? error.message : String(error);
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
  id: 'deck/globe-clouds',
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
