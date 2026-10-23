# basic/animation/map-flyto

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/animation/map-flyto/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-74.08087539941407, 40.636167734187026],
  zoom: 15,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

changeView();

function changeView() {
  map.animateTo(
    {
      center: [-74.08087539941407, 40.636167734187026],
      zoom: 13,
      pitch: 0,
      bearing: 20,
    },
    {
      duration: 5000,
    }
  );
  setTimeout(function () {
    map.animateTo(
      {
        center: [-74.10704772446428, 40.66032606133018],
        zoom: 18,
        pitch: 65,
        bearing: 360,
      },
      {
        duration: 7000,
      }
    );
  }, 7000);
}
```
