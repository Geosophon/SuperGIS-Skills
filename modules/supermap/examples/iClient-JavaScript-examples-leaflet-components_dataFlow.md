# iClient-JavaScript/examples/leaflet/components_dataFlow.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/leaflet/components_dataFlow.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title data-i18n="resources.title_dataFlow"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
    <script type="text/javascript" include="iclient-leaflet-css"
            src="../../dist/leaflet/include-leaflet.js"></script>
</head>
<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
<div id="map" style="margin:0 auto;width: 100%;height: 100%"></div>
<script>
    var map = L.map('map', {
        center: [39.88, 116.42],
        maxZoom: 18,
        zoom: 12
    });
    var host = window.isLocal ? window.server : "https://iserver.supermap.io";
    var url = host + '/iserver/services/map-china/rest/maps/ChinaDark';

    new L.supermap.TiledMapLayer(url).addTo(map);

    new L.supermap.Components.DataFlow({
        //pointToLayer 设置点样式：
        pointToLayer: function (geoJsonPoint, latlng) {
            return L.circleMarker(latlng, {
                color: "blue",
                weight: 1.5,
                fillColor: "blue",
                fillOpacity: 0.4,
                radius: 6
            });
        },
    }).addTo(map);
</script>
</body>
</html>
```
