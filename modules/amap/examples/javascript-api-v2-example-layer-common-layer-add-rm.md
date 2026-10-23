# 图层添加与移除

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/layer-common/layer-add-rm`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>图层的 添加 / 移除</title>
    <meta name="description" content="操作图层进行添加 setMap(map)、移除 setMap(null) 操作。">
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"/>
    <style>

        html,
        body,
        #container {
            width: 100%;
            height: 100%;
        }

        .btn {
            margin: 0 5px;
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
        <button id="add-layer-btn" class="btn">添加图层</button>
        <button id="rm-layer-btn" class="btn">移除图层</button>
    </div>
    <div class="input-item">
        <button id="show-obj3d-btn" class="btn">显示图层</button>
        <button id="hide-obj3d-btn" class="btn">隐藏图层</button>
    </div>
</div>
<script src="https://cache.amap.com/lbs/static/es5.min.js"></script>
<script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    var map = new AMap.Map('container', {
        center: [116.40, 39.91],
        features: ['road', 'bg'],
        zoom: 13
    });

    var satellite = new AMap.TileLayer.Satellite();
    map.addLayer(satellite);

    //绑定按钮事件
    function addLayer() {
        map.addLayer(satellite);
    }

    function rmLayer() {
        map.removeLayer(satellite);
    }

    function showLayer() {
        satellite.show();
    }

    function hideLayer() {
        satellite.hide();
    }
  	document.getElementById('add-layer-btn').addEventListener('click', addLayer);
  	document.getElementById('rm-layer-btn').addEventListener('click', rmLayer);
  	document.getElementById('show-obj3d-btn').addEventListener('click', showLayer);
  	document.getElementById('hide-obj3d-btn').addEventListener('click', hideLayer);

</script>
</body>
</html>
```

