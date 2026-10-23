# getfeatureinfo-layers

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/getfeatureinfo-layers.html`

## 页面

```html
---
layout: example.html
title: WMS GetFeatureInfo (Layers)
shortdesc: >
  Shows how to fetch features per layer name in a single WMS GetFeatureInfo
  request
docs: >
  Demonstrates the use of the `layers` option in the
  `ol/format/WMSGetFeatureInfo` format object, which allows features returned
  by a single WMS GetFeatureInfo request that asks for more than one layer
  to be read by layer name.
---
<table id="info">
  <tr>
    <td>All features:</td>
    <td id="all"></td>
  </tr>
  <tr>
    <td>Hotel features:</td>
    <td id="hotel"></td>
  </tr>
  <tr>
    <td>Restaurant features:</td>
    <td id="restaurant"></td>
  </tr>
</table>
```

## 脚本

```js
import WMSGetFeatureInfo from '../src/ol/format/WMSGetFeatureInfo.js';

fetch('data/wmsgetfeatureinfo/osm-restaurant-hotel.xml')
  .then(function (response) {
    return response.text();
  })
  .then(function (response) {
    // this is the standard way to read the features
    const allFeatures = new WMSGetFeatureInfo().readFeatures(response);
    document.getElementById('all').innerText = allFeatures.length.toString();

    // when specifying the 'layers' options, only the features of those
    // layers are returned by the format
    const hotelFeatures = new WMSGetFeatureInfo({
      layers: ['hotel'],
    }).readFeatures(response);
    document.getElementById('hotel').innerText =
      hotelFeatures.length.toString();

    const restaurantFeatures = new WMSGetFeatureInfo({
      layers: ['restaurant'],
    }).readFeatures(response);
    document.getElementById('restaurant').innerText =
      restaurantFeatures.length.toString();
  });
```
