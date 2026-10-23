# indoorparking

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/indoorparking.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <title>智能停车位图层</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no">
    <style>
        body,
        html {
            overflow: hidden;
            height: 100%;
            margin: 0;
            padding: 0;
        }
        #container {
            /* width: 100%; */
            height: 800px;
            /* color:''#657d95'' */
        }
        .info {
            z-index: 999;
            width: auto;
            padding: 0 10px;
            margin-left: 1.25rem;
            position: fixed;
            bottom: 1rem;
            background-color: #fff;
            border-radius: .25rem;
            line-height: 24px;
            font-size: 14px;
            color: #666;
            box-shadow: 0 2px 6px 0 rgba(27, 142, 236, 0.5);
        }
    </style>
    <script src="https://bj.bcebos.com/v1/mapopen-pub-jsapigl/assets/npm/Pako.js"></script>
    <script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
</head>
<body>
<div>
    <div class="info">
        <p>车位：<span id="spot-name">-</span></p>
        <p>状态：<span id="spot-state">-</span></p>
    </div>
    <div id="container"></div>
</div>
</body>
</html>
<script>
    var stateInfo;
    var spotname = '-';
    var map = new BMapGL.Map('container', {
        indoorControl: true, // 室内图控件
        showControls: true
    });
    var center = new BMapGL.Point(116.33292006683187,39.79396372676026); 
    map.centerAndZoom(center, 19);
    map.enableScrollWheelZoom();
    map.disablePinchToZoom();
    map.disableRotateGestures();
    map.setTilt(60);

      var parking = new BMapGL.ParkingSpot({
        callback: function(res) {
            console.log(res)
            var spotname = document.querySelector('#spot-name');
            spotname.innerHTML = res.properties.name;
            var state = document.querySelector('#spot-state');
            state.innerHTML = res.state;
            }
        });
        map.addParkingSpot(parking);
    

</script>
```
