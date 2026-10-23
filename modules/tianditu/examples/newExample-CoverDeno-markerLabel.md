# newExample-CoverDeno-markerLabel

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/newExample/CoverDeno/markerLabel.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <title>天地图－地图API－范例－设置覆盖物的文字标签</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">
        body, html {
            width: 100%;
            height: 100%;
            margin: 0;
            font-family: "微软雅黑";
        }

        #mapDiv {
            height: 400px;
            width: 100%;
        }

        input, p {
            margin-top: 10px;
            margin-left: 5px;
            font-size: 14px;
        }
    </style>
    <script>
        var map, marker, label;
        var zoom = 12;
        function onLoad() {
            //初始化地图对象
            map = new T.Map("mapDiv");
            //设置显示地图的中心点和级别
            map.centerAndZoom(new T.LngLat(116.40093, 39.90313), zoom);
            marker = new T.Marker(new T.LngLat(116.400244, 39.92556));// 创建标注

            map.addOverLay(marker);             // 将标注添加到地图中
            label = new T.Label({
                text: "<b>文字标注!!!<b>",
                position: marker.getLngLat(),
                offset: new T.Point(3, -30)
            });
            map.addOverLay(label);
            marker.addEventListener("drag", function (e) {
                label.setLngLat(marker.getLngLat());
            })
        }
    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv"></div>
<div>
    <p>本例演示设置覆盖物的文字标签</p>
    <input type="button" onclick="marker.enableDragging();" value="可拖拽"/>
    <input type="button" onclick="marker.disableDragging();" value="不可拖拽"/>
</div>
</body>
</html>
```

