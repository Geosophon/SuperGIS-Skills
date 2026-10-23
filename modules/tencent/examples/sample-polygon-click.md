# 多边形点击事件

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-polygon-click.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>多边形点击事件</title>
</head>
<script charset="utf-8"
    src="https://map.qq.com/api/gljs?v=1.exp&key=YOUR_TOKEN"></script>
<style>
    html,
    body {
        height: 100%;
        margin: 0px;
        padding: 0px;
    }

    #mapContainer {
        width: 100%;
        height: 100%;
    }

    #info {
        display: none;
        position: absolute;
        left: 30px;
        top: 90px;
        background: #fff;
        border-radius: 5px;
        padding: 10px;
        z-index: 9999;
    }

    #buttonContainer {
        position: absolute;
        left: 30px;
        top: 30px;
        z-index: 9999;
    }

    #buttonContainer input {
        background: #fff;
        padding: 10px;
        width: 120xp;
        outline-style: none;
        margin-right: 10px;
        border-radius: 10px;
    }
</style>

<body onload="initMap()">
    <div id="buttonContainer">
        <input type="button" id = "bindClick" value="绑定点击事件">
        <input type="button" id = "unbindClick" value="解绑点击事件">
    </div>
    <div id="info">
    </div>
    <div id="mapContainer"></div>
</body>

</html>
<script>
    var map = null;
    var polygon = null;
    var infoDom = document.getElementById('info');
    var bindBtn = document.getElementById('bindClick');
    var unbindBtn = document.getElementById('unbindClick');
    function initMap() {
        var center = new TMap.LatLng(40.040452,116.273486);//设置中心点坐标
        //初始化地图
        map = new TMap.Map('mapContainer', {
            center: center,
            zoom: 16
        });
        var pathTen = [ //多边形的位置信息
            new TMap.LatLng(40.041054, 116.272303),
            new TMap.LatLng(40.039419, 116.272721),
            new TMap.LatLng(40.039764, 116.274824),
            new TMap.LatLng(40.041374, 116.274491)
        ]
        var pathOther = [
            new TMap.LatLng(40.041649, 116.275059),
            new TMap.LatLng(40.040828, 116.275237),
            new TMap.LatLng(40.040934, 116.276079),
            new TMap.LatLng(40.041041, 116.276229),
            new TMap.LatLng(40.041095, 116.276481),
            new TMap.LatLng(40.041058, 116.276787),
            new TMap.LatLng(40.041144, 116.277613),
            new TMap.LatLng(40.041965, 116.277404),
            new TMap.LatLng(40.041879, 116.276653),
            new TMap.LatLng(40.041776, 116.276293),
            new TMap.LatLng(40.041752, 116.276073),
            new TMap.LatLng(40.041768, 116.275864)
        ]
        //初始化polygon
        polygon = new TMap.MultiPolygon({
            id: 'polygon-layer', //图层id
            map: map, //显示多边形图层的底图
            styles: { //多边形的相关样式
                'polygon': new TMap.PolygonStyle({
                    'color': '#3777FF', //面填充色
                    'showBorder': false, //是否显示拔起面的边线
                    'borderColor': '#00FFFF' //边线颜色
                })
            },
            geometries: [
                {
                    'id': 'polygonTen', //多边形图形数据的标志信息
                    'styleId': 'polygon', //样式id
                    'paths': pathTen, //多边形的位置信息
                    'properties': { //多边形的属性数据
                        'title': '腾讯北京总部'
                    }
                },
                {
                    'id': 'polygonSina', //多边形图形数据的标志信息
                    'styleId': 'polygon', //样式id
                    'paths': pathOther, //多边形的位置信息
                    'properties': { //多边形的属性数据
                        'title': '其他建筑物'
                    }
                }
            ]
        });
    }
    var eventClick = function (res) {
        var res = res && res.geometry;
        if (res) {
            infoDom.style.display = 'block';
            infoDom.innerHTML = '多边形ID：' + res.id + '; 样式ID：' + res.styleId + '; 自定义字段：' + res.properties.title;
        }
    }

    //绑定点击事件
    bindBtn.addEventListener('click',bindClick,false);
    function bindClick() {
        polygon.on('click', eventClick);
        bindBtn.removeEventListener('click', bindClick, false); //绑定polygon点击事件后，解绑绑定按钮（即只绑定一次polygon）
        unbindBtn.addEventListener('click',unbindClick,false); //绑定解绑按钮
    }
    //解绑点击事件
    function unbindClick() {
        infoDom.style.display = 'none';
        polygon.off('click', eventClick); //解绑polygon
        unbindBtn.removeEventListener('click', unbindClick, false);
        bindBtn.addEventListener('click',bindClick,false);
    }
</script>
```

