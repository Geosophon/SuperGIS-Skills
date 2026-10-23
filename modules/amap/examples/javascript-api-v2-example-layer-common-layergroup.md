# 批量修改图层

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/layer-common/layergroup`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>批量修改图层</title>
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"/>
    <script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
    <script src='https://a.amap.com/jsapi_demos/static/citys.js'></script>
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
<div class="input-card" style="width: auto;">
    <div class="input-item">
        <button class="btn" onclick="layerGroup.hide()">隐藏图层</button>
    </div>
    <div class="input-item">
        <button class="btn" onclick="layerGroup.show()">显示图层</button>
    </div>
    <div class="input-item">
        <button class="btn" onclick="layerGroup.setOptions({ opacity: Math.random() })">随机修改图层透明度</button>
    </div>
    <div class="input-item">
        <button class="btn" onclick="layerGroup.reload()">重载图层</button>
    </div>
</div>
<script language="javascript">
    var map = new AMap.Map('container', {
        center: [116.40, 39.91],
        zoom: 13
    });

    var trafficLayer = new AMap.TileLayer.Traffic({
        zIndex: 11
    });

    var roadNetLayer = new AMap.TileLayer.RoadNet({
        zIndex: 10
    });


    var layerGroup = new AMap.LayerGroup([trafficLayer, roadNetLayer]);
    layerGroup.setMap(map);
</script>
</body>
</html>
```

