# tile/pmtile_vector.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/tile/pmtile_vector.ts`

## 脚本

```ts
import { PolygonLayer, Scene, Source } from '@antv/l7';
import { Protocol } from 'pmtiles';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';
const protocol = new Protocol();
//@ts-ignore
Scene.addProtocol('pmtiles', protocol.tile);

export const vectorPmTile: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [11.2438, 43.7799],
      zoom: 12,
    },
  });

  const source = new Source(
    'pmtiles://https://mdn.alipayobjects.com/afts/file/A*HYvHSZ-wQmIAAAAAAAAAAAAADrd2AQ/protomaps(vector)ODbL_firenze.bin',
    {
      parser: {
        type: 'mvt',
        tileSize: 256,
        maxZoom: 14,
        extent: [-180, -85.051129, 179, 85.051129],
      },
    },
  );

  const buildings = new PolygonLayer({
    //   featureId: 'COLOR',
    sourceLayer: 'buildings', // woods hillshade contour ecoregions ecoregions2 city
  })
    .source(source)
    .color('#f1b6da')
    .shape('fill')
    .style({
      opacity: 1,
    });
  scene.addLayer(buildings);

  return scene;
};
```
