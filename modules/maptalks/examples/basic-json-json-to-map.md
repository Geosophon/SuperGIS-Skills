# basic/json/json-to-map

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/json/json-to-map/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div id="json"></div>
```

## 脚本

```js
const mapJSON = {
  version: "1.0",
  options: {
    center: { x: -0.113049, y: 51.49856800000001 },
    zoom: 13,
  },
  baseLayer: {
    type: "TileLayer",
    id: "base",
    options: {
      urlTemplate: "http://{s}.tile.osm.org/{z}/{x}/{y}.png",
      subdomains: ["a", "b", "c"],
    },
  },
  layers: [
    {
      type: "VectorLayer",
      id: "v",
      geometries: [
        {
          feature: {
            type: "Feature",
            geometry: {
              type: "Point",
              coordinates: [-0.113049, 51.498568],
            },
          },
        },
      ],
    },
  ],
};

maptalks.Map.fromJSON("map", mapJSON);

document.getElementById("json").innerHTML = JSON.stringify(mapJSON);
```
