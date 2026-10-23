# newExample-DriveLine-CarTrack

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/newExample/DriveLine/CarTrack.html`

## 页面

```html
<!DOCTYPE html>

<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－车辆轨迹</title>
    <script src=" http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥" type="text/javascript"></script>
    <script src="http://lbs.tianditu.gov.cn/js/lib/d3/d3.min.js" charset="utf-8"></script>
    <script src="http://lbs.tianditu.gov.cn/api/js4.0/opensource/openlibrary/D3SvgOverlay.js"></script>
    <script src="http://lbs.tianditu.gov.cn/api/js4.0/opensource/openlibrary/CarTrack.js"></script>
    <script src="http://lbs.tianditu.gov.cn/api/js4.0/opensource/data/point.js"></script>
    <style type="text/css">
        body, html{width: 100%;height: 100%;margin:0;font-family:"微软雅黑";}
        #mapDiv{height:400px;width:100%;}
        p,input { margin-top: 10px; margin-left: 5px; font-size: 14px;  }
    </style>
</head>
<body>
<div id="mapDiv" ></div>
<p>本例演示车辆轨迹</p>
<div >
    <input type="button" value="开始" onClick="_CarTrack.start();"/>
    <input type="button" value="暂停" onClick="_CarTrack.pause();"/>
    <input type="button" value="结束" onClick="_CarTrack.stop();"/>
</div>
<script>
    var tile = new T.TileLayer("http://t4.tianditu.gov.cn/DataServer?T=vec_w&x={x}&y={y}&l={z}&tk=您的密钥");
    var map = new T.Map("mapDiv", {layers: [tile]});
    map.centerAndZoom(new T.LngLat(116.318090, 39.920270), 13);
    var _CarTrack = new T.CarTrack(map, {
        interval: 5,
        speed: 10,
        dynamicLine: true,
        polylinestyle: {color: "#2C64A7", weight: 5, opacity: 0.9},
        Datas: datas.features.map(function (obj, i) {
                    var coordinates = obj.geometry.coordinates;
                    var lnlat = new T.LngLat(coordinates[0], coordinates[1]);
                    return lnlat;
                }
        )
    })
</script>
</body>
</html>
```

