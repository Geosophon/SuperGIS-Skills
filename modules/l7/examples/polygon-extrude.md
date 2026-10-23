# polygon/extrude.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/polygon/extrude.ts`

## 脚本

```ts
import { PolygonLayer } from '@antv/l7';
import data from '../../data/nanjing-city.json';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const extrude: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.434765, 31.256735],
      zoom: 14.83,
      pitch: 45,
    },
  });

  const filllayer = new PolygonLayer({
    name: 'fill',
    zIndex: 3,
    autoFit: true,
    enableRelativeCoordinates: true,
  })
    .source(data)
    .shape('extrude')
    .active(true)
    .size('unit_price', (unit_price) => unit_price)
    .color('count', ['#f2f0f7', '#dadaeb', '#bcbddc', '#9e9ac8', '#756bb1', '#54278f'])
    .style({
      pickLight: true,
      opacity: 1,
    });
  scene.addLayer(filllayer);

  return scene;
};
```
