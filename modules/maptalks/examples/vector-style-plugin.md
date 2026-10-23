# vector/style/plugin

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/style/plugin/index.html`

## 页面

```html
<script type="text/javascript" src="/lib/mt.gui.min.js"></script>

<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-74.00912099912109, 40.71107610933129],
  zoom: 16,
  pitch: 60,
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
const vt = new maptalks.VectorTileLayer("vt", {
  urlTemplate: "http://tile.maptalks.com/test/planet-single/{z}/{x}/{y}.mvt"
});

const style = [
  {
    filter: ["all", ["==", "$layer", "building"], ["==", "$type", "Polygon"]],
    renderPlugin: {
      dataConfig: {
        type: "fill"
      },
      type: "fill"
    },
    symbol: {
      polygonFill: "#bd604b",
      polygonOpacity: 1
    }
  }
];
vt.setStyle(style);

function setFill() {
  const style = {
    style: [
      {
        filter: ["all", ["==", "$layer", "building"], ["==", "$type", "Polygon"]],
        renderPlugin: {
          dataConfig: {
            type: "fill"
          },
          type: "fill"
        },
        symbol: {
          polygonFill: "#2e7e57",
          polygonOpacity: 1
        }
      }
    ]
  };
  vt.setStyle(style);
}

function setLine() {
  const style = {
    style: [
      {
        filter: ["all", ["==", "$layer", "building"], ["==", "$type", "Polygon"]],
        renderPlugin: {
          dataConfig: {
            type: "line"
          },
          sceneConfig: {},
          type: "line"
        },
        symbol: {
          lineWidth: 2,
          lineColor: [0.23, 0.73, 0.51, 1],
          lineDasharray: [0, 0, 0, 0],
          lineDashColor: [1, 1, 1, 0]
        }
      }
    ]
  };
  vt.setStyle(style);
}

function setIcon() {
  const style = {
    style: [
      {
        filter: ["all", ["==", "$layer", "building"], ["==", "$type", "Polygon"]],
        renderPlugin: {
          dataConfig: {
            type: "point"
          },
          sceneConfig: {
            collision: true,
            fading: true,
            depthFunc: "always"
          },
          type: "icon"
        },
        symbol: {
          markerType: "ellipse",
          markerFill: [0.53, 0.77, 0.94, 1],
          markerFillOpacity: 1,
          markerHeight: 20,
          markerWidth: 20
        }
      }
    ]
  };
  vt.setStyle(style);
}

function setText() {
  const style = {
    style: [
      {
        filter: ["all", ["==", "$layer", "building"], ["==", "$type", "Polygon"]],
        renderPlugin: {
          dataConfig: {
            type: "point"
          },
          sceneConfig: {
            collision: true,
            fading: true,
            depthFunc: "always"
          },
          type: "text"
        },
        symbol: {
          textName: "{name}",
          textOpacity: 1,
          textPitchAlignment: "viewport",
          textPlacement: "point",
          textRotationAlignment: "viewport",
          textSize: 14,
          textSpacing: 250,
          textStyle: "normal",
          textVerticalAlignment: "middle",
          textWeight: "normal"
        }
      }
    ]
  };
  vt.setStyle(style);
}

function setLit() {
  const style = {
    style: [
      {
        filter: ["all", ["==", "$layer", "building"], ["==", "$type", "Polygon"]],
        renderPlugin: {
          type: "lit",
          dataConfig: {
            type: "3d-extrusion",
            altitudeProperty: "height",
            minHeightProperty: "null",
            altitudeScale: 1,
            defaultAltitude: 10,
            topThickness: 0,
            top: true,
            side: true
          },
          sceneConfig: {}
        },
        symbol: {
          polygonOpacity: 1,
          material: {
            baseColorFactor: [1, 1, 1, 1],
            roughnessFactor: 1,
            metallicFactor: 1
          }
        }
      }
    ]
  };
  vt.setStyle(style);
}
/**end**/

const groupLayer = new maptalks.GroupGLLayer("group", [vt], {
  sceneConfig: {
    environment: {
      enable: true,
      mode: 1,
      level: 0,
      brightness: 0
    }
  }
});
groupLayer.addTo(map);

const gui = new mt.GUI();

const changeEventMap = {
  fill: setFill,
  line: setLine,
  icon: setIcon,
  text: setText,
  lit: setLit
};

gui
  .add({
    label: "渲染插件",
    type: "select",
    value: "fill",
    options: [
      {
        label: "fill",
        value: "fill"
      },
      {
        label: "line",
        value: "line"
      },
      {
        label: "icon",
        value: "icon"
      },
      {
        label: "text",
        value: "text"
      },
      {
        label: "lit",
        value: "lit"
      }
    ]
  })
  .onChange((value) => {
    changeEventMap[value]();
  });
```
