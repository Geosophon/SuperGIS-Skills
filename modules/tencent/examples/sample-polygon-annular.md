# 环形多边形

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-polygon-annular.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>环形多边形</title>
</head>
<script charset="utf-8"
    src="https://map.qq.com/api/gljs?v=1.exp&key=YOUR_TOKEN"></script>
<style>
    html,
    body {
        height: 100%;
        margin: 0px;
        padding: 0px;
    }

    #mapContainer {
        width: 100%;
        height: 100%;
    }
</style>

<body onload="initMap()">
    <div id="mapContainer"></div>
</body>

</html>
<script>
    function initMap() {
        var center = new TMap.LatLng(40.040452,116.273486);//设置中心点坐标
        //初始化地图
        var map = new TMap.Map('mapContainer', {
            center: center,
            zoom: 16
        });
        var path = [//环形多边形的位置信息
            [
                new TMap.LatLng(40.041054, 116.272303),
                new TMap.LatLng(40.039419, 116.272721),
                new TMap.LatLng(40.039764, 116.274824),
                new TMap.LatLng(40.041374, 116.274491),
            ], [
                new TMap.LatLng(40.040852, 116.273756),
                new TMap.LatLng(40.040458, 116.273804),
                new TMap.LatLng(40.040544, 116.274464),
                new TMap.LatLng(40.040926, 116.274282),
            ]]
        //初始化polygon
        var polygon = new TMap.MultiPolygon({
            id: 'polygon-layer', //图层id
            map: map, //显示多边形图层的底图
            styles: { //多边形的相关样式
                'polygon': new TMap.PolygonStyle({
                    'color': '#00F0CC', //面填充色
                    'showBorder': false, //是否显示拔起面的边线
                    'borderColor': '#999' //边线颜色
                })
            },
            geometries: [
                {
                    'id': 'polygon', //多边形图形数据的标志信息
                    'styleId': 'polygon', //样式id
                    'paths': path, //多边形的位置信息
                    'properties': { //多边形的属性数据
                        'title': 'polygon'
                    }
                }
            ]
        });
    }
</script>
```

