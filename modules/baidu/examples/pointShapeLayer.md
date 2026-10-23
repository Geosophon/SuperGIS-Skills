# pointShapeLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/pointShapeLayer.htm`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <title>PointShape图层</title>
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
    var point = new BMapGL.Point(116.41400, 39.91500);
    map.centerAndZoom(point, 13);
    map.enableScrollWheelZoom(true);
    var pointLayer = null;

    // 添加图层
    function addPointLayer(){
        fetch("//mapopen-pub-jsapigl.bj.bcebos.com/demo/demodata/pointLayerData.json").then(res => {
            return res.json();
        }).then(testPointData => {
            if (!pointLayer) {
                pointLayer = new BMapGL.PointShapeLayer({
                    zIndex: 6,
                    enablePicked: true,
                    pickWidth: 30,
                    pickHeight: 30,
                    opacity: 1,
                    selectedColor: 'blue', // 选中项颜色
                    isFlat: true,
                    isTop: true,
                    style: {
                        opacity : .5,
                        size: 32,
                        anchor: 0,
                        color: ['match', ['get', 'shapeType'], 2, 'red', 0, 'blue', 5,'orange','green'],
                        rotation: ['get','angle'],
                        shapeType:['get','shapeType'] // 新图形需求请填写工单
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
    function removePointLayer(){
        map.removeNormalLayer(pointLayer);
    }
</script>
```
