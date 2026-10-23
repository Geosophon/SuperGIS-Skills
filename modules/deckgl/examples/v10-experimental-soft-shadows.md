# v10-experimental/soft-shadows

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/soft-shadows/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <!-- luma-example-support -->
  <meta name="luma-example-id" content="deck/soft-shadows" />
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
  <title>Riverfront soft shadows · luma.gl</title>
</head>
<body>
  <div id="scene" aria-label="Riverfront with animated sunlight and soft shadows"></div>
  <aside class="luma-example-infobox luma-example-infobox--overlay">
    <p class="eyebrow">luma.gl + deck.gl</p>
    <h1>Riverfront soft shadows</h1>
    <section class="control-card"><h2>Sunlight</h2>
      <label>Device<select id="backend" aria-label="Device"><option value="webgpu">WebGPU</option><option value="webgl">WebGL2</option></select></label>
      <label class="toggle"><input id="animated" type="checkbox" checked /> Animate time</label>
      <label>Time of day<input id="hour" type="range" min="0" max="24" step="0.01" value="6.5" /></label>
      <output id="time" class="selection">06:30 EDT</output>
      <label>Time speed<input id="speed" type="range" min="0.05" max="3" step="0.05" value="0.8" /></label>
    </section>
    <section class="control-card"><h2>Sky</h2>
      <label class="toggle"><input id="show-sun" type="checkbox" checked /> Sun</label>
      <label class="toggle"><input id="show-moon" type="checkbox" checked /> Moon</label>
      <div class="sky-actions"><button id="center" type="button">Center</button><button id="look-sun" type="button">Sun</button><button id="look-moon" type="button">Moon</button></div>
    </section>
    <section class="control-card"><h2>Atmosphere</h2>
      <label class="toggle"><input id="atmosphere" type="checkbox" checked /> Atmospheric sky</label>
      <label>Haze<input id="haze" type="range" min="0" max="5" step="0.1" value="1" /></label>
    </section>
    <section class="control-card"><h2>Clouds</h2>
      <label class="toggle"><input id="clouds" type="checkbox" checked /> Clouds</label>
      <label class="toggle"><input id="cloud-shadows" type="checkbox" checked /> Cloud shadows</label>
      <label class="toggle"><input id="cloud-animated" type="checkbox" checked /> Animate clouds</label>
      <label>Cloud cover<input id="cloud-cover" type="range" min="0" max="1" step="0.01" value="0.4" /></label>
      <label>Wind speed<input id="wind-speed" type="range" min="0" max="80" step="1" value="18" /></label>
      <label>Wind direction<input id="wind-direction" type="range" min="0" max="360" step="1" value="75" /></label>
    </section>
    <section class="control-card"><h2>Shadows</h2>
      <label class="toggle"><input id="shadows" type="checkbox" checked /> Soft shadows</label>
      <label>Softness<input id="softness" type="range" min="0" max="0.06" step="0.001" value="0.018" /></label>
      <label>Quality<select id="quality"><option value="low">Low</option><option value="balanced" selected>Balanced</option><option value="cinematic">Cinematic</option></select></label>
    </section>
    <output id="status" class="selection" aria-live="polite">Preparing the riverfront…</output>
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
import {SunLayer, MoonLayer, CloudLayer, AtmosphereLayer} from '@deck.gl-community/gpu-layers';
import type {CloudProps, AtmosphereProps} from '@luma.gl/shadertools';
import {getMoonPosition, getMoonIllumination, getSkyDirection} from '@math.gl/sun';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {CITY_ORIGIN, makeCityFeatures} from '../river-district-data';
import {RiverfrontShadowEffect, type ShadowSettings} from './shadow-effect';
import {ShadowDistrictLayer} from './shadow-layer';
import {DEFAULT_HOUR, FIRST_HOUR, LAST_HOUR, getRiverfrontSun} from './sun';
import {getSkyCameraState, SKY_FIELD_OF_VIEW} from './sky-camera';
import {getRiverfrontSkyLighting} from '../riverfront-sky-lighting';

export function createRiverfrontSoftShadowScene(
  parent: HTMLDivElement,
  options: DeckExampleDeviceOptions = {}
) {
  const features = makeCityFeatures();
  for (const feature of features) {
    if (feature.kind === 'ground') feature.color = [0.72, 0.73, 0.69];
    if (feature.kind === 'building') feature.color = [0.85, 0.82, 0.75];
    if (feature.kind === 'water') feature.color = [0.14, 0.4, 0.47];
  }
  const settings: ShadowSettings = {
    hour: DEFAULT_HOUR,
    animated: true,
    hoursPerSecond: 0.8,
    enabled: true,
    softness: 0.018,
    quality: 'balanced'
  };
  const diagnostics = {frames: 0, backend: '', error: '', finalized: false};
  let resolveReady: () => void;
  let rejectReady: (error: Error) => void;
  const ready = new Promise<void>((resolve, reject) => {
    resolveReady = resolve;
    rejectReady = reject;
  });
  const shadowEffect = new RiverfrontShadowEffect(features, settings);
  const sky = {sun: true, moon: true};
  const atmosphereSettings = {enabled: true, haze: 1};
  const cloudSettings = {
    enabled: true,
    shadows: true,
    animated: true,
    cover: 0.4,
    windSpeed: 18,
    windDirection: 75,
    time: 0
  };
  function shouldAnimate() {
    return settings.animated || (cloudSettings.enabled && cloudSettings.animated);
  }
  function getMoon(hour: number) {
    const date = new Date(getRiverfrontSun(hour).timestamp);
    const position = getMoonPosition(date, CITY_ORIGIN[1], CITY_ORIGIN[0]);
    const illumination = getMoonIllumination(date);
    const altitude = position.altitude;
    const direction = getSkyDirection(altitude, position.azimuth);
    const limbAngle =
      Math.PI / 2 +
      illumination.angle -
      position.parallacticAngle -
      (illumination.phase > 0.5 ? Math.PI : 0);
    return {direction, phase: illumination.phase, limbAngle, altitude};
  }
  function getClouds(): CloudProps {
    const lighting = getRiverfrontSkyLighting(settings.hour);
    const sun = lighting.sun;
    const daylight = sun.direction[2] > 0;
    return {
      cover: cloudSettings.enabled ? cloudSettings.cover : 0,
      time: cloudSettings.time,
      velocity: [
        Math.sin((cloudSettings.windDirection * Math.PI) / 180) * cloudSettings.windSpeed,
        Math.cos((cloudSettings.windDirection * Math.PI) / 180) * cloudSettings.windSpeed
      ],
      sunDirection: daylight ? [...sun.direction] : [...lighting.moonDirection],
      sunColor: daylight
        ? lighting.sunlight.color
        : [
            lighting.moonColor[0] * lighting.moonIntensity,
            lighting.moonColor[1] * lighting.moonIntensity,
            lighting.moonColor[2] * lighting.moonIntensity
          ]
    };
  }
  function getAtmosphere(): AtmosphereProps {
    return {
      enabled: atmosphereSettings.enabled ? 1 : 0,
      sunDirection: [...getRiverfrontSun(settings.hour).direction],
      haze: atmosphereSettings.haze,
      sunIntensity: 10 * getRiverfrontSkyLighting(settings.hour).sunlight.intensity,
      groundColor: features.find(feature => feature.kind === 'ground')!.color
    };
  }
  function getLayers() {
    const sun = getRiverfrontSun(settings.hour);
    const moon = getMoon(settings.hour);
    return [
      new AtmosphereLayer({
        id: 'riverfront-atmosphere',
        coordinateOrigin: CITY_ORIGIN,
        ...getAtmosphere(),
        visible: atmosphereSettings.enabled
      }),
      new SunLayer({
        id: 'riverfront-sun',
        direction: sun.direction,
        coordinateOrigin: CITY_ORIGIN,
        color: [sun.color[0], sun.color[1], sun.color[2], 255],
        radiusPixels: 14,
        visible: sky.sun
      }),
      new MoonLayer({
        id: 'riverfront-moon',
        direction: moon.direction,
        coordinateOrigin: CITY_ORIGIN,
        phase: moon.phase,
        limbAngle: moon.limbAngle,
        radiusPixels: 18,
        visible: sky.moon
      }),
      new CloudLayer({
        id: 'riverfront-clouds',
        coordinateOrigin: CITY_ORIGIN,
        visible: cloudSettings.enabled,
        ...getClouds()
      }),
      new ShadowDistrictLayer({
        id: 'riverfront-shadow-district',
        data: features,
        features,
        shadowEffect,
        clouds: () => ({...getClouds(), cover: cloudSettings.shadows ? getClouds().cover : 0}),
        atmosphere: getAtmosphere,
        pickable: true,
        coordinateSystem: 'meter-offsets',
        coordinateOrigin: CITY_ORIGIN
      })
    ];
  }
  let lastFrameTime = 0;
  let viewState: MapViewState = getSkyCameraState(
    {
      longitude: CITY_ORIGIN[0],
      latitude: CITY_ORIGIN[1],
      zoom: 15,
      pitch: 80,
      bearing:
        (Math.atan2(
          getRiverfrontSun(DEFAULT_HOUR).direction[0],
          getRiverfrontSun(DEFAULT_HOUR).direction[1]
        ) *
          180) /
          Math.PI -
        12
    },
    parent.clientWidth,
    parent.clientHeight
  );
  const initialViewState = {...viewState};
  const deck = new Deck<MapView>({
    parent,
    ...getDeckExampleProps(options),
    views: new MapView({id: 'riverfront-shadows', fovy: SKY_FIELD_OF_VIEW, controller: true}),
    viewState,
    onViewStateChange: ({viewState: nextViewState}) => {
      viewState = getSkyCameraState(nextViewState, parent.clientWidth, parent.clientHeight);
      deck.setProps({viewState});
    },
    onResize: ({width, height}) => {
      viewState = getSkyCameraState(viewState, width, height);
      deck.setProps({viewState});
    },
    effects: [shadowEffect],
    layers: getLayers(),
    _animate: true,
    onDeviceInitialized: device => {
      diagnostics.backend = device.type;
    },
    onLoad: () => resolveReady(),
    onBeforeRender: () => {
      const now = performance.now();
      if (settings.animated && lastFrameTime) {
        settings.hour =
          FIRST_HOUR +
          ((settings.hour - FIRST_HOUR + ((now - lastFrameTime) / 1000) * settings.hoursPerSecond) %
            (LAST_HOUR - FIRST_HOUR));
      }
      if (lastFrameTime && cloudSettings.enabled && cloudSettings.animated) {
        cloudSettings.time += Math.min(now - lastFrameTime, 1000) / 1000;
      }
      lastFrameTime = now;
      if (shouldAnimate()) deck.setProps({layers: getLayers()});
    },
    onAfterRender: () => {
      diagnostics.frames++;
      parent.dispatchEvent(new Event('sun-frame'));
    },
    onError: error => {
      diagnostics.error ||= error.message;
      rejectReady(error);
    },
    getTooltip: info => info.object?.name ?? null
  });
  return {
    deck,
    settings,
    sky,
    get viewState() {
      return viewState;
    },
    cloudSettings,
    atmosphereSettings,
    shadowEffect,
    diagnostics,
    ready,
    get moon() {
      return getMoon(settings.hour);
    },
    setClouds(enabled: boolean): void {
      cloudSettings.enabled = enabled;
      lastFrameTime = 0;
      deck.setProps({_animate: shouldAnimate(), layers: getLayers()});
      deck.redraw('cloud toggle');
    },
    setCloudAnimated(enabled: boolean): void {
      cloudSettings.animated = enabled;
      lastFrameTime = 0;
      deck.setProps({_animate: shouldAnimate()});
      deck.redraw('cloud animation');
    },
    setCloudShadows(enabled: boolean): void {
      cloudSettings.shadows = enabled;
      deck.setProps({layers: getLayers()});
      deck.redraw('cloud shadows');
    },
    setAtmosphere(enabled: boolean): void {
      atmosphereSettings.enabled = enabled;
      deck.setProps({layers: getLayers()});
      deck.redraw('atmosphere');
    },
    setHaze(value: number): void {
      atmosphereSettings.haze = value;
      deck.setProps({layers: getLayers()});
      deck.redraw('atmospheric haze');
    },
    setCloudTime(value: number): void {
      cloudSettings.time = value;
      lastFrameTime = 0;
      deck.setProps({layers: getLayers()});
      deck.redraw('cloud time');
    },
    setCloudCover(value: number): void {
      cloudSettings.cover = value;
      deck.setProps({layers: getLayers()});
      deck.redraw('cloud cover');
    },
    setWindSpeed(value: number): void {
      cloudSettings.windSpeed = value;
      deck.setProps({layers: getLayers()});
      deck.redraw('cloud wind');
    },
    setWindDirection(value: number): void {
      cloudSettings.windDirection = value;
      deck.setProps({layers: getLayers()});
      deck.redraw('cloud wind direction');
    },
    setSkyBody(body: 'sun' | 'moon', visible: boolean): void {
      sky[body] = visible;
      deck.setProps({layers: getLayers()});
    },
    centerView(): void {
      viewState = getSkyCameraState(initialViewState, parent.clientWidth, parent.clientHeight);
      deck.setProps({viewState});
      deck.redraw('center riverfront');
    },
    lookAtSkyBody(body: 'sun' | 'moon'): void {
      let hour = settings.hour;
      if (body === 'sun' && getRiverfrontSun(hour).direction[2] <= 0) hour = DEFAULT_HOUR;
      if (body === 'moon' && getMoon(hour).direction[2] <= 0) {
        hour =
          Array.from({length: 48}, (_, index) => index / 2).find(value => {
            const altitude = (getMoon(value).altitude * 180) / Math.PI;
            return altitude > 4 && altitude < 15;
          }) ?? settings.hour;
      }
      settings.hour = hour;
      settings.animated = false;
      lastFrameTime = 0;
      const direction = body === 'sun' ? getRiverfrontSun(hour).direction : getMoon(hour).direction;
      viewState = getSkyCameraState(
        {
          longitude: CITY_ORIGIN[0],
          latitude: CITY_ORIGIN[1],
          zoom: 15,
          pitch: 90 + (Math.asin(direction[2]) * 180) / Math.PI,
          bearing: (Math.atan2(direction[0], direction[1]) * 180) / Math.PI
        },
        parent.clientWidth,
        parent.clientHeight
      );
      deck.setProps({_animate: shouldAnimate(), layers: getLayers(), viewState});
      deck.redraw('sky body view');
    },
    get sun() {
      return getRiverfrontSun(settings.hour);
    },
    setHour(hour: number): void {
      settings.hour = Math.max(FIRST_HOUR, Math.min(LAST_HOUR, hour));
      deck.setProps({layers: getLayers()});
      deck.redraw('sun time');
    },
    setAnimated(enabled: boolean): void {
      settings.animated = enabled;
      lastFrameTime = 0;
      deck.setProps({_animate: shouldAnimate()});
      deck.redraw('sun animation');
    },
    setShadows(enabled: boolean): void {
      settings.enabled = enabled;
      deck.setProps({layers: getLayers()});
      deck.redraw('shadow toggle');
    },
    setSoftness(value: number): void {
      settings.softness = value;
      deck.setProps({layers: getLayers()});
      deck.redraw('shadow softness');
    },
    setSpeed(value: number): void {
      settings.hoursPerSecond = value;
    },
    setQuality(value: ShadowSettings['quality']): void {
      settings.quality = value;
      deck.setProps({layers: getLayers()});
      deck.redraw('shadow quality');
    },
    finalize(): void {
      if (diagnostics.finalized) return;
      diagnostics.finalized = true;
      deck.finalize();
    }
  };
}
```

## main.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {createRiverfrontSoftShadowScene} from './app';
import {formatSunHour} from './sun';
import {resolveDeckExampleDeviceType} from '../deck-example-device';

declare global {
  interface Window {
    riverfrontSoftShadowScene: ReturnType<typeof createRiverfrontSoftShadowScene>;
  }
}

const parent = document.querySelector<HTMLDivElement>('#scene')!;
const status = document.querySelector<HTMLOutputElement>('#status')!;
const hourInput = document.querySelector<HTMLInputElement>('#hour')!;
const timeOutput = document.querySelector<HTMLOutputElement>('#time')!;
const backend = document.querySelector<HTMLSelectElement>('#backend')!;
const deviceType = await resolveDeckExampleDeviceType(
  new URLSearchParams(location.search).get('backend')
);
backend.value = deviceType;
backend.addEventListener('change', () => {
  location.search = `?backend=${backend.value}`;
});
const scene = createRiverfrontSoftShadowScene(parent, {deviceType});
window.riverfrontSoftShadowScene = scene;

parent.addEventListener('sun-frame', () => {
  const hour = scene.settings.hour;
  const daylight = Math.max(0, Math.min(1, scene.sun.direction[2] * 3));
  const topColor = [4, 10, 22].map(
    (value, index) => value + daylight * ([36, 72, 99][index] - value)
  );
  const bottomColor = [25, 44, 68].map(
    (value, index) => value + daylight * ([116, 150, 165][index] - value)
  );
  parent.style.background = `linear-gradient(rgb(${topColor.join(',')}), rgb(${bottomColor.join(',')}))`;
  timeOutput.value = formatSunHour(hour);
  if (document.activeElement !== hourInput) hourInput.value = String(hour);
  status.value = `Sun altitude ${((scene.sun.altitude * 180) / Math.PI).toFixed(0)}° · New York, June 21`;
});
hourInput.addEventListener('input', () => {
  scene.setAnimated(false);
  document.querySelector<HTMLInputElement>('#animated')!.checked = false;
  scene.setHour(Number(hourInput.value));
});
for (const [id, setter] of [
  ['animated', scene.setAnimated],
  ['shadows', scene.setShadows],
  ['clouds', scene.setClouds],
  ['cloud-shadows', scene.setCloudShadows],
  ['cloud-animated', scene.setCloudAnimated],
  ['atmosphere', scene.setAtmosphere]
] as const) {
  const input = document.querySelector<HTMLInputElement>(`#${id}`)!;
  input.addEventListener('change', () => setter(input.checked));
}
for (const [id, setter] of [
  ['softness', scene.setSoftness],
  ['speed', scene.setSpeed],
  ['cloud-cover', scene.setCloudCover],
  ['wind-speed', scene.setWindSpeed],
  ['wind-direction', scene.setWindDirection],
  ['haze', scene.setHaze]
] as const) {
  const input = document.querySelector<HTMLInputElement>(`#${id}`)!;
  input.addEventListener('input', () => setter(Number(input.value)));
}
document
  .querySelector<HTMLButtonElement>('#center')!
  .addEventListener('click', () => scene.centerView());
for (const body of ['sun', 'moon'] as const) {
  const input = document.querySelector<HTMLInputElement>(`#show-${body}`)!;
  input.addEventListener('change', () => scene.setSkyBody(body, input.checked));
  document.querySelector<HTMLButtonElement>(`#look-${body}`)!.addEventListener('click', () => {
    scene.lookAtSkyBody(body);
    document.querySelector<HTMLInputElement>('#animated')!.checked = false;
  });
}
const qualityInput = document.querySelector<HTMLSelectElement>('#quality')!;
qualityInput.addEventListener('change', () => {
  const value = qualityInput.value;
  if (value === 'low' || value === 'balanced' || value === 'cinematic') scene.setQuality(value);
});
scene.ready
  .then(() => {
    document.body.dataset['ready'] = 'true';
  })
  .catch(error => {
    status.value = error instanceof Error ? error.message : String(error);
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
  id: 'deck/soft-shadows',
  mobileMode: 'full',
  mobileProfile: 'standard',
  requirements: {backends: ['webgpu']}
} satisfies ExampleSupportDefinition;

export default exampleSupport;
```

## shadow-effect.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {Effect, EffectContext, PreRenderOptions, Viewport} from '@deck.gl/core';
import type {Buffer} from '@luma.gl/core';
import {Model, ShaderInputs} from '@luma.gl/engine';
import {
  ShadowMapRenderer,
  type ShadowCamera,
  type ShadowRenderView,
  type ShadowShaderProps
} from '@luma.gl/experimental';
import type {ShaderModule} from '@luma.gl/shadertools';
import {Matrix4} from '@math.gl/core';
import {CITY_ORIGIN, makeCityMesh, type CityFeature} from '../river-district-data';
import {getRiverfrontSkyLighting} from '../riverfront-sky-lighting';

export type ShadowSettings = {
  hour: number;
  animated: boolean;
  hoursPerSecond: number;
  enabled: boolean;
  softness: number;
  quality: 'low' | 'balanced' | 'cinematic';
};

const casterUniforms = {
  name: 'riverfrontCaster',
  uniformTypes: {viewProjectionMatrix: 'mat4x4<f32>'},
  vs: `layout(std140) uniform riverfrontCasterUniforms { mat4 viewProjectionMatrix; } riverfrontCaster;`,
  source: `struct RiverfrontCasterUniforms { viewProjectionMatrix: mat4x4f };
@group(0) @binding(auto) var<uniform> riverfrontCaster: RiverfrontCasterUniforms;`
} as const satisfies ShaderModule;

/** Fits luma cascades to Deck's camera, with both receivers and casters in local meters. */
export class RiverfrontShadowEffect implements Effect {
  readonly id = 'riverfront-soft-shadows';
  readonly props = {};
  readonly useInPicking = false;
  renderer: ShadowMapRenderer | null = null;
  shadowProps: ShadowShaderProps | null = null;
  viewMatrix = new Matrix4();
  frameCount = 0;
  private vertices: Buffer | null = null;
  private casters: Model[] = [];

  constructor(
    readonly features: readonly CityFeature[],
    readonly settings: ShadowSettings
  ) {}

  setup({device}: EffectContext): void {
    this.renderer = new ShadowMapRenderer(device, {
      quality: this.settings.quality,
      spotLightCapacity: 0,
      pointLightCapacity: 0
    });
    const mesh = makeCityMesh(
      this.features.filter(feature => feature.kind === 'building' || feature.kind === 'bridge')
    );
    this.vertices = device.createBuffer({id: 'riverfront-shadow-casters', data: mesh});
    // Each recorded cascade must retain its own matrix until command submission.
    this.casters = Array.from(
      {length: 4},
      (_, index) =>
        new Model(device, {
          id: `riverfront-caster-${index}`,
          vs: `#version 300 es
in vec3 position;
void main() {
  vec4 clip = riverfrontCaster.viewProjectionMatrix * vec4(position, 1.0);
  gl_Position = vec4(clip.xy, clip.z * 2.0 - clip.w, clip.w);
}`,
          fs: '#version 300 es\nprecision highp float; void main() {}',
          source: `@vertex fn vertexMain(@location(0) position: vec3f) -> @builtin(position) vec4f {
  return riverfrontCaster.viewProjectionMatrix * vec4f(position, 1.0);
}
@fragment fn fragmentMain() {}`,
          shaderInputs: new ShaderInputs({riverfrontCaster: casterUniforms}),
          topology: 'triangle-list',
          vertexCount: mesh.length / 10,
          bufferLayout: [
            {
              name: 'vertices',
              byteStride: 40,
              attributes: [{attribute: 'position', format: 'float32x3', byteOffset: 0}]
            }
          ],
          attributes: {vertices: this.vertices!},
          colorAttachmentFormats: [],
          depthStencilAttachmentFormat: 'depth32float',
          parameters: {depthCompare: 'less-equal', depthWriteEnabled: true, cullMode: 'none'}
        })
    );
  }

  preRender(options: PreRenderOptions): void {
    if (options.isPicking || !this.renderer || !options.viewports[0]) return;
    const camera = getShadowCamera(options.viewports[0]);
    this.viewMatrix = camera.viewMatrix;
    this.renderer.setProps({quality: this.settings.quality});
    const skyLighting = getRiverfrontSkyLighting(this.settings.hour);
    const sunlight = skyLighting.sun.direction[2] > 0;
    this.shadowProps = this.renderer.render({
      camera,
      directionalLights: [
        {
          direction: sunlight ? skyLighting.sun.direction : skyLighting.moonDirection,
          shadowDistance: Math.min(camera.far, 2600),
          casterDistance: 450,
          sourceAngularRadius: Math.max(this.settings.softness, sunlight ? 0 : 0.025),
          cascadeSplitLambda: 0.65,
          cascadeBlendFraction: 0.15,
          normalBias: 0.12,
          depthBias: 2,
          depthBiasSlopeScale: 2,
          strength: this.settings.enabled
            ? sunlight
              ? 1
              : Math.min(0.22, skyLighting.moonIntensity)
            : 0
        }
      ],
      drawShadowCasters: view => this.drawCasters(view)
    });
    this.frameCount++;
  }

  cleanup(): void {
    for (const caster of this.casters) caster.destroy();
    this.casters = [];
    this.vertices?.destroy();
    this.vertices = null;
    this.renderer?.destroy();
    this.renderer = null;
    this.shadowProps = null;
  }

  private drawCasters(view: ShadowRenderView): void {
    const caster = this.casters[view.cascadeIndex ?? 0];
    caster.shaderInputs.setProps({
      riverfrontCaster: {viewProjectionMatrix: view.viewProjectionMatrix}
    });
    caster.setParameters(view.rasterParameters);
    caster.draw(view.renderPass);
  }
}

export function getShadowCamera(viewport: Viewport): ShadowCamera & {viewMatrix: Matrix4} {
  const originCommon = viewport.projectPosition(CITY_ORIGIN);
  const unitsPerMeter = viewport.getDistanceScales(CITY_ORIGIN).unitsPerMeter;
  const viewUnitsPerMeter =
    unitsPerMeter[2] *
    Math.hypot(viewport.viewMatrix[8], viewport.viewMatrix[9], viewport.viewMatrix[10]);
  const viewMatrix = new Matrix4()
    .scale([1 / viewUnitsPerMeter, 1 / viewUnitsPerMeter, 1 / viewUnitsPerMeter])
    .multiplyRight(viewport.viewMatrix)
    .translate(originCommon)
    .scale(unitsPerMeter);
  // Deck uses OpenGL depth; luma's shadow cascade fitting uses WebGPU's [0, 1] clip depth.
  const projectionMatrix = new Matrix4([1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0.5, 0, 0, 0, 0.5, 1])
    .multiplyRight(viewport.projectionMatrix)
    .scale(viewUnitsPerMeter);
  const depthScale = viewport.projectionMatrix[10];
  const depthOffset = viewport.projectionMatrix[14] / viewUnitsPerMeter;
  return {
    viewMatrix,
    projectionMatrix,
    clipDepth: 'zero-to-one',
    near: depthOffset / (depthScale - 1),
    far: depthOffset / (depthScale + 1)
  };
}
```

## shadow-layer.ts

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
import {shadow} from '@luma.gl/experimental';
import {
  lambertMaterial,
  clouds,
  atmosphere,
  type CloudProps,
  type AtmosphereProps,
  type ShaderModule
} from '@luma.gl/shadertools';
import {getMeterOffsetPosition} from '@deck.gl-community/gpu-layers';
import {makeCityMesh, type CityFeature} from '../river-district-data';
import {RiverfrontShadowEffect} from './shadow-effect';
import {getRiverfrontSkyLighting} from '../riverfront-sky-lighting';

type ShadowDistrictLayerProps = LayerProps & {
  features: readonly CityFeature[];
  shadowEffect: RiverfrontShadowEffect;
  clouds: () => CloudProps;
  atmosphere: () => AtmosphereProps;
};

const receiverUniforms = {
  name: 'riverfrontReceiver',
  uniformTypes: {viewMatrix: 'mat4x4<f32>', cameraPosition: 'vec3<f32>'},
  vs: `layout(std140) uniform riverfrontReceiverUniforms { mat4 viewMatrix;
vec3 cameraPosition; } riverfrontReceiver;`,
  fs: `layout(std140) uniform riverfrontReceiverUniforms {
    mat4 viewMatrix;
    vec3 cameraPosition;
  } riverfrontReceiver;`,
  source: `struct RiverfrontReceiverUniforms { viewMatrix: mat4x4f,
cameraPosition: vec3f };
@group(3) @binding(auto) var<uniform> riverfrontReceiver: RiverfrontReceiverUniforms;`
} as const satisfies ShaderModule;

/** Deck projection/picking adapter; luma owns material lighting and shadow filtering. */
export class ShadowDistrictLayer extends Layer<ShadowDistrictLayerProps> {
  static override layerName = 'ShadowDistrictLayer';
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
    this.setState({vertices});
    try {
      const model = new Model(this.context.device, {
        ...this.getShaders({
          source: SOURCE,
          vs: VERTEX_SHADER,
          fs: FRAGMENT_SHADER,
          modules: [
            project32,
            picking,
            lambertMaterial,
            shadow,
            clouds,
            atmosphere,
            receiverUniforms
          ]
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
      this.setState({model});
    } catch (error) {
      this.destroyMesh();
      throw error;
    }
  }

  override getModels(): Model[] {
    return this.state.model ? [this.state.model] : [];
  }

  override draw({renderPass}: {renderPass: RenderPass}): void {
    const effect = this.props.shadowEffect;
    if (!effect.shadowProps) return;
    const skyLighting = getRiverfrontSkyLighting(effect.settings.hour, this.props.clouds().cover);
    this.state.model?.shaderInputs.setProps({
      shadow: effect.shadowProps,
      clouds: {...clouds.defaultUniforms, ...this.props.clouds()},
      atmosphere: {...atmosphere.defaultUniforms, ...this.props.atmosphere()},
      riverfrontReceiver: {
        viewMatrix: effect.viewMatrix,
        cameraPosition: getMeterOffsetPosition(
          this.context.viewport,
          this.props.coordinateOrigin,
          this.context.viewport.cameraPosition
        )
      },
      lambertMaterial: {ambient: 0.3, diffuse: 0.85},
      lighting: skyLighting.lights
    });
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
  @builtin(position) position: vec4f,
  @location(0) color: vec3f,
  @location(1) @interpolate(flat) pickingColor: vec3f,
  @location(2) worldPosition: vec3f,
  @location(3) normal: vec3f,
  @location(4) viewDepth: f32,
};
@vertex fn vertexMain(
  @location(0) position: vec3f, @location(1) normal: vec3f,
  @location(2) color: vec3f, @location(3) featureIndex: f32
) -> CityVertex {
  var output: CityVertex;
  output.position = project_position_to_clipspace(position, vec3f(0.0), vec3f(0.0));
  output.worldPosition = position;
  output.normal = normal;
  output.viewDepth = -(riverfrontReceiver.viewMatrix * vec4f(position, 1.0)).z;
  output.color = color;
  output.pickingColor = picking_getPickingColorFromIndex(u32(featureIndex));
  return output;
}
@fragment fn fragmentMain(input: CityVertex) -> @location(0) vec4f {
  if (picking.isActive > 0.5) {
    if (picking_isColorZero(input.pickingColor)) { discard; }
    return vec4f(input.pickingColor, 1.0);
  }
  let normal = normalize(input.normal);
  let ambient = lambertMaterial.ambient * input.color * lighting.ambientColor;
  let lit = lighting_getLightColor2(input.color, vec3f(0.0), input.worldPosition, normal);
  let visibility = shadow_getDirectionalFactor(input.worldPosition, normal, input.viewDepth) * clouds_getTransmittance(input.worldPosition);
  var color = ambient + (lit - ambient) * visibility;
  if (picking.isHighlightActive > 0.5 && distance(input.pickingColor, picking_normalizeColor(picking.highlightedObjectColor)) < 0.00001) {
    color = mix(color, picking.highlightColor.rgb, picking.highlightColor.a);
  }
  return atmosphere_getColor(vec4f(color, layer.opacity), input.worldPosition, riverfrontReceiver.cameraPosition);
}
`;

const VERTEX_SHADER = /* glsl */ `#version 300 es
in vec3 position;
in vec3 normal;
in vec3 color;
in float featureIndex;
out vec3 surfaceColor;
out vec3 worldPosition;
out vec3 surfaceNormal;
out float viewDepth;
void main() {
  geometry.worldPosition = position;
  geometry.pickingColor = picking_getPickingColorFromIndex(featureIndex);
  vec4 commonPosition;
  gl_Position = project_position_to_clipspace(position, vec3(0.0), vec3(0.0), commonPosition);
  geometry.position = commonPosition;
  DECKGL_FILTER_GL_POSITION(gl_Position, geometry);
  vec4 filterColor = vec4(color, 1.0);
  DECKGL_FILTER_COLOR(filterColor, geometry);
  surfaceColor = color;
  worldPosition = position;
  surfaceNormal = normal;
  viewDepth = -(riverfrontReceiver.viewMatrix * vec4(position, 1.0)).z;
}`;
const FRAGMENT_SHADER = /* glsl */ `#version 300 es
precision highp float;
in vec3 surfaceColor;
in vec3 worldPosition;
in vec3 surfaceNormal;
in float viewDepth;
out vec4 fragColor;
void main() {
  vec3 normal = normalize(surfaceNormal);
  vec3 ambient = material.ambient * surfaceColor * lighting.ambientColor;
  vec3 lit = lighting_getLightColor(surfaceColor, vec3(0.0), worldPosition, normal);
  float visibility = shadow_getDirectionalFactor(worldPosition, normal, viewDepth) * clouds_getTransmittance(worldPosition);
  fragColor = atmosphere_getColor(vec4(ambient + (lit - ambient) * visibility, layer.opacity), worldPosition, riverfrontReceiver.cameraPosition);
  DECKGL_FILTER_COLOR(fragColor, geometry);
}`;
```

## sky-camera.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {WebMercatorViewport, type MapViewState} from '@deck.gl/core';

export const SKY_FIELD_OF_VIEW = 50;
export const MAXIMUM_SKY_PITCH = 165;
const MINIMUM_CAMERA_HEIGHT = 20;

/** Keep the eye above ground while orbiting past the horizon to look up at the sky. */
export function getSkyCameraState<State extends MapViewState>(
  state: State,
  width: number,
  height: number
): State {
  const pitch = Math.max(0, Math.min(MAXIMUM_SKY_PITCH, state.pitch ?? 0));
  // Explicit clipping planes avoid the ground-intersection estimate's singularity at 90 degrees.
  const clipping = {nearZ: 0.01, farZ: 100};
  const viewport = new WebMercatorViewport({
    ...state,
    ...clipping,
    width,
    height,
    pitch,
    fovy: SKY_FIELD_OF_VIEW,
    position: [0, 0, 0]
  });
  const cameraHeight = viewport.cameraPosition[2] / viewport.getDistanceScales().unitsPerMeter[2];
  return {
    ...state,
    ...clipping,
    pitch,
    maxPitch: MAXIMUM_SKY_PITCH,
    position: [0, 0, Math.max(0, MINIMUM_CAMERA_HEIGHT - cameraHeight)]
  };
}
```

## sun.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {getSkyDirection, getSunPosition} from '@math.gl/sun';
import type {NumberArray3} from '@math.gl/core';
import {CITY_ORIGIN} from '../river-district-data';

export const FIRST_HOUR = 0;
export const LAST_HOUR = 24;
export const DEFAULT_HOUR = 6.5;
// June 21 in New York: EDT is UTC minus four hours. Fix the date for reproducible shadows.
const MIDNIGHT_UTC = Date.UTC(2026, 5, 21, 4);

export function getRiverfrontSun(hour: number) {
  const timestamp = MIDNIGHT_UTC + hour * 3_600_000;
  const position = getSunPosition(timestamp, CITY_ORIGIN[1], CITY_ORIGIN[0]);
  const direction = getSkyDirection(position.altitude, position.azimuth);
  const warmth = Math.max(0, 1 - direction[2] * 1.6);
  const color: NumberArray3 = [255, 250 - warmth * 58, 238 - warmth * 105];
  return {direction, color, altitude: position.altitude, timestamp};
}

export function formatSunHour(hour: number): string {
  const totalMinutes = Math.round(hour * 60);
  return `${String(Math.floor(totalMinutes / 60)).padStart(2, '0')}:${String(totalMinutes % 60).padStart(2, '0')} EDT`;
}
```

## vite.config.ts

```ts
export {default} from '../vite.config';
```
