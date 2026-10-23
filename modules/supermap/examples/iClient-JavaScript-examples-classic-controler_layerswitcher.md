# iClient-JavaScript/examples/classic/controler_layerswitcher.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/classic/controler_layerswitcher.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
    <title data-i18n="resources.title_layerSwitcher"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
</head>
<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
<div id="map" style="margin:0 auto;width: 100%;height: 100%"></div>
<script type="text/javascript" exclude="iclient-classic" src="../../dist/classic/include-classic.js"></script>
<script type="text/javascript">
    var host = window.isLocal ? window.server : "https://iserver.supermap.io";
    var map, worldLayer, layer;
    var url = host + "/iserver/services/map-world/rest/maps/World";
    map = new SuperMap.Map("map", {
        controls: [
            new SuperMap.Control.Navigation({     //添加Navigation控件到map
                dragPanOptions: {
                    enableKinetic: true
                }
            }),
            new SuperMap.Control.LayerSwitcher()
        ], allOverlays: true
    });

    var options = {numZoomLevels: 12, useCanvas: false};
    var bounds = new SuperMap.Bounds(-180, -90, 180, 90);
    layer = new SuperMap.Layer.Image(        //image图层
        'World_Day',
        'images/Day.jpg',
        bounds,
        options
    );
    worldLayer = new SuperMap.Layer.TiledDynamicRESTLayer("World", url, {transparent: true, cacheEnabled: true});   //获取World地图服务地址
    worldLayer.events.on({"layerInitialized": addLayer});

    function addLayer() {
        map.addLayers([worldLayer, layer]);
        map.setCenter(new SuperMap.LonLat(0, 0), 2);
    }

</script>
</body>
</html>
```
