# mapbox-style

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/mapbox-style.html`

## 页面

```html
---
layout: example.html
title: Vector tiles created from a Mapbox Style object
shortdesc: Example of using ol-mapbox-style with tiles from maptiler.com.
docs: >
  Example of using `ol-mapbox-style` with tiles from maptiler.com.
  **Note**: Make sure to get your own API key at https://www.maptiler.com/cloud/ when using this example. No map will be visible when the API key has expired.
tags: "vector tiles, mapbox style, ol-mapbox-style, maptiler"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import olms from 'ol-mapbox-style';
import FullScreen from '../src/ol/control/FullScreen.js';

olms(
  'map',
  'https://api.maptiler.com/maps/outdoor-v2/style.json?key=YOUR_TOKEN',
).then(function (map) {
  map.addControl(new FullScreen());
});
```
