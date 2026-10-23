# customlayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/customlayer.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <title>自定义图层</title>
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
    ul li {
        list-style: none;
    }
    .btn-wrap {
        z-index: 999;
        position: fixed;
        bottom: 3.5rem;
        margin-left: 3rem;
        padding: 1rem 1rem;
        border-radius: .25rem;
        background-color: #fff;
        box-shadow: 0 2px 6px 0 rgba(27, 142, 236, 0.5);
    }
    .btn {
        width: 75px;
        height: 30px;
        float: left;
        background-color: #fff;
        color: rgba(27, 142, 236, 1);
        font-size: 14px;
        border: 1px solid rgba(27, 142, 236, 1);
        border-radius: 5px;
        margin: 0 5px;
        text-align: center;
        line-height: 30px;
    }
    .btn:hover {
        background-color: rgba(27, 142, 236, 0.8);
        color: #fff;
        cursor: pointer;
    }
    </style>
    <script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
</head>

<body style="margin:0">
    <div id="map_container"></div>
    <ul class="btn-wrap" style="z-index: 99;">
        <li class="btn" onclick="hideCusLayer()">隐藏</li>
        <li class="btn" onclick="showCusLayer()">显示</li>
        <li class="btn" onclick="updateLayer()">更新数据</li>
        <li class="btn" onclick="removeCustomLayer()">移除</li>
        <li class="btn" onclick="deleteOverlay()">删除一个</li>
    </ul>
</body>
</html>

<script>
var map = new BMapGL.Map('map_container');
map.centerAndZoom(new BMapGL.Point(116.266067, 39.70465), 14);
map.enableKeyboard();
map.enableScrollWheelZoom();
// 创建自定义覆盖物DOM
function createDOM(feature) {
    var img = document.createElement('img');
    img.style.height = '240px';
    img.style.width = '80px';
    img.src = 'https://bj.bcebos.com/v1/mapopen-pub-jsapigl/assets/images/fire.gif';
    img.draggable = false;
    return img;
}
// 自定义图层
var cusLayer = new BMapGL.CustomHtmlLayer(createDOM, {
    offsetX: 0,
    offsetY: 0,
    minZoom: 5,
    maxZoom: 17,
    enablePick: true
});
var data = { 
    "type": "FeatureCollection",
    "features": [
        { 
            "type": "Feature",
            "geometry": {
                "type": "Point",
                "coordinates": [116.27882, 39.71164]
            },
            "properties": {"prop0": "value0"}
        },
        { 
            "type": "Feature",
            "geometry": {
                "type": "Point",
                "coordinates": [116.28882, 39.72164]
            },
            "properties": {"prop0": "value0"}
        }
    ]
};
var data2 = { 
    "type": "FeatureCollection",
    "features": [
        { 
            "type": "Feature",
            "geometry": {
                "type": "Point",
                "coordinates": [116.28882, 39.71164]
            },
            "properties": {"prop0": "111"}
        },
        { 
            "type": "Feature",
            "geometry": {
                "type": "Point",
                "coordinates": [116.28882, 39.72164]
            },
            "properties": {"prop0": "222"}
        }
    ]
};
cusLayer.setData(data);
map.addCustomHtmlLayer(cusLayer);
cusLayer.addEventListener('click', function (e) {
    var data = '经度：' + e.latLng.lat + ','+ '纬度：' + e.latLng.lng ;
    alert(data);
});
// 隐藏
function hideCusLayer() {
    cusLayer.hide();
}
// 显示
function showCusLayer() {
    cusLayer.show();
}
// 移除该图层所有覆盖物
function removeCustomLayer() {
    cusLayer.removeAllOverlays();
}
// 删除指定覆盖物
function deleteOverlay() {
    var list = cusLayer.getCustomOverlays();
    cusLayer.removeOverlay(list[1]);
}
// 更新图层数据
function updateLayer() {
    cusLayer.updateData(data2);
}

</script>
```
