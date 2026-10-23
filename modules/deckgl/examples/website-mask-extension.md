# website/mask-extension

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/deck.gl/examples/website/mask-extension/index.html`

## 页面

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>deck.gl Example</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {margin: 0; font-family: sans-serif; width: 100vw; height: 100vh; overflow: hidden; background: #111;}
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
      // Shape trail into teardrop
      'fs:DECKGL_FILTER_COLOR': `\
float f = (vTimestamp - trips.timeRange.x) / (trips.timeRange.y - trips.timeRange.x);
color.a *= pow(f, 5.0);
float cap = 10.0 * (f - 0.9);
float w = pow(f, 4.0) - smoothstep(0.89, 0.91, f) * pow(cap, 4.0);
color.a *= smoothstep(1.1 * w, w, abs(geometry.uv.y));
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
import {useState, useMemo} from 'react';
import {createRoot} from 'react-dom/client';
import {Map} from 'react-map-gl/maplibre';

import {DeckGL} from '@deck.gl/react';
import type {Device} from '@luma.gl/core';
import {GeoJsonLayer} from '@deck.gl/layers';
import {MaskExtension} from '@deck.gl/extensions';

import {load} from '@loaders.gl/core';
import {CSVLoader} from '@loaders.gl/csv';

import AnimatedArcLayer from './animated-arc-group-layer';
import RangeInput from './range-input';
import type {MapViewState} from '@deck.gl/core';
import type {AnimatedArcLayerProps} from './animated-arc-layer';

// Data source
const DATA_URL =
  'https://raw.githubusercontent.com/visgl/deck.gl-data/master/examples/globe/2020-01-14.csv';
const MAP_STYLE = 'https://tiles.openfreemap.org/styles/dark';

const INITIAL_VIEW_STATE: MapViewState = {
  longitude: -40,
  latitude: 40,
  zoom: 2,
  maxZoom: 6
};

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

/* eslint-disable react/no-deprecated */
export default function App({
  device,
  data,
  mapStyle = MAP_STYLE,
  showFlights = true,
  timeWindow = 30,
  animationSpeed = 3
}: {
  device?: Device;
  data?: Flight[];
  mapStyle?: string;
  showFlights?: boolean;
  timeWindow?: number;
  animationSpeed?: number;
}) {
  const [currentTime, setCurrentTime] = useState(0);

  const citiesLayers = useMemo(
    () => [
      new GeoJsonLayer({
        id: 'cities',
        data: 'https://d2ad6b4ur7yvpq.cloudfront.net/naturalearth-3.3.0/ne_10m_populated_places_simple.geojson',

        pointType: 'circle',
        pointRadiusUnits: 'pixels',
        getFillColor: [255, 232, 180]
      }),

      new GeoJsonLayer({
        id: 'cities-highlight',
        data: 'https://d2ad6b4ur7yvpq.cloudfront.net/naturalearth-3.3.0/ne_10m_populated_places_simple.geojson',

        pointType: 'circle',
        pointRadiusUnits: 'common',
        pointRadiusScale: 0.3,
        pointRadiusMinPixels: 2,
        pointRadiusMaxPixels: 30,
        getLineColor: [255, 232, 180, 90],
        getLineWidth: 3,
        lineWidthUnits: 'pixels',
        filled: false,
        stroked: true,

        extensions: [new MaskExtension()],
        maskId: 'flight-mask'
      })
    ],
    []
  );

  const flightLayerProps: Partial<AnimatedArcLayerProps<Flight>> = {
    data,
    greatCircle: true,
    getSourcePosition: d => [d.lon1, d.lat1],
    getTargetPosition: d => [d.lon2, d.lat2],
    getSourceTimestamp: d => d.time1,
    getTargetTimestamp: d => d.time2,
    getHeight: 0
  };

  const flightPathsLayer =
    showFlights &&
    new AnimatedArcLayer<Flight>({
      ...flightLayerProps,
      id: 'flight-paths',
      timeRange: [currentTime - 600, currentTime], // 10 minutes
      getWidth: 0.2,
      widthMinPixels: 1,
      widthMaxPixels: 4,
      widthUnits: 'common',
      getSourceColor: [180, 232, 255],
      getTargetColor: [180, 232, 255],
      parameters: {depthCompare: 'always'}
    });

  const flightMaskLayer = new AnimatedArcLayer<Flight>({
    ...flightLayerProps,
    id: 'flight-mask',
    timeRange: [currentTime - timeWindow * 60, currentTime],
    operation: 'mask',
    getWidth: 5000,
    widthUnits: 'meters'
  });

  return (
    <>
      <DeckGL
        device={device}
        initialViewState={INITIAL_VIEW_STATE}
        controller={true}
        layers={[flightPathsLayer, flightMaskLayer, citiesLayers]}
      >
        <Map reuseMaps mapStyle={mapStyle} />
      </DeckGL>
      {data && (
        <RangeInput
          min={0}
          max={86400}
          value={currentTime}
          animationSpeed={animationSpeed}
          formatLabel={formatTimeLabel}
          onChange={setCurrentTime}
        />
      )}
    </>
  );
}

function formatTimeLabel(seconds: number) {
  const h = Math.floor(seconds / 3600);
  const m = Math.floor(seconds / 60) % 60;
  const s = seconds % 60;
  return [h, m, s].map(x => x.toString().padStart(2, '0')).join(':');
}

export async function renderToDOM(container: HTMLDivElement) {
  const root = createRoot(container);
  root.render(<App />);

  const flights = (await load(DATA_URL, CSVLoader, {csv: {shape: 'object-row-table'}})).data;
  root.render(<App data={flights} showFlights />);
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
  color: '#f5f1d8',
  justifyContent: 'center',
  alignItems: 'center'
});

const SliderInput = withStyles({
  root: {
    marginLeft: 12,
    width: '40%',
    color: '#f5f1d8'
  },
  valueLabel: {
    '& span': {
      whiteSpace: 'nowrap',
      background: 'none',
      color: '#f5f1d8'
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
        color="inherit"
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
