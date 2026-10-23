# v10-experimental/depth-of-field

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/depth-of-field/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <!-- luma-example-support -->
  <meta name="luma-example-id" content="deck/depth-of-field" />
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
  <title>Riverfront depth of field · luma.gl</title>
</head>
<body>
  <div id="scene" aria-label="Riverfront rendered with luma.gl screen-space effects"></div>
  <aside class="luma-example-infobox luma-example-infobox--overlay">
    <p class="eyebrow">luma.gl + deck.gl</p>
    <h1>Riverfront depth of field</h1>
    <section class="control-card"><h2>Scene</h2>
      <label>Renderer<select id="backend" aria-label="Renderer"><option value="webgpu">WebGPU</option></select></label>
      <label class="toggle"><input id="enabled" type="checkbox" checked /> Depth of field</label>
      <label class="toggle"><input id="automatic" type="checkbox" checked /> Automatic focus</label>
      <label>Lens blur<input id="blur" type="range" min="0" max="60" step="1" value="24" /></label>
    </section>
    <output id="status" class="selection" aria-live="polite">Preparing the riverfront…</output>
    <p class="hint">Click a building to focus<br />Drag to move · Scroll to zoom<br />Shift + drag to orbit</p>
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

import {Deck, MapView, type Viewport} from '@deck.gl/core';
import {SceneBufferEffect, ShaderPassEffect} from '@deck.gl-community/gpu-layers';
import {dofCompositeShaderPass} from '@luma.gl/effects';
import {Matrix4} from '@math.gl/core';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {RIVERFRONT_VIEW_LIMITS} from '../riverfront-view';
import {CITY_ORIGIN, makeCityFeatures, type CityFeature} from '../river-district-data';
import {RiverDistrictLayer} from '../river-district-layer';
import {FocusController} from './focus-controller';

/** Reuses luma.gl's depth-of-field pipeline with the auxiliary depth captured from Deck. */
export function createRiverfrontDepthOfFieldScene(
  parent: HTMLDivElement,
  options: DeckExampleDeviceOptions = {}
) {
  const features = makeCityFeatures();
  const focus = new FocusController();
  const settings = {enabled: true, blur: 24};
  const diagnostics = {
    frames: 0,
    backend: '',
    error: '',
    finalized: false,
    focusedBuilding: '',
    focusDistance: 0,
    targetDistance: 0
  };
  let resolveReady!: () => void;
  let rejectReady!: (error: Error) => void;
  const ready = new Promise<void>((resolve, reject) => {
    resolveReady = resolve;
    rejectReady = reject;
  });
  const startTime = performance.now();
  const capture = new SceneBufferEffect({
    id: 'depth-of-field-buffers',
    colorFormat: 'rgba8unorm',
    getLayerOptions: layer => (layer instanceof RiverDistrictLayer ? {mode: 'opaque'} : null)
  });
  const effect = new ShaderPassEffect({
    id: 'riverfront-depth-of-field',
    shaderPasses: [dofCompositeShaderPass],
    colorFormat: 'rgba8unorm',
    getRenderOptions: options => {
      const viewport = options.viewports[0];
      if (!viewport) return null;
      const frame = capture.getFrame(viewport.id);
      if (!frame) return null;
      const time = (performance.now() - startTime) / 1000;
      const distances = features.map(feature => getFeatureDistance(viewport, feature));
      const candidates = features
        .flatMap((feature, index) => {
          if (feature.kind !== 'building') return [];
          const position = getFeaturePosition(viewport, feature);
          const clipPosition = new Matrix4(viewport.viewProjectionMatrix).transform(position);
          return clipPosition[3] > 0 &&
            Math.abs(clipPosition[0] / clipPosition[3]) < 0.95 &&
            Math.abs(clipPosition[1] / clipPosition[3]) < 0.9
            ? [index]
            : [];
        })
        .sort((first, second) => distances[first] - distances[second]);
      // Visit alternating near/far buildings, traversing the whole visible set.
      const tour: number[] = [];
      for (let index = 0; index < Math.ceil(candidates.length / 2); index++) {
        tour.push(candidates[index]);
        const oppositeIndex = candidates.length - index - 1;
        if (oppositeIndex !== index) tour.push(candidates[oppositeIndex]);
      }
      focus.updateSelection(time, tour);
      if (focus.selectedIndex < 0) return null;
      const depthScale = viewport.projectionMatrix[10];
      const depthOffset = viewport.projectionMatrix[14];
      const nearPlane = depthOffset / (depthScale - 1);
      const farPlane = depthOffset / (depthScale + 1);
      const targetDistance = Math.max(nearPlane, distances[focus.selectedIndex]);
      const focusDistance = focus.updateDistance(time, targetDistance);
      diagnostics.focusedBuilding = features[focus.selectedIndex].name;
      const viewUnitsPerMeter =
        viewport.distanceScales.unitsPerMeter[2] *
        Math.hypot(viewport.viewMatrix[8], viewport.viewMatrix[9], viewport.viewMatrix[10]);
      diagnostics.focusDistance = focusDistance / viewUnitsPerMeter;
      diagnostics.targetDistance = targetDistance / viewUnitsPerMeter;
      return {
        sourceTexture: frame.buffer.colorTexture,
        bindings: {depthTexture: frame.buffer.depthTexture},
        uniforms: {
          dof: {
            depthRange: [nearPlane, farPlane],
            focusDistance,
            // An artistic miniature lens: blur scales with relative distance, in physical pixels.
            blurCoefficient: settings.enabled ? (settings.blur * frame.buffer.height) / 800 : 0,
            pixelsPerMillimeter: 1
          }
        }
      };
    }
  });
  const deck = new Deck({
    parent,
    ...getDeckExampleProps(options),
    views: new MapView({id: 'riverfront', controller: true}),
    initialViewState: {
      ...RIVERFRONT_VIEW_LIMITS,
      longitude: CITY_ORIGIN[0],
      latitude: CITY_ORIGIN[1],
      zoom: 15.9,
      pitch: 62,
      bearing: -18
    },
    layers: [
      new RiverDistrictLayer({
        id: 'riverfront-city',
        features,
        data: features,
        pickable: true,
        coordinateSystem: 'meter-offsets',
        coordinateOrigin: CITY_ORIGIN
      })
    ],
    effects: [capture, effect],
    _animate: true,
    onDeviceInitialized: device => {
      diagnostics.backend = device.type;
    },
    onLoad: () => resolveReady(),
    onAfterRender: () => {
      diagnostics.frames++;
    },
    onError: error => {
      diagnostics.error ||= error.message;
      rejectReady(error);
    },
    onClick: info => {
      const feature: CityFeature | undefined = info.object;
      if (feature?.kind === 'building') focus.select(features.indexOf(feature));
    },
    getTooltip: info => (info.object?.kind === 'building' ? `Focus on ${info.object.name}` : null)
  });
  return {
    deck,
    capture,
    effect,
    focus,
    settings,
    diagnostics,
    features,
    ready,
    setAutomatic(enabled: boolean): void {
      focus.setAutomatic(enabled, (performance.now() - startTime) / 1000);
    },
    finalize(): void {
      if (diagnostics.finalized) return;
      diagnostics.finalized = true;
      deck.finalize();
    }
  };
}

function getFeaturePosition(
  viewport: Viewport,
  feature: CityFeature
): [number, number, number, number] {
  const origin = viewport.projectPosition(CITY_ORIGIN);
  const unitsPerMeter = viewport.distanceScales.unitsPerMeter;
  return [
    origin[0] + feature.center[0] * unitsPerMeter[0],
    origin[1] + feature.center[1] * unitsPerMeter[1],
    origin[2] + (feature.center[2] + feature.size[2] * 0.6) * unitsPerMeter[2],
    1
  ];
}

function getFeatureDistance(viewport: Viewport, feature: CityFeature): number {
  return -new Matrix4(viewport.viewMatrix).transform(getFeaturePosition(viewport, feature))[2];
}
```

## focus-controller.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

/** Smoothly racks focus in reciprocal distance (diopters), with an optional five-second tour. */
export class FocusController {
  automatic = true;
  selectedIndex = -1;
  private nextSelectionTime = 0;
  private lastUpdateTime?: number;
  private inverseDistance?: number;

  select(index: number): void {
    this.selectedIndex = index;
    this.automatic = false;
  }

  setAutomatic(enabled: boolean, time: number): void {
    this.automatic = enabled;
    this.nextSelectionTime = time + 5;
  }

  updateSelection(time: number, candidates: readonly number[]): void {
    if (!this.automatic || !candidates.length) return;
    if (this.selectedIndex >= 0 && time < this.nextSelectionTime) return;
    const currentIndex = candidates.indexOf(this.selectedIndex);
    this.selectedIndex = candidates[(currentIndex + 1) % candidates.length];
    this.nextSelectionTime = time + 5;
  }

  updateDistance(time: number, targetDistance: number): number {
    const targetInverseDistance = 1 / Math.max(targetDistance, 0.0001);
    if (this.inverseDistance === undefined) this.inverseDistance = targetInverseDistance;
    const elapsed = this.lastUpdateTime === undefined ? 0 : Math.max(0, time - this.lastUpdateTime);
    // Frame-rate-independent easing also follows the focused building while the camera moves.
    const blend = 1 - Math.exp(-elapsed / 0.65);
    this.inverseDistance += (targetInverseDistance - this.inverseDistance) * blend;
    this.lastUpdateTime = time;
    return 1 / this.inverseDistance;
  }
}
```

## main.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {createRiverfrontDepthOfFieldScene} from './app';

declare global {
  interface Window {
    riverfrontDepthOfFieldScene: ReturnType<typeof createRiverfrontDepthOfFieldScene>;
  }
}
const parent = document.querySelector<HTMLDivElement>('#scene')!;
const status = document.querySelector<HTMLOutputElement>('#status')!;
const automatic = document.querySelector<HTMLInputElement>('#automatic')!;
const enabled = document.querySelector<HTMLInputElement>('#enabled')!;
const blur = document.querySelector<HTMLInputElement>('#blur')!;
const scene = createRiverfrontDepthOfFieldScene(parent);
window.riverfrontDepthOfFieldScene = scene;
automatic.addEventListener('change', () => scene.setAutomatic(automatic.checked));
enabled.addEventListener('change', () => {
  scene.settings.enabled = enabled.checked;
});
blur.addEventListener('input', () => {
  scene.settings.blur = Number(blur.value);
});
const statusTimer = window.setInterval(() => {
  automatic.checked = scene.focus.automatic;
  if (scene.diagnostics.focusedBuilding) {
    status.value = `${scene.focus.automatic ? 'Tour' : 'Focus'}: ${scene.diagnostics.focusedBuilding} · ${Math.round(scene.diagnostics.focusDistance)} m`;
  }
}, 100);
scene.ready
  .then(() => {
    document.body.dataset['ready'] = 'true';
  })
  .catch(error => {
    status.value = error instanceof Error ? error.message : String(error);
    document.body.dataset['ready'] = 'error';
  });
window.addEventListener('pagehide', () => {
  window.clearInterval(statusTimer);
  scene.finalize();
});
```

## mobile-support.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import type {ExampleSupportDefinition} from '../shared/example-support';

const exampleSupport = {
  id: 'deck/depth-of-field',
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
