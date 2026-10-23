# components/zoom.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/components/zoom.ts`

## 脚本

```ts
import { PointLayer, Zoom } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const zoom: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.46552, 31.223009],
      zoom: 19,
    },
  });

  const imageLayerText = new PointLayer()
    .source(
      [
        {
          longitude: 121.46552,
          latitude: 31.223009,
        },
      ],
      {
        parser: {
          type: 'json',
          x: 'longitude',
          y: 'latitude',
        },
      },
    )
    .shape('circle')
    .color('#f00')
    .size(10)
    .style({
      opacity: 0.8,
    });

  scene.addLayer(imageLayerText);

  const newControl = new Zoom({
    showZoom: true,
  });
  scene.addControl(newControl);

  return scene;
};
```
