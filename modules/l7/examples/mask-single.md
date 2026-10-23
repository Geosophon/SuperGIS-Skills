# mask/single.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/mask/single.ts`

## 脚本

```ts
import { PointLayer, PolygonLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const single: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [120.165, 30.26],
      pitch: 0,
      zoom: 15,
    },
  });

  const maskData = {
    type: 'FeatureCollection',
    features: [
      {
        type: 'Feature',
        geometry: {
          type: 'MultiPolygon',
          coordinates: [
            [
              [
                [120.16, 30.259660295442085],
                [120.16, 30.25313608393673],
                [120.17, 30.253729211980726],
                [120.17, 30.258474107402265],
              ],
            ],
          ],
        },
      },
    ],
  };

  const polygonLayer = new PolygonLayer()
    .source(maskData)
    .shape('fill')
    .color('#f00')
    .style({ opacity: 0.5 });

  const point1 = new PointLayer({
    zIndex: 1,
    maskLayers: [polygonLayer],
  })
    .source(
      [
        {
          name: 'n5',
          lng: 120.17,
          lat: 30.255,
        },
      ],
      {
        parser: {
          type: 'json',
          x: 'lng',
          y: 'lat',
        },
      },
    )
    .shape('simple')
    .size(30)
    .style({
      opacity: 0.6,
    })
    .active(true);

  const point2 = new PointLayer({
    maskLayers: [polygonLayer],
  })
    .source(
      [
        {
          name: 'n4',
          lng: 120.17,
          lat: 30.2565,
        },
      ],
      {
        parser: {
          type: 'json',
          x: 'lng',
          y: 'lat',
        },
      },
    )
    .shape('simple')
    .size(30)
    .color('#0f0')
    .active(true);

  scene.addLayer(point1);
  scene.addLayer(polygonLayer);
  scene.addLayer(point2);

  return scene;
};
```
