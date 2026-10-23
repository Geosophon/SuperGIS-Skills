# pointIconLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/pointIconLayer.htm`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <style type="text/css">
        body,
        html {
            width: 100%;
            height: 100%;
            margin: 0;
        }

        #allmap {
            height: 100%;
            width: 100%;
        }

        ul li {
            list-style: none;
        }

        .btn-wrap {
            z-index: 999;
            position: fixed;
            bottom: 3.5rem;
            margin-left: 3rem;
            padding: 1rem 1rem;
            border-radius: .25rem;
            background-color: #fff;
            box-shadow: 0 2px 6px 0 rgba(27, 142, 236, 0.5);
        }

        .btn {
            width: 75px;
            height: 30px;
            float: left;
            background-color: #fff;
            color: rgba(27, 142, 236, 1);
            font-size: 14px;
            border: 1px solid rgba(27, 142, 236, 1);
            border-radius: 5px;
            margin: 0 5px;
            text-align: center;
            line-height: 30px;
        }

        .btn:hover {
            background-color: rgba(27, 142, 236, 0.8);
            color: #fff;
        }
    </style>
    <script type="text/javascript"
        src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <title>PointIcon图层</title>
</head>

<body>
    <div id="allmap"></div>
    <ul class="btn-wrap" style="z-index: 99;">
        <li class="light btn" onclick="addPointLayer()">添加图层</li>
        <li class="night btn" onclick="removePointLayer()">清除图层</li>
    </ul>
</body>

</html>
<script type="text/javascript">
    var map = new BMapGL.Map('allmap');
    var point = new BMapGL.Point(116.375, 39.904);
    map.centerAndZoom(point, 14);
    map.enableScrollWheelZoom(true);

    function getTextureCanvas(s, p) {
        var canvas = document.createElement('canvas');
        canvas.width = 200;
        canvas.height = 50;
        var ctx = canvas.getContext('2d');
        var radius = 20;
        ctx.beginPath();
        ctx.moveTo(radius, 0);
        ctx.lineTo(canvas.width - radius, 0);
        ctx.arcTo(canvas.width, 0, canvas.width, radius, radius);
        ctx.lineTo(canvas.width, canvas.height - radius);
        ctx.arcTo(canvas.width, canvas.height, canvas.width - radius, canvas.height, radius);
        ctx.lineTo(0, canvas.height);
        ctx.lineTo(0, 0);
        ctx.closePath();
        ctx.clip();

        ctx.fillStyle = '#0097bd';
        if(p.shapeType === 4){
            ctx.fillStyle = '#1b8eec';

        }else if(p.shapeType >=5){
            ctx.fillStyle = '#8aaae4';

        }
        ctx.strokeStyle = 'rgba(255,255,255,.2)';
        ctx.lineWidth = 4;
        ctx.lineCap = 'square';
        ctx.fill();
        ctx.stroke();

        ctx.beginPath();
        ctx.moveTo(4, 0);
        ctx.lineTo(4, canvas.height);
        ctx.strokeStyle = '#ffc107';
        ctx.lineWidth = 8;
        ctx.stroke();
        ctx.fillStyle = 'white';
        ctx.font = '24px serif';
        if (p && p.name) {
            var str = 'TEST ' + p.name;

        } else {
            var str = '百度地图技术支持';

        }
        var w = ctx.measureText(str);
        ctx.fillText(str, (200 - w.width) / 2, 32);
        return canvas;
    }

    var pointLayer = null;
    // 添加图层
    function addPointLayer() {
        fetch("//mapopen-pub-jsapigl.bj.bcebos.com/demo/demodata/pointLayerData.json").then(res => {
            return res.json();
        }).then(testPointData => {
            if (!pointLayer) {
                pointLayer = new BMapGL.PointIconLayer({
                    zIndex: 6,
                    isTop: true,
                    enablePicked: true,
                    pickWidth: 30,
                    pickHeight: 30,
                    opacity: 1,
                    isFlat: true,
                    isFixed: true,
                    style: {
                        opacity: 1,
                        // icon:'./images/bus.png',
                        // sizes: [100, 300],
                        iconObj: function (style, properties) { return { canvas: getTextureCanvas(style, properties) } },
                        sizes: [200, 50],
                        scale: 3,
                        rotation: ['get', 'angle'],
                    }
                });
                pointLayer.addEventListener('click', function (e) {
                    if (e.value.dataIndex !== -1 && e.value.dataItem) {
                        console.log(e.value.dataItem);
                    }
                    else {
                        console.log('未选中');
                    }
                });
            }
            map.addNormalLayer(pointLayer);
            pointLayer.setData(testPointData);
        });
    }
    addPointLayer();
    // 移除图层
    function removePointLayer() {
        map.removeNormalLayer(pointLayer);
    }
    map.setMapStyleV2({ styleJson: [
        {
    "featureType": "land",
    "elementType": "geometry",
    "stylers": {
        "fillTexture": "china"
    }
}
    ]});
</script>
```
