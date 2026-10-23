# bugfix/touch-event.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/bugfix/touch-event.ts`

## 脚本

```ts
import { PolygonLayer } from '@antv/l7';
import type { TestCase } from '../../types';
import { CaseScene } from '../../utils';

export const touchEvent: TestCase = async (options) => {
  const scene = await CaseScene({
    ...options,
    mapConfig: {
      center: [-96, 37.8],
      zoom: 3,
    },
  });

  const data = await fetch(
    'https://mdn.alipayobjects.com/afts/file/A*CFbnRqXpg8wAAAAAAAAAAAAADrd2AQ/test.json',
  ).then((res) => res.json());

  const layer = new PolygonLayer({ autoFit: true })
    .source(data)
    .color('#f00')
    .shape('fill')
    .active(true);

  scene.addLayer(layer);
  // layer.on('touchstart',(e)=>{
  //     console.log('touchstart',e)

  // })

  // layer.on('touchend',(e)=>{
  //     console.log('touchend',e)

  // })
  // layer.on('panmove',(e)=>{
  //     console.log('touchmove',e)

  // })
  layer.on('touchmove', (e) => {
    console.log('touchmove', e);
  });

  // layer.on('mouseup',()=>{
  //     alert('mouseup')

  // })

  return scene;
};
```
