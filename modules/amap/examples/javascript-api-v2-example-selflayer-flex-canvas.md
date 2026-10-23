# Canvas作为切片

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/selflayer/flex-canvas`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>TileLayer.Flexible</title>
    <style>

        html,
        body,
        #container {
            margin: 0;
            padding: 0;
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
      
</head>
<body>
<div id="container"></div>
<script src="//cache.amap.com/lbs/static/es5.min.js"></script>
<script src="//webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    var map = new AMap.Map('container', {
        zoom: 14,
        zooms: [2, 20],
    });

    var layer = new AMap.TileLayer.Flexible({
        cacheSize: 300,
        zIndex: 200,
        createTile: function (x, y, z, success, fail) {
            var c = document.createElement('canvas');
            c.width = c.height = 256;

            var cxt = c.getContext("2d");
            cxt.font = "15px Verdana";
            cxt.fillStyle = "#ff0000";
            cxt.strokeStyle = "#FF0000";
            cxt.strokeRect(0, 0, 256, 256);
            cxt.fillText('(' + [x, y, z].join(',') + ')', 10, 30);

            // 通知API切片创建完成
            success(c);
        }
    });

    layer.setMap(map);


</script>
</body>
</html>
```

