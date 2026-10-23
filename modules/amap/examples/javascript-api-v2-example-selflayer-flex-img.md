# img作为切片

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/selflayer/flex-img`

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
<script src="//webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    var map = new AMap.Map('container', {
        zoom: 14,
        zooms: [3, 20],
    });

    //该demo可模拟水印效果
    var layer = new AMap.TileLayer.Flexible({
        cacheSize: 30,
        opacity: 0.3,
        createTile: function (x, y, z, success, fail) {
            if ((x + y) % 3) {
                fail();
                return;
            }

            var img = document.createElement('img');
            img.onload = function () {
                success(img)
            };
            img.crossOrigin = "anonymous";// 必须添加，同时图片要有跨域头
            img.onerror = function () {
                fail()
            };

            img.src = 'https://a.amap.com/jsapi_demos/static/images/amap.png';
        }
    });

    map.addLayer(layer);


</script>
</body>
</html>
```

