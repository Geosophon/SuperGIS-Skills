# groundPointOverlay

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/groundPointOverlay.htm`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <title>GroundPointOverlay</title>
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
            padding: 6px;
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
        <li class="light btn" onclick="addGroundPoint()">添加地面点覆盖物</li>
        <li class="night btn" onclick="removeGroundPoint()">清除地面点覆盖物</li>
    </ul>
</body>

</html>
<script type="text/javascript">
    var map = new BMapGL.Map('allmap');
    var point = new BMapGL.Point(116.44726962485353, 39.90159846491159);
    map.centerAndZoom(point, 13);
    map.enableScrollWheelZoom(true);

    // GeoJSON解析
    var gParse = new BMapGL.GeoJSONParse({
        reference: 'GCJ02'
    });
    var groundPointsOverlay = []; // 存储地面覆盖物

    // 添加覆盖物
    function loadGroundPoint() {
        // 清空
        removeGroundPoint();
        groundPointsOverlay = [];

        fetch("//mapopen-pub-jsapigl.bj.bcebos.com/demo/demodata/pointLayerData.json").then(res => {
            return res.json();
        }).then(testPointData => {
            gParse.readFeaturesFromObject(testPointData, {
                isPoints: true
            }, function (data) {
                var _overlay = new BMapGL.GroundPoint(data.points, {
                    scale: 20,
                    rotation: data.properties.angle || 0,
                    anchor: new BMapGL.Size(0, 0),
                    offset: new BMapGL.Size(0, 0),
                    level: 18,
                    type: 'image',
                    size: new BMapGL.Size(15, 53),
                    url: 'https://mapopen-pub-jsapigl.bj.bcebos.com/demoimg/carpoint.png',
                    opacity: 1
                });
                _overlay.properties = data.properties;
                _overlay.on('click', function (e) {
                    console.log('click', e);
                });
                _overlay.on('mousemove', function (e) {
                    console.log('mousemove', e);
                    this.setScale(20*1.5);

                });
                _overlay.on('mouseout', function (e) {
                    console.log('mouseout', e);
                    this.setScale(20*1);

                });
                map.addOverlay(_overlay);
                // map.addOverlay(new BMapGL.Marker(data.points));
                groundPointsOverlay.push(_overlay);
            });
        });
    }
    loadGroundPoint();

    var obj = {
        _scale: 20
    };
    // 新增监听属性
    Object.defineProperty(obj, "scale", {
        set: function (x) {
            if(x !== this._scale){
                groundPointsOverlay.forEach(item=>{
                    item.setScale(x);
                });
            }
            this._scale = x;
        },
        get: function () {
            return this._scale;
        }
    }); 
    map.addEventListener('zoomend', function (e) {
        if(this.getZoom() > 16) {
            obj.scale = 20*0.1;
        }else if(this.getZoom() > 14){
            obj.scale = 20*0.3;
        }else{
            obj.scale = 20;
        }
    });
    
    // 移除地面点覆盖物
    function removeGroundPoint() {
        groundPointsOverlay.forEach(item=>{
            map.removeOverlay(item);

        });
    }
    // 添加地面点覆盖物
    function addGroundPoint(){
        groundPointsOverlay.forEach(item=>{
            map.addOverlay(item); 
        });
    }
</script>
```
