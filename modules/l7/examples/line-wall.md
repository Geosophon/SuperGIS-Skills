# line/wall.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/line/wall.ts`

## 脚本

```ts
import { LineLayer } from '@antv/l7';
import data from '../../data/hunan-citys.json';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const wall: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.434765, 31.256735],
      zoom: 14.83,
      pitch: 45,
    },
  });

  const layer = new LineLayer({
    autoFit: true,
  })
    .source(data)
    .size(100000)
    .shape('wall')
    .style({
      opacity: 0.4,
      sourceColor: '#0DCCFF',
      targetColor: 'rbga(255,255,255, 0)',
      heightfixed: true,
    });

  scene.addLayer(layer);

  return scene;
};
```
