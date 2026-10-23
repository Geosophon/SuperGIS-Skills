# tms

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/tms.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8" />
    <title>加载TMS地图展示</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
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
    <script type="text/javascript"
        src="https://api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>

</head>

<body>
    <div id="container"></div>
    <script>
        var map = new BMapGL.Map('container'); // 创建Map实例
        map.centerAndZoom(new BMapGL.Point(116.404, 39.915), 8); // 初始化地图,设置中心点坐标和地图级别
        map.enableScrollWheelZoom(true); // 开启鼠标滚轮缩放
        
        // 定义XYZLayer图层
        var tms = new BMapGL.XYZLayer({
            tms: true,
            useThumbData: true, 
            minZoom: 7,
            maxZoom: 12,
            tileUrlTemplate: 'https://mapopen-pub-jsapigl.bj.bcebos.com/tms-bj/[z]/[x]/[y].png',
            extent: [12848196.067, 4784679.341, 13080063.094, 5021083.333] // "EPSG":3857 左下角坐标，右上角坐标
        });
        map.addTileLayer(tms);
    </script>
</body>

</html>
```
