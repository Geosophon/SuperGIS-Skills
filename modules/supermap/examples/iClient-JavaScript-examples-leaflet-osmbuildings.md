# iClient-JavaScript/examples/leaflet/osmbuildings.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/leaflet/osmbuildings.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入
* osmbuildings (https://github.com/kekscom/osmbuildings)
*********************************************************************-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title data-i18n="resources.title_osmBuildingsLeaflet"></title>
    <script type="text/javascript" include="jquery" src="../js/include-web.js"></script>
</head>
<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
<div id="map" style="margin:0 auto;width: 100%;height: 100%"></div>
<script type="text/javascript" include="osmbuildings" src="../../dist/leaflet/include-leaflet.js"></script>
<script>
    var map = new L.Map('map', {
        center: [39.916, 116.450],
        zoom: 16
    });
    var host = window.isLocal ? window.server : "https://iserver.supermap.io";
    var url = host + "/iserver/services/map-china/rest/maps/China";
    new L.supermap.TiledMapLayer(url).addTo(map);

    loadData();

    function loadData() {
        var data;
        $.get('../data/buildings.json', function (geojson) {
            data = geojson;
            new OSMBuildings(map)
                .date(new Date(2017, 5, 15, 17, 30))
                .set(geojson)
                .click(bindPopup);
        });


        function bindPopup(evt) {
            var name = getFeatureNameById(evt.feature);
            name = name || "<span style='color:red'>" + resources.text_noData + "</span>";
            L.popup().setContent(name).setLatLng(L.latLng(evt.lat, evt.lon)).openOn(map);
        }

        function getFeatureNameById(id) {
            if (!data || !id) {
                return null;
            }
            var features = data.features;
            for (var i = 0; i < features.length; i++) {
                if (features[i].properties.id === id) {
                    return features[i].properties.name;
                }
            }
        }
    }
</script>
</body>
</html>
```
