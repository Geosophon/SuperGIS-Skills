# tile/vector-perf.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/tile/vector-perf.ts`

## 脚本

```ts
import { PolygonLayer, Source } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const vectorPerf: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      zoom: 4.5,
      center: [116.412427, 39.303573],
    },
  });
  const url =
    'https://mvt.amap.com/district/CHN3/{z}/{x}/{y}/4096?key=YOUR_TOKEN&version=';
  const source = new Source(url, {
    parser: {
      type: 'mvt',
      tileSize: 256,
      warp: false,
    },
  });

  const colors: Record<string, any> = {};
  const getColorByAdcode = function (adcode: string) {
    if (!colors[adcode]) {
      const gb = Math.floor(Math.random() * 155 + 50);
      colors[adcode] = 'rgb(' + gb + ',' + gb + ',255)';
    }

    return colors[adcode];
  };
  // 绿地
  const fill = new PolygonLayer({
    sourceLayer: 'CHN_Districts',
    featureId: 'adcode',
  })
    .source(source)
    .shape('fill')
    // .color('#f00');
    .color('adcode', getColorByAdcode);

  fill.on('click', (e) => {
    console.log(e);
  });

  // const line = new LineLayer({
  //   sourceLayer: 'CHN_Districts_L',
  // })
  //   .source(source)
  //   .shape('simple')
  //   .color('#fee0d2');

  // const line2 = new LineLayer({
  //   sourceLayer: 'CHN_Citys_L',
  // })
  //   .source(source)
  //   .shape('line')
  //   .size(0.6)
  //   .color('#fc9272');

  // const line3 = new LineLayer({
  //   sourceLayer: 'CHN_Provinces_L',
  // })
  //   .source(source)
  //   .shape('line')
  //   .size(0.6)
  //   .color('#de2d26');

  scene.addLayer(fill);
  // scene.addLayer(line);
  // scene.addLayer(line2);
  // scene.addLayer(line3);
  //   scene.addLayer(line2);
  // const debugerLayer = new TileDebugLayer({ usage: 'basemap' });
  // scene.addLayer(debugerLayer);

  return scene;
};
```
