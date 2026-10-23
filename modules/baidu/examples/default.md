# default

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/default.htm`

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

    var cluster = null;
    // 添加聚合数据
    function addCluster() {
        if(cluster){
            return;
        }
        cluster = new Cluster.View(map);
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
