# point/column.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/point/column.ts`

## 脚本

```ts
import { PointLayer } from '@antv/l7';
import data from '../../data/shanghaixi-village.json';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const column: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      style: 'light',
      center: [121.400257, 31.25287],
      zoom: 14.55,
      pitch: 45,
    },
  });

  const pointLayer = new PointLayer({})
    .source(data, {
      parser: {
        type: 'json',
        x: 'longitude',
        y: 'latitude',
      },
    })
    .shape('name', ['cylinder', 'triangleColumn', 'hexagonColumn', 'squareColumn'])
    .active(true)
    .size('unit_price', () => {
      return [6, 6, 100];
    })
    .color('name', ['#739DFF', '#61FCBF', '#FFDE74', '#FF896F'])
    .style({
      opacity: 1,
    });

  scene.addLayer(pointLayer);

  return scene;
};
```
