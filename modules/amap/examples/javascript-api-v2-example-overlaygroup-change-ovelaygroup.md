# 批量修改属性

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/overlaygroup/change-ovelaygroup`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>批量修改属性</title>
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"/>
    <style>

        html, body, #container {
            height: 100%;
            width: 100%;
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
    <input id="changeOverlayGroupAttr" type="button" class="btn" value="批量修改属性"/>
</div>
<script type="text/javascript"
        src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    // 创建地图实例
    var map = new AMap.Map("container", {
        zoom: 14,
        center: [116.396959,39.918288],
        resizeEnable: true
    });

    var paths = [
        [new AMap.LngLat(116.367519,39.921711), new AMap.LngLat(116.414383,39.929017)],
        [new AMap.LngLat(116.370953,39.915918), new AMap.LngLat(116.429489,39.907293)]
    ];

    var polylines = [];

    for (var i = 0; i < paths.length; i++) {
        var path = paths[i];

        // 创建线实例
        var polyline = new AMap.Polyline({
            path: path,
            strokeWeight: 6,
            strokeColor: '#3366FF',
            isOutline: true,
            borderWeight: 3,
            outlineColor: '#ffeeff'
        });

        polylines.push(polyline);
    }

    var overlayGroups = new AMap.OverlayGroup(polylines);

    map.add(overlayGroups);

    // 批量改变 overlaygroup 内覆盖物的属性
    function changeAttribute (){

        overlayGroups.setOptions({
            strokeColor: '#ffeeff',
            outlineColor: '#3366FF'
        });
    }

    // 绑定获取覆盖物事件
    document.getElementById("changeOverlayGroupAttr").onclick = changeAttribute;

</script>
</body>
</html>
```

