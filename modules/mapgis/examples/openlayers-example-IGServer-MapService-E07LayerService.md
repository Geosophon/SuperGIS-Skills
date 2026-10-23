# openlayers/example/IGServer/MapService/E07LayerService.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/openlayers/example/IGServer/MapService/E07LayerService.htm`

## 页面

```html
﻿<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
    <head>
        <title>加载MapGIS矢量图层服务</title>
        <script include="jquery" src="./static/libs/include-openlayers-local.js"></script>
        <script type="text/javascript">
            //地图初始化函数
            function init() {
                var extent = [632742.4059, 3423051.6221, 645504.0492, 3431914.8]
                var projection = new ol.proj.Projection({ units: ol.proj.Units.METERS, extent: extent })
                //中心点
                var center = ol.extent.getCenter(extent)
                var { ip, port } = window.webclient
                //图层显示名称
                var name = 'MapGIS IGS VecLayer'
                //要显示的图层的gdbps地址
                var gdbps = ['gdbp://MapGISLocalPlus/sample/ds/地图综合/sfcls/等高线']
                //创建一个图层
                var VecLayer = new Zondy.Map.GdbpLayer(name, gdbps, {
                    ip: `${ip}`,
                    port: `${port}`, //访问IGServer的端口号，.net版为6163，Java版为8089
                    extent: extent,
                })
                //初始化地图容器
                var map = new ol.Map({
                    //目标DIV
                    target: 'mapCon',
                    //将图层添加到地图容器
                    layers: [VecLayer],
                    view: new ol.View({
                        projection: projection,
                        center: center,
                        //最大显示级数
                        maxZoom: 5,
                        //最小显示级数
                        minZoom: 1,
                        //当前显示级数
                        zoom: 3,
                    }),
                })
            }
        </script>
    </head>

    <body onload="init();">
        <!--地图显示-->
        <div id="mapCon" style="width: 100%; height: 95%; position: absolute;"></div>
    </body>
</html>
```
