# heatmap/normal-3d.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/heatmap/normal-3d.ts`

## 脚本

```ts
import { HeatmapLayer } from '@antv/l7';
import data from '../../data/globe-earthquake-mag.json';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const normal3D: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.434765, 31.256735],
      zoom: 14.83,
    },
  });

  const layer = new HeatmapLayer({ autoFit: true })
    .source(data)
    .shape('heatmap3d')
    .size('mag', [0, 1.0]) // weight映射通道
    .style({
      intensity: 2,
      radius: 20,
      opacity: 1.0,
      rampColors: {
        colors: ['#FF4818', '#F7B74A', '#FFF598', '#91EABC', '#2EA9A1', '#206C7C'].reverse(),
        positions: [0, 0.2, 0.4, 0.6, 0.8, 1.0],
      },
    });
  scene.addLayer(layer);
  layer.on('inited', () => {
    console.log(layer.getLegend('color'));
  });

  return scene;
};
```
