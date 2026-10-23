# fEditOverlay

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/fEditOverlay.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <title>线/面/圆可编辑</title>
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
    ul li {
        list-style: none;
    }
    .drawing-panel {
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
        width: 150px;
        height: 30px;
        float: left;
        background-color: #fff;
        color: rgba(27, 142, 236, 1);
        font-size: 14px;
        border:1px solid rgba(27, 142, 236, 1);
        border-radius: 5px;
        margin: 0 5px;
        text-align: center;
        line-height: 30px;
    }
    .btn:hover {
        background-color: rgba(27, 142, 236, 0.8);
        color: #fff;
    }
    </style>
    <script src="//bj.bcebos.com/v1/mapopen/cms/bmapgldemo/custom/customgreen.js"></script>
    <script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
</head>
<body>
    <div id="container"></div>
    <ul class="drawing-panel" style="z-index: 99;">
        <li class = "btn" onclick = "openEdit()">开启线/面/圆可编辑</li>
        <li class = "btn" onclick = "closeEdit()">关闭线/面/圆可编辑</li>
    </ul>
</body>
</html>

<script>
var map = new BMapGL.Map('container');
var point = new BMapGL.Point(116.399, 39.910);
map.centerAndZoom(point, 14);
map.enableScrollWheelZoom(true);

var nodeT = new BMapGL.Icon('//mapopen-pub-jsapigl.bj.bcebos.com/demoimg/ditie_beijing_2.png', new BMapGL.Size(11, 11), {
    offset: new BMapGL.Size(5, 5)
});
var node = new BMapGL.Icon('//mapopen-pub-jsapigl.bj.bcebos.com/demoimg/zhongheyiyuan.png', new BMapGL.Size(11, 11), {
    offset: new BMapGL.Size(5, 5)
});
// 绘制面
var polygon = new BMapGL.Polygon([
    new BMapGL.Point(116.387112, 39.920977),
    new BMapGL.Point(116.385243, 39.913063),
    new BMapGL.Point(116.394226, 39.917988),
    new BMapGL.Point(116.401772, 39.921364),
    new BMapGL.Point(116.41248, 39.927893)
], {
    zIndex: 10,
    node: node,
    nodeT: nodeT,
    fillOpacity: 1,
    strokeStyle: 'dashed',
    strokeColor: 'blue',
    strokeWeight: 8,
    strokeOpacity: 1,
});
map.addOverlay(polygon);
// 绘制线
var polyline = new BMapGL.Polyline([
    new BMapGL.Point(116.399, 39.910),
    new BMapGL.Point(116.405, 39.920),
    new BMapGL.Point(116.423493, 39.907445)
], {
    strokeStyle: 'dashed',
    strokeColor: 'blue',
    strokeTexture: {
        url: 'https://mapopen-pub-jsapigl.bj.bcebos.com/svgmodel/Icon_road_blue_arrow.png',
        width: 16,
        height: 64
    },
    strokeWeight: 8,
    strokeOpacity: 0.8,
    node: node
});
map.addOverlay(polyline);
// 绘制圆
var circle = new BMapGL.Circle(new BMapGL.Point(116.404, 39.915), 500, {
    strokeColor: 'blue',
    strokeWeight: 2,
    strokeOpacity: 0.5,
    nodeT: nodeT,
});
map.addOverlay(circle);

// 绘制镂空面
var polyHole = new BMapGL.Polygon([[
    new BMapGL.Point(116.35965, 39.92855),
    new BMapGL.Point(116.35391, 39.93740),
    new BMapGL.Point(116.34873, 39.92855),
    new BMapGL.Point(116.34696, 39.91527),
    new BMapGL.Point(116.38335, 39.90930),
    new BMapGL.Point(116.38121, 39.93461),
    new BMapGL.Point(116.37920, 39.92855),
    new BMapGL.Point(116.37518, 39.93674),
    new BMapGL.Point(116.36885, 39.92877)
    ],[
    new BMapGL.Point(116.35, 39.925),
    new BMapGL.Point(116.36, 39.925),
    new BMapGL.Point(116.36, 39.92),
    new BMapGL.Point(116.35, 39.92),
    new BMapGL.Point(116.35, 39.925)
    ],[
    new BMapGL.Point(116.365, 39.925),
    new BMapGL.Point(116.37, 39.925),
    new BMapGL.Point(116.37, 39.92),
    new BMapGL.Point(116.365, 39.92),
    new BMapGL.Point(116.365, 39.925)
    ]], {
        zIndex: 5,
        fillOpacity: 1,
        fillColor: 'pink',
        strokeColor: '#8055e3',
        strokeWeight: 5,
        strokeOpacity: 1
});
map.addOverlay(polyHole);

function openEdit() {
    polyline.enableEditing();
    polygon.enableEditing();
    circle.enableEditing();
    polyHole.enableEditing();
}
function closeEdit() {
    polygon.disableEditing();
    polyline.disableEditing();
    circle.disableEditing();
    polyHole.disableEditing();
}
</script>
```
