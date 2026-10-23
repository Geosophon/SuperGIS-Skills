# 固定视角

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/3d/fixed-view`

## 页面

```html
<!DOCTYPE HTML>
<html>
<head>
<meta name="viewport" content="width=device-width initial-scale=1.0 maximum-scale=1.0 user-scalable=0">
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
<title>3D地图固定视角</title>
<style>

body,html{ margin:0;padding:0;font:12px/16px Verdana,Helvetica,Arial,sans-serif;width: 100%;height: 100%}
.container{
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
<body >
  <div id="container" style="width:100%; height:100%;resize:both;"></div>
  <script language="javascript" src="//webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
  <script>

  var map = new AMap.Map('container', {
    rotateEnable: false,
    pitchEnable: false,
    zoom: 17,
    pitch: 65,
    rotation: 45,
    viewMode:'3D',//开启3D视图,默认为关闭
    zooms:[2,20],
    center:[116.333926,39.997245]
  });

</script>
</body>
</html>
```

