# newExample-CoverDeno-showOverLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/newExample/CoverDeno/showOverLayer.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <title>天地图－地图API－范例－设置覆盖物的显示与隐藏</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">
        body, html{width: 100%;height: 100%;margin:0;font-family:"微软雅黑";}
        #mapDiv{height:400px;width:100%;}
        input,p { margin-top: 10px; margin-left: 5px; font-size: 14px;  }
    </style>
    <script>
        var map,marker ,polyline,circle,polygon,rectangle;
        var zoom = 14;
        function onLoad() {
            //初始化地图对象
            map = new T.Map("mapDiv");
            //设置显示地图的中心点和级别
            map.centerAndZoom(new T.LngLat(116.40093, 39.92113), zoom);

            var lnglat = new T.LngLat(116.404, 39.915);
            marker = new T.Marker(new T.LngLat(116.404, 39.915)); // 创建点
            polyline = new T.Polyline([
                new T.LngLat(116.399, 39.910),
                new T.LngLat(116.405, 39.920),
                new T.LngLat(116.425, 39.900)
            ], {color:"blue", weight:2, opacity:0.5});   //创建折线

            circle = new T.Circle(lnglat,500,{color:"blue", weight:2, opacity:0.5}); //创建圆

            polygon = new T.Polygon([
                new T.LngLat(116.387112,39.920977),
                new T.LngLat(116.385243,39.913063),
                new T.LngLat(116.394226,39.917988),
                new T.LngLat(116.401772,39.921364),
                new T.LngLat(116.41248,39.927893)
            ], {color:"blue", weight:2, opacity:0.5});  //创建多边形

            var pStart = new T.LngLat(116.392214,39.918985);
            var pEnd = new T.LngLat(116.41478,39.911901);
            rectangle = new T.Polygon([
                new T.LngLat(pStart.lng,pStart.lat),
                new T.LngLat(pEnd.lng,pStart.lat),
                new T.LngLat(pEnd.lng,pEnd.lat),
                new T.LngLat(pStart.lng,pEnd.lat)
            ], {color:"blue", weight:2, opacity:0.5});  //创建矩形
            add_overlay();

        }
        
        //添加覆盖物
        function add_overlay(){
            map.addOverLay(marker);            //增加点
            map.addOverLay(polyline);          //增加折线
            map.addOverLay(circle);            //增加圆
            map.addOverLay(polygon);           //增加多边形
            map.addOverLay(rectangle);         //增加矩形
        }
        
        function showOver(){
            marker.show(); polyline.show(); circle.show();
        }
        
        function hideOver(){
            marker.hide(); polyline.hide(); circle.hide();
        }
    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<div>
    <p>本例演示多种覆盖物的显示和隐藏</p>
    <input type="button" onclick="showOver()" value="显示" />
    <input type="button" onclick="hideOver()" value="隐藏" />
</div>
</body>
</html>
```

