# bugfix/muti-polygon.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/bugfix/muti-polygon.ts`

## 脚本

```ts
import { PolygonLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const mutiPolygon: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [121.434765, 31.256735],
      zoom: 14.83,
    },
  });

  const geoData = await fetch(
    'https://npm.elemecdn.com/static-geo-atlas/geo-data/choropleth-data/country/100000_country_province.json',
  )
    .then((res) => res.json())
    .then((data) => data.features.slice(4, 5));

  const layer = new PolygonLayer({
    autoFit: true,
  })
    .source(geoData, {
      parser: {
        type: 'json',
        geometry: 'geometry',
      },
    })
    .color('rgb(22,199,255)')
    .shape('fill')
    // .shape('extrude')
    // .size(1200 * 100)
    .active(true)
    .style({
      opacity: 0.5,
    });

  scene.addLayer(layer);

  return scene;
};
```
