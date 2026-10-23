# basic/layer/imagelayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/layer/imagelayer/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.09270712, 51.50615],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const imageLayer = new maptalks.ImageLayer("images", [
  {
    url: "{res}/images/1.png",
    extent: [
      -0.11854216406254636, 51.50043810048564, -0.09081885168461667,
      51.50994770979011,
    ],
    opacity: 1,
  },
  {
    url: "{res}/images/2.png",
    extent: [
      -0.10343596289067136, 51.50797115663946, -0.07897421667485105,
      51.51876102463089,
    ],
    opacity: 1,
  },
]);

map.addLayer(imageLayer);
```
