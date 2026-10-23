# point/radar.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/point/radar.ts`

## 脚本

```ts
import { PointLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const radar: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [120, 30],
      zoom: 13,
    },
  });

  const layer = new PointLayer()
    .source([{ lng: 120, lat: 30 }], {
      parser: { type: 'json', x: 'lng', y: 'lat' },
    })
    .shape('radar')
    .size(100)
    .color('#d00')
    .style({
      speed: 5,
    })
    .animate(true);

  scene.addLayer(layer);

  return scene;
};
```
