# components/marker-cluster.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/components/marker-cluster.ts`

## 脚本

```ts
import { Marker, MarkerLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const markerCluster: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [105.790327, 30],
      zoom: 2,
    },
  });

  const resp = await fetch(
    'https://gw.alipayobjects.com/os/basement_prod/d3564b06-670f-46ea-8edb-842f7010a7c6.json',
  );
  const data = await resp.json();

  const markerLayer = new MarkerLayer({
    cluster: true,
  });

  for (let i = 0; i < data.features.length; i++) {
    const { coordinates } = data.features[i].geometry;
    // create marker with configurable style and color
    const color = i % 2 === 0 ? '#ff5722' : '#5B8FF9';
    const marker = new Marker({
      color,
      style: {
        width: '28px',
        height: '28px',
      },
    }).setLnglat({
      lng: coordinates[0],
      lat: coordinates[1],
    });
    markerLayer.addMarker(marker);
  }

  scene.addMarkerLayer(markerLayer);

  scene.render();

  markerCluster.extendGUI = (gui) => {
    return [
      gui.add(
        {
          setZoom: () => {
            scene.setZoom(5);
          },
        },
        'setZoom',
      ),
    ];
  };

  return scene;
};
```
