# webgpu/utils/common.ts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/L7/examples/demos/webgpu/utils/common.ts`

## 脚本

```ts
import type { Device } from '@antv/g-device-api';
import { Format, TextureDimension, TextureUsage } from '@antv/g-device-api';

async function loadImage(url: string) {
  const imgBitmap = await createImageBitmap(await fetch(url).then((response) => response.blob()));
  return imgBitmap;
}

export async function generateTexture(device: Device) {
  // 创建纹理和纹理视图
  const image = await loadImage(
    'https://mdn.alipayobjects.com/huamei_qa8qxu/afts/img/A*p4PURaZpM-cAAAAAAAAAAAAADmJ7AQ/original',
  );

  const texture = device.createTexture({
    format: Format.F32_RGBA,
    width: image.width,
    height: image.height,
    usage: TextureUsage.SAMPLED,
    dimension: TextureDimension.TEXTURE_2D,
    mipLevelCount: 1,
  });
  texture.setImageData([image]);
  return texture;
}

export async function createTexture(
  device: Device,
  width: number,
  height: number,
  data: Uint8Array,
) {
  // 创建纹理和纹理视图
  const texture = device.createTexture({
    format: Format.U8_RGBA_NORM,
    width,
    height,
    usage: TextureUsage.SAMPLED,
    dimension: TextureDimension.TEXTURE_2D,
    mipLevelCount: 1,
  });
  // @ts-ignore
  const rawDevice = device.device;
  rawDevice.queue.writeTexture(
    // @ts-ignore
    { texture: texture.gpuTexture },
    data,
    { bytesPerRow: width * 4 },
    { width: width, height: height },
  );

  // texture.setImageData([img]);
  return texture;
}
```
