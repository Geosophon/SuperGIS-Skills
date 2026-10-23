# 跨日期线绘制

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/overlayers/cross-date-line`

## 页面

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="chrome=1">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>跨日期线的覆盖物绘制</title>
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
    <div id="container" tabindex="0"></div>
    <script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script> 
    <script>

    // 此处添加示例js代码
     var map = new AMap.Map('container',{ 
         zoom:3,
         center:[180,40] ,
         viewMode:'3D', 
    });
    var arr = []; //经纬度坐标数组  
    arr.push(new AMap.LngLat("116.39", "39.9",true));
    arr.push(new AMap.LngLat("238.25","37.48",true));

    var polyline = new AMap.Polyline({
        path:arr,
        geodesic:true,
        lineJoin:'round',
        showDir:true,
        dirColor:'white',
        strokeColor:'#29b6f6',
        outlineColor:'white',
        isOutline:true,
        strokeWeight:6.0
    });
    var circle = new AMap.Circle({
        center:arr[0],
        fillColor:'#81d4fa',
        strokeColor:'white',
        radius:100000//m
    })
    var circleMarker = new AMap.CircleMarker({
        center:arr[1],
        fillColor:'#80d8ff',
        strokeColor:'white',
        radius:20//px
    })
    
    var arr = []; //经纬度坐标数组  
    arr.push(new AMap.LngLat("126.39", "27.48",true));
    arr.push(new AMap.LngLat("238.25","27.48",true));
    arr.push(new AMap.LngLat("228.25","37.48",true));
    arr.push(new AMap.LngLat("116.39","37.48",true));

    var polygon = new AMap.Polygon({
        path:arr,
        fillColor:'#0277bd',
        zIndex:80,
        strokeColor:'white',
        });
    map.add([polyline,polygon,circle,circleMarker])
    
</script>
   

  </body>
</html>
```

