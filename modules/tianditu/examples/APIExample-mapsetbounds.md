# APIExample-mapsetbounds

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/APIExample/mapsetbounds.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－保存地图状态</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">body,html{width:100%;height:100%;margin:0;font-family:"Microsoft YaHei"}#mapDiv{width:100%;height:400px}input,b,p{margin-left:5px;font-size:14px}</style>
    <script>
        var map;
        var zoom = 12;
        function onLoad() {
            map = new T.Map('mapDiv');
            map.centerAndZoom(new T.LngLat(116.40769, 39.89945), zoom);
        }
        
        function setBounds() {
            var bounds = document.getElementById("bounds").value.split(",");
            map.setMaxBounds(new T.LngLatBounds(new T.LngLat(bounds[0], bounds[1]), new T.LngLat(bounds[2], bounds[3])));
        }
    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv" ></div>
<p>本示例演示如何设置地图的显示范围，当前坐标范围为北京五环，设置完成后，地图的显示范围超过当前北京五环坐标时，地图会禁止拖动。</p>
<div >
    <p>显示范围：</p>
    <input type="text" id="bounds" value="116.27648,39.84042,116.4605,39.9721" size="30"/>
    <input type="button" id="button1" onclick="setBounds()" value="设置"/>
    <input type="button" id="button2" onclick=" map.setMaxBounds(null)" value="重置"/>
</div>
</body>
</html>
```

