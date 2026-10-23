# 图片图层

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/selflayer/imagelayer`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>图片图层</title>
    <script src="//webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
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
<script>

    var imageLayer = new AMap.ImageLayer({
        url: 'https://amappc.cn-hangzhou.oss-pub.aliyun-inc.com/lbs/static/img/dongwuyuan.jpg',
        bounds: new AMap.Bounds(
            [116.327911, 39.939229],
            [116.342659, 39.946275]
        ),
        zooms: [15, 20]
    });
    var map = new AMap.Map('container', {
        center: [116.33719, 39.942384],
        zoom: 15,
        layers: [
            AMap.createDefaultLayer(),
            imageLayer,
        ]
    });

</script>
</body>
</html>
```

