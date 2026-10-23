# iClient-JavaScript/examples/leaflet/03_themeLabel.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/leaflet/03_themeLabel.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title data-i18n="resources.title_themeLabel"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
</head>
<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
<div id="map" style="margin:0 auto;width: 100%;height: 100%"></div>
<script type="text/javascript" src="../../dist/leaflet/include-leaflet.js"></script>
<script type="text/javascript">
    var host = window.isLocal ? window.server : "https://iserver.supermap.io";
    var map, themeService, themeLabel, themeParameters, themeLayer,
        url = host + "/iserver/services/map-world/rest/maps/World";
    map = L.map('map', {
        crs: L.CRS.EPSG4326,
        center: [0, 0],
        maxZoom: 18,
        zoom: 1
    });
    new L.supermap.TiledMapLayer(url, {noWrap: true, transparent: true}).addTo(map);
    createTheme();

    function createTheme() {
        themeService = new L.supermap.ThemeService(url);
        var style1 = new L.supermap.ServerTextStyle({
            fontHeight: 4,
            foreColor: new L.supermap.ServerColor(100, 20, 50),
            sizeFixed: true,
            bold: true

        });
        var style2 = new L.supermap.ServerTextStyle({
            fontHeight: 4,
            foreColor: new L.supermap.ServerColor(250, 0, 0),
            sizeFixed: true,
            bold: true
        });
        var style3 = new L.supermap.ServerTextStyle({
            fontHeight: 4,
            foreColor: new L.supermap.ServerColor(93, 95, 255),
            sizeFixed: true,
            bold: true
        });
        var themeLabelItem1 = new L.supermap.ThemeLabelItem({
            start: 0.0,
            end: 7800000,
            style: style1
        });
        var themeLabelItem2 = new L.supermap.ThemeLabelItem({
            start: 7800000,
            end: 15000000,
            style: style2
        });
        var themeLabelItem3 = new L.supermap.ThemeLabelItem({
            start: 15000000,
            end: 30000000,
            style: style3
        });
        var themeLabelItem4 = new L.supermap.ThemeLabelItem({
            start: 0.0,
            end: 55,
            style: style1
        });
        var themeLabelItem5 = new L.supermap.ThemeLabelItem({
            start: 55,
            end: 109,
            style: style2
        });
        var themeLabelItem6 = new L.supermap.ThemeLabelItem({
            start: 109,
            end: 300,
            style: style3
        });

        themeLabel = new L.supermap.ThemeLabel({
            matrixCells: [
                [new L.supermap.LabelThemeCell({
                    themeLabel: new L.supermap.ThemeLabel({
                        labelExpression: "CAP_POP",
                        rangeExpression: "CAP_POP",
                        numericPrecision: 0,
                        items: [themeLabelItem1, themeLabelItem2, themeLabelItem3]
                    })
                })],
                [new L.supermap.LabelThemeCell({
                    themeLabel: new L.supermap.ThemeLabel({
                        labelExpression: "CAPITAL",
                        rangeExpression: "SmID",
                        numericPrecision: 0,
                        items: [themeLabelItem4, themeLabelItem5, themeLabelItem6]
                    })
                })]
            ],
            background: new L.supermap.ThemeLabelBackground({
                backStyle: new L.supermap.ServerStyle({
                    fillForeColor: new L.supermap.ServerColor(179, 209, 193),
                    fillOpaqueRate: 60,
                    lineWidth: 0.1
                }),
                labelBackShape: "RECT"
            })
        });
        themeParameters = new L.supermap.ThemeParameters({
            themes: [themeLabel],
            datasetNames: ["Capitals"],
            dataSourceNames: ["World"]
        });
        themeService.getThemeInfo(themeParameters).then(function (serviceResult) {
            var result = serviceResult.result;
            if (result && result.newResourceID) {
                themeLayer = new L.supermap.TiledMapLayer(url, {
                    noWrap: true,
                    cacheEnabled: false,
                    transparent: true,
                    layersID: result.newResourceID
                }).addTo(map);
            }
        });
    }
</script>
</body>
</html>
```
