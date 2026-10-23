# sequenceLineLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/sequenceLineLayer.htm`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <title>LineLayer图层</title>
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
    var map = new BMapGL.Map('allmap', {
        displayOptions: {
            poi: false,
            poiText: false
        }
    });
    var point = new BMapGL.Point(116.51397, 39.73517);
    map.centerAndZoom(point, 11);
    map.enableScrollWheelZoom(true);
    var icon1 = '//mapopen-pub-jsapigl.bj.bcebos.com/svgmodel/Icon_road_red_arrow.png';
    var icon2 = '//mapopen-pub-jsapigl.bj.bcebos.com/svgmodel/Icon_road_blue_arrow.png';
    var icon3 = '//mapopen-pub-jsapigl.bj.bcebos.com/svgmodel/Icon_road_green_arrow.png';
    var upTwo = "//mapopen-pub-jsapigl.bj.bcebos.com/svgmodel/up-two.png"
    var lineLayer = null;
    // 添加图层
    function addLineLayer() {
        fetch("https://mapopen-pub-jsapigl.bj.bcebos.com/svgmodel/lineLayerData.json").then(res => {
            return res.json();
        }).then(testLineData => {
            if (!lineLayer) {
                lineLayer = new BMapGL.LineLayer({
                    enablePicked: true,
                    autoSelect: true,
                    pickWidth: 30,
                    pickHeight: 30,
                    opacity: 1,
                    selectedColor: 'blue', // 选中项颜色
                    style: {
                        sequence: true, // 是否采用间隔填充纹理，默认false
                        marginLength: 8, // 间隔距离，默认16，单位像素
                        borderColor: 'rgba(0,125,125,1)',
                        borderMask: true, // 是否受内部填充区域掩膜，默认true,如果存在borderWeight小于0，则自动切换false
                        borderWeight: 2, // 描边宽度，可以设置负值
                        strokeWeight: 6, // 描边线宽度，默认0
                        strokeLineJoin: 'miter',//描边线连接处类型, 可选'miter', 'round', 'bevel'
                        strokeLineCap: 'square',// 描边线端头类型，可选'round', 'butt', 'square'，默认round
                        // 填充纹理图片地址，默认是空。图片需要是竖向表达，在填充时会自动横向处理。
                        strokeTextureUrl: ['match', ['get', 'name'], 'demo1', upTwo, 'demo2', icon1, 'demo3', icon2, icon3],
                        strokeTextureWidth: ['match', ['get', 'name'], 'demo1', 32, 16],
                        strokeTextureHeight: ['match', ['get', 'name'], 'demo1', 64, 64],
                        strokeColor: ['case', ['boolean', ['feature-state', 'picked'], false], '#6704ff', ['match', ['get', 'name'], 'demo1', '#ce4848', 'demo2', 'red', 'demo3', '#666', '#6704ff']],
                        strokeOpacity: .5
                    }
                });
            }
            lineLayer.addEventListener('click', function (e) {
                if (e.value.dataIndex !== -1 && e.value.dataItem) {
                    this.updateState(e.value.dataIndex, { picked: true })
                }
            })
            map.addNormalLayer(lineLayer);
            lineLayer.setData(testLineData);
        })
    }
    // 移除图层
    function removeLineLayer() {
        map.removeNormalLayer(lineLayer);
        lineLayer = null;
    }
    addLineLayer();
</script>
```
