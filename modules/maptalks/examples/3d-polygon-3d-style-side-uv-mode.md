# 3d/polygon-3d-style/side-uv-mode

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/3d/polygon-3d-style/side-uv-mode/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [114.392331, 30.6652025],
  zoom: 9,
  pitch: 63,
  lights: {
    directional: {
      direction: [1, 0, -1],
      color: [1, 1, 1]
    },
    ambient: {
      resource: {
        url: {
          front: "{res}/hdr/gradient/front.png",
          back: "{res}/hdr/gradient/back.png",
          left: "{res}/hdr/gradient/left.png",
          right: "{res}/hdr/gradient/right.png",
          top: "{res}/hdr/gradient/top.png",
          bottom: "{res}/hdr/gradient/bottom.png"
        },
        prefilterCubeSize: 32
      },
      exposure: 1,
      hsv: [0, 0.34, 0],
      orientation: 0
    }
  }
});

/**start**/
const layer = new maptalks.GeoJSONVectorTileLayer("geo", {
  data: "{res}/geojson/area.geojson"
});

const style = {
  style: [
    {
      filter: true,
      renderPlugin: {
        type: "lit",
        dataConfig: {
          type: "3d-extrusion",
          altitudeScale: 30,
          defaultAltitude: 400,
          topThickness: 0,
          top: true,
          side: false
        }
      },
      symbol: {
        material: {
          baseColorFactor: [2 / 500, 26 / 500, 84 / 500, 1],
          roughnessFactor: 1,
          metallicFactor: 0
        }
      }
    },
    {
      filter: true,
      renderPlugin: {
        type: "lit",
        dataConfig: {
          type: "3d-extrusion",
          altitudeScale: 30,
          defaultAltitude: 400,
          topThickness: 0,
          top: false,
          side: true,
          sideVerticalUVMode: 1
        }
      },
      symbol: {
        material: {
          baseColorTexture: "{res}/textures/side_mode.jpg",
          outputSRGB: 1,
          roughnessFactor: 0.69,
          metallicFactor: 0.16,
          uvScale: [0.84, 0.84]
        }
      }
    }
  ]
};
layer.setStyle(style);
/**end**/

const groupLayer = new maptalks.GroupGLLayer("group", [layer], {
  sceneConfig: {
    environment: {
      enable: true,
      mode: 1,
      level: 0,
      brightness: 0
    },
    ground: {
      enable: true,
      renderPlugin: {
        type: "fill"
      },
      symbol: {
        polygonFill: [0.3098039, 0.3098039, 0.3098039, 1],
        polygonOpacity: 1
      }
    }
  }
});
groupLayer.addTo(map);
```
