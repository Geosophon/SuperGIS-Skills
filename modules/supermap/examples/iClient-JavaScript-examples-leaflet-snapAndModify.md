# iClient-JavaScript/examples/leaflet/snapAndModify.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/leaflet/snapAndModify.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入
* leaflet-geoman (https://github.com/geoman-io/leaflet-geoman)
*********************************************************************-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title data-i18n="resources.title_snapDrawFeatures"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
</head>
<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
<div id="map" style="width: 100%;height:100%"></div>
<script type="text/javascript" include="leaflet-geoman" src="../../dist/leaflet/include-leaflet.js"></script>
<script type="text/javascript">
    var host = window.isLocal ? window.server : "https://iserver.supermap.io";
    var map, url = host+"/iserver/services/map-china/rest/maps/China";
    map = L.map('map', {
        center: [33, 114],
        zoom: 5
    });
    new L.supermap.TiledMapLayer(url).addTo(map);
    var options = {
        position: 'topleft',
        drawMarker: true,
        drawPolygon: true,
        drawPolyline: true,
        editPolygon: true,
        deleteLayer: true
    };
    map.pm.addControls(options);
</script>
</body>
</html>
```
