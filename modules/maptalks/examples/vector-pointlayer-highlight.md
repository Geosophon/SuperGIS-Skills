# vector/pointlayer/highlight

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/pointlayer/highlight/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:highlightAll();">highlight all</a>
  <a href="javascript:highlightPart();">highlight id 10-15</a>
  <a href="javascript:cancelhighlight();">cancel highlight</a>
</div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.49856],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const pointLayer = new maptalks.PointLayer("point", {
  collision: true,
});

const center = map.getCenter();
const width = 0.055;
const height = 0.03;
const markers = [];

for (let i = 0; i <= 30; i++) {
  const x = center.x + (Math.random() - 0.5) * width;
  const y = center.y + (Math.random() - 0.5) * height;
  markers.push(
    new maptalks.Marker([x, y], {
      id: i,
      symbol: {
        markerType: "ellipse",
        markerFill: "#0e595e",
        markerFillOpacity: 0.4,
        markerLineWidth: 2,
        markerLineColor: "#fff",
        markerWidth: 70,
        markerHeight: 70,
      },
    })
  );
}

pointLayer.addGeometry(markers);

function highlightAll() {
  pointLayer.outlineAll();
}

function highlightPart() {
  pointLayer.outline([10, 11, 12, 13, 14, 15]);
}

function cancelhighlight() {
  pointLayer.cancelOutline();
}

function closeFading() {
  pointLayer.options.sceneConfig.fading = false;
}

const sceneConfig = {
  // 需要先开启后处理中的outline后处理
  postProcess: {
    enable: true,
    outline: {
      enable: true,
      outlineFactor: 0.3,
      highlightFactor: 0.2,
      outlineWidth: 1,
      outlineColor: [1, 1, 0],
    },
  },
};

const groupLayer = new maptalks.GroupGLLayer("group", [pointLayer], {
  sceneConfig,
});
groupLayer.addTo(map);
```
