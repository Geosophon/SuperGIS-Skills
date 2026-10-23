# OverlayGroup批处理矢量图形

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/overlayers/overlaygroup`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>折线、多边形、圆</title>
    <style>

    html,
    body,
    #container {
      width: 100%;
      height: 100%;
    }
    .button-group {
        position: fixed;
        bottom: 20px;
        right: 20px;
    }
    
</style>
      <!-- 重要，请到 https://console.amap.com 申请 JS API 的 key和密钥 -->
      <script> 
        window._AMapSecurityConfig = {
          securityJsCode: 'YOUR_SECURITY_CODE',
        }
      </script>
      
    <script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
    <script type="text/javascript" src="https://cache.amap.com/lbs/static/addToolbar.js"></script>
</head>
<body>
<div id="container"></div>
<div class="button-group">
  <input type="button" class="button" value="显示覆盖物" onClick="overlayGroup.show()"/>
  <input type="button" class="button" value="隐藏覆盖物" onClick="overlayGroup.hide()"/>
  <input type="button" class="button" value="修改覆盖物颜色" onClick="overlayGroup.setOptions({ fillColor: randomColor(), strokeColor: randomColor(), outlineColor: randomColor() })"/>
</div>
<script>

    var map = new AMap.Map('container', {
        resizeEnable: true,
        center: [116.40, 39.91],
        zoom: 13
    });
    var lineArr = [
        [116.37, 39.91],
        [116.38, 39.90],
        [116.39, 39.91],
        [116.40, 39.90]
    ];
    var polyline = new AMap.Polyline({
        path: lineArr,          //设置线覆盖物路径
        strokeColor: "#3366FF", //线颜色
        strokeOpacity: 1,       //线透明度
        strokeWeight: 5,        //线宽
        strokeStyle: "solid",   //线样式
        strokeDasharray: [10, 5] //补充线样式
    });


    var polygonArr = new Array();//多边形覆盖物节点坐标数组
    polygonArr.push([116.40, 39.92]);
    polygonArr.push([116.41, 39.90]);
    polygonArr.push([116.40, 39.89]);
    polygonArr.push([116.39, 39.89]);
    var  polygon = new AMap.Polygon({
        path: polygonArr,//设置多边形边界路径
        strokeColor: "#FF33FF", //线颜色
        strokeOpacity: 0.2, //线透明度
        strokeWeight: 3,    //线宽
        fillColor: "#1791fc", //填充色
        fillOpacity: 0.35//填充透明度
    });


    var circle = new AMap.Circle({
        center: new AMap.LngLat("116.40", "39.92"),// 圆心位置
        radius: 1000, //半径
        strokeColor: "#F33", //线颜色
        strokeOpacity: 1, //线透明度
        strokeWeight: 3, //线粗细度
        fillColor: "#ee2200", //填充颜色
        fillOpacity: 0.35//填充透明度
    });


    var overlayGroup = new AMap.OverlayGroup([ polyline, polygon, circle ])
    map.add(overlayGroup);
    function randomColor() {
      return '#' + (Math.random() * 0xffffff<<0).toString(16)
    }

</script>
</body>
</html>
```

