# lite_2_2

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/lite_2_2.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, minimum-scale=1, user-scalable=no">
<meta http-equiv="Cache-Control" content="max-age=3600">
<title>Lite Map</title>
<script type="text/javascript" src="//api.map.baidu.com/api?ak=YOUR_TOKEN&type=lite&v=1.0"></script>
<style type="text/css">
html,
body {
    height: 100%;
    margin: 0;
    padding: 0;
    font-family: Times New Roman, serif;
}
#map_container {
    height: 100%;
    width: auto;
}
#control {
    position: absolute;
    bottom: 15px;
}
.button {
    margin: 5px;
    padding: 13px 23px;
    border-radius: 10px;
    box-shadow: 0 3px 14px rgba(0, 0, 0, 0.4);
    font: 16px/14px Tahoma, Verdana, sans-serif;
    text-align: center;
    color: #fefefe;
    background: #1e90ff;
}
.popup {
    z-index: 1;
    position: absolute;
    text-align: center;
    border: none;
    text-align: center;
    width: 100%;
    height: 60px;
    font: 16px/60px Tahoma, Verdana, sans-serif;
    box-shadow: 0 10px 14px rgba(0, 0, 0, 0.4);
    color: #fefefe;
    background: #1e90ff;
}
</style>
</head>
<body>
<div class="popup">点击Marker显示信息</div>
<div id="map_container"></div>
<div id="control">
    <div onclick="addMarker()" class="button">添加海量覆盖物</div>
    <div onclick="removeMarker()" class="button">删除海量覆盖物</div>
</div>
</body>
</html>
<script type="text/javascript">

/* 注释中添加globals描述变量为代码规范 对功能没有影响 */
/* globals BMap */

// 本示例演示添加多个海量覆盖物的使用方法,和Marker覆盖物主要区别是：
// 此覆盖物可支持上千个数量的覆盖物，性能还能保持流畅

var liteMap = new BMap.Map('map_container');
var pt = new BMap.Point(116.404, 39.915);
liteMap.centerAndZoom(pt, 12);
liteMap.addControl(new BMap.ZoomControl());

// 获取地图区域的边界
var bounds = liteMap.getBounds();
// 获取西南角的经纬度信息
var sw = bounds.getSouthWest();
// 获取东北角的经纬度信息 东边的经度>西边的经度 北边的纬度>南边的纬度
var ne = bounds.getNorthEast();

// lng为longitute 经度 lat为latitute纬度
var lngSpan = ne.lng - sw.lng;
var latSpan = ne.lat - sw.lat;
var arrFeatures = [];
for (var i = 0; i < 500; i ++) {
    // 初始化位置
    var mpt = new BMap.Point(sw.lng + lngSpan * (Math.random() * 0.7 + 0.15),
            sw.lat + latSpan * (Math.random() * 0.7 + 0.15));
    // 变换icon
    var iconOffsetX = 42;
    var iconOffsetY = 66;

    var massFeature = new BMap.MassFeature(mpt, {data: 'MassFeature' + i});
    arrFeatures.push(massFeature);
}
// 添加海量覆盖物
function addMarker() {
    liteMap.addMassFeatures(arrFeatures);
}
// 移除海量覆盖物
function removeMarker() {
    liteMap.removeMassFeatures(arrFeatures);
    document.querySelector('.popup').innerHTML = '点击Marker显示信息';
}

// 为海量覆盖物(新版Marker)添加监听
liteMap.addEventListener('massfeaturesclick', function (evt) {
    var popup = document.querySelector('.popup');
    var massFeatures = evt.massFeatures;
    if (massFeatures.length > 0) {
        var feature = massFeatures[0];
        var name = feature.getData();
        var point = feature.getPosition();
        popup.innerHTML = name + ': ' + point.lng.toFixed(0) + ', ' + point.lat.toFixed(0);
    } else {
        popup.innerHTML = '点击Marker显示信息';
    }
});
</script>
```
