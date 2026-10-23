# basic/animation/marker-anim

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/animation/marker-anim/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane"><a href="javascript:replay();">Replay</a></div>
```

## 脚本

```js
const center = new maptalks.Coordinate(-0.113049, 51.498568);
const map = new maptalks.Map("map", {
  center: center,
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
  layers: [new maptalks.VectorLayer("v")],
});

const bars = getBars();
map.getLayer("v").addGeometry(bars);

replay();

function replay() {
  reset();
  animate();
}

function animate() {
  bars[0].animate(
    {
      symbol: {
        markerHeight: 82,
      },
    },
    {
      duration: 1000,
    }
  );

  bars[1].animate(
    {
      symbol: {
        markerHeight: 197,
      },
    },
    {
      duration: 1000,
    }
  );

  bars[2].animate(
    {
      symbol: {
        markerHeight: 154,
      },
    },
    {
      duration: 1000,
    }
  );
}

function reset() {
  bars[0].updateSymbol({
    markerHeight: 33,
  });
  bars[1].updateSymbol({
    markerHeight: 47,
  });
  bars[2].updateSymbol({
    markerHeight: 79,
  });
}

function getBars() {
  const bar1 = new maptalks.Marker(center.add(-0.012, -0.002), {
    symbol: {
      markerType: "bar",
      markerWidth: 48,
      markerHeight: 33,
      markerFill: "rgb(135,196,240)",
      markerLineWidth: 2,
      markerLineColor: "#fff",
    },
  });

  const bar2 = new maptalks.Marker(center.add(-0.004, -0.002), {
    symbol: {
      markerType: "bar",
      markerWidth: 48,
      markerHeight: 47,
      markerFill: "rgb(216,115,149)",
      markerLineWidth: 2,
      markerLineColor: "#fff",
    },
  });

  const bar3 = new maptalks.Marker(center.add(0.004, -0.002), {
    symbol: {
      markerType: "bar",
      markerWidth: 48,
      markerHeight: 79,
      markerFill: "#1bbc9b",
      markerLineWidth: 2,
      markerLineColor: "#fff",
    },
  });

  return [bar1, bar2, bar3];
}
```
