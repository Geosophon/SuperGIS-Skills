# custom-post-process

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/custom-post-process/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);
</style>
<div id="cesiumContainer" class="fullSize"></div>
<div id="loadingOverlay"><h1>Loading...</h1></div>
<div id="toolbar"></div>
```

## 脚本

```js
import * as Cesium from "cesium";

const viewer = new Cesium.Viewer("cesiumContainer", {
  shouldAnimate: true,
});

const position = Cesium.Cartesian3.fromDegrees(-123.0744619, 44.0503706);
const url = "../../SampleData/models/CesiumMan/Cesium_Man.glb";
viewer.trackedEntity = viewer.entities.add({
  name: url,
  position: position,
  model: {
    uri: url,
  },
});

const fragmentShaderSource = `
          uniform sampler2D colorTexture;
          in vec2 v_textureCoordinates;
          const int KERNEL_WIDTH = 16;
          void main(void)
          {
              vec2 step = czm_pixelRatio / czm_viewport.zw;
              vec2 integralPos = v_textureCoordinates - mod(v_textureCoordinates, 8.0 * step);
              vec3 averageValue = vec3(0.0);
              for (int i = 0; i < KERNEL_WIDTH; i++)
              {
                  for (int j = 0; j < KERNEL_WIDTH; j++)
                  {
                      averageValue += texture(colorTexture, integralPos + step * vec2(i, j)).rgb;
                  }
              }
              averageValue /= float(KERNEL_WIDTH * KERNEL_WIDTH);
              out_FragColor = vec4(averageValue, 1.0);
          }
          `;
viewer.scene.postProcessStages.add(
  new Cesium.PostProcessStage({
    fragmentShader: fragmentShaderSource,
  }),
);
```
