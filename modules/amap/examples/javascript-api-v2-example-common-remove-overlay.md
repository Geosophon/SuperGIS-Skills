# 移除一个或多个覆盖物

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/common/remove-overlay`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>移除一个或多个覆盖物</title>
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"/>
    <style>

        html, body, #container {
            height: 100%;
            width: 100%;
        }

        .amap-icon img {
            width: 25px;
            height: 34px;
        }

        .input-card .btn {
            width: 9rem;
        }

        .input-card .btn:first-child {
            margin-right: 1.3rem;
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
    <h4>移除覆盖物</h4>
    <div class="input-item">
        <input id="removeOneOverlay" type="button" class="btn" value="移除一个覆盖物"/>
        <input id="removeSeveralOverlay" type="button" class="btn" value="移除多个覆盖物"/>
    </div>
</div>
<script type="text/javascript"
        src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    // 创建地图实例
    var map = new AMap.Map("container", {
        zoom: 13,
        center: [116.43, 39.92],
        resizeEnable: true
    });

    // 创建点覆盖物
    var marker = new AMap.Marker({
        position: new AMap.LngLat(116.39, 39.92),
        icon: '//a.amap.com/jsapi_demos/static/demo-center/icons/poi-marker-default.png',
        offset: new AMap.Pixel(-13, -30)
    });

    var polylinePath = [
        new AMap.LngLat(116.41, 39.93),
        new AMap.LngLat(116.43, 39.91)
    ];

    // 创建线覆盖物
    var polyline = new AMap.Polyline({
        path: polylinePath
    });

    var polygonPath = [
        new AMap.LngLat(116.46, 39.93),
        new AMap.LngLat(116.44, 39.91),
        new AMap.LngLat(116.49, 39.91)
    ];

    // 创建面覆盖物
    var polygon = new AMap.Polygon({
        path: polygonPath
    });

    map.add([marker, polyline, polygon]);

    var removeOneOverlayButton = document.getElementById('removeOneOverlay');
    var removeSeveralOverlayButton = document.getElementById('removeSeveralOverlay');

    // 绑定移除一个覆盖物事件
    removeOneOverlayButton.onclick = function () {
        map.remove(marker);
    };

    // 绑定移除多个覆盖物事件
    removeSeveralOverlayButton.onclick = function () {
        map.remove([polyline, polygon]);
    };

</script>
</body>
</html>
```

