# indoor3_0

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/indoor3_0.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=yes" />
    <link href="//api.map.baidu.com/library/IndoorMap/1.0/src/indoor.min.css?v=1.0.1 " rel="stylesheet" type="text/css">
    <style type="text/css">
        html, body {
            width: 100%;
            height: 100%;
            margin: 0;
            padding: 0;
            font-family:"微软雅黑";
            overflow: hidden;
        }
        #map {
            width: 100%;
            height: 500px;
        }
        p {
            margin-left:5px;
            font-size:14px;
        }
    </style>
    <script type="text/javascript" src="//api.map.baidu.com/api?v=3.0&ak=YOUR_TOKEN "></script>
    <script type="text/javascript" src="//api.map.baidu.com/library/IndoorMap/1.0/src/indoor.min.js?v=1.0.1 "></script>
    <title>显示/隐藏底图</title>
</head>
<body>
<div id="map"></div>
<div id="r-result">
    <input type="button" onclick="showBaseMap();" value="显示室内图底图" />
    <input type="button" onclick="hideBaseMap();" value="隐藏室内图底图" />
    <input type="button" onclick="map.enableDragging();" value="允许拖拽底图" />
    <input type="button" onclick="map.disableDragging();" value="禁止拖拽底图" />
</div>
</body>
</html>
<script type="text/javascript">
    // 百度地图API功能
    var map = new BMap.Map("map");

    // 创建Map实例
    map.centerAndZoom(new BMap.Point(116.340739,40.03592), 19);  // 初始化地图,设置中心点坐标和地图级别
    map.enableScrollWheelZoom(true); // 开启鼠标滚轮缩放

    var indoorManager = new BMapLib.IndoorManager(map);
    // 显示室内图底图
    function showBaseMap() {
        indoorManager.showBaseMap();
    }
    // 隐藏室内图底图
    function hideBaseMap() {
        indoorManager.hideBaseMap();
    }
</script>
```
