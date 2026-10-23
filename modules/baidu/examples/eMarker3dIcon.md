# eMarker3dIcon

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/eMarker3dIcon.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <title>带高度的点纹理贴图</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no">
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
    <style>
    body,
    html,
    #container {
        overflow: hidden;
        width: 100%;
        height: 100%;
        margin: 0;
        font-family: "微软雅黑";
    }
    </style>
    <script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
</head>
<body>
    <div id="container"></div>
</body>
</html>
<script>
var map = new BMapGL.Map('container');
var point = new BMapGL.Point(116.443, 39.935);
map.centerAndZoom(point, 13);
map.enableScrollWheelZoom();
map.setTilt(70);

var citys = [{
    name: '北京大学',
    img: '/jsdemo/img/beida.png'
}, {
    name: '清华大学',
    img: '/jsdemo/img/qinghua.png'
}, {
    name: '中央财经大学',
    img: '/jsdemo/img/zhongcai.png'
}, {
    name: '北京交通大学',
    img: '/jsdemo/img/beijiao.png'
}, {
    name: '北京工业大学',
    img: '/jsdemo/img/beigong.png'
}, {
    name: '北京邮电大学',
    img: '/jsdemo/img/beiyou.png'
}, {
    name: '北京理工大学',
    img: '/jsdemo/img/beili.png'
}, {
    name: '北京航空航天大学',
    img: '/jsdemo/img/beihang.png'
}, {
    name: '中国传媒大学',
    img: '/jsdemo/img/zhongchuan.png'
}];

var cityGeo = new BMapGL.Geocoder();
for (let i = 0; i < citys.length; i++) {
    cityGeo.getPoint(citys[i].name, function (point) { // 地址解析获取对应经纬度
        var pt = new BMapGL.Point(point.lng, point.lat);
        var icon = new BMapGL.Icon(citys[i].img, new BMapGL.Size(40, 40));
        var marker = new BMapGL.Marker3D(pt, Math.round(Math.random()) * 6000, {
            size: 80,
            icon: icon
        });
        map.addOverlay(marker);
    });
}
</script>
```
