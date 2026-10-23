# vector/polygonlayer/highlight

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/polygonlayer/highlight/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:highlightAll();">Highlight all</a>
  <a href="javascript:highlightPart();">Highlight id 1,2</a>
  <a href="javascript:cancelhighlight();">Cancel highlight</a>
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

const layer = new maptalks.PolygonLayer("polygon");

// prepare data
for (let i = 0; i < 3; i++) {
  new maptalks.Polygon(
    [
      [-0.123049 + 0.02 * i, 51.503568],
      [-0.136049 + 0.02 * i, 51.503568],
      [-0.136049 + 0.02 * i, 51.488568],
      [-0.123049 + 0.02 * i, 51.488568],
    ],
    {
      id: i,
      symbol: {
        polygonFill: "rgb(135,196,240)",
        polygonOpacity: 1,
        lineColor: "#1bbc9b",
        lineWidth: 6,
      },
    }
  ).addTo(layer);
}

function highlightAll() {
  layer.outlineAll();
}

function highlightPart() {
  layer.outline([1, 2]);
}

function cancelhighlight() {
  layer.cancelOutline();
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

const groupLayer = new maptalks.GroupGLLayer("group", [layer], {
  sceneConfig,
});
groupLayer.addTo(map);
```
