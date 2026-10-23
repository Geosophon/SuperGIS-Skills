# patternFillLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/patternFillLayer.htm`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <title>FillLayer图层</title>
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
    <script src="https://mapv.baidu.com/gl/examples/static/common.js"></script>

</head>

<body>
    <div id="allmap"></div>
    <ul class="btn-wrap" style="z-index: 99;">
        <li class="light btn" onclick="addFillLayer()">添加图层</li>
        <li class="night btn" onclick="removeFillLayer()">清除图层</li>
    </ul>
</body>

</html>
<script type="text/javascript">
    var map = new BMapGL.Map('allmap');
    var point = new BMapGL.Point(116.41400, 39.91500);
    map.centerAndZoom(point, 10);
    map.enableScrollWheelZoom(true);
    map.setMapStyleV2({ styleJson: snowStyle });
    var img = "//mapopen-pub-jsapigl.bj.bcebos.com/svgmodel/fill_pattern.png"
    var fillLayer = null;
    // 添加图层
    function addFillLayer() {
        fetch("https://mapopen-pub-jsapigl.bj.bcebos.com/svgmodel/fillLayerData.json").then(res => {
            return res.json();
        }).then(testFillData => {
            if (!fillLayer) {
                fillLayer = new BMapGL.FillLayer({
                    crs: 'GCJ02',
                    enablePicked: true,
                    autoSelect: true,
                    pickWidth: 30,
                    pickHeight: 30,
                    border: true,
                    style: {
                        pattern: true,
                        patternUrl: img,
                        patternMapping: ['match', ['get', 'name'], '海淀区', '4, 132, 120, 120', '朝阳区', '132, 4, 120, 120', '通州区', '132, 4, 120, 120', '丰台区', '4, 4, 120, 120', '房山区', '4, 4, 120, 120', '132, 132, 120, 120'],
                        patternScale: .2,
                        patternOffset: '0, 0',
                        fillColor: ['case', ['boolean', ['feature-state', 'picked'], false], 'red', 'orange'],
                        fillOpacity: .3,
                        strokeWeight: 1,
                        strokeColor: 'blue',
                    }
                });

                fillLayer.addEventListener('click', function (e) {
                    if (e.value.dataIndex !== -1 && e.value.dataItem) {
                        console.log('click', e.value.dataItem);
                        // 使用样式配置，实现单选或多选效果
                        // this.updateState(e.value.dataIndex, { picked: true }, true)
                    }
                })

                fillLayer.addEventListener('mousemove', function (e) {
                    if (e.value.dataIndex !== -1 && e.value.dataItem) {
                        console.log('mousemove', e.value.dataItem);
                    }
                })
            }
            map.addNormalLayer(fillLayer);
            fillLayer.setData(testFillData);
        })
    }
    // 移除图层
    function removeFillLayer() {
        map.removeNormalLayer(fillLayer);
        fillLayer = null;
    }
    addFillLayer();
</script>
```
