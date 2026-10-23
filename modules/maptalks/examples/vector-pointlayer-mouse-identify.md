# vector/pointlayer/mouse-identify

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/pointlayer/mouse-identify/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">click on circles to identify</div>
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

const pointLayer = new maptalks.PointLayer("point");

map.on("click", (e) => {
  // reset colors
  pointLayer.forEach((g) => {
    g.updateSymbol({
      markerFill: "#0e595e",
    });
  });
  // identify
  map.identify(
    {
      coordinate: e.coordinate,
      layers: [pointLayer],
    },
    (geos) => {
      if (geos.length === 0) {
        return;
      }
      geos.forEach((g) => {
        g.geometry.updateSymbol({
          markerFill: "#f00",
        });
      });
    }
  );
});

const center = map.getCenter();
const width = 0.055;
const height = 0.03;
const markers = [];

for (let i = 65; i <= 90; i++) {
  const x = center.x + (Math.random() - 0.5) * width;
  const y = center.y + (Math.random() - 0.5) * height;
  markers.push(
    new maptalks.Marker([x, y], {
      symbol: {
        textName: String.fromCharCode(i),
        textSize: 30,
        textFill: "#fff",
        markerType: "ellipse",
        markerFill: "#0e595e",
        markerFillOpacity: 0.4,
        markerLineWidth: 2,
        markerLineColor: "#fff",
        markerWidth: 70,
        markerHeight: 70,
        markerVerticalAlignment: "middle",
      },
    })
  );
}

pointLayer.addGeometry(markers);

const groupLayer = new maptalks.GroupGLLayer("group", [pointLayer]);
groupLayer.addTo(map);
```
