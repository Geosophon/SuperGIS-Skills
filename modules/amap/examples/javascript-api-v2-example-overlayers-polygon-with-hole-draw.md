# 带洞多边形的绘制

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/overlayers/polygon-with-hole-draw`

## 页面

```html
<!doctype html>
<html>

<head>
  <meta charset="utf-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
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
      
  <title>带洞多边形的绘制</title>
  <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css" />
  <script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
  <script src="https://a.amap.com/jsapi_demos/static/demo-center/js/demoutils.js"></script>
</head>

<body>
  <div id="container"></div>
  <script>


    var singleHole = [[[116.472833, 39.962855], [116.471476, 39.963143], [116.469709, 39.963297], [116.46826, 39.961842], [116.470652, 39.960202], [116.474724, 39.960193], [116.473896, 39.961207], [116.473988, 39.962838]], [[116.472867, 39.962644], [116.472987, 39.962015], [116.47198, 39.961771], [116.471148, 39.961864], [116.471017, 39.962166], [116.470656, 39.961889], [116.470667, 39.961369], [116.470721, 39.961126], [116.473578, 39.961226], [116.473392, 39.962652]]];
    var multiHole = [[[116.470642, 39.954485], [116.468287, 39.953937], [116.468165, 39.956291], [116.467968, 39.958317], [116.4678, 39.958853], [116.470095, 39.959657], [116.473104, 39.95968], [116.473089, 39.955265]], [[116.472174, 39.956411], [116.469913, 39.955826], [116.469784, 39.956135], [116.470082, 39.956623], [116.470309, 39.957031], [116.470653, 39.957249], [116.471079, 39.957332], [116.471824, 39.957188], [116.472228, 39.957002], [116.472353, 39.956871]], [[116.469962, 39.959104], [116.469268, 39.958791], [116.469238, 39.957987], [116.469917, 39.957757], [116.47067, 39.957868], [116.470641, 39.958368], [116.470211, 39.958756]]];
    var map = new AMap.Map("container", {
      center: [116.471569, 39.959523],
      zoom: 16
    });

    function addPolygon(data) {
      let polygon = new AMap.Polygon({
        path: data,
        fillColor: '#f6bb7b',
        strokeOpacity: 1,
        fillOpacity: 0.7,
        strokeColor: '#ffa10c',
        strokeWeight: 1,
        strokeStyle: 'dashed',
        strokeDasharray: [5, 5],
      });
      map.add(polygon);
    }
    // 单个洞多边形绘制
    addPolygon(singleHole);
    // 多个洞多边形绘制
    addPolygon(multiHole);
  
</script>
</body>

</html>
```

