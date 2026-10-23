# heatmap/grid.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/heatmap/grid.ts`

## 脚本

```ts
import { HeatmapLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const grid: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.434765, 31.256735],
      zoom: 14.83,
    },
  });

  const data = await fetch(
    'https://gw.alipayobjects.com/os/antfincdn/aBQAMIpvPL/qingdao_500m.csv',
  ).then((res) => res.text());

  const layer = new HeatmapLayer({
    autoFit: true,
  })
    .source(data, {
      parser: { type: 'csv', x: 'lng', y: 'lat' },
      transforms: [{ type: 'grid', size: 3000, field: 'count', method: 'sum' }],
    })
    .shape('square')
    .style({
      coverage: 0.9,
    })
    .color(
      'count',
      [
        '#FF3417',
        '#FF7412',
        '#FFB02A',
        '#FFE754',
        '#46F3FF',
        '#02BEFF',
        '#1A7AFF',
        '#0A1FB2',
      ].reverse(),
    );

  scene.addLayer(layer);

  return scene;
};
```
