# webgpu/idw.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/webgpu/idw.ts`

## 脚本

```ts
// import Flatbush from 'flatbush';
// https://github.com/mourner/kdbush
import type { Scene } from '@antv/l7-scene';
import KDBush from 'kdbush';
import type { TestCase } from '../../types';

export const idw: TestCase = async () => {
  const rawdata = await (
    await fetch('https://mdn.alipayobjects.com/afts/file/A*yHeJTaQ6iVsAAAAAAAAAAAAADrd2AQ/aqi.json')
  ).json();
  const data = rawdata.map((row: any) => {
    const { CityCode, Area, PositionName, Latitude, Longitude, AQI } = row;
    return {
      CityCode,
      Area,
      PositionName,
      Latitude: Latitude * 1,
      Longitude: Longitude * 1,
      AQI: AQI * 1,
    };
  });
  const dataIndex = new KDBush(data.length);
  for (const { Longitude, Latitude } of data) {
    dataIndex.add(Longitude, Latitude);
  }
  dataIndex.finish();

  console.log(dataIndex);

  const scene = {
    destroy: () => {},
  };

  return scene as Scene;
};
```
