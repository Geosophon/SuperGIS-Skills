# webgl1_5

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/webgl1_5.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
	<style type="text/css">
		body, html,#allmap {width: 100%;height: 100%;overflow: hidden;margin:0;font-family:"微软雅黑";}
	</style>
    <script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
	<title>贝塞尔曲线</title>
</head>
<body>
	<div id="allmap"></div>
</body>
</html>
<script type="text/javascript">
	// 百度地图API功能
	var map = new BMapGL.Map("allmap");
	var point = new BMapGL.Point(113.504, 39.925);
    map.centerAndZoom(point, 8);
    map.enableScrollWheelZoom();
	
	var path = [
        new BMapGL.Point(116.399,39.910),
        new BMapGL.Point(113.399,39.910),
        new BMapGL.Point(110.399,39.910)
    ];
    var cp1 = new BMapGL.Point(115.399,40.910);
    var cp2 = new BMapGL.Point(114.399,38.910);
    var cp3 = new BMapGL.Point(112.399,38.910);
    var controlPoints = [
        [
            cp1,
            cp2
        ],
        [
            cp3
        ]
    ];
    var bc = new BMapGL.BezierCurve(path, controlPoints);
    map.addOverlay(bc);
    map.addOverlay(new BMapGL.Marker(cp1));
    map.addOverlay(new BMapGL.Marker(cp2));
    map.addOverlay(new BMapGL.Marker(cp3));
</script>
```
