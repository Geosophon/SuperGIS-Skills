# WMS 

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/thirdlayer/wms-layer`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>TileLayer.WMTS</title>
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
<script src="//webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    var map = new AMap.Map('container', {
        zoom: 9.6,
        center: [121.456493, 31.252764]
    });

    var wms = new AMap.TileLayer.WMS({
        url: 'https://wmts-service.pre-fc.alibaba-inc.com/amap/service/wms',
        blend: true,
        blend: true,
        tileSize: 256,
        params: {
          'LAYERS': 'map:shanghai',
          VERSION: '1.1.0'
        }
    });

    wms.setMap(map);


</script>
</body>
</html>
```

