# 颜色转换

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/utils/util-color`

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

    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"/> 
    <style>

        .code{
            padding:3rem;   
        }
        input:not(:last-child){
            margin-right:-1px;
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
    <div class="info code"> 
        <h4>颜色格式转换</h4>
        
        <div class="input-item">
                <input disabled type="text">
                <input disabled type="text" value='原格式'>
                <input disabled type="text" value='rgba( r, g, b, a )格式'>
                <input disabled type="text" value='[ r, g, b, a ]格式'>
        </div>
        
        <div class="input-item">
                <input disabled type="text" class='block' style='background-color:red'>
                <input class="origin" disabled type="text" value='red'>
                <input class="rgba" disabled type="text">
                <input class="rgbaArray" disabled type="text">
        
        </div>
        
        <div class="input-item">
                <input disabled type="text" class='block' style='background-color:#3399ff'>
                <input class="origin" disabled type="text" value='#3399ff'>
                <input class="rgba" disabled type="text">
                <input class="rgbaArray" disabled type="text">
        
        </div>
        <div class="input-item">
                <input disabled type="text" class='block' style='background-color:rgb(102,255,255)'>
                <input class="origin" disabled type="text" value='rgb(102,255,255)'>
                <input class="rgba" disabled type="text">
                <input class="rgbaArray" disabled type="text">
        
        </div>
        <div class="input-item">
                <input disabled type="text" class='block' style='background-color:rgba(102,255,255,0.5)'>
                <input class="origin" disabled type="text" value='rgba(102,255,255,0.5)'>
                <input class="rgba" disabled type="text">
                <input class="rgbaArray" disabled type="text">
        
        </div>

    </div>


<script>

    
    var wrapper = document.getElementById("result");
    var blocks = document.getElementsByClassName('block');
    var origins = document.getElementsByClassName('origin');
    var rgbas = document.getElementsByClassName('rgba');
    var rgbaArrays = document.getElementsByClassName('rgbaArray');
    
    for(var i = 0;i<blocks.length;i+=1){
        var originColor = origins[i].value;
        
        var rgba = AMap.Util.color2Rgba(originColor)
        var rgbaArray = AMap.Util.color2RgbaArray(originColor)
        rgbas[i].value = rgba
        rgbaArrays[i].value = JSON.stringify(rgbaArray)
        
    }
     

</script>

</body>
</html>
```

