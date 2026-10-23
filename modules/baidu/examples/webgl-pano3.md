# webgl-pano3

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/webgl-pano3.htm`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
	<style type="text/css">
		body, html,#allmap {width: 100%;height: 100%;margin:0;font-family:"微软雅黑";}
		#panorama {width:100%; height: 500px; overflow: hidden;}
		#svInfoText {width:100%;font-size:14px;}
	</style>
	<script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
	<title>获取全景数据</title>
</head>
<body>
	<div id="panorama"></div>
	<div id="svInfoText"></div>
</body>
</html>
<script type="text/javascript">
	var panorama = new BMapGL.Panorama('panorama');
	panorama.setPosition(new BMapGL.Point(120.31, 31.58));
	var panoramaService = new BMapGL.PanoramaService();
	panoramaService.getPanoramaByLocation(new BMapGL.Point(120.31, 31.58), function(data){
		var panoramaInfo="";
		if (data == null) {
				console.log('no data');
				return;
			}
		panoramaInfo +='全景id为：'+data.id+'\n';
		panoramaInfo +='<br/>全景路段名为：'+data.description+'\n';
		panoramaInfo +='<br/>坐标为：'+data.position.lng+':'+data.position.lat+'\n';
		document.getElementById('svInfoText').innerHTML= panoramaInfo;
	});
</script>
```
