# 地图平滑变化

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-map-easeto.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<meta http-equiv="X-UA-Compatible" content="ie=edge">
	<title>地图平滑变化</title>
</head>
<script charset="utf-8" src="https://map.qq.com/api/gljs?v=1.exp&key=YOUR_TOKEN"></script>
<style type="text/css">
	html,
	body {
		height: 100%;
		margin: 0px;
		padding: 0px;
	}

	#container {
		width: 100%;
		height: 100%;
	}
	#set-EaseTo{
		position: absolute;
		z-index: 9999;
		left:20px;
		top:10px;
	}
</style>

<body>
<div id="container"></div>
<input type="button" id="set-EaseTo" onclick="easeTo()" value="easeTo">
<script>
	var center = new TMap.LatLng(39.907093, 116.396875);//设置中心点坐标
	//初始化地图
	var map = new TMap.Map("container", {
		center: center,
	  zoom:15,
	});
	function easeTo() {
		map.easeTo({zoom:17,rotation:90},{duration: 2000});//平滑缩放,旋转到指定级别
	}

</script>
</body>

</html>
```

