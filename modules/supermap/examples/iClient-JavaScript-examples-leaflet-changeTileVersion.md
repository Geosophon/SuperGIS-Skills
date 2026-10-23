# iClient-JavaScript/examples/leaflet/changeTileVersion.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/leaflet/changeTileVersion.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title data-i18n="resources.title_changeTileVersion"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
</head>
<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
<div id="map" style="margin:0 auto;width: 100%;height: 100%"></div>
<script type="text/javascript" include="iclient-leaflet-css" src="../../dist/leaflet/include-leaflet.js"></script>
<script type="text/javascript">
    var url = "https://iserver.supermap.io/iserver/services/map-ChinaProvinces/rest/maps/ChinaProvinces";
    var map = L.map('map', {
        crs: L.CRS.EPSG4326,
        center: [33.03, 104.79],
        zoom: 3,
    });
    var baseLayer = new L.supermap.TiledMapLayer(url,{transparent:true}).addTo(map);

    new L.supermap.control.ChangeTileVersion({
        layer: baseLayer,
        position: "topleft",
        orientation: "horizontal"
    }).addTo(map);
</script>
</body>
</html>
```
