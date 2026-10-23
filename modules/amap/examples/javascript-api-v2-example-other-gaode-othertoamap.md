# 其他坐标 -> 高德坐标

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/other-gaode/othertoamap`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>其他坐标变换成高德坐标</title>
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css"/>
    <style>

        html,body,#container{
            height:100%;
            width:100%;
        }
        .btn-box{
            position: absolute;
            right: 5rem;
            top: 5rem;
        }
        .btn{
            background: '#0277bd';
            width: 14em;
            margin-left: 3.2rem;  
            margin-top: 0.8rem; 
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
<div class="input-card" style="width:18rem">
    <h4>坐标转换</h4>
    <div id="coordinate">
      <div class="input-item"><input id="gps" name="language" type="radio" checked="checked"><span class="input-text">GPS 坐标转为高德坐标</span></div>
      <div class="input-item"><input id="mapbar" name="language" type="radio"><span class="input-text">图吧坐标转为高德坐标</span></div>
      <div class="input-item"><input id="baidu" name="language" type="radio"><span class="input-text">百度坐标转为高德坐标</span></div>
    </div>
</div>

<script type="text/javascript" src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    var map = new AMap.Map("container", {
        center: [116.473222,39.993214],
        zoom: 15
    });

    var $ = function(elementId){
        return document.getElementById(elementId);
    };

    // 创建gps坐标位置点标记
    var lnglat = [116.46706996,39.99188446];
    var m1 = new AMap.Marker({
        position: lnglat,
        icon: "https://webapi.amap.com/theme/v1.3/markers/n/mark_r.png"
    });
    map.add(m1);
    m1.setLabel({
        offset: new AMap.Pixel(20, 20),
        content: "GPS 坐标系中首开广场"
    });
    var m2;

    // 坐标转换
    function convertFrom(lnglat, type){
        AMap.convertFrom(lnglat, type, function (status, result) {
          if (result.info === 'ok') {
            var resLnglat = result.locations[0];
            m2 = new AMap.Marker({
                position: resLnglat,
            });
            map.add(m2);
            // 设置标签
            m2.setLabel({
                offset: new AMap.Pixel(20, 20),
                content: "高德坐标系中首开广场（正确）"
            });
          }
        });
    }
    convertFrom(lnglat,'gps');
   

    function setCoordinate() {
        var type = this.id;
        var m1Text = "GPS 坐标系中首开广场";
        if(type == 'mapbar'){
            m1Text = '图吧坐标系中首开广场';
            lnglat = [116.46179996,39.99241446]; // 图吧坐标系下首开广场
        }else if(type == 'baidu'){
            m1Text = '百度坐标系中首开广场';
            lnglat = [116.4798674287,39.9989020876]; // 百度坐标系下首开广场
        }else if(type == 'gps'){
            lnglat = [116.46706996,39.99188446]; // 百度坐标系下首开广场
        }
        // 设置label标签
        m1.setLabel({
            offset: new AMap.Pixel(20, 20),
            content: m1Text
        });
        m1.setPosition(lnglat);
        map.remove(m2);
        // 坐标转换
        convertFrom(lnglat,type);

    }
    
    //绑定radio点击事件
    var radios = document.querySelectorAll("#coordinate input");
    radios.forEach(function(ratio) {
      ratio.onclick = setCoordinate;
    });



</script>
</body>
</html>
```

