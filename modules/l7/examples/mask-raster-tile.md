# mask/raster-tile.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/mask/raster-tile.ts`

## 脚本

```ts
import { PolygonLayer, RasterLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const rasterTile: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.434765, 31.256735],
      zoom: 14.83,
    },
  });

  const maskData = await fetch(
    'https://gw.alipayobjects.com/os/bmw-prod/fccd80c0-2611-49f9-9a9f-e2a4dd12226f.json',
  ).then((res) => res.json());

  const maskPolygon = new PolygonLayer({
    visible: false, // 隐藏maskPolygon
    autoFit: true,
  })
    .source(maskData)
    .shape('fill')
    .color('#f00')
    .style({
      opacity: 0.5,
    });
  const layer = new RasterLayer({
    maskLayers: [maskPolygon],
  })
    .source(
      'https://tiles{1-3}.geovisearth.com/base/v1/terrain_rgb/{z}/{x}/{y}?format=png&tmsIds=w&token=YOUR_TOKEN',
      {
        parser: {
          type: 'rasterTile',
          dataType: 'terrainRGB',
          tileSize: 256,
          zoomOffset: 0,
        },
      },
    )
    .style({
      clampLow: false,
      clampHigh: false,
      domain: [0, 7000],
      rampColors: {
        type: 'linear',
        colors: ['#d73027', '#fc8d59', '#fee08b', '#d9ef8b', '#91cf60', '#1a9850'],
        positions: [0, 200, 500, 1000, 2000, 7000], // '#1a9850'
      },
    });

  scene.addLayer(layer);
  scene.addLayer(maskPolygon);

  return scene;
};
```
