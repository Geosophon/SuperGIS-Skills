# openlayers/example/mapgis-igserver/map/tilemapdisplay.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/openlayers/example/mapgis-igserver/map/tilemapdisplay.htm`

## 页面

```html
﻿<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
    <title>显示瓦片地图</title>
    <script include="jquery" src="./static/libs/include-openlayers-local.js"></script>
    <script type="text/javascript">
        var map = null;
        var TileLayer = null;
        //地图初始化函数
        function init() {
            //瓦片的显示名称
            var name = "MapGIS IGS TileLayer";
            //瓦片地图的名称
            var TileName = "WorldJWTile";
            var { protocol, ip, port } = window.webclient;
            TileLayer = new Zondy.Map.TileLayer(name, TileName, {
                ip: `${ip}`,
                port: `${port}`
            });
            map = new ol.Map({
                //目标DIV
                target: 'mapCon',
                //将图层添加到地图容器
                layers: [TileLayer],
                view: new ol.View({
                    projection: 'EPSG:4326',
                    center: [7.06, -7.51],
                    //最大显示级数
                    maxZoom: 5,
                    //最小显示级数
                    minZoom: 1,
                    //当前显示级数
                    zoom: 3
                })
            });

        }
    </script>
</head>

<body onload="init()">
    <div id="mapCon" style="width: 100%; height: 95%; position: absolute">
    </div>
</body>

</html>
```
