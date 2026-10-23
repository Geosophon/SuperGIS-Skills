# 点是否在线上

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/relationship-judgment/is-point-on-segment`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>点线关系</title>
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css" type="text/css">
    <style>

      html,body,#container{
        height: 100%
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
<div class='info'>拖动Marker可调整位置</div>
<script type="text/javascript" src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    //初始化地图对象，加载地图
    var map = new AMap.Map("container", {
        zoom: 13
    });
    
    // 创建折线
    var path = [
        [116.368904, 39.913423],
        [116.382122, 39.901176],
        [116.387271, 39.912501],
        [116.398258, 39.904600]
    ]
    var polyline = new AMap.Polyline({
        map: map,
        path: path,
        strokeColor:'#80d8ff',
        strokeWeight: 5
    });

    // 创建marker
    var marker = new AMap.Marker({
        map: map,
        draggable:true,
        position: [116.377904, 39.915423]
    });

    // 判断点线关系
    function pointOnSegment(){
        var pos = marker.getPosition();
        // mp = getResolution() 获取指定位置的地图分辨率，单位：米/像素
        var mp = map.getResolution();
        // m 为Polyline宽度的米数
        var m = 5 * mp;
        // 判断 marker 是否在线段上，最后一个参数为 m米 的误差
        var inLine = AMap.GeometryUtil.isPointOnSegment(pos, path[0], path[1],m);
        var text = '点不在第一条线段上';
        if(inLine){
            text = '点在第一条线段上';
        }
        marker.setLabel({
            offset: new AMap.Pixel(20, 20),
            content: text
        });

    }
    
    map.setFitView();
    pointOnSegment();
    marker.on('dragging',pointOnSegment)


</script>
</body>
</html>
```

