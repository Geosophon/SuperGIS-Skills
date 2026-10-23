# 绘制几何图形

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbs.qq.com/javascript_gl/sample/sample-tool-draw.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>绘制几何图形</title>
</head>
<script charset="utf-8" src="https://map.qq.com/api/gljs?libraries=tools&v=1.exp&key=YOUR_TOKEN"></script>
<style type="text/css">
    html,
    body {
        height: 100%;
        margin: 0px;
        padding: 0px;
    }

    #container {
        width: 100%;
        height: 80%;
    }

	#toolControl {
		position: absolute;
		top: 10px;
		left: 0px;
		right: 0px;
		margin: auto;
		width: 168px;
		z-index: 1001;
	}
	.toolItem {
		width: 30px;
		height: 30px;
		float: left;
		margin: 1px;
		padding: 4px;
		border-radius: 3px;
		background-size: 30px 30px;
		background-position: 4px 4px;
		background-repeat: no-repeat;
		box-shadow: 0 1px 2px 0 #E4E7EF;
		background-color: #ffffff;
		border: 1px solid #ffffff;
	}
	.toolItem:hover {
		border-color: #789CFF;
	}
	.active {
		border-color: #D5DFF2;
		background-color: #D5DFF2;
	}

	#marker {
		background-image: url('./img/marker_editor.png');
	}
	#polyline {
		background-image: url('./img/polyline.png');
	}
	#polygon {
		background-image: url('./img/polygon.png');
	}
	#circle {
		background-image: url('./img/circle.png');
	}
</style>

<body onload="initMap()">
	<div id="container"></div>
	<div id="toolControl">
		<div class="toolItem active" id="marker" title="点标记"></div>
		<div class="toolItem" id="polyline" title="折线"></div>
		<div class="toolItem" id="polygon" title="多边形"></div>
		<div class="toolItem" id="circle" title="圆形"></div>
	</div>
	<div>
		绘制：鼠标左键点击及移动即可绘制图形<br/>
		结束绘制：鼠标左键双击即可结束绘制折线、多边形、多边形会自动闭合；圆形单击即可结束<br/>
		中断：绘制过程中按下esc键可中断该过程
	</div>
	<script type="text/javascript">
		var map, editor, activeType = 'marker';

		// 切换激活图层
		document.getElementById('toolControl').addEventListener('click', (e) => {
			let id = e.target.id;
			if (id !== 'toolControl') {
				document.getElementById(activeType).className = "toolItem";
				document.getElementById(id).className = "toolItem active";
				activeType = id;

				editor.setActiveOverlay(id);
			}
		});

        function initMap() {
            // 初始化地图
            map = new TMap.Map("container", {
                zoom: 12, // 设置地图缩放级别
                center: new TMap.LatLng(39.984104, 116.307503) // 设置地图中心点坐标
			});
			
			// 初始化几何图形及编辑器
			editor = new TMap.tools.GeometryEditor({
				map, // 编辑器绑定的地图对象
				overlayList: [ // 可编辑图层
					{
						overlay: new TMap.MultiMarker({
							map
						}),
						id: 'marker'
					},
					{
						overlay: new TMap.MultiPolyline({
							map
						}),
						id: 'polyline'
					},
					{
						overlay: new TMap.MultiPolygon({
							map
						}),
						id: 'polygon'
					},
					{
						overlay: new TMap.MultiCircle({
							map
						}),
						id: 'circle'
					}
				],
				actionMode: TMap.tools.constants.EDITOR_ACTION.DRAW, // 编辑器的工作模式
				activeOverlayId: 'marker', // 激活图层
				snappable: true // 开启吸附
			});

			// 监听绘制结束事件，获取绘制几何图形
			editor.on('draw_complete', (geometry) => { 
				console.log(geometry);
			});
		}
    </script>
</body>

</html>
```

