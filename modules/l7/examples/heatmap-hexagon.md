# heatmap/hexagon.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/heatmap/hexagon.ts`

## 脚本

```ts
import { HeatmapLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const hexagon: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.434765, 31.256735],
      zoom: 14.83,
    },
  });

  const data = await fetch(
    'https://gw.alipayobjects.com/os/basement_prod/513add53-dcb2-4295-8860-9e7aa5236699.json',
  ).then((res) => res.json());

  const layer = new HeatmapLayer({ autoFit: true })
    .source(data, {
      transforms: [
        {
          type: 'hexagon',
          size: 100,
          field: 'h12',
          method: 'sum',
        },
      ],
    })
    .shape('hexagon')
    .style({
      opacity: 1,
    })
    .active(true)
    .color(
      'sum',
      [
        '#094D4A',
        '#146968',
        '#1D7F7E',
        '#289899',
        '#34B6B7',
        '#4AC5AF',
        '#5FD3A6',
        '#7BE39E',
        '#A1EDB8',
        '#CEF8D6',
      ].reverse(),
    );

  scene.addLayer(layer);

  return scene;
};
```
