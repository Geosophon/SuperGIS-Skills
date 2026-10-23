# website/maplibre

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/maplibre/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>deck.gl Example</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body, body > div {margin: 0; width: 100vw; height: 100vh; overflow: hidden;font-family: sans-serif;}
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
import {useState, useCallback, useEffect} from 'react';
import 'maplibre-gl/dist/maplibre-gl.css';
import {Map, useControl, useMap} from 'react-map-gl/maplibre';
import type {ViewState} from 'react-map-gl/maplibre';
import {MapLibreOverlay as DeckOverlay} from '@deck.gl/maplibre';

import {createRoot} from 'react-dom/client';
import {load} from '@loaders.gl/core';
import {CSVLoader} from '@loaders.gl/csv';

import AnimatedArcLayer from './animated-arc-group-layer';
import RangeInput from './range-input';

// Data source
const DATA_URL = 'https://raw.githubusercontent.com/visgl/deck.gl-data/master/examples/globe';

const INITIAL_VIEW_STATE: ViewState = {
  longitude: 90,
  latitude: 20,
  zoom: 2,
  pitch: 0,
  bearing: 0,
  padding: {top: 0, bottom: 0, left: 0, right: 0}
};

const ANIMATION_SPEED = 60;
const TIME_WINDOW = 1800; // 30 minutes
const SEC_PER_DAY = 60 * 60 * 24;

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

function DeckGLOverlay(props) {
  const overlay = useControl(() => new DeckOverlay(props));
  const {current: map} = useMap();

  useEffect(() => {
    if (map) {
      map.flyTo({center: [-90, 20], curve: 0.1, speed: 0.002});
    }
  }, [map]);

  overlay.setProps(props);
  return null;
}

export default function App({
  data,
  interleaveLabels = true
}: {
  data?: DailyFlights[];
  interleaveLabels?: boolean;
}) {
  const [currentTime, setCurrentTime] = useState(0);
  const timeRange: [number, number] = [currentTime, currentTime + TIME_WINDOW];

  const formatLabel = useCallback((t: number) => getDate(data, t).toUTCString(), [data]);
  const layers =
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
          getHeight: 0.3,
          getWidth: 2,
          timeRange,
          getSourceColor: [63, 81, 181],
          getTargetColor: [63, 181, 173],
          parameters: {cullMode: 'none'},
          ...(interleaveLabels ? {beforeId: 'water_name'} : {})
        })
    );

  return (
    <div
      style={{
        position: 'absolute',
        height: '100%',
        width: '100%',
        top: 0,
        left: 0,
        background: 'linear-gradient(0, #000, #223)'
      }}
    >
      <Map
        reuseMaps
        projection="globe"
        id="map"
        initialViewState={INITIAL_VIEW_STATE}
        mapStyle="https://tiles.openfreemap.org/styles/dark"
        dragRotate={false}
        maxPitch={0}
      >
        <DeckGLOverlay layers={layers} interleaved />
      </Map>
      {data && (
        <RangeInput
          min={0}
          max={data.length * SEC_PER_DAY}
          value={currentTime}
          animationSpeed={ANIMATION_SPEED}
          formatLabel={formatLabel}
          onChange={setCurrentTime}
        />
      )}
    </div>
  );
}

function getDate(data: DailyFlights[], t: number) {
  const index = Math.min(data.length - 1, Math.floor(t / SEC_PER_DAY));
  const date = data[index].date;
  const timestamp = new Date(`${date}T00:00:00Z`).getTime() + (t % SEC_PER_DAY) * 1000;
  return new Date(timestamp);
}

export async function renderToDOM(container: HTMLDivElement) {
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
    ).data as Flight[];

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
  const [isPlaying, setIsPlaying] = useState(true);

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
