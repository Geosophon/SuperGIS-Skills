# 图层透明度

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/layer-common/layer-opacity`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>图层的透明度调节</title>
    <meta name="description" content="对图层进行透明度调节。setOpacity(value)">
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"/>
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
      
</head>
<body>
<div id="container"></div>
<div class="input-card" style="width: auto;">
    <div>
        <label>图层透明度：</label><span id="opa-val">-</span>
        <br>
        <input id="opacity" type="range" value="0.6" min="0" max="1" step="0.01">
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

    var opacity = 0.6;

    var satellite = new AMap.TileLayer.Satellite({
        map: map,
        opacity: opacity
    });

    updateOpa(opacity);

    function updateOpa(v) {
        document.getElementById('opa-val').innerText = v;
    }

    function setOpacity(e) {
      	var val = e.target.value
        updateOpa(val);
        satellite.setOpacity(val);
    }
  	
  	document.getElementById('opacity').addEventListener('input', setOpacity);

</script>
</body>
</html>
```

