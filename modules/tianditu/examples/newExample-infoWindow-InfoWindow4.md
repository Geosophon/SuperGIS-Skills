# newExample-infoWindow-InfoWindow4

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/newExample/infoWindow/InfoWindow4.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <title>天地图－地图API－范例－获取信息窗口内容</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">
        body, html{width: 100%;height: 100%;margin:0;font-family:"微软雅黑";}
        #mapDiv{height:400px;width:100%;}
        input,p { margin-top: 10px; margin-left: 5px; font-size: 14px;  }
    </style>
    <script>
        var map, pLngLat;
        var zoom = 15;
        function onLoad() {
            //初始化地图对象
            var sContent = "天安门坐落在中国北京市中心,故宫的南侧,与天安门广场隔长安街相望,是清朝皇城的大门...";
            map = new T.Map("mapDiv");
            pLngLat = new T.LngLat(116.391280,39.907140);
            map.centerAndZoom(pLngLat, zoom);
            var infoWindow = new T.InfoWindow(sContent);
            map.openInfoWindow(infoWindow, pLngLat); //开启信息窗口
            document.getElementById("result").innerHTML = "信息窗口的内容是：<br />" + infoWindow.getContent();
        }
    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<p>本例演示获取信息窗口内容</p>
<div id="result"></div>
</body>
</html>
```

