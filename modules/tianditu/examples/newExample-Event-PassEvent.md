# newExample-Event-PassEvent

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/newExample/Event/PassEvent.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <title>天地图－地图API－范例－给覆盖物注册事件</title>
    <style type="text/css">
    body, html {
        width: 100%;
        height: 100%;
        margin: 0;
        font-family: "Microsoft YaHei"
    }

    #mapDiv {
        width: 100%;
        height: 400px;
    }

    p {
        margin-top: 10px;
        margin-left: 5px;
        font-size: 14px;
    }
    </style>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <script>
        var map, zoom = 12;
        function onLoad() {
            //初始化地图对象
            map = new T.Map("mapDiv");
            //设置显示地图的中心点和级别
            map.centerAndZoom(new T.LngLat(116.40969, 39.90940), zoom);
            var marker = new T.Marker(new T.LngLat(116.404, 39.945)); // 创建点
            map.addOverLay(marker);            //增加点
            marker.addEventListener("click", overlay_style);

            var polyline = new T.Polyline([
                new T.LngLat(116.344752, 39.91334),
                new T.LngLat(116.36792, 39.960866),
                new T.LngLat(116.390567, 39.906532)
            ]);   //创建折线
            map.addOverLay(polyline);          //增加折线
            polyline.addEventListener("click", overlay_style);

            var circle = new T.Circle(new T.LngLat(116.416157, 39.914004), 1000); //创建圆
            map.addOverLay(circle);            //增加圆
            circle.addEventListener("click", overlay_style);

        }

        //获取marker的属性
        function overlay_style(e) {
            var p = e.target;
            if (p instanceof T.Marker) {
                alert("该覆盖物是点，点的坐标是：" + p.getLngLat().lng + "," + p.getLngLat().lat);
            } else if (p instanceof T.Circle) {
                alert("该覆盖物是圆，圆的半径是：" + p.getRadius() + "，圆的中心点坐标是：" + p.getCenter().lng + "," + p.getCenter().lat);
            } else if (p instanceof T.Polyline) {
                alert("该覆盖物是折线，所画点的个数是：" + p.getLngLats().length);
            } else {
                alert("无法获知该覆盖物类型");
            }
        }

    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<p>本例演示给覆盖物注册事件</p>
</body>
</html>
```

