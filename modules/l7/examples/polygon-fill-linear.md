# polygon/fill-linear.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/polygon/fill-linear.ts`

## 脚本

```ts
import { PolygonLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const fillLinear: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.434765, 31.256735],
      zoom: 14.83,
    },
  });

  const data = {
    type: 'FeatureCollection',
    features: [
      {
        type: 'Feature',
        properties: {
          testOpacity: 0.8,
        },
        geometry: {
          type: 'Polygon',
          coordinates: [
            [
              [113.8623046875, 30.031055426540206],
              [116.3232421875, 30.031055426540206],
              [116.3232421875, 31.090574094954192],
              [113.8623046875, 31.090574094954192],
              [113.8623046875, 30.031055426540206],
            ],
          ],
        },
      },
    ],
  };

  const layer = new PolygonLayer({
    autoFit: true,
  })
    .source(data)
    .shape('fill')
    .color('red')
    .active(true)
    .style({
      opacity: 0.5,
      opacityLinear: {
        enable: true,
        dir: 'in',
      },
    });

  scene.addLayer(layer);

  return scene;
};
```
