# lineLayerMuti

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/lineLayerMuti.htm`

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
      <script>
        window.BMAP_AUTHENTIC_KEY = 'YOUR_TOKEN';
    </script>
    <script type="text/javascript"
        src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <script src="//mapv.baidu.com/gl/examples/static/common.js"></script>

    <title>LineLayer图层</title>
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
    var map = new BMapGL.Map('allmap',{
        displayOptions: {
            poiText: false,
            building: false,
        }
    });
    var point = new BMapGL.Point(116.41400, 39.91500);
    map.centerAndZoom(point, 10);
    map.enableScrollWheelZoom(true);
    map.setMapStyleV2({ styleJson: darkStyle });

    var lineLayer = null;
    var distances = {
        0: 5000,
        1: 10000,
        2: 15000,
        3: 15000,
        4: 15000
    }
    // 添加图层
    
    function addLineLayer() {
        fetch("https://mapopen-pub-jsapigl.bj.bcebos.com/svgmodel/mutiLineLayerData.json").then(res => {
            return res.json();
        }).then(testLineData => {
            if (!lineLayer) {
                lineLayer = new BMapGL.LineLayer({
                    zIndex: 6,
                    enablePicked: true,
                    pickWidth: 30,
                    pickHeight: 30,
                    opacity: 1,
                    selectedColor: 'blue', // 选中项颜色
                    style: {
                        // 暂不支持按属性设置，输入参数是第几条线，输出是距离线起点的长度单位为米
                        // traceControl: (index) => {
                        //     var result = [];
                        //     index.forEach(element => {
                        //         result.push(distances[element] || 0);
                        //     });
                        //     return result;
                        // },
                        traceColor: [200, 200, 200],
                        traceDisappear: false, // 设置是否消失
                        linksLine: true,
                        strokeColorControl: (index, link) => {
                            return ['#a9f49e', '#3faf7c', 'pink', '#3faf7c'][link % 4];
                        },
                        sequence: true, 
                        marginLength: 32, 
                        borderColor: 'green',
                        borderMask: false,
                        borderWeight: 2, 
                        strokeWeight: 6, 
                        strokeLineJoin: 'miter',
                        strokeLineCap: 'round',
                        strokeTextureUrl: 'https://mapopen-pub-jsapigl.bj.bcebos.com/demo/img/img2.png',
                        strokeTextureWidth: 32,
                        strokeTextureHeight: 64
                    }
                });
            }
            lineLayer.addEventListener('click', function (e) {
                if (e.value.dataIndex !== -1 && e.value.dataItem) {
                    console.log(e.value.dataItem);
                }
                else {
                    console.log('未选中');
                }
            });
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
