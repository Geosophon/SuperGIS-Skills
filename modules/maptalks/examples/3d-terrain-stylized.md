# 3d/terrain/stylized

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/3d/terrain/stylized/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [94.50812103, 29.45095163, 1469],
  zoom: 11,
  pitch: 60,
  lights: {
    directional: {
      direction: [0.5, 0, -1],
      color: [1, 1, 1]
    },
    ambient: {
      resource: {
        url: {
          front: "{res}/hdr/446/front.jpg",
          back: "{res}/hdr/446/back.jpg",
          left: "{res}/hdr/446/left.jpg",
          right: "{res}/hdr/446/right.jpg",
          top: "{res}/hdr/446/top.jpg",
          bottom: "{res}/hdr/446/bottom.jpg"
        },
        prefilterCubeSize: 1024
      },
      exposure: 0.787,
      hsv: [0, 0, 0],
      orientation: 0
    }
  }
});

// const token =
//   "YOUR_TOKEN";
const token =
  "YOUR_TOKEN";

/**start**/
const layers = [
  new maptalks.VectorTileLayer("vt", {
    urlTemplate: "http://tile.maptalks.com/test/planet-single/{z}/{x}/{y}.mvt",
    style: "{res}/styles/maptalks-common/style.json"
  })
];

const terrain = {
  type: "mapbox",
  urlTemplate: `https://{s}.tiles.mapbox.com/v4/mapbox.terrain-rgb/{z}/{x}/{y}.pngraw?access_token=${token}`,
  subdomains: ["a", "b", "c", "d"],
  shader: "lit",
  material: {
    baseColorFactor: [1, 1, 1, 1],
    outputSRGB: 1,
    roughnessFactor: 0.69,
    metallicFactor: 0
  }
};

const group = new maptalks.GroupGLLayer("group", layers, {
  terrain,
  sceneConfig: {
    environment: {
      enable: true,
      mode: 1,
      level: 0,
      brightness: 0.489
    }
  }
});
group.addTo(map);
/**end**/
```
