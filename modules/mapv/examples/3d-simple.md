# 3d-simple.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/mapv/examples/3d-simple.html`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
	<meta charset="UTF-8">
	<title></title>

	<style type="text/css">
		#canvas {
			border: 5px dotted red;
			width: 800px;
			height: 800px;
		}
	</style>
</head>

<body>

	<div id="canvas"></div>
	<!-- data -->
	<script type="text/javascript" src="data/3d-simple.js"></script>
	<!-- library -->
	<script type="text/javascript" src="js/three.min.js"></script>
	<script type="text/javascript" src="js/OrbitControls.js"></script>
	<script type="text/javascript" src="../build/mapv.3d.js"></script>
	<script type="text/javascript">
		var canvas = document.querySelector('#canvas');
		var map = new mapv.x(canvas, {
			center: {
				lng: 105.403119,
				lat: 38.028658
			},
			grid: {
				size: 1,
			}
		});
	</script>

</body>

</html>
```
