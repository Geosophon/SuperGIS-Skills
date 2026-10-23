# webgl-pano2

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/webgl-pano2.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
	<style type="text/css">
		body, html{width: 100%;height: 100%;margin:0;font-family:"微软雅黑";}
		#panorama {width:100%; height: 500px;}
		#result {width:100%;font-size:12px;}
	</style>
	<script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
	<title>获取指定的全景图</title>
</head>
<body>
	<div id="panorama"></div>
	<div id="result">
		<button id="setPanoramaByLocation">按经纬度展示全景</button><button id="setPanoramaById">按全景Id展示全景</button>
	</div>
</body>
</html>
<script type="text/javascript"> 
	var map = new BMapGL.Map('panorama');
	map.centerAndZoom(new BMapGL.Point(120.305456, 31.570037), 12);
	map.addTileLayer(new BMapGL.PanoramaCoverageLayer());

	var panorama = new BMapGL.Panorama('panorama'); 
	panorama.setPov({heading: -40, pitch: 6});
	document.getElementById("setPanoramaByLocation").onclick = function(){ 
		panorama.setPosition(new BMapGL.Point(120.320032, 31.589666)); //根据经纬度坐标展示全景图		
	};
	document.getElementById("setPanoramaById").onclick = function(){ 
		panorama.setId('0100010000130501122416015Z1');//根据全景id展示全景图
	};
</script>
```
