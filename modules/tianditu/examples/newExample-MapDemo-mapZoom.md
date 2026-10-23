# newExample-MapDemo-mapZoom

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/newExample/MapDemo/mapZoom.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－缩放地图</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">
        body, html {
            width: 100%;
            height: 400px;
            margin: 0;
            font-family: "微软雅黑";
        }

        #mapDiv {
            width: 100%;
            height: 400px;
        }

        p {
            margin-left: 5px;
            font-size: 14px;
        }
    </style>
    <script>
        var map;
        var zoom = 8;
        function onLoad() {
            map = new T.Map('mapDiv');
            map.centerAndZoom(new T.LngLat(116.40769, 39.89945), zoom);
            setTimeout(function () {
                map.setZoom(14);
            }, 2000);
        }
    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<p>本示例展示地图缩放的功能</p>
<p>初始化展示中心点为（116.40769, 39.89945），缩放级别为8的北京市地图，2秒后，通过设置缩放级别将地图放大到14级</p>
</body>
</html>
```

