# geometry/snow.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/geometry/snow.ts`

## 脚本

```ts
import { GeometryLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const snow: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      pitch: 40,
      style: 'dark',
      center: [120, 30],
      zoom: 6,
    },
  });

  const layer = new GeometryLayer()
    .shape('sprite')
    .size(10)
    .style({
      mapTexture:
        'https://gw.alipayobjects.com/mdn/rms_816329/afts/img/A*zLQwQKBSagYAAAAAAAAAAAAAARQnAQ', // snow
      center: [120, 30],
      spriteCount: 60,
      spriteRadius: 10,
      spriteTop: 300,
      spriteUpdate: 5,
    });
  scene.addLayer(layer);

  return scene;
};
```
