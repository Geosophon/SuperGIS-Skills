# APIExample-mapmarkerclusterer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/APIExample/mapmarkerclusterer.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－聚合Marker</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">body,html{width:100%;height:100%;margin:0;font-family:"Microsoft YaHei"}#mapDiv{width:100%;height:400px}input,b,p{margin-left:5px;font-size:14px}</style>
    <script>
        var zoom = 3;
        var map;
        function onLoad() {
            map = new T.Map('mapDiv', {
                attributionControl: false,
                inertia: false
            });
            map.centerAndZoom(new T.LngLat(116.40969, 37.43997405227057), zoom);

            var arrayObj = new Array();
            for (var i = 0; i < 500; i++) {
                var marker = new T.Marker(new T.LngLat(Math.random() * 40 + 85, Math.random() * 30 + 21), {title: i});
                arrayObj.push(marker);
            }
            var markers = new T.MarkerClusterer(map, {markers: arrayObj});
        }

    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<p>本示例演示如何利用聚合接口来解决加载大量标注点到地图上产生覆盖现象的问题，并提高性能。</p>
</body>
</html>
```

