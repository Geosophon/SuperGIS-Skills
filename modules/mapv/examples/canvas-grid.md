# canvas-grid.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/mapv/examples/canvas-grid.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="UTF-8">
	<title></title>

    <style type="text/css">
        html, body {
            width: 100%;
            height: 100%;
            margin: 0;
            padding: 0;
            overflow: hidden;
        }

        #canvas {
        }
    </style>
</head>
<body>

    <canvas id="canvas"></canvas>

    <script type="text/javascript" src="../build/mapv.js"></script>

    <script type="text/javascript">

        var canvas = document.querySelector('#canvas');

        canvas.width = document.body.offsetWidth;
        canvas.height = document.body.offsetHeight;

        var ctx = canvas.getContext('2d');

        mapv.canvasResolutionScale(ctx);

        var data = [];

        var randomCount = parseInt(canvas.width * canvas.height / 2000);

        while (randomCount--) {
            data.push({
                geometry: {
                    type: 'Point',
                    coordinates: [ctx.canvas.width * Math.random(), ctx.canvas.height * Math.random()]
                },
                count: Math.random() * 50
            });
        }

        var options = {
            fillStyle: 'rgba(55, 50, 250, 0.3)',
            shadowColor: 'rgba(55, 50, 250, 0.3)',
            globalCompositeOperation: 'lighter',
            lineWidth: 0.5,
            shadowBlur: 2,
            max: 50,
            gradient: {
                0: 'lightblue',
                1: 'blue'
            },
            offset: {
                x: 20,
                y: 20
            },
            draw: 'grid'
        }

        var dataSet = new mapv.DataSet(data);
        mapv.canvasDrawGrid.draw(ctx, dataSet, options);

        var options = {
            fillStyle: 'rgba(255, 250, 50, 0.8)',
            shadowColor: 'rgba(255, 250, 50, 0.8)',
            shadowBlur: 10,
            size: 2,
            draw: 'simple'
        }

        mapv.canvasDrawSimple.draw(ctx, dataSet, options);

    </script>
	
</body>
</html>
```
