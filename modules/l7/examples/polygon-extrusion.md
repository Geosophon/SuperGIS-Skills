# polygon/extrusion.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/polygon/extrusion.ts`

## 脚本

```ts
import { PolygonLayer } from '@antv/l7';
import data from '../../data/indoor-3d-map.json';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const extrusion: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [120, 29.732983],
      zoom: 6.2,
      pitch: 30,
    },
  });

  const provincelayerSide = new PolygonLayer({
    autoFit: true,
  })
    .source(data)
    .size('height')
    .shape('extrusion')
    .color('color')
    .style({
      extrusionBase: {
        field: 'base_height',
      },
      opacity: 1.0,
    });
  scene.addLayer(provincelayerSide);

  return scene;
};
```
