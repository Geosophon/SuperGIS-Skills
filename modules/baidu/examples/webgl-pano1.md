# webgl-pano1

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/webgl-pano1.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
	<style type="text/css">
		body, html {width: 100%;height: 100%;margin:0;font-family:"微软雅黑";}
		#allmap{width:100%;height:500px;}
		p{margin-left:5px; font-size:14px;}
	</style>
	<script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
	<title>叠加全景图层</title>
</head>
<body>
	<div id="allmap"></div>
	<p>全景图层用于展示全景覆盖的城市范围</p>
</body>
</html>
<script type="text/javascript">
	var map = new BMapGL.Map('allmap');
	map.centerAndZoom(new BMapGL.Point(120.305456, 31.570037),10);
	// 覆盖区域图层测试
	map.addTileLayer(new BMapGL.PanoramaCoverageLayer());
</script>
```
