# 3d/3dtiles/model-flatten

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/3d/3dtiles/model-flatten/index.html`

## 页面

```html
<link href="http://localhost:6688/packages/analysis/demo/js/light.css"/>
<script type="text/javascript" src="https://maptalks.com/api/transcoders.draco.js"></script>
<script type="text/javascript" src="/lib/mt.gui.min.js"></script>
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [108.95965, 34.2189],
  zoom: 18,
  bearing: 0,
  pitch: 45,
  lights: {
    directional: { direction: [-1, -1, -1], color: [1, 1, 1] },
    ambient: {
      resource: {
        url: {
          front: "{res}/hdr/923/front.jpg",
          back: "{res}/hdr/923/back.jpg",
          left: "{res}/hdr/923/left.jpg",
          right: "{res}/hdr/923/right.jpg",
          top: "{res}/hdr/923/top.jpg",
          bottom: "{res}/hdr/923/bottom.jpg"
        }
      },
      exposure: 1.426,
      hsv: [0, 0, 0],
      orientation: 302.553
    }
  }
});

const layer = new maptalks.Geo3DTilesLayer("3dtiles", {
  services: [
    {
      url: "http://resource.dvgis.cn/data/3dtiles/dayanta/tileset.json",
      maximumScreenSpaceError: 1.0,
      pointOpacity: 0.5,
      pointSize: 3,
      heightOffset: -400
    }
  ]
});

const groupGLLayer = new maptalks.GroupGLLayer("gl", [layer], {
  sceneConfig: {
    environment: {
      enable: true,
      mode: 1,
      level: 0,
      brightness: 0.915
    },
    postProcess: {
      enable: true
    },
    ground: {
      enable: true,
      renderPlugin: {
        type: "lit"
      },
      symbol: {
        polygonOpacity: 1,
        material: {
          baseColorFactor: [0.48235, 0.48235, 0.48235, 1],
          hsv: [0, 0, -0.532],
          roughnessFactor: 0.22,
          metallicFactor: 0.58
        }
      }
    }
  }
}).addTo(map);
/**start**/
const masks = [];
function updateFlattenRegion(mask) {
  masks.push(mask);
  layer.setMask(masks);
}

const vlayer = new maptalks.VectorLayer("vector", {
  enableAltitude: true
}).addTo(map);

let coordinates = [],
  first = true;
const drawTool = new maptalks.DrawTool({
  mode: "LineString",
  enableAltitude: true,
  symbol: {
    lineColor: "#f00"
  }
})
  .addTo(map)
  .disable();

drawTool.on("mousemove", (e) => {
  const coordinate = getPickedCoordinate(e.coordinate);
  if (!coordinate) {
    return;
  }
  if (first) {
    coordinates.push(coordinate);
  } else {
    coordinates[coordinates.length - 1] = coordinate;
  }
  e.geometry.setCoordinates(coordinates);
  first = false;
});

drawTool.on("drawvertex", (e) => {
  const coordinate = getPickedCoordinate(e.coordinate);
  if (!coordinate) {
    return;
  }
  if (first) {
    coordinates.push(coordinate);
    first = false;
  } else {
    coordinates[coordinates.length - 1] = coordinate;
    first = true;
  }
  e.geometry.setCoordinates(coordinates);
});

drawTool.on("drawstart", (e) => {
  const coordinate = getPickedCoordinate(e.coordinate);
  if (!coordinate) {
    return;
  }
  coordinates.push(coordinate);
  e.geometry.setCoordinates(coordinates);
  first = true;
});

drawTool.on("drawend", () => {
  coordinates.push(coordinates[0]);
  new maptalks.LineString(coordinates, {
    symbol: {
      lineColor: "#f00"
    }
  }).addTo(vlayer);
  const mask = new maptalks.FlatInsideMask(coordinates);
  updateFlattenRegion(mask);
  coordinates = [];
});

function getPickedCoordinate(coordinate) {
  const identifyData = groupGLLayer.identify(coordinate)[0];
  return (identifyData && identifyData.coordinate) || coordinate;
}
/**end**/
const gui = new mt.GUI();
gui
  .add({
    type: "button",
    label: "绘制范围",
    role: "draw"
  })
  .onClick(() => {
    drawTool.enable();
  });

gui
  .add({
    type: "button",
    label: "重置",
    role: "clear"
  })
  .onClick(() => {
    vlayer.clear();
    layer.removeMask();
  });
```
