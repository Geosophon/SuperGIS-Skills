# 浏览器环境

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/utils/browser`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>浏览器环境检测</title>
    <script type="text/javascript" src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
   
    <!--以下 JS、CSS 仅为在示例展示结果使用，JSAPI本身不依赖以下资源，正式开发请删除-->
    <script type="text/javascript" src='https://a.amap.com/jsapi_demos/static/demo-center/jsonTree/jsonTree.js'></script>
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"/> 
    <!--以上 JS、CSS 仅为在示例中展示结果使用，JSAPI本身不依赖以上资源，正式开发请删除-->

        <link rel="stylesheet" type="text/css" href="./index.css"/>
        
      <!-- 重要，请到 https://console.amap.com 申请 JS API 的 key和密钥 -->
      <script> 
        window._AMapSecurityConfig = {
          securityJsCode: 'YOUR_SECURITY_CODE',
        }
      </script>
      
        </head>
<body>
<div class="info code"> 
    <h4>浏览器环境检测结果:</h4><div id="result" class="result" style='top:3rem;'></div>
</div>

<script>

    
    var wrapper = document.getElementById("result");
    var env = {
        '是否移动设备':AMap.Browser.mobile,
        '是否触摸设备':AMap.Browser.touch,
        '是否高清屏':AMap.Browser.retina,
        '是否安卓设备':AMap.Browser.android,
        '是否 iOS 设备':AMap.Browser.ios,
        '是否 Windows 系统':AMap.Browser.windows,
        '是否 iMac 系统':AMap.Browser.mac,
        '是否 IE678':AMap.Browser.ielt9,
        '是否支持 Canvas':AMap.Browser.isCanvas,
        '是否支持 WebGL':AMap.Browser.isWebGL,
        '是否支持 SVG':AMap.Browser.isSvg,
        '是否支持 WebWorker':AMap.Browser.isWorker,
        '是否支持 WebSocket':AMap.Browser.isWebsocket,
        'User-Agent':AMap.Browser.ua,
        '其他':'还有很多有用字段'
    }
    var tree = jsonTree.create(env, wrapper)
    tree.expand();
     

</script>

</body>
</html>
```

