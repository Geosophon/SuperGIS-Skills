# basemap/wgs84-data.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/basemap/wgs84-data.ts`

## 脚本

```ts
import { LineLayer, Source } from '@antv/l7';
import type { Map } from 'maplibre-gl';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const wgs84Data: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.434765, 31.256735],
      zoom: 14.83,
      maxZoom: 23.9,
    },
  });

  const geoData = {
    type: 'FeatureCollection',
    features: [
      {
        type: 'Feature',
        properties: {},
        geometry: {
          type: 'LineString',
          coordinates: [
            [120.10121458655186, 30.269329295915544],
            [120.10122467185921, 30.2693341645727],
            [120.10123176240315, 30.269323019911795],
          ],
        },
      },
    ],
  };

  const source = new Source(geoData);
  const layer = new LineLayer({ blend: 'normal', autoFit: true })
    .source(source)
    .size(2)
    .shape('line')
    .color('#f00')
    .style({
      opacity: 1,
    });

  scene.addLayer(layer);

  if (scene.getType() === 'mapbox') {
    const baseMap = scene.map as Map;
    baseMap.on('load', () => {
      baseMap.addSource('route', {
        type: 'geojson',
        data: geoData,
      });
      baseMap.addLayer({
        id: 'route',
        type: 'line',
        source: 'route',
        layout: {
          'line-join': 'round',
          'line-cap': 'round',
        },
        paint: {
          'line-color': '#0083FE',
          'line-width': 2,
        },
      });
    });
  }

  return scene;
};
```
