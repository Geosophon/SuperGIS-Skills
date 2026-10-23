# website/google-3d

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/google-3d/index.html`

## 页面

```html
<!doctype html>
<html>
  <head>
    <meta charset='UTF-8' />
    <title>google-maps-example</title>
    <style>
      body {
        font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
        font-size: 13px;
        -webkit-font-smoothing: antialiased;
        margin:0;
        padding:0;
        overflow:hidden;
      }
      #app {
        width: 100vw;
        height: 100vh;
      }
      .deck-tooltip {
        white-space: nowrap;
      }
    </style>
  </head>
  <body>
    <div id="app"></div>
  </body>
  <script type="module">
    import {renderToDOM} from './app.js';
    renderToDOM(document.getElementById('app'));
  </script>
</html>
```

## app.js

```js
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

/* global fetch, requestAnimationFrame, cancelAnimationFrame */
import {GoogleMapsOverlay as DeckOverlay} from '@deck.gl/google-maps';
import {ScenegraphLayer} from '@deck.gl/mesh-layers';
import {PathLayer} from '@deck.gl/layers';
import {Loader} from '@googlemaps/js-api-loader';

import TripBuilder from './trip-builder';

// Set your Google Maps API key here or via environment variable
const GOOGLE_MAPS_API_KEY = process.env.GoogleMapsAPIKey; // eslint-disable-line
const GOOGLE_MAP_ID = process.env.GoogleMapsMapId; // eslint-disable-line

const DATA_URL =
  'https://raw.githubusercontent.com/visgl/deck.gl-data/master/examples/google-3d/trips.json'; // eslint-disable-line
const MODEL_URL =
  'https://raw.githubusercontent.com/visgl/deck.gl-data/master/examples/google-3d/truck.gltf'; // eslint-disable-line

export async function renderToDOM(
  container,
  options = {
    tracking: true,
    showPaths: true
  }
) {
  const loader = new Loader({apiKey: GOOGLE_MAPS_API_KEY});
  const googlemaps = await loader.importLibrary('maps');

  const resp = await fetch(DATA_URL);
  const data = await resp.json();

  const map = new googlemaps.Map(container, {
    center: {lng: -95.36403, lat: 29.756433},
    zoom: 19,
    heading: 0,
    tilt: 45,
    isFractionalZoomEnabled: true,
    mapId: GOOGLE_MAP_ID,
    mapTypeControlOptions: {
      mapTypeIds: ['roadmap', 'terrain']
    },
    streetViewControl: false
  });

  const overlay = new DeckOverlay({});
  overlay.setMap(map);

  const stopAnimation = startAnimation(map, overlay, data, options);

  return {
    update: newOpts => Object.assign(options, newOpts),
    remove: () => {
      stopAnimation();
      overlay.finalize();
    }
  };
}

function startAnimation(map, overlay, data, options) {
  const trips = data.map(waypoints => new TripBuilder({waypoints, loop: true}));
  let timestamp = 0;
  let animation = null;

  const onAnimationFrame = () => {
    timestamp += 0.02;

    const frame = trips.map(trip => trip.getFrame(timestamp));

    // Set the camera to follow the first truck
    if (options.tracking) {
      map.moveCamera({
        center: {lat: frame[0].point[1], lng: frame[0].point[0]},
        heading: frame[0].heading
      });
    }

    const layers = [
      options.showPaths &&
        new PathLayer({
          id: 'trip-lines',
          data: trips,
          getPath: d => d.keyframes.map(f => f.point),
          getColor: _ => [128 * Math.random(), 255 * Math.random(), 255],
          jointRounded: true,
          opacity: 0.5,
          getWidth: 0.5
        }),
      new ScenegraphLayer({
        id: 'truck',
        data: frame,
        scenegraph: MODEL_URL,
        sizeScale: 2,
        getPosition: d => d.point,
        getTranslation: [0, 0, 1],
        getOrientation: d => [0, 180 - d.heading, 90],
        _lighting: 'pbr'
      })
    ];
    overlay.setProps({layers});

    animation = requestAnimationFrame(onAnimationFrame);
  };
  onAnimationFrame();

  return () => cancelAnimationFrame(animation);
}
```

## trip-builder.js

```js
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

import getDistance from '@turf/rhumb-distance';
import getBearing from '@turf/rhumb-bearing';

export default class TripBuilder {
  constructor({
    waypoints,
    speed = 10, // meters
    turnSpeed = 45, // degrees
    loop = false
  }) {
    this.keyframes = [];
    this.speed = speed;
    this.turnSpeed = turnSpeed;
    this.loop = loop;
    this.totalTime = 0;

    for (const p of waypoints) {
      this._moveTo(p);
    }
    if (loop && waypoints.length > 2) {
      this._moveTo(waypoints[0]);
      this._turnTo(this.keyframes[0].heading);
    }
  }

  _moveTo(point) {
    if (this.keyframes.length === 0) {
      this.keyframes.push({
        point,
        time: 0
      });
      return;
    }

    const prevKeyframe = this.keyframes[this.keyframes.length - 1];
    const distance = getDistance(prevKeyframe.point, point, {units: 'kilometers'}) * 1000;
    const heading = getBearing(prevKeyframe.point, point);

    if (distance < 0.1) {
      return;
    }
    if (prevKeyframe.heading === undefined) {
      prevKeyframe.heading = heading;
    } else {
      this._turnTo(heading);
    }

    const duration = distance / this.speed;

    this.keyframes.push({
      point,
      heading,
      time: (this.totalTime += duration)
    });
  }

  _turnTo(heading) {
    const prevKeyframe = this.keyframes[this.keyframes.length - 1];
    const angle = Math.abs(getTurnAngle(prevKeyframe.heading, heading));

    if (angle > 0) {
      const duration = angle / this.turnSpeed;
      this.keyframes.push({
        point: prevKeyframe.point,
        heading,
        time: (this.totalTime += duration)
      });
    }
  }

  getFrame(timestamp) {
    timestamp = this.loop ? timestamp % this.totalTime : Math.min(timestamp, this.totalTime);
    const i = this.keyframes.findIndex(s => s.time >= timestamp);
    const startState = this.keyframes[i - 1];
    const endState = this.keyframes[i];
    const r = (timestamp - startState.time) / (endState.time - startState.time);

    return {
      point: [
        startState.point[0] * (1 - r) + endState.point[0] * r,
        startState.point[1] * (1 - r) + endState.point[1] * r
      ],
      heading: startState.heading + getTurnAngle(startState.heading, endState.heading) * r
    };
  }
}

function getTurnAngle(startHeading, endHeading) {
  let turnAngle = endHeading - startHeading;
  if (turnAngle < -180) turnAngle += 360;
  if (turnAngle > 180) turnAngle -= 360;
  return turnAngle;
}
```

## vite.config.js

```js
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

export default {
  define: {
    'process.env.GoogleMapsAPIKey': JSON.stringify(process.env.GoogleMapsAPIKey),
    'process.env.GoogleMapsMapId': JSON.stringify(process.env.GoogleMapsMapId)
  }
};
```
