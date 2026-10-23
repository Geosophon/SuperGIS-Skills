# APIExample-mapcircletool

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://lbs.tianditu.gov.cn/api/js4.0/APIExample/mapcircletool.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="content-type" content="text/html; charset=utf-8"/>
    <title>天地图－地图API－范例－画圆工具</title>
    <script type="text/javascript" src="http://api.tianditu.gov.cn/api?v=4.0&tk=您的密钥"></script>
    <style type="text/css">body,html{width:100%;height:100%;margin:0;font-family:"Microsoft YaHei"}#mapDiv{width:100%;height:400px}input,b,p{margin-left:5px;font-size:14px}</style>
    <script>
        var map, zoom = 12, circleTool
        function onLoad() {
            //初始化地图对象
            map = new T.Map("mapDiv");
            //设置显示地图的中心点和级别
            map.centerAndZoom(new T.LngLat(116.40969, 39.94940), zoom);
            //允许鼠标滚轮放大地图
            map.enableScrollWheelZoom();
            circleTool = new T.CircleTool(map
                    ,{ color: "blue", weight: 3, opacity: 0.5, fillColor: "#FFFFFF", fillOpacity: 0.5}
            );
            circleTool.on('draw', function (e) {
                onDrawCircle(e.currentCenter, e.currentRadius);

            });
        }
        
        function onDrawCircle(center, radius) {
            document.getElementById('info').value = "圆的半径是 " + parseInt(radius) + " 米";
        }
    </script>
</head>
<body onLoad="onLoad()">
<div id="mapDiv" ></div>
<p>本示例演示如何在地图上用鼠标画圆。<p>
<div >
    <input type="button" value="开启" onClick="circleTool.open();"/>
    <input type="button" value="关闭" onClick="circleTool.close();"/>
    <input type="text" id="info" value=""/>
</div>
</body>
</html>
```

