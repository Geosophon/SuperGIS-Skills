# APIExample-maphandlekeyboard

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/APIExample/maphandlekeyboard.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <meta name="keywords" content="天地图"/>
    <title>天地图－地图API－范例－键盘操作地图</title>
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
    <p>本示例演示如何设置是否允许键盘操作地图。</p>
    <p>滚动鼠标滑轮，地图将进行缩放操作；</p>
    <p>小键盘上的四个方向键，地图将向相应的方向移动一段距离；</p>
    <p>敲击大小键盘上的+、-两个键，地图将放大或缩小</p>
    <input type="button" id="button1" onClick="map.enableKeyboard()" value="允许键盘操作地图"/>
    <input type="button" id="button2" onClick="map.disableKeyboard()" value="禁止键盘操作地图"/>
</div>
</body>
</html>
```

