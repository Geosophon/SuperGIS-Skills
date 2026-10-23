# 清除所有覆盖物

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/common/overlay-clear`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>清除所有覆盖物</title>
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"/>
    <style>

        html,body,#container{
            height:100%;
            width:100%;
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
<div class="input-card">
    <h4>清除所有覆盖物</h4>
    <input id="removeAllOverlay" type="button" class="btn" value="清除所有覆盖物" />
</div>
<script type="text/javascript" src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    // 创建地图实例
    var map = new AMap.Map("container", {
        zoom: 13,
        center: [116.43, 39.92],
        resizeEnable: true
    });

    // 创建点、线、面覆盖物实例
    var marker = new AMap.Marker({
        position: new AMap.LngLat(116.39, 39.92),
    });

    var polylinePath = [
        new AMap.LngLat(116.41, 39.93),
        new AMap.LngLat(116.43, 39.91)
    ];

    var polyline = new AMap.Polyline({
        path: polylinePath
    });

    var polygonPath = [
        new AMap.LngLat(116.46, 39.93),
        new AMap.LngLat(116.44, 39.91),
        new AMap.LngLat(116.49, 39.91)
    ];

    var polygon = new AMap.Polygon({
        path: polygonPath
    });

    // 将点，线，面添加到地图
    map.add([marker, polyline, polygon]);

    function removeAllOverlay(){

        // 清除地图上所有添加的覆盖物
        map.clearMap();
    }

    // 绑定移除事件
    document.getElementById("removeAllOverlay").onclick = removeAllOverlay;

</script>
</body>
</html>
```

