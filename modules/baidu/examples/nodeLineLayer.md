# nodeLineLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/nodeLineLayer.htm`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <title>NodeLine图层</title>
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
        <li class="light btn" onclick="addLineLayer()">添加图层</li>
        <li class="night btn" onclick="removeLineLayer()">清除图层</li>
    </ul>
</body>

</html>
<script type="text/javascript">
    var map = new BMapGL.Map('allmap');
    var point = new BMapGL.Point(115, 30);
    map.centerAndZoom(point, 7);
    map.enableScrollWheelZoom(true);

    var icon1 = '//mapopen-pub-jsapigl.bj.bcebos.com/svgmodel/Icon_road_red_arrow.png';
    
    var lineLayer = null;
    // 添加图层
    function addLineLayer() {
        fetch("//mapopen-pub-jsapigl.bj.bcebos.com/demo/demodata/lineDirectData.json").then(res => {
            return res.json();
        }).then(testLineData => {
            if (!lineLayer) {
                lineLayer = new BMapGL.LineLayer({
                    enablePicked: true,
                    pickWidth: 30,
                    pickHeight: 30,
                    opacity: 1,
                    selectedColor: 'red', // 选中项颜色
                    minZoom: 6,
                    nodeShow: true,
                    nodeMask: true,
                    linkLine: true,
                    nodeStrict: true,
                    nodeMinZoom: 6,
                    nodeMiddleShow: true,
                    nodeBreakpoint: true,
                    style: {
                        strokeColor: 'red',
                        strokeWeight: 6,
                        strokeLineJoin: 'miter',
                        strokeLineCap: 'butt',
                        strokeStyle: ['match', ['get', 'name'], 'demo3', 'dashed','solid'],
                        borderColor: 'rgba(0,0,0,0)',
                        borderWeight: 1,
                        strokeTextureUrl: ['match', ['get', 'name'], 'demo1', icon1, ''],
                        strokeTextureWidth: ['match', ['get', 'name'], 'demo1', 16, 16],
                        strokeTextureHeight: ['match', ['get', 'name'], 'demo1', 64, 64],
                        shapeType: ['match', ['get', 'line_node_type'], 1, 2, 5],
                        color: ['match', ['get', 'line_node_type'], 3, 'blue', 'red'],
                        size: 20,
                        rotation: ['get', 'rotation'],
                        anchor: 2,
                        visibility: ['match', ['get', 'line_node_type'], 4, false, true],
                    }
                });
                lineLayer.addEventListener('click', function (e) {
                    if (e.value.dataIndex !== -1 && e.value.dataItem) {
                        console.log(e.value.dataItem);
                    }
                    else {
                        console.log('未选中');
                    }
                });
            }
            map.addNormalLayer(lineLayer);
            lineLayer.setData(testLineData);
        })
    }
    // 移除图层
    function removeLineLayer() {
        map.removeNormalLayer(lineLayer);
    }
    addLineLayer();
</script>
```
