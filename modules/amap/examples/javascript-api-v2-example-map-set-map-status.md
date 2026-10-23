# 交互控制

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/map/set-map-status`

## 页面

```html
<!doctype html>
<html>

<head>
  <meta charset="utf-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
  <title>交互控制</title>
  <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css" />
  <link rel="stylesheet" type="text/css" href="https://a.amap.com/jsapi_demos/static/demo-center/css/prety-json.css">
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
  <div class="info">
    <h4>当前地图状态（Status）</h4>
    <p><span id="map-status"></span></p>
  </div>
  <script src="https://a.amap.com/jsapi_demos/static/demo-center/js/demoutils.js"></script>
  <script type="text/javascript" src="https://a.amap.com/jsapi_demos/static/demo-center/js/jquery-1.11.1.min.js"></script>
  <script type="text/javascript" src="https://a.amap.com/jsapi_demos/static/demo-center/js/underscore-min.js"></script>
  <script type="text/javascript" src="https://a.amap.com/jsapi_demos/static/demo-center/js/backbone-min.js"></script>
  <script type="text/javascript" src="https://a.amap.com/jsapi_demos/static/demo-center/js/prety-json.js"></script>
  <script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
  <script>

    var mapOpts = {
      showIndoorMap: false, // 是否在有矢量底图的时候自动展示室内地图，PC默认true,移动端默认false
      dragEnable: false, // 地图是否可通过鼠标拖拽平移，默认为true
      keyboardEnable: false, //地图是否可通过键盘控制，默认为true
      doubleClickZoom: false, // 地图是否可通过双击鼠标放大地图，默认为true
      zoomEnable: false, //地图是否可缩放，默认值为true
      rotateEnable: false, // 地图是否可旋转，3D视图默认为true，2D视图默认false
    }
    
    //获取并展示地图状态信息
    function logMapOptions() {
      var node = new PrettyJSON.view.Node({
        el: document.querySelector("#map-status"),
        data: mapOpts
      });
    }

    logMapOptions();
    
    //创建地图
    var map = new AMap.Map('container', mapOpts);

    //通过map.setStatus方法动态设置地图状态
    /**
    map.setStatus({
      dragEnable: true,
      keyboardEnable: true,
      doubleClickZoom: true,
      zoomEnable: true,
      rotateEnable: true
    });
    */

  
</script>
</body>

</html>
```

