# iClient-JavaScript/examples/openlayers/tiandituLayer_mecartor.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/openlayers/tiandituLayer_mecartor.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <title data-i18n="resources.title_tiandituLayer_mecartor"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
    <script type="text/javascript" src="../../dist/ol/include-ol.js"></script>
</head>

<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%; position: absolute;top: 0;">
    <div id="map" style="width: 100%;height:100%"></div>
    <script type="text/javascript">
        var resolutions = [];
        for (var i = 0; i < 18; i++) {
            resolutions.push(78271.5169640203125 * 2 / (Math.pow(2, i)));
        }
        new ol.Map({
            target: 'map',
            // ol v7版本用法为ol.control.defaults.defaults； v6版本以下用法为ol.control.defaults
            controls: ol.control.defaults.defaults({
                    attributionOptions: {
                        collapsed: false
                    }
                })
                .extend([new ol.supermap.control.Logo({ link: "https://iclient.supermap.io" })]),
            view: new ol.View({
                center: [0, 0],
                zoom: 1,
                multiWorld: true
            }),
            layers: [new ol.layer.Tile({
                source: new ol.source.Tianditu({
                    layerType: 'img',
                    key: "YOUR_TOKEN",
                })
            }), new ol.layer.Tile({
                source: new ol.source.Tianditu({
                    layerType: 'img',
                    isLabel: true,
                    key: "YOUR_TOKEN"
                })
            })]
        });
    </script>
</body>

</html>
```
