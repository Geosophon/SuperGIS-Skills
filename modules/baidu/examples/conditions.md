# conditions

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/conditions.htm`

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

        .cluster-marker {
            position: absolute;
            left: 0;
            top: 0;
            width: auto;
            height: 22px;
            color: #555;
            font-size: 12px;
            white-space: nowrap;
            border: 1px solid #8e8e8e;
            border-radius: 5px 5px 5px 0;
            background-color: #fffeef;
        }

        .cluster-marker::before {
            content: '';
            display: block;
            position: absolute;
            left: 13px;
            bottom: -13px;
            width: 0;
            height: 0;
            border: solid rgba(0, 0, 0, 0);
            border-top-color: #8e8e8e;
            border-width: 6px;
        }

        .cluster-marker::after {
            content: '';
            display: block;
            position: absolute;
            left: 13px;
            bottom: -12px;
            width: 0;
            height: 0;
            border: solid rgba(0, 0, 0, 0);
            border-width: 6px;
            border-top-color: #fffeef;
        }

        .cluster-marker span {
            display: inline-block;
            vertical-align: middle;
            padding: 3px 5px;
            height: 16px;
            line-height: 16px;
        }

        .cluster-marker-title {
            border-radius: 5px 0 0 0;
        }

        .cluster-marker-body {
            color: #fff;
            border-radius: 0 4px 4px 0;
            background-color: #dc3912;
        }

        .cluster-marker-body-content {
            min-width: 26px;
            text-align: center;
            color: #dc3912;
            background-color: #fffeef;
            border-radius: 4px 4px 4px 0;
        }

        .cluster-marker-body .bg0 {
            background-color: #dc3912;
        }

        .cluster-marker-body .bg1 {
            background-color: #36c;
        }

        .cluster-marker-body .bg2 {
            background-color: #909;
        }

        .cluster-marker-body .bg3 {
            background-color: #d47;
        }
    </style>
    <script type="text/javascript"
        src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
    <script src="//unpkg.com/@bmapgl-plugin/cluster"></script>
    <script src="//mapopen-pub-jsapi.cdn.bcebos.com/static/js/bjpoi.js"></script>
    <title>Cluster聚合能力</title>
</head>

<body>
    <div id="allmap"></div>
    <ul class="btn-wrap" style="z-index: 99;">
        <li class="light btn" onclick="addCluster()">添加聚合</li>
        <li class="night btn" onclick="removeCluster()">清除聚合</li>
    </ul>
</body>

</html>
<script type="text/javascript">
    var map = new BMapGL.Map('allmap');
    var point = new BMapGL.Point(116.41400, 39.91500);
    map.centerAndZoom(point, 12);
    map.enableScrollWheelZoom(true);

    var indexs = ['province', 'city', 'area'];
    function getHTMLDOM(context) {
        var index = context.belongKey ?? 'other'; // 聚合的条件
        var text = context.belongValue;
        var count = context.pointCount || 1; // 聚合中点的总数
        var i = indexs.indexOf(index);

        count === 1 && (i = 3);
        i < 0 && (i = 3);

        var div = document.createElement('div');
        div.className = 'cluster-marker';
        var content = '';
        if (context.isCluster && text) {
            if(context.type === Cluster.ClusterType.GEO_FENCE){
                text = REGION[text].name;
            }
            content += '<span class="cluster-marker-title">' + text + '</span>';
            content += `<span class="cluster-marker-body bg${i}">` + count + '</span>';
        }
        if (context.isCluster && !text) {
            content += `<span class="cluster-marker-body-content">` + count + '</span>';
        }
        if (!context.isCluster) {
            content += '<span class="cluster-marker-title">' + context.name + '</span>';
        }

        div.innerHTML = content;
        return div;
    }
    var cluster = null;
    // 添加聚合数据
    function addCluster() {
        if (cluster) {
            return;
        }
        cluster = new Cluster.View(map, {
            clusterMinPoints: 2,
            clusterMaxZoom: 18,
            updateRealTime: true,
            fitViewOnClick: true,
            clusterType: [
                [3, 10, Cluster.ClusterType.GEO_FENCE, [11001, 11002]],
                [11, 11, Cluster.ClusterType.ATTR_REF, 'city'],
                [12, 12, Cluster.ClusterType.ATTR_REF, ['city', 'area']],
                [13, null, Cluster.ClusterType.DIS_PIXEL, 64]
            ],
            clusterDictionary: (type, key) => {
                if (type === Cluster.ClusterType.GEO_FENCE) {
                    var properties = REGION[key];
                    if (properties && properties.center) {
                        return {
                            point: properties.center,
                            region: properties.fence
                        };
                    }
                } else if (type === Cluster.ClusterType.ATTR_REF) {
                    var properties = DISTRICT[key];
                    if (properties && properties.center) {
                        return {
                            point: properties.center,
                        };
                    }
                }
                return null;
            },
            renderClusterStyle: {
                type: Cluster.ClusterRender.DOM,
                style: {
                    anchors: [0, 1],
                    offsetX: -20,
                    offsetY: -9.5
                },
                inject: getHTMLDOM
            },
            renderSingleStyle: {
                type: Cluster.ClusterRender.DOM,
                style: {
                    anchors: [0, 1],
                    offsetX: -20,
                    offsetY: -9.5
                },
                inject: getHTMLDOM
            }
        });
        cluster.on(Cluster.ClusterEvent.CLICK, (e) => {
            console.log('ClusterEvent.CLICK', e);
        });
        cluster.on(Cluster.ClusterEvent.MOUSE_OVER, (e) => {
            console.log('ClusterEvent.MOUSEOVER', e);
        });
        cluster.on(Cluster.ClusterEvent.MOUSE_OUT, (e) => {
            console.log('ClusterEvent.MOUSEOUT', e);
        });
        var points = Cluster.pointTransformer(POIS, function (data) {
            return {
                point: [data.location.lng, data.location.lat],
                properties: {
                    name: data.name,
                    address: data.address,
                    province: data.province,
                    city: data.city,
                    area: data.area
                }
            }
        });
        cluster.setData(points);
    }
    // 移除聚合数据
    function removeCluster() {
        cluster && cluster.destroy();
        cluster = null;
    }
    addCluster();
</script>
```
