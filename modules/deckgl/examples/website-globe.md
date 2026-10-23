# website/globe

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/globe/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>deck.gl Example</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style>
      html,
      body,
      #app {
        margin: 0;
        width: 100%;
        height: 100%;
        overflow: hidden;
        overscroll-behavior: none;
        font-family: sans-serif;
        background: #111;
      }

      /*
       * See https://deck.gl/docs/developer-guide/tips-and-tricks#optimization-for-mobile
       * for CSS guards when using deck.gl controllers in mobile experiences.
       */
      #app,
      #app canvas {
        touch-action: none;
        user-select: none;
        -webkit-user-select: none;
        -webkit-touch-callout: none;
        -webkit-tap-highlight-color: transparent;
      }
    </style>
  </head>
  <body>
    <div id="app"></div>
  </body>
  <script type="module">
    import {renderToDOM} from './app.tsx';
    renderToDOM(document.getElementById('app'));
  </script>
</html>
```

## animated-arc-group-layer.ts

```ts
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

import {CompositeLayer, UpdateParameters} from '@deck.gl/core';
import AnimatedArcLayer, {AnimatedArcLayerProps} from './animated-arc-layer';

const MAX_ARCS_PER_LAYER = 2500;

type ArcsGroup<DataT> = {
  startTime: number;
  endTime: number;
  data: DataT[];
};

/** Same effect as the AnimatedArcLayer, but perf optimized.
 * Data is divided into smaller groups, and one sub layer is rendered for each group.
 * This allows us to cheaply cull invisible arcs by turning layers off and on.
 */
export default class AnimatedArcGroupLayer<DataT = any, ExtraProps = {}> extends CompositeLayer<
  ExtraProps & Required<AnimatedArcLayerProps<DataT>>
> {
  layerName = 'AnimatedArcGroupLayer';
  defaultProps = AnimatedArcLayer.defaultProps;

  state!: {
    groups: ArcsGroup<DataT>[];
  };

  updateState({props, changeFlags}: UpdateParameters<this>) {
    if (changeFlags.dataChanged) {
      // Sort and group data
      const {data, getSourceTimestamp, getTargetTimestamp} = props;
      // @ts-ignore
      const groups = sortAndGroup(data, getSourceTimestamp, getTargetTimestamp);
      this.setState({groups});
    }
  }

  renderLayers() {
    const {timeRange} = this.props;
    const {groups = []} = this.state;

    return groups.map(
      (group, index) =>
        new AnimatedArcLayer(
          this.props,
          this.getSubLayerProps({
            id: index.toString(),
            data: group.data,
            visible: group.startTime < timeRange[1] && group.endTime > timeRange[0],
            timeRange
          })
        )
    );
  }
}

function sortAndGroup<DataT>(
  data: DataT[],
  getStartTime: (d: DataT) => number,
  getEndTime: (d: DataT) => number,
  groupSize: number = MAX_ARCS_PER_LAYER
): ArcsGroup<DataT>[] {
  const groups: ArcsGroup<DataT>[] = [];
  let group: ArcsGroup<DataT>;

  data.sort((d1, d2) => getStartTime(d1) - getStartTime(d2));

  for (const d of data) {
    if (!group || group.data.length >= groupSize) {
      group = {
        startTime: Infinity,
        endTime: -Infinity,
        data: []
      };
      groups.push(group);
    }
    group.data.push(d);
    group.startTime = Math.min(group.startTime, getStartTime(d));
    group.endTime = Math.max(group.endTime, getEndTime(d));
  }
  return groups;
}
```

## animated-arc-layer.ts

```ts
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

import {ArcLayer, ArcLayerProps} from '@deck.gl/layers';
import {Accessor, DefaultProps} from '@deck.gl/core';

import type {ShaderModule} from '@luma.gl/shadertools';

const uniformBlock = `\
uniform tripsUniforms {
  vec2 timeRange;
} trips;
`;

export type TripsProps = {
  timeRange: [number, number];
};

export const tripsUniforms = {
  name: 'trips',
  vs: uniformBlock,
  fs: uniformBlock,
  uniformTypes: {
    timeRange: 'vec2<f32>'
  }
} as const satisfies ShaderModule<TripsProps>;

export type AnimatedArcLayerProps<DataT = any> = _AnimatedArcLayerProps<DataT> &
  ArcLayerProps<DataT>;

type _AnimatedArcLayerProps<DataT = any> = {
  getSourceTimestamp?: Accessor<DataT, number>;
  getTargetTimestamp?: Accessor<DataT, number>;
  timeRange?: [number, number];
};

const defaultProps: DefaultProps<_AnimatedArcLayerProps> = {
  getSourceTimestamp: {type: 'accessor', value: 0},
  getTargetTimestamp: {type: 'accessor', value: 1},
  timeRange: {type: 'array', compare: true, value: [0, 1]}
};

export default class AnimatedArcLayer<DataT = any, ExtraProps = {}> extends ArcLayer<
  DataT,
  ExtraProps & Required<_AnimatedArcLayerProps>
> {
  layerName = 'AnimatedArcLayer';
  defaultProps = defaultProps;

  getShaders() {
    const shaders = super.getShaders();
    shaders.inject = {
      'vs:#decl': `\
in float instanceSourceTimestamp;
in float instanceTargetTimestamp;
out float vTimestamp;
`,
      'vs:#main-end': `\
vTimestamp = mix(instanceSourceTimestamp, instanceTargetTimestamp, segmentRatio);
`,
      'fs:#decl': `\
in float vTimestamp;
`,
      'fs:#main-start': `\
if (vTimestamp < trips.timeRange.x || vTimestamp > trips.timeRange.y) {
  discard;
}
`,
      'fs:DECKGL_FILTER_COLOR': `\
color.a *= (vTimestamp - trips.timeRange.x) / (trips.timeRange.y - trips.timeRange.x);
`
    };
    shaders.modules = [...shaders.modules, tripsUniforms];
    return shaders;
  }

  initializeState() {
    super.initializeState();
    this.getAttributeManager().addInstanced({
      instanceSourceTimestamp: {
        size: 1,
        accessor: 'getSourceTimestamp'
      },
      instanceTargetTimestamp: {
        size: 1,
        accessor: 'getTargetTimestamp'
      }
    });
  }

  draw(params) {
    const {timeRange} = this.props;
    const tripsProps: TripsProps = {timeRange};
    const model = this.state.model!;
    model.shaderInputs.setProps({trips: tripsProps});
    super.draw(params);
  }
}
```

## app.tsx

```tsx
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

import React from 'react';
import {useState, useMemo, useCallback} from 'react';

import {createRoot} from 'react-dom/client';

import {DeckGL} from '@deck.gl/react';
import type {Device} from '@luma.gl/core';
import {
  _GlobeView as GlobeView,
  LightingEffect,
  AmbientLight,
  _SunLight as SunLight
} from '@deck.gl/core';
import {GeoJsonLayer} from '@deck.gl/layers';
import {SimpleMeshLayer} from '@deck.gl/mesh-layers';

import {SphereGeometry} from '@luma.gl/engine';
import {load} from '@loaders.gl/core';
import {CSVLoader} from '@loaders.gl/csv';

import AnimatedArcLayer from './animated-arc-group-layer';
import RangeInput from './range-input';
import type {GlobeViewState} from '@deck.gl/core';

// Data source
const DATA_URL = 'https://raw.githubusercontent.com/visgl/deck.gl-data/master/examples/globe';

const INITIAL_VIEW_STATE: GlobeViewState = {
  longitude: 0,
  latitude: 20,
  zoom: 0
};

const TIME_WINDOW = 900; // 15 minutes
const EARTH_RADIUS_METERS = 6.3e6;
const SEC_PER_DAY = 60 * 60 * 24;

const ambientLight = new AmbientLight({
  color: [255, 255, 255],
  intensity: 0.5
});
const sunLight = new SunLight({
  color: [255, 255, 255],
  intensity: 2.0,
  timestamp: 0
});
// create lighting effect with light sources
const lightingEffect = new LightingEffect({ambientLight, sunLight});

type Flight = {
  // Departure
  time1: number;
  lon1: number;
  lat1: number;
  alt1: number;

  // Arrival
  time2: number;
  lon2: number;
  lat2: number;
  alt2: number;
};

type DailyFlights = {
  date: string;
  flights: Flight[];
};

export default function App({device, data}: {device?: Device; data?: DailyFlights[]}) {
  const [currentTime, setCurrentTime] = useState(0);

  const timeRange: [number, number] = [currentTime, currentTime + TIME_WINDOW];

  const formatLabel = useCallback((t: number) => getDate(data, t).toUTCString(), [data]);

  if (data) {
    sunLight.timestamp = getDate(data, currentTime);
  }

  const backgroundLayers = useMemo(
    () => [
      new SimpleMeshLayer({
        id: 'earth-sphere',
        data: [0],
        mesh: new SphereGeometry({radius: EARTH_RADIUS_METERS, nlat: 18, nlong: 36}),
        coordinateSystem: 'cartesian',
        getPosition: [0, 0, 0],
        getColor: [255, 255, 255]
      }),
      new GeoJsonLayer({
        id: 'earth-land',
        data: 'https://d2ad6b4ur7yvpq.cloudfront.net/naturalearth-3.3.0/ne_50m_land.geojson',
        // Styles
        stroked: false,
        filled: true,
        opacity: 0.1,
        getFillColor: [30, 80, 120]
      })
    ],
    []
  );

  const dataLayers =
    data &&
    data.map(
      ({date, flights}) =>
        new AnimatedArcLayer<Flight>({
          id: `flights-${date}`,
          data: flights,
          getSourcePosition: d => [d.lon1, d.lat1, d.alt1],
          getTargetPosition: d => [d.lon2, d.lat2, d.alt2],
          getSourceTimestamp: d => d.time1,
          getTargetTimestamp: d => d.time2,
          getHeight: 0.5,
          getWidth: 1,
          timeRange,
          getSourceColor: [255, 0, 128],
          getTargetColor: [0, 128, 255],
          parameters: {cullMode: 'none'}
        })
    );

  return (
    <>
      <DeckGL
        device={device}
        views={new GlobeView()}
        initialViewState={INITIAL_VIEW_STATE}
        controller={true}
        effects={[lightingEffect]}
        layers={[backgroundLayers, dataLayers]}
      />
      {data && (
        <RangeInput
          min={0}
          max={data.length * SEC_PER_DAY}
          value={currentTime}
          animationSpeed={TIME_WINDOW * 0.2}
          formatLabel={formatLabel}
          onChange={setCurrentTime}
        />
      )}
    </>
  );
}

function getDate(data: DailyFlights[], t: number) {
  const index = Math.min(data.length - 1, Math.floor(t / SEC_PER_DAY));
  const date = data[index].date;
  const timestamp = new Date(`${date}T00:00:00Z`).getTime() + (t % SEC_PER_DAY) * 1000;
  return new Date(timestamp);
}

export async function renderToDOM(container: HTMLDivElement) {
  // See https://deck.gl/docs/developer-guide/tips-and-tricks#optimization-for-mobile
  // for browser UI guards that keep mobile controller gestures focused on the canvas.
  addCanvasInteractionGuards(container);

  const root = createRoot(container);
  root.render(<App />);

  const dates = [
    '2020-01-14',
    '2020-02-11',
    '2020-03-10',
    '2020-04-14',
    '2020-05-12',
    '2020-06-09',
    '2020-07-14',
    '2020-08-11',
    '2020-09-08',
    '2020-10-13',
    '2020-11-10',
    '2020-12-08'
  ];

  const data: DailyFlights[] = [];
  for (const date of dates) {
    const url = `${DATA_URL}/${date}.csv`;
    const flights: Flight[] = (
      await load(url, CSVLoader, {csv: {shape: 'object-row-table', skipEmptyLines: true}})
    ).data;

    // Join flight data from multiple dates into one continuous animation
    const offset = SEC_PER_DAY * data.length;
    for (const f of flights) {
      f.time1 += offset;
      f.time2 += offset;
    }
    data.push({flights, date});
    root.render(<App data={data} />);
  }
}

function addCanvasInteractionGuards(container: HTMLDivElement): void {
  const preventCanvasBrowserUI = (event: Event) => {
    if (event.target instanceof HTMLCanvasElement) {
      event.preventDefault();
    }
  };
  const listenerOptions = {passive: false};

  for (const type of [
    'contextmenu',
    'selectstart',
    'gesturestart',
    'gesturechange',
    'gestureend'
  ]) {
    container.addEventListener(type, preventCanvasBrowserUI, listenerOptions);
  }
}
```

## range-input.tsx

```tsx
// deck.gl
// SPDX-License-Identifier: MIT
// Copyright (c) vis.gl contributors

/* global requestAnimationFrame, cancelAnimationFrame */
import React, {useEffect, useState} from 'react';
import {styled, withStyles} from '@material-ui/core/styles';
import Slider from '@material-ui/core/Slider';
import Button from '@material-ui/core/IconButton';
import PlayIcon from '@material-ui/icons/PlayArrow';
import PauseIcon from '@material-ui/icons/Pause';

const PositionContainer = styled('div')({
  position: 'absolute',
  zIndex: 1,
  bottom: '40px',
  width: '100%',
  display: 'flex',
  justifyContent: 'center',
  alignItems: 'center'
});

const SliderInput = withStyles({
  root: {
    marginLeft: 12,
    width: '40%'
  },
  valueLabel: {
    '& span': {
      whiteSpace: 'nowrap',
      background: 'none',
      color: '#fff'
    }
  }
})(Slider);

export default function RangeInput({
  min,
  max,
  value,
  animationSpeed,
  onChange,
  formatLabel
}: {
  min: number;
  max: number;
  value: number;
  animationSpeed: number;
  formatLabel: (x: number) => string;
  onChange: (newValue: number) => void;
}) {
  const [isPlaying, setIsPlaying] = useState(false);

  // prettier-ignore
  useEffect(() => {
    let animation;

    if (isPlaying) {
      animation = requestAnimationFrame(() => {
        let nextValue = value + animationSpeed;
        if (nextValue > max) {
          nextValue = min;
        }
        onChange(nextValue);
      });
    }

    return () => animation && cancelAnimationFrame(animation);
  });

  return (
    <PositionContainer>
      <Button
        color="primary"
        onClick={() => setIsPlaying(!isPlaying)}
        title={isPlaying ? 'Stop' : 'Animate'}
      >
        {isPlaying ? <PauseIcon /> : <PlayIcon />}
      </Button>
      <SliderInput
        min={min}
        max={max}
        value={value}
        onChange={(event, newValue) => onChange(newValue as number)}
        valueLabelDisplay="on"
        valueLabelFormat={formatLabel}
      />
    </PositionContainer>
  );
}
```
