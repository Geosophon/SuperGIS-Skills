# 地图移动相关事件

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/event/event-state`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>事件系统</title>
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
<div class="info">
    <h4 id="text"></h4>
    <p>当前中心点：<span id="map-center">121.498586,31.239637</span></p>
</div>
<div class="input-card" style="width:16rem">
    <h4>地图移动事件</h4>
    <div>
      <div class="input-item">
        <button id="moveOn" class="btn" style="margin-right:1rem;">绑定事件</button>
        <button id="moveOff" class="btn">解绑事件</button>
      </div>
    </div>
</div>
<div id="tip"></div>
<script type="text/javascript" src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script src="https://a.amap.com/jsapi_demos/static/demo-center/js/demoutils.js"></script>
<script>

    //初始化地图对象，加载地图
    var map = new AMap.Map("container", {
        zoom: 11
    });


    var logMapinfo = function (){
        var zoom = map.getZoom(); //获取当前地图级别
        var center = map.getCenter(); //获取当前地图级别
        document.querySelector("#map-center").innerText = center.toString();
    };
    logMapinfo();

    function mapMovestart(){
        document.querySelector("#text").innerText = '地图移动开始';
    }
    function mapMove(){
        logMapinfo();
        document.querySelector("#text").innerText = '地图正在移动';
    }
    function mapMoveend(){
        document.querySelector("#text").innerText = '地图移动结束';
    }
        
    // 事件绑定
    function moveOn(){
        log.success("绑定事件!");  
        map.on('movestart', mapMovestart);
        map.on('mapmove', mapMove);
        map.on('moveend', mapMoveend);
    }
    // 解绑事件
    function moveOff(){
        log.success("解除事件绑定!"); 
        map.off('movestart', mapMovestart);
        map.off('mapmove', mapMove);
        map.off('moveend', mapMoveend);
    }
    
    // 给按钮绑定事件
    document.getElementById("moveOn").onclick = moveOn;
    document.getElementById("moveOff").onclick = moveOff;



</script>
</body>
</html>
```

