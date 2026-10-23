# polygon/fill.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/polygon/fill.ts`

## 脚本

```ts
import { PolygonLayer } from '@antv/l7';
import data from '../../data/us-states.json';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const fill: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [-96, 37.8],
      zoom: 3,
    },
  });

  const color = [
    'rgb(255,255,217)',
    'rgb(237,248,177)',
    'rgb(199,233,180)',
    'rgb(127,205,187)',
    'rgb(65,182,196)',
    'rgb(29,145,192)',
    'rgb(34,94,168)',
    'rgb(12,44,132)',
  ];
  const layer = new PolygonLayer({
    enableRelativeCoordinates: true,
  })
    .source(data)
    .scale('density', {
      type: 'quantile',
    })
    .color('density', color)
    .shape('fill')
    .active(true);

  scene.addLayer(layer);

  return scene;
};
```
