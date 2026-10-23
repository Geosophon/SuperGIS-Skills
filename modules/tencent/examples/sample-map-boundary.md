# boundary

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-map-boundary.html`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
	<title>boundary</title>
	<meta charset='utf-8'>
	<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
	<style>
		* {
			padding: 0px;
			margin: 0px;
		}

		#mapContainer {
			width: 100vw;
			height: 100vh;
        }
        input{
            position: absolute;
            left: 30px;
            top: 30px;
            z-index: 9999;
        }
	</style>
</head>

<body>

	<div id='mapContainer'></div>
    <input id="btn" type="button" value="点击设置boundary">


	<script charset="utf-8" src="https://jsapi_v3.sparta.html5.qq.com/api/gljs?v=1.exp&key=YOUR_TOKEN"></script>
	<script>
		window.onload = init;

		var map, polygon;

		function init() {
			let sw = new TMap.LatLng(39.744154,116.124115);
			let ne = new TMap.LatLng(40.104336,116.691284);
			let boundary = new TMap.LatLngBounds(sw, ne);

			map = new TMap.Map('mapContainer', {
				zoom: 6,
				center: new TMap.LatLng(39.919216,116.328735)
			});

			polygon = new TMap.MultiPolygon({
				map,
				geometries: [{
					paths: [
						boundary.getSouthWest(),
						boundary.getSouthEast(),
						boundary.getNorthEast(),
						boundary.getNorthWest()
					]
				}]
			});

            let btn = document.getElementById('btn');
            btn.addEventListener('click', () => {
                map.setBoundary(boundary);
            },false);
		}
	</script>
</body>

</html>
```

