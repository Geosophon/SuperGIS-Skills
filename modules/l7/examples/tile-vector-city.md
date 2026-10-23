# tile/vector-city.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/tile/vector-city.ts`

## 脚本

```ts
import { PointLayer, PolygonLayer, Scene, Source } from '@antv/l7';
import { Protocol } from 'pmtiles';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

const protocol = new Protocol();
Scene.addProtocol('pmtiles', protocol.tile);

export const vectorCity: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [11.2438, 43.7799],
      zoom: 12.83,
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

  const layer = new PolygonLayer({
    //   featureId: 'COLOR',
    sourceLayer: 'earth', // woods hillshade contour ecoregions ecoregions2 city
  });
  layer
    .source(source)
    .color('#ddd')

    .style({
      opacity: 0.5,
    });

  const boundaries = new PolygonLayer({
    //   featureId: 'COLOR',
    sourceLayer: 'boundaries', // woods hillshade contour ecoregions ecoregions2 city
  })
    .source(source)
    .color('#ffffbf')
    .shape('line')
    .size(1)
    .style({
      opacity: 1,
    });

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

  const natural = new PolygonLayer({
    //   featureId: 'COLOR',
    sourceLayer: 'natural', // woods hillshade contour ecoregions ecoregions2 city
  })
    .source(source)
    .color('#e6f5d0')
    .shape('fill')

    .style({
      opacity: 1,
    });

  const water = new PolygonLayer({
    //   featureId: 'COLOR',
    sourceLayer: 'water', // woods hillshade contour ecoregions ecoregions2 city
  })
    .source(source)
    .color('#92c5de')
    .shape('fill')

    .style({
      opacity: 1,
    });
  const roads = new PolygonLayer({
    //   featureId: 'COLOR',
    sourceLayer: 'roads', // woods hillshade contour ecoregions ecoregions2 city
  })
    .source(source)
    .color('#bababa')
    .shape('line')
    .size(0.5)
    .style({
      opacity: 1,
    });
  const transit = new PolygonLayer({
    //   featureId: 'COLOR',
    sourceLayer: 'transit', // woods hillshade contour ecoregions ecoregions2 city
  })
    .source(source)
    .color('#542788')
    .shape('line')
    .size(0.5)
    .style({
      opacity: 1,
    });

  const point = new PointLayer({
    //   featureId: 'COLOR',
    sourceLayer: 'places', // woods hillshade contour ecoregions ecoregions2 city
  })
    .source(source)
    .color('#542788')
    .shape('circle')
    .size(5)
    .style({
      opacity: 1,
    });

  scene.addLayer(layer);
  scene.addLayer(boundaries);
  scene.addLayer(natural);
  scene.addLayer(buildings);
  scene.addLayer(transit);
  scene.addLayer(roads);
  scene.addLayer(water);
  scene.addLayer(point);
  layer.on('inited', () => {
    console.log(layer.tileLayer?.getLayers());
  });

  return scene;
};
```
