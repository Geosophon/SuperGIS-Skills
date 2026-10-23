# line/arc-3d.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/line/arc-3d.ts`

## 脚本

```ts
import { LineLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const arc3D: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      style: 'dark',
      center: [104.34278, 41.12554],
      zoom: 2.94888,
      pitch: 0,
    },
  });

  const data = await fetch(
    'https://gw.alipayobjects.com/os/bmw-prod/e495c407-953b-44cc-8f77-87b9cf257578.json',
  ).then((res) => res.json());

  const layer = new LineLayer({})
    .source(data, {
      parser: {
        type: 'json',
        x: 'from_lon',
        y: 'from_lat',
        x1: 'to_lon',
        y1: 'to_lat',
      },
    })
    .size(2)
    .shape('arc3d')
    .color('#FF7C6A')
    .style({
      segmentNumber: 15,
      opacity: 0.8,
    });

  scene.addLayer(layer);

  return scene;
};
```
