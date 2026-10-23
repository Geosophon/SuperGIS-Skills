# geometry/plane.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/geometry/plane.ts`

## 脚本

```ts
import { GeometryLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const plane: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [120.1025, 30.2594],
      style: 'dark',
      zoom: 10,
    },
  });

  const layer = new GeometryLayer()
    .shape('plane')
    .style({
      opacity: 0.8,
      width: 0.074,
      height: 0.061,
      center: [120.1025, 30.2594],
    })
    .active(true)
    .color('#ff0');
  scene.addLayer(layer);

  return scene;
};
```
