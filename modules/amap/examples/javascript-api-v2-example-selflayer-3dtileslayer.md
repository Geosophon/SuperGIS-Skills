# 3D Tiles 图层

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/selflayer/3dtileslayer`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta
      name="viewport"
      content="initial-scale=1.0, user-scalable=no, width=device-width"
    />
    <title>3dtiles</title>
    <link
      rel="stylesheet"
      href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"
    />
    <style>

      html,
      body,
      #container {
        height: 100%;
        width: 100%;
        background: black !important;
      }

      .input-card {
        width: 25rem;
      }

      .input-card .btn {
        width: 7rem;
        margin-right: 0.7rem;
      }

      .input-card .btn:last-child {
        margin-right: 0;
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
    <div id="container" class="map" tabindex="0"></div>
    <script src="https://a.amap.com/jsapi_demos/static/data3d/lib/three.117.js"
    ></script>
    <script src="https://a.amap.com/jsapi_demos/static/data3d/lib/GLTFLoader.117.min.js"
    ></script>
    <script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN&plugin=AMap.3DTilesLayer"
    ></script>
    <script>

      var map = new AMap.Map('container', {
        resizeEnable: true,
        viewMode: '3D',
        center: [121.502325, 31.238165],
        pitch: 90,
        rotation: -50,
        zoom: 16,
        mapStyle: 'amap://styles/darkblue', // 加载自定义样式
        features: ['bg', 'road'],
      });

      // 创建 3DTilesLayer
      var tiles = new AMap['3DTilesLayer']({
        map: map,
        url: 'https://a.amap.com/jsapi_demos/static/data3d/single.json', // 3d Tiles 入口文件
        style: {
          light: {
            color: 'rgb(44,59,75)', // 设置光照颜色
            intensity: 2, // 设置光照强度
          },
        },
      });
    
</script>
  </body>
</html>
```

