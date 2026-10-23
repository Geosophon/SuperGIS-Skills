# 路径是否顺时针

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/calculation-other/is-clockwise`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>是否顺时针</title>
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"/>
    <style>

        html,
        body,
        #container {
            width: 100%;
            height: 100%;
        }

        .info span {
            color: #0288d1;
        }
        .amap-overlay-text-container{
            border: 1px solid #000;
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
<script src="https://cache.amap.com/lbs/static/es5.min.js"></script>
<script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    //初始化地图对象，加载地图
    var map = new AMap.Map("container", {
        center: [116.400274, 39.905812],
        zoom: 14
    });

    var path = [
        [116.403322, 39.920255],
        [116.410703, 39.897555],
        [116.402292, 39.892353],
        [116.389846, 39.891365]
    ]
  

    // 路径上点按顺序标明
    var markers = [{
        icon: 'https://webapi.amap.com/theme/v1.3/markers/n/mark_b1.png',
        position: path[0]
    }, {
        icon: 'https://webapi.amap.com/theme/v1.3/markers/n/mark_b2.png',
        position: path[1]
    }, {
        icon: 'https://webapi.amap.com/theme/v1.3/markers/n/mark_b3.png',
        position: path[2]
    }, {
        icon: 'https://webapi.amap.com/theme/v1.3/markers/n/mark_b4.png',
        position: path[3]
    }];

    // 添加点标记，作为参照
    markers.forEach(function(marker) {
        new AMap.Marker({
            map: map,
            icon: marker.icon,
            position: [marker.position[0], marker.position[1]],
            offset: new AMap.Pixel(-9, -31)
        });
    });

    // 根据路径绘制多边形
    var polygon = new AMap.Polygon({
        map: map,
        path: path
    });

    var clockwise = AMap.GeometryUtil.isClockwise(path);
    var text = '该路径为逆时针方向';
    if(clockwise){
        text = '该路径为顺时针方向';
    }
    var textBox = new AMap.Text({
        position: new AMap.LngLat(116.403322, 39.920255),
        text: text,
        offset: new AMap.Pixel(90, -20)
    })
    map.add(textBox);


</script>
</body>
</html>
```

