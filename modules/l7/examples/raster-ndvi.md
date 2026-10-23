# raster/ndvi.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/raster/ndvi.ts`

## 脚本

```ts
import { RasterLayer } from '@antv/l7';
import * as GeoTIFF from 'geotiff';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const ndvi: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [130.5, 47],
      zoom: 10.5,
    },
  });

  const url1 = 'https://gw.alipayobjects.com/zos/raptor/1667832825992/LC08_3857_clip_2.tif';
  const tiffdata = await getTiffData(url1);
  const layer = new RasterLayer({ zIndex: 10 });
  const tiff = await GeoTIFF.fromArrayBuffer(tiffdata);
  const image1 = await tiff.getImage();
  const value = await image1.readRasters();
  layer
    .source(value, {
      parser: {
        type: 'ndi',
        width: value.width,
        height: value.height,
        bands: [3, 4], //  4 为 Band5是近红外（NIR）波段，3 为Band4是红光波段
        extent: [130.39565357746957, 46.905730725742366, 130.73364094187343, 47.10217234153133],
      },
    })
    .style({
      domain: [-0.3, 0.5],
      rampColors: {
        colors: ['#ce4a2e', '#f0a875', '#fff8ba', '#bddd8a', '#5da73e', '#235117'],
        positions: [0, 0.2, 0.4, 0.6, 0.8, 1.0],
      },
    });

  scene.addLayer(layer);

  return scene;
};

async function getTiffData(url: string) {
  const response = await fetch(url);
  const arrayBuffer = await response.arrayBuffer();
  return arrayBuffer;
}
```
