# 反向地理编码

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/reverse-geocode/`

## 片段 1

```javascript
require([
        "geoscene/config",
        "geoscene/Map",
        "geoscene/views/MapView",

        "geoscene/rest/locator"

    ], function (geosceneConfig, Map, MapView, locator) {
```


## 片段 2

```javascript
const view = new MapView({
        container: "viewDiv",
        map: map,
        center: [-78.50169, -0.21489],
        zoom: 12
    });

    const serviceUrl = "https://www.geosceneonline.cn/server/rest/services/Utilities/GeocodingTools/GPServer";
```


## 片段 3

```javascript
const serviceUrl = "https://www.geosceneonline.cn/server/rest/services/Utilities/GeocodingTools/GPServer";

    view.on("click", function (evt) {
        const params = {
        location: evt.mapPoint
    };

});
```


## 片段 4

```javascript
view.on("click", function (evt) {
        const params = {
        location: evt.mapPoint
    };

});

function showAddress(address, pt) {
    view.openPopup({
        title: +Math.round(pt.longitude \* 100000) / 100000 + ", " + Math.round(pt.latitude \* 100000) / 100000,
        content: address,
        location: pt
    });
}
```


## 片段 5

```javascript
view.on("click", function (evt) {
        const params = {
        location: evt.mapPoint
    };

    locator.locationToAddress(serviceUrl, params).then(
        function (response) {
            // Show the address found
            const address = response.address;
            showAddress(address, evt.mapPoint);
        },
        function (err) {
            // Show no address found
            showAddress("No address found.", evt.mapPoint);
        }
    );

});
```

