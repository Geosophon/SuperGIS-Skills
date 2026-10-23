# 自定义图层-SVG

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/selflayer/cus-svg`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>自定义图层-SVG</title>
    <style>

        html,
        body,
        #container {
            margin: 0;
            padding: 0;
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
<script src="//webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>


    var starCenter = [116.306206, 39.975468]
    var map = new AMap.Map('container', {
        center: starCenter,
        zoom: 3,
    });

    var size = map.getSize();
    var canvas = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
    canvas.setAttribute('xmlns', 'http://www.w3.org/2000/svg');
    canvas.setAttribute('width', size.width);
    canvas.setAttribute('height', size.height);

    var path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
    path.onclick = function () {
        console.log('svg path clicked')
    }
    var styleText = [];
    styleText.push('stroke:red');
    styleText.push('fill:green');
    styleText.push('fill-opacity:0.3');
    path.style.cssText = styleText.join(';');

    canvas.appendChild(path)
    var customLayer = new AMap.CustomLayer(canvas, {
        // zooms: [3, 8],
        // alwaysRender:true,
        zIndex: 300
    });
    customLayer.render = onRender;
    customLayer.setMap(map);

    function buildPath() {
        var path = [];
        var center = map.lngLatToContainer(starCenter)

        for (var k = 0; k < 6; k += 1) {
            var ag = Math.PI * 60 / 180 * k
            var x = center.x + Math.cos(ag) * 50
            var y = center.y + Math.sin(ag) * 50
            path.push((k == 0 ? 'M' : 'L') + x + ' ' + y);
        }
        return path.join(' ') + ' Z';
    }

    function onRender() { //更新路径
        var newPath = buildPath();
        path.setAttribute('d', newPath);
    }

</script>
</body>
</html>
```

