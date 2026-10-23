# amap/amap-point-bubble.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/mapv/examples/amap/amap-point-bubble.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <title>amap-point-bubble</title>
    <meta charset="utf-8"/>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="http://cache.amap.com/lbs/static/main1119.css"/>
    <script src="http://webapi.amap.com/maps?v=1.4.2&key=YOUR_TOKEN"></script>
    <style>
        html, body, #map {
            height: 100%;
            padding: 0;
            margin: 0;
        }
    </style>
</head>
<body>
<div id="map"></div>
<script src="../../build/mapv.js"></script>
<script>
    var map = new AMap.Map('map', {
        resizeEnable: true,
        zoom: 4,
        center: [-102.17609405517578, 34.41583177128595],
        mapStyle: 'amap://styles/dark'
    });
    var randomCount = 300;
    var data = [];
    while (randomCount--) {
        data.push({
            geometry: {
                type: 'Point',
                coordinates: [-125.8 + Math.random() * 50, 30.3 + Math.random() * 20]
            },
            count: 30 * Math.random()
        });
    }
    var dataSet = new mapv.DataSet(data);
    var options = {
        fillStyle: 'rgba(255, 250, 50, 0.8)',
        globalCompositeOperation: "lighter",
        maxSize: 10,
        max: 30,
        shadowBlur: 30,
        shadowColor: 'rgba(255, 250, 50, 1)',
        draw: 'bubble',
        methods: {
            click: function (event) {
                console.log(event)
            },
            mousemove: function (event) {
            }
        }
    };
    var mapvLayer = new mapv.AMapLayer(map, dataSet, options);;
</script>
</body>
</html>
```
