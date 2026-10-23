# iClient-JavaScript/examples/classic/controler_overviewmap.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/classic/controler_overviewmap.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
    <title data-i18n="resources.title_overviewmap"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
</head>
<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
<div id="map" style="margin:0 auto;width: 100%;height: 100%"></div>
<script type="text/javascript" exclude="iclient-classic" src="../../dist/classic/include-classic.js"></script>
<script type="text/javascript">
    var host = window.isLocal ? window.server : "https://iserver.supermap.io";
    var map, layerWorld;
    var url = host + "/iserver/services/map-world/rest/maps/World";

    map = new SuperMap.Map("map", {
        controls: [
            new SuperMap.Control.Navigation({
                dragPanOptions: {
                    enableKinetic: true
                }
            })]
    });
    //初始化鹰眼控件类
    overviewmap = new SuperMap.Control.OverviewMap();
    //属性minRectSize：鹰眼范围矩形边框的最小的宽度和高度。默认为8pixels
    overviewmap.minRectSize = 20;
    layerWorld = new SuperMap.Layer.TiledDynamicRESTLayer("World", url);     //获取图层服务地址
    layerWorld.events.on({"layerInitialized": addLayer});
    //添加地图图层、鹰眼控件到map
    function addLayer() {
        map.addLayers([layerWorld]);
        map.addControl(overviewmap);
        map.setCenter(new SuperMap.LonLat(118, 40), 6);
    }
</script>
</body>
</html>
```
