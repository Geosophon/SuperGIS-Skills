# 绘制大地线

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/overlayers/draw-ground-line`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>绘制大地线</title>
    <style>

    html,
    body,
    #container {
      width: 100%;
      height: 100%;
    }
    
</style>
      <!-- 重要，请到 https://console.amap.com 申请 JS API 的 key和密钥 -->
      <script> 
        window._AMapSecurityConfig = {
          securityJsCode: 'YOUR_SECURITY_CODE',
        }
      </script>
      
    <script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
    <script type="text/javascript" src="http://cache.amap.com/lbs/static/addToolbar.js"></script>
</head>
<body>
<div id="container"></div>
<script>

    var map = new AMap.Map('container', {
        resizeEnable: true,
        center: [12.334928,31.503067],
        zoom: 2
    });
    var lineArr = [
         ['75.757904', '38.118117'],
         ['-63.375719', '24.598057']
    ];
    var polyline = new AMap.Polyline({
        path: lineArr,            // 设置线覆盖物路径
        strokeColor: '#3366FF',   // 线颜色
        strokeOpacity: 1,         // 线透明度
        strokeWeight: 2,          // 线宽
        strokeStyle: 'solid',     // 线样式
        strokeDasharray: [10, 5], // 补充线样式
        geodesic: true            // 绘制大地线
    });
    map.add(polyline);

</script>
</body>
</html>
```

