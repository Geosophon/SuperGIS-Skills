# canvas/layer.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/canvas/layer.ts`

## 脚本

```ts
import { CanvasLayer, PointLayer } from '@antv/l7';
import * as turf from '@turf/turf';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

const POSITION = [120.104697, 30.260704] as [number, number];

export const layer: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: POSITION,
      zoom: 14.89,
      minZoom: 10,
    },
  });

  const canvasLayer = new CanvasLayer({
    zIndex: 4,
    draw: ({ ctx, container, utils }) => {
      const context = ctx as CanvasRenderingContext2D;
      context.clearRect(0, 0, container.width, container.height);
      context.fillStyle = 'blue';
      const { x, y } = utils.lngLatToContainer(POSITION);
      const size = 36 * window.devicePixelRatio;
      context.fillRect(x - size / 2, y - size / 2, size, size);
    },
  });
  scene.addLayer(canvasLayer);

  const pointLayer = new PointLayer({});
  pointLayer
    .source(turf.featureCollection([turf.point(POSITION)]))
    .color('red')
    .shape('circle')
    .size(30);
  scene.addLayer(pointLayer);

  layer.extendGUI = (gui) => {
    return [
      gui.add(
        {
          'Show CanvasLayer': () => {
            canvasLayer.show();
          },
        },
        'Show CanvasLayer',
      ),
      gui.add(
        {
          'Hide CanvasLayer': () => {
            canvasLayer.hide();
          },
        },
        'Hide CanvasLayer',
      ),
    ];
  };

  return scene;
};
```
