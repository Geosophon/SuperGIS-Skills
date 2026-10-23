# bugfix/tile-update.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/bugfix/tile-update.ts`

## 脚本

```ts
import { RasterLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const tileUpdate: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.434765, 31.256735],
      zoom: 2,
    },
  });

  const url1 =
    'https://tiles{1-3}.geovisearth.com/base/v1/ter/{z}/{x}/{y}?format=webp&tmsIds=w&token=YOUR_TOKEN';
  const url2 =
    'https://tiles{1-3}.geovisearth.com/base/v1/cat/{z}/{x}/{y}?format=png&tmsIds=w&token=YOUR_TOKEN';

  const layer1 = new RasterLayer({
    zIndex: 1,
  }).source(url1, {
    parser: {
      type: 'rasterTile',
      tileSize: 256,
      zoomOffset: 0,
    },
  });

  scene.addLayer(layer1);

  tileUpdate.extendGUI = (gui) => {
    return [
      gui.add(
        {
          setData: () => {
            layer1.setData(url2);
            console.log('update');
          },
        },
        'setData',
      ),
    ];
  };

  return scene;
};
```
