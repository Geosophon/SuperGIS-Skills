# APIExample-mapinertia

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/APIExample/mapinertia.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－地图惯性拖拽操作</title>
    <style type="text/css">body,html{width:100%;height:100%;margin:0;font-family:"Microsoft YaHei"}#mapDiv{width:100%;height:400px}input,b,p{margin-left:5px;font-size:14px}</style>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <script>
        var map;
        var zoom = 12;
        function onLoad() {
            //初始化地图对象
            map = new T.Map("mapDiv");
            //设置显示地图的中心点和级别
            map.centerAndZoom(new T.LngLat(116.40969, 39.89945), zoom);
        }

    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<div>
    <p>本示例演示当鼠标拖拽完地图后，地图会自动的向鼠标拖拽的方向移动一段距离。</p>
    <input type="button" id="button1" onClick="map.enableInertia()" value="允许鼠标地图惯性拖拽"/>
    <input type="button" id="button2" onClick="map.disableInertia()" value="禁止鼠标地图惯性拖拽"/>
</div>
</body>
</html>
```

