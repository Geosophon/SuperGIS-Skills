# iClient-JavaScript/examples/openlayers/onlineWebMap.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/openlayers/onlineWebMap.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
        <title data-i18n="resources.title_onlineWebMap"></title>
        <script type="text/javascript" src="../js/include-web.js"></script>
        <script type="text/javascript" src="../../dist/ol/include-ol.js"></script>
    </head>
    <body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%; position: absolute;top: 0;">
        <div id="map" style="width: 100%;height:100%"></div>
        <div
            id="popup"
            class="ol-popup"
            style="background-color: white;padding: 15px;border-radius: 10px;border: 1px solid #cccccc;max-width:400px;"
        >
            <div id="popup-content"></div>
        </div>
        <script type="text/javascript">
            new ol.supermap.WebMap(659947449, {
                server: 'https://www.supermapol.com',
                successCallback: function(map) {
                    var popup = new ol.Overlay({
                        element: document.getElementById('popup')
                    });
                    map.addOverlay(popup);
                    map.on('click', function(evt) {
                        var feature = map.forEachFeatureAtPixel(
                            evt.pixel,
                            function(feature) {
                                return feature;
                            },
                            { hitTolerance: 10 }
                        );
                        if (feature) {
                            var attributes = feature.getProperties().attributes;
                            var title = attributes.dataViz_title;
                            var description = attributes.dataViz_description;
                            if (title && description) {
                                popup.setPosition(evt.coordinate);
                                document.getElementById('popup-content').innerHTML =
                                    feature.getProperties().attributes.dataViz_title +
                                    ': ' +
                                    feature.getProperties().attributes.dataViz_description;
                            }
                        } else {
                            popup.setPosition();
                        }
                    });
                }
            });
        </script>
    </body>
</html>
```
