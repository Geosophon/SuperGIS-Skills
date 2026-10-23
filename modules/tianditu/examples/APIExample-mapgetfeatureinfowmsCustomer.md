# APIExample-mapgetfeatureinfowmsCustomer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/APIExample/mapgetfeatureinfowmsCustomer.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－叠加其它wms服务图层</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">
    body, html {
        width: 100%;
        height: 100%;
        margin: 0;
        font-family: "Microsoft YaHei"
    }

    #mapDiv {
        width: 100%;
        height: 400px
    }

    input, b, p {
        margin-left: 15px;
        font-size: 14px
    }
    </style>
    <script type="text/javascript">
        var map;
        var zoom = 6;
        var wmsLayer;
        function onLoad() {
            map = new T.Map('mapDiv');
            map.centerAndZoom(new T.LngLat(116.40769, 39.89945), zoom);
            map.setMinZoom(6);
            map.setMaxZoom(10);
        }

        function getWMS(url, config) {
            if (wmsLayer) {
                map.removeLayer(wmsLayer);
            }
            wmsLayer = new T.TileLayer.WMS(url, config);
            map.addLayer(wmsLayer);
        }

        function addWmsLayer(layers, url) {
            var config = {
                version: "1.1.1",	//请求服务的版本
                layers: layers,
                transparent: true,	//输出图像背景是否透明
                styles: "",			//每个请求图层的用","分隔的描述样式
                format: "image/png"	//输出图像的类型
            };
            getWMS(url, config);
        }

    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<p>本示例演示如何叠加其它WMS服务图层。</p>
<div style="position:absolute;">
    <p>叠加一个WMS图层，服务地址为：http://gisserver.tianditu.com/tiandituService/wms</p>
    <input type="button" value="叠加WMS服务图层" onClick="addWmsLayer('demo_city,demo_road,demo_anno','http://gisserver.tianditu.com/tiandituService/wms')"/>
    <input type="button" value="删除WMS服务图层" onClick="map.removeLayer(wmsLayer);"/>
</div>
</body>
</html>
```

