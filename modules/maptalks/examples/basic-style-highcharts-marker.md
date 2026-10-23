# basic/style/highcharts-marker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/highcharts-marker/index.html`

## 页面

```html
<script
  type="text/javascript"
  src="https://cdnjs.cloudflare.com/ajax/libs/highcharts/4.2.5/highcharts.js"
></script>
<div id="map" class="container"></div>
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

const highChartsUI = new maptalks.ui.UIMarker([-0.113049, 51.49856], {
  draggable: true,
  content: createBar(),
})
  .addTo(map)
  .show();

function createBar() {
  const dom = document.createElement("div");
  dom.style.cssText = "min-width: 300px; height: 300px; margin: 0 auto;";
  new Highcharts.Chart({
    chart: {
      renderTo: dom,
      backgroundColor: "rgba(255, 255, 255, 0.8)",
      type: "area",
      spacingBottom: 30,
    },
    title: {
      text: "Fruit consumption *",
    },
    subtitle: {
      text: "* Jane's banana consumption is unknown",
      floating: true,
      align: "right",
      verticalAlign: "bottom",
      y: 15,
    },
    legend: {
      layout: "vertical",
      align: "left",
      verticalAlign: "top",
      x: 150,
      y: 100,
      floating: true,
      borderWidth: 1,
      backgroundColor:
        (Highcharts.theme && Highcharts.theme.legendBackgroundColor) ||
        "#FFFFFF",
    },
    xAxis: {
      categories: [
        "Apples",
        "Pears",
        "Oranges",
        "Bananas",
        "Grapes",
        "Plums",
        "Strawberries",
        "Raspberries",
      ],
    },
    yAxis: {
      title: {
        text: "Y-Axis",
      },
      labels: {
        formatter: function () {
          return this.value;
        },
      },
    },
    tooltip: {
      formatter: function () {
        return "<b>" + this.series.name + "</b><br/>" + this.x + ": " + this.y;
      },
    },
    plotOptions: {
      area: {
        fillOpacity: 0.5,
      },
    },
    credits: {
      enabled: false,
    },
    series: [
      {
        name: "John",
        data: [0, 1, 4, 4, 5, 2, 3, 7],
      },
      {
        name: "Jane",
        data: [1, 0, 3, null, 3, 1, 2, 1],
      },
    ],
  });
  return dom;
}
```
