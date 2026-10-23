# 自定义折线方向箭头

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/overlayers/linedir`

## 页面

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="chrome=1">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>polyline example</title>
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
    <div id="container" class="map" tabindex="0"></div>
    <script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
    <script>


    var map = new AMap.Map('container');
    var path1 = [
        [75.757904, 38.118117],
        [97.375719, 24.598057],
        [117.375719, 38.118117]
    ];
    var path2 = [
        [75.757904, 41.118117],
        [97.375719, 27.598057],
        [117.375719, 41.118117]
    ];
    var path3 = [
        [75.757904, 44.118117],
        [97.375719, 30.598057],
        [117.375719, 44.118117]
    ];
    var path4 = [
        [75.757904, 47.118117],
        [97.375719, 33.598057],
        [117.375719, 47.118117]
    ];
    var polyline1 = new AMap.Polyline({
        path: path1,            // 设置线覆盖物路径
     	showDir:true,
        strokeColor: '#3366bb',   // 线颜色
        strokeWeight: 10           // 线宽
    });
    var polyline2 = new AMap.Polyline({
        path: path2,            // 设置线覆盖物路径
     	showDir:true,
     	dirColor:'pink',
        strokeColor: '#336688',   // 线颜色
        strokeWeight: 10           // 线宽
    });
    
    var canvasDir = document.createElement('canvas')
    var width = 24;
    canvasDir.width = width;
    canvasDir.height = width;
    var context = canvasDir.getContext('2d');
    context.strokeStyle = 'red';
    context.lineJoin = 'round';
    context.lineWidth = 8;
    context.moveTo(-4, width - 4);
    context.lineTo(width / 2, 6);
    context.lineTo(width + 4, width - 4);
    context.stroke();

    var polyline3 = new AMap.Polyline({
        path: path3,            // 设置线覆盖物路径
     	showDir:true,
     	dirImg:canvasDir,
        strokeColor: '#3366cc',   // 线颜色
        strokeWeight: 10           // 线宽
    });
    
    
    map.add([polyline1,polyline2,polyline3])
    
    map.setFitView()
    
</script>
   

  </body>
</html>
```

