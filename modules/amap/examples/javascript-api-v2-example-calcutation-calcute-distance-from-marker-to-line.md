# 点到线的距离

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/calcutation/calcute-distance-from-marker-to-line`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>点到线的距离和最近点</title>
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
<div class='info'>拖动蓝色Marker可调整位置</div>
<script type="text/javascript" src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    //初始化地图对象，加载地图
    var map = new AMap.Map("container", {
        resizeEnable: true,
        zoom: 13
    });
    var pos = [116.377904, 39.915423]
    var marker = new AMap.Marker({
        draggable:true,
        position: pos
    });
    map.add(marker);
    
    
    var path = [
        [116.368904, 39.913423],
        [116.382122, 39.901176],
        [116.387271, 39.912501],
        [116.398258, 39.904600]
    ]
    var polyline = new AMap.Polyline({
        path: path,
        strokeColor:'#80d8ff',
    });
    map.add(polyline)
    var polyline2 = new AMap.Polyline({
        strokeStyle:'dashed',
        strokeColor:'blue',
        strokeWeight:2
    });
    map.add(polyline2)
    var text = new AMap.Text({
        text:'',
        style:{'background-color':'#ccccff',
                'border-color':'green',
                'font-size':'12px'}
    });
    map.add(text)
    marker2 = new AMap.Marker({
        icon: "https://webapi.amap.com/theme/v1.3/markers/n/mark_r.png",
        offset:new AMap.Pixel(-9,-31)
    });
    map.add(marker2)
    
    function compute(){
        var pos = marker.getPosition();
        // 计算path上距离pos最近的点
        var closestPositionOnLine  = AMap.GeometryUtil.closestOnLine(pos,path);
        marker2.setPosition(closestPositionOnLine)
        // 设置label标签
        marker2.setLabel({
            offset: new AMap.Pixel(5, 0),
            content: '折线上离蓝色点最近的点'
        });
        polyline2.setPath([pos,closestPositionOnLine])
        
        var distance = Math.round(AMap.GeometryUtil.distanceToLine(pos,path));
        var textPos = [(pos.lng+closestPositionOnLine[0])/2,(pos.lat+closestPositionOnLine[1])/2]

        text.setPosition(textPos)
        text.setText('点线距离'+distance+'米')
        map.setFitView();
    }

        
    compute();
    marker.on('dragging',compute)


</script>
</body>
</html>
```

