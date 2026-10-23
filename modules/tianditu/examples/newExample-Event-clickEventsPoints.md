# newExample-Event-clickEventsPoints

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/newExample/Event/clickEventsPoints.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <title>天地图－地图API－范例－传递事件参数</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">
        body, html{width: 100%;height: 100%;margin:0;font-family:"微软雅黑";}
        #mapDiv{height:400px;width:100%;}
        p { margin-top: 10px;margin-left: 5px;font-size: 14px;}
    </style>
    <script>
        var map, zoom = 14;
        function onLoad() {
            //初始化地图对象
            map = new T.Map("mapDiv");
            //设置显示地图的中心点和级别
            map.centerAndZoom(new T.LngLat(116.40969, 39.90940), zoom);
            var json_data = [[116.404,39.915],[116.383752,39.91334],[116.384502,39.932241]];
            var pointArray = new Array();
            for(var i=0;i<json_data.length;i++){
                var marker = new T.Marker(new T.LngLat(json_data[i][0], json_data[i][1])); // 创建点
                map.addOverLay(marker);    //增加点
                pointArray[i] = new T.LngLat(json_data[i][0], json_data[i][1]);
                marker.addEventListener("click",attribute);
            }
            //让所有点在视野范围内
            map.setViewport(pointArray);
            //获取覆盖物位置
            function attribute(e){
                var p = e.target;
                alert("marker的位置是" + p.getLngLat().lng + "," + p.getLngLat().lat);
            }
        }
    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<p>本例演示传递事件参数</p>
</body>
</html>
```

