# customoverlay-canvas

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/customoverlay-canvas.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <title>自定义覆盖物-Canvas</title>
    <style>
    body,
    html {
        overflow: hidden;
        height: 100%;
        margin: 0;
        padding: 0;
    }
    #map_container {
        width: 100%;
        height: 100%;
    }
    </style>
    <script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <script type="text/javascript" src="https://mapv.baidu.com/gl/examples/static/common.js"></script>
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
</head>

<body style="margin:0">
    <div id="map_container"></div>
</body>
</html>

<script>
var map = new BMapGL.Map('map_container', {
    style: {styleJson: snowStyle}
});
map.centerAndZoom(new BMapGL.Point(116.38623, 39.95577), 15);
map.enableKeyboard();
map.enableScrollWheelZoom();

function createDOM(config) {
    var canvas = document.createElement('canvas');
    var dpr = window.devicePixelRatio || 1;
     canvas.style.width = 150 + 'px'
     canvas.style.height = 150 + 'px'
     canvas.setAttribute('width', 150 * dpr);
     canvas.setAttribute('height', 150 * dpr);

    var ctx = canvas.getContext('2d');
    ctx.scale(dpr, dpr);
    ctx.save();
    ctx.beginPath();
    ctx.fillStyle = '#fff';
    ctx.arc(75, 75, 40, 0, Math.PI * 2, true);
    ctx.closePath();
    ctx.fill();

    ctx.save();
    ctx.beginPath();
    ctx.translate(75, 75);
    ctx.rotate(0.6 * Math.PI);
    ctx.lineWidth = config.lineWidth;
    ctx.lineCap = 'butt';
    ctx.strokeStyle = '#add';
    ctx.arc(0, 0, config.radius, 0, 1.8 * Math.PI * 0.5,true);
    ctx.stroke();
    ctx.beginPath();
    ctx.arc(0, 0, config.radius, 0, 1.8 * Math.PI * 0.8,true);
    ctx.strokeStyle = '#9d55ef';
    ctx.stroke();
    ctx.beginPath();
    ctx.arc(0, 0, config.radius, 0, 1.8 * Math.PI * 0.5,false);
    ctx.strokeStyle = 'blue';
    ctx.stroke();
    ctx.restore();

    ctx.save();
    ctx.beginPath();
    ctx.fillStyle = '#000';
    ctx.font = '26px Arial';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText(config.data * 100 + '', config.width * 1.5, config.height * 1.5);
    ctx.restore();

    return canvas;
}
// 实例化自定义canvas覆盖物
var customOverlay = new BMapGL.CustomOverlay(createDOM, {
    point: new BMapGL.Point(116.38623, 39.95577),
    offsetX: 0,
    offsetY: 0,
    minZoom: 13,
    maxZoom: 19,
    properties: {
           width: 50,
           height: 50,
           radius: 50,
           lineWidth: 20,
           data: 2
        },       
});
// 添加自定义canvas到地图上
map.addOverlay(customOverlay);
// 绑定点击事件
customOverlay.addEventListener('click', function (e) {
    var data = e.target.properties.data * 100 ;
    alert(data);
});
</script>
```
