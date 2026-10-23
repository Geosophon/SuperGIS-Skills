# 3d/waterstyle/draw-text

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/3d/waterstyle/draw-text/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-74.00912099912109, 40.71107610933129],
  zoom: 16,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}"
  })
});

const vt = new maptalks.VectorTileLayer("vt", {
  urlTemplate: "http://tile.maptalks.com/test/planet-single/{z}/{x}/{y}.mvt"
});

const style = {
  style: [
    {
      filter: ["all", ["==", "$layer", "building"], ["==", "$type", "Polygon"]],
      renderPlugin: {
        dataConfig: {
          type: "fill"
        },
        sceneConfig: {},
        type: "water"
      },
      symbol: {
        ssr: true,
        texWaveNormal: "{res}/textures/texWaveNormal.png",
        texWavePerturbation: "{res}/textures/texWavePerturbation.png",
        waterBaseColor: [0.611764705882353, 0.7529411764705882, 0.9764705882352941, 1],
        contrast: 1.425,
        hsv: [0, -0.596, 0],
        uvScale: 3,
        animation: true,
        waterSpeed: 1,
        waterDirection: 0
      }
    },
    {
      filter: ["all", ["==", "$layer", "building"], ["==", "$type", "Polygon"]],
      renderPlugin: {
        dataConfig: {
          type: "point"
        },
        sceneConfig: {
          collision: true,
          fading: false,
          depthFunc: "<="
        },
        type: "text"
      },
      symbol: {
        textFaceName: "Microsoft YaHei,sans-serif",
        textName: "MapTalks",
        textPitchAlignment: "map",
        textSize: 12,
        textFill: "#34974f",
        textWrapWidth: 200
      }
    }
  ]
};
vt.setStyle(style);

const groupLayer = new maptalks.GroupGLLayer("group", [vt]);
groupLayer.addTo(map);
```
