# v10-experimental/flow-particles

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/v10-experimental/flow-particles/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <!-- luma-example-support -->
  <meta name="luma-example-id" content="deck/flow-particles" />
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
  <title>Riverfront flow · luma.gl</title>
</head>
<body>
  <div id="scene" aria-label="Interactive river flow"></div>
  <aside class="luma-example-infobox luma-example-infobox--overlay">
    <p class="eyebrow">luma.gl + deck.gl</p><h1>Riverfront flow</h1>
    <section class="control-card"><h2>Scene</h2>
      <label>Renderer<select id="backend"><option value="webgpu">WebGPU</option><option value="webgl">WebGL2</option></select></label>
      <label class="toggle"><input id="playing" type="checkbox" checked /> Animate</label>
      <label>Field<select id="field"><option value="river">River current</option><option value="eddies">Eddies</option><option value="missing">Missing samples</option><option value="changing">Changing currents</option></select></label>
      <label class="toggle"><input id="northern-section" type="checkbox" checked /> Northern section</label>
    </section>
    <section class="control-card"><h2>Particles</h2>
      <label>Density<select id="count"><option value="2048" selected>2,048</option><option value="8192">8,192</option><option value="32768">32,768</option></select></label>
      <label>Time scale<input id="speed" type="range" min="0.25" max="8" step="0.25" value="2" /></label>
      <label>Trail (s)<input id="trail" type="range" min="0" max="12" step="0.1" value="6" /></label>
      <label>Width (px)<input id="width" type="range" min="0.5" max="4" step="0.25" value="1.5" /></label>
      <button id="reset" type="button">Reset particles</button>
    </section>
    <output id="selection" class="selection" aria-live="polite">Click a particle to inspect</output>
    <p class="hint" id="status">GPU advection · velocities in metres/second.<br />Drag to move · Scroll to zoom<br />Shift + drag to orbit</p>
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
import {assert, type Device} from '@luma.gl/core';
import {FlowParticleLayer} from '@deck.gl-community/gpu-layers';
import {
  FlowFieldAtlas,
  FlowParticleSimulation,
  type FlowParticleStepResult
} from '@luma.gl/experimental';
import {CITY_ORIGIN, makeCityFeatures} from '../river-district-data';
import {getDeckExampleProps, type DeckExampleDeviceOptions} from '../deck-example-device';
import {RIVERFRONT_VIEW_LIMITS} from '../riverfront-view';
import {RiverDistrictLayer} from '../river-district-layer';

const BOUNDS = [-84, -620, 84, 620] as const;
export type FlowPattern = 'river' | 'eddies' | 'missing' | 'changing';

export function createFlowScene(parent: HTMLDivElement, options: DeckExampleDeviceOptions = {}) {
  const buildings = makeCityFeatures();
  for (const feature of buildings) {
    if (feature.kind === 'water') feature.color = [0.035, 0.15, 0.2];
    else
      feature.color = [feature.color[0] * 0.65, feature.color[1] * 0.65, feature.color[2] * 0.65];
  }
  let device: Device | null = null;
  let fieldAtlas: FlowFieldAtlas | null = null;
  let northernSection = true;
  let fieldTime = 0;
  let fieldTick = -1;
  let simulation: FlowParticleSimulation | null = null;
  let particles: FlowParticleStepResult | null = null;
  let particleCount = 2048;
  let pattern: FlowPattern = 'river';
  let playing = true;
  let speed = 2;
  let trailSeconds = 6;
  let widthPixels = 1.5;
  let previousTime = 0;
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
    selected: -1,
    finalized: false,
    advancedTime: 0,
    droppedTime: 0,
    submissionMilliseconds: 0,
    fieldTime: 0,
    fieldUpdates: 0
  };
  const deckDeviceProps = getDeckExampleProps(options);
  const deck = new Deck({
    parent,
    ...deckDeviceProps,
    deviceProps: {
      ...deckDeviceProps.deviceProps,
      createCanvasContext: {alphaMode: 'opaque'},
      webgl: {alpha: false}
    },
    views: new MapView({controller: true}),
    initialViewState: {
      ...RIVERFRONT_VIEW_LIMITS,
      longitude: CITY_ORIGIN[0],
      latitude: CITY_ORIGIN[1],
      zoom: 15.6,
      pitch: 50,
      bearing: -25
    },
    layers: [],
    _animate: true,
    onDeviceInitialized: nextDevice => {
      device = nextDevice;
      diagnostics.backend = device.type;
      rebuildSimulation();
    },
    onLoad: () => {
      updateLayers();
      resolveReady();
    },
    onBeforeRender: () => {
      const now = performance.now();
      const elapsed = previousTime ? (now - previousTime) / 1000 : 1 / 60;
      previousTime = now;
      if (simulation && playing) {
        if (pattern === 'changing' && Math.floor(fieldTime * 2) !== fieldTick) updateField();
        particles = simulation.step(elapsed * speed);
        fieldTime += particles.advancedTime;
        diagnostics.fieldTime = fieldTime;
        diagnostics.submissionMilliseconds = performance.now() - now;
        diagnostics.advancedTime += particles.advancedTime;
        diagnostics.droppedTime += particles.droppedTime;
      }
    },
    onAfterRender: () => {
      diagnostics.frames++;
    },
    onError: error => {
      diagnostics.error ||= error.message;
      rejectReady(error);
    },
    onClick: info => {
      diagnostics.selected = info.layer?.id === 'particles' ? info.index : -1;
      parent.dispatchEvent(new Event('flow-selection'));
    },
    getTooltip: info =>
      info.layer?.id === 'particles' ? `Particle ${info.index}` : info.object?.name || null
  });
  function rebuildSimulation() {
    if (!device) return;
    if (!fieldAtlas) {
      fieldAtlas = new FlowFieldAtlas(device, {
        bounds: BOUNDS,
        coordinates: 'cartesian',
        tileSize: [64, 64],
        tileCount: [1, 4]
      });
      updateField();
    }
    const nextSimulation = new FlowParticleSimulation(device, {
      particleCount,
      field: fieldAtlas.field,
      seed: 29,
      lifetime: 90
    });
    const previousSimulation = simulation;
    simulation = nextSimulation;
    particles = simulation.step(1 / 60);
    previousSimulation?.destroy();
    previousTime = 0;
  }
  function updateField() {
    if (!fieldAtlas) return;
    fieldTick = Math.floor(fieldTime * 2);
    for (let row = 0; row < 4; row++) {
      if (row === 3 && !northernSection) fieldAtlas.clearTile(0, row);
      else writeFlowFieldTile(fieldAtlas, row, pattern, fieldTick / 2);
    }
    diagnostics.fieldUpdates++;
  }
  function updateLayers() {
    if (!particles) return;
    const projection = {
      coordinateSystem: 'meter-offsets',
      coordinateOrigin: CITY_ORIGIN
    };
    deck.setProps({
      layers: [
        new RiverDistrictLayer({
          id: 'buildings',
          features: buildings,
          data: buildings,
          pickable: true,
          ...projection
        }),
        new FlowParticleLayer({
          id: 'particles',
          particles: () => {
            assert(particles);
            return particles;
          },
          particleCount,
          bounds: BOUNDS,
          widthPixels,
          trailSeconds,
          altitude: 1,
          color: [0.45, 0.93, 0.88, 0.9],
          pickable: true,
          ...projection
        })
      ]
    });
  }
  return {
    deck,
    diagnostics,
    ready,
    get simulation() {
      return simulation;
    },
    get fieldAtlas() {
      return fieldAtlas;
    },
    get particles() {
      return particles;
    },
    setPlaying(value: boolean) {
      playing = value;
      previousTime = 0;
      deck.setProps({_animate: playing});
    },
    setSpeed(value: number) {
      speed = value;
    },
    setTrail(value: number) {
      trailSeconds = value;
      updateLayers();
    },
    setWidth(value: number) {
      widthPixels = value;
      updateLayers();
    },
    setCount(value: number) {
      particleCount = value;
      rebuildSimulation();
      updateLayers();
    },
    setPattern(value: FlowPattern) {
      if (!device || !simulation) return;
      pattern = value;
      updateField();
      particles = simulation.step(1 / 60);
      updateLayers();
    },
    setNorthernSection(value: boolean) {
      northernSection = value;
      if (!fieldAtlas || !simulation) return;
      if (value) writeFlowFieldTile(fieldAtlas, 3, pattern, fieldTick / 2);
      else fieldAtlas.clearTile(0, 3);
      diagnostics.fieldUpdates++;
      particles = simulation.step(1 / 60);
      updateLayers();
    },
    reset() {
      fieldTime = 0;
      diagnostics.fieldTime = 0;
      previousTime = 0;
      updateField();
      simulation?.reset();
      particles = simulation?.step(1 / 60) ?? null;
      updateLayers();
    },
    finalize() {
      if (diagnostics.finalized) return;
      diagnostics.finalized = true;
      deck.finalize();
      simulation?.destroy();
      fieldAtlas?.destroy();
    }
  };
}

function writeFlowFieldTile(
  atlas: FlowFieldAtlas,
  tileRow: number,
  pattern: FlowPattern,
  time: number
): void {
  const [width, height] = atlas.tileSize;
  const fullHeight = height * atlas.tileCount[1];
  const data = new Float32Array(width * height * 4);
  for (let row = 0; row < height; row++) {
    for (let column = 0; column < width; column++) {
      const east = BOUNDS[0] + (column / (width - 1)) * (BOUNDS[2] - BOUNDS[0]);
      const north =
        BOUNDS[1] + ((tileRow * height + row) / (fullHeight - 1)) * (BOUNDS[3] - BOUNDS[1]);
      const bankFalloff = Math.max(0.05, 1 - (east / 84) ** 2);
      const index = (row * width + column) * 4;
      data[index] =
        pattern === 'eddies'
          ? 5 * Math.sin(north / 55) * bankFalloff
          : Math.sin(north / 100) * bankFalloff;
      data[index + 1] =
        pattern === 'eddies'
          ? 3 + 6 * Math.sin(east / 35) * Math.cos(north / 55)
          : 3 + 5 * bankFalloff;
      if (pattern === 'changing') {
        data[index] += 3 * Math.sin(time * 0.35 + north / 180) * bankFalloff;
        data[index + 1] *= 0.35 + 0.65 * Math.cos(time * 0.4);
      }
      data[index + 2] = pattern === 'missing' && Math.hypot(east * 1.5, north - 100) < 75 ? 0 : 1;
    }
  }
  atlas.writeTile(0, tileRow, data);
}
```

## main.ts

```ts
// luma.gl
// SPDX-License-Identifier: MIT
// SPDX-FileCopyrightText: Copyright (c) vis.gl contributors

import {createFlowScene} from './app';
import {resolveDeckExampleDeviceType} from '../deck-example-device';

declare global {
  interface Window {
    flowScene: ReturnType<typeof createFlowScene>;
  }
}
const parent = document.querySelector<HTMLDivElement>('#scene')!;
const backend = document.querySelector<HTMLSelectElement>('#backend')!;
const deviceType = await resolveDeckExampleDeviceType(
  new URLSearchParams(location.search).get('backend')
);
backend.value = deviceType;
const scene = createFlowScene(parent, {deviceType});
window.flowScene = scene;
backend.addEventListener('change', () => {
  location.search = `?backend=${backend.value}`;
});
const playing = document.querySelector<HTMLInputElement>('#playing')!;
playing.addEventListener('change', () => scene.setPlaying(playing.checked));
const field = document.querySelector<HTMLSelectElement>('#field')!;
field.addEventListener('change', () =>
  scene.setPattern(
    field.value === 'changing'
      ? 'changing'
      : field.value === 'eddies'
        ? 'eddies'
        : field.value === 'missing'
          ? 'missing'
          : 'river'
  )
);
const northernSection = document.querySelector<HTMLInputElement>('#northern-section')!;
northernSection.addEventListener('change', () => scene.setNorthernSection(northernSection.checked));
const count = document.querySelector<HTMLSelectElement>('#count')!;
count.addEventListener('change', () => scene.setCount(Number(count.value)));
for (const [identifier, setter] of [
  ['speed', scene.setSpeed],
  ['trail', scene.setTrail],
  ['width', scene.setWidth]
] as const) {
  const input = document.querySelector<HTMLInputElement>(`#${identifier}`)!;
  input.addEventListener('input', () => setter(Number(input.value)));
}
document.querySelector('#reset')!.addEventListener('click', () => scene.reset());
parent.addEventListener('flow-selection', () => {
  document.querySelector('#selection')!.textContent =
    scene.diagnostics.selected >= 0
      ? `Particle ${scene.diagnostics.selected}`
      : 'Click a particle to inspect';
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
  id: 'deck/flow-particles',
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
