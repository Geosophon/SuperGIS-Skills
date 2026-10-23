# mvtLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/mvtLayer.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="utf-8">
    <title>加载MVT展示</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no">
    <meta http-equiv="X-UA-Compatible" content="IE=Edge">
    <style>
        body,
        html,
        #container {
            overflow: hidden;
            width: 100%;
            height: 100%;
            margin: 0;
            font-family: "微软雅黑";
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
            cursor: pointer;
        }
    </style>
    <!--引入已定义的darkStyle个性化样式-->
    <script src="https://mapv.baidu.com/gl/examples/static/common.js"></script>
    <!--引入地图sdk-->
    <!--  -->
    <script src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
</head>

<body>
    <div id="container"></div>
    <ul class="btn-wrap" style="z-index: 99;">
        <li class="add btn" onclick="addLayer()">增加图层</li>
        <li class="remove btn" onclick="removeLayer()">移除图层</li>
    </ul>
</body>

</html>
<script>
    var map = new BMapGL.Map('container'); // 创建Map实例
    map.centerAndZoom(new BMapGL.Point(116.404, 40.195), 9); // 初始化地图,设置中心点坐标和地图级别
    map.setMapStyleV2({ styleJson: darkStyle });
    map.enableScrollWheelZoom(true); // 开启鼠标滚轮缩放

    // 确认瓦片地址
    var ak = 'YOUR_TOKEN';
    var mapId = '4b7f8e00dcec4fcda39b639ea27c51f6';
    var mode = 1;
    var tileUrl = 
    'https://api.map.baidu.com/region_lite/v1/region/huitu/encryption/mvt?ak='+ak+'&mapId='+mapId+'&x=[x]&y=[y]&z=[z]&tileSize=256&mode='+mode ;
    // 定义MVTayer图层
    var layer = new BMapGL.MVTLayer({
        encrypt: true,
        idProperty: 'region_id',
        spanLevel: -1,
        noCollision: false, // 图层文字碰撞
        style: {
            point: {
                type: 'point',
                maxZoom: 12,
                painter: {
                    name: ['get', 'name'],
                    fontSize: 32,
                    symbolPath: 9,
                    symbolFillColor: ['case', ['boolean', ['feature-state', 'hover'], false], 'orange', 'red']
                }
            },
            fill: {
                type: 'polygon',
                painter: {
                    fillColor: ['case', ['boolean', ['feature-state', 'hover'], false], 'blue', '#f5f975'],
                    fillOpacity: 0.3,
                    strokeWeight: 2,
                    strokeOpacity: 0.6,
                    strokeColor: 'rgb(141,33,33)'
                }
            }
        },
        minZoom: 9,
        maxZoom: 17,
        tileUrlTemplate: tileUrl
    });
    
    // 定义事件
    layer.addEventListener('onmousemove', function (e) {
        layer.updateState(e.value, {
            hover: true
        }, false);
    });
    layer.addEventListener('onmouseout', function (e) {
        layer.clearState();
    });

    // 初始化添加图层
    addLayer();

    function addLayer() {
        map.addTileLayer(layer);
    }

    function removeLayer() {
        map.removeTileLayer(layer);
    }
</script>
```
