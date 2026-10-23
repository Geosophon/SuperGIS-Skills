# 根据覆盖物调整地图范围

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/common/setfitview`

## 页面

```html
<!doctype html>
<html>

<head>
  <meta charset="utf-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
  <title>根据覆盖物调整显示范围</title>
  <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css" />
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
  <div class="input-card" style="width:24rem;">
    <h4>根据覆盖物调整显示范围</h4>
    <div class="input-item">
      <button class="btn" id="fitblue" style="margin-right:1rem;">自适应蓝色标记</button>
      <button class="btn" id="fitall">自适应所有标记</button>
    </div>
  </div>

  <script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
  <script src="https://a.amap.com/jsapi_demos/static/demo-center/js/demoutils.js"></script>
  <script>

    //创建地图
    var map = new AMap.Map('container', {
      zoom: 10,
      center: [116.405285, 39.904989]
    });

    // 创建两个点标记
    var m1 = new AMap.Marker({
      position: [116.49, 39.9]
    });
    var m2 = new AMap.Marker({
      position: [116.29, 39.9]
    });
    var m3 = new AMap.Marker({
      position: [116.69, 39.9],
      icon: "https://webapi.amap.com/theme/v1.3/markers/n/mark_r.png"
    });

    map.add(m1);
    map.add(m2);
    map.add(m3);

    //自动适配到指定视野范围
    document.querySelector("#fitblue").onclick = function(){
      map.setFitView([m1, m2]);
    }

    //无参数时，自动自适应所有覆盖物
    document.querySelector("#fitall").onclick = function(){
      map.setFitView();
    }
  
</script>
</body>

</html>
```

