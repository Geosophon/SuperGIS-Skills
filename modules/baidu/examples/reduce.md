# reduce

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/reduce.htm`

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
        .cluster-item {
            display: flex;
            justify-content: center;
            flex-direction: column;
            align-items: center;
            font-size: 12px;
            padding: 6px 12px;
            box-sizing: border-box;
        }
        .clusterTitle {
            font-size: 14px;
        }
        .clusterCount,.clusterTitle {
            display: inline-flex;
            text-overflow: ellipsis;
            justify-content: center;
            justify-items: center;
            white-space: nowrap;
            overflow: hidden;
            width: 100%;
        }

        .icon{
            width: 20px;
            height: 20px;
        }

        .icon2{
            width: 18px;
            height: 17px;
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
    var map = new BMapGL.Map('allmap',{
        displayOptions: {
            building: false,
            poi: false
        }
    });
    var point = new BMapGL.Point(116.40400, 39.91000);
    map.centerAndZoom(point, 14.5);
    map.enableScrollWheelZoom(true);

    var icons = {
        '景点': 'https://mapopen-pub-jsapi.cdn.bcebos.com/static/img/place.png',
        '美食': 'https://mapopen-pub-jsapi.cdn.bcebos.com/static/img/food.png',
        '娱乐': 'https://mapopen-pub-jsapi.cdn.bcebos.com/static/img/play.png',
        '其他': 'https://mapopen-pub-jsapi.cdn.bcebos.com/static/img/other.png'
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
                [3, 14, Cluster.ClusterType.ATTR_REF, 'region'],
                [15, null, Cluster.ClusterType.DIS_PIXEL, 64]
            ],
            clusterDictionary: (type, key) => {
                var center = REGION2[key];
                if (center){
                    return {
                        point: center
                    };
                }
                return null;
            },
            clusterMap: (props) => {
                var data = {
                    '景点': 0,
                    '美食': 0,
                    '娱乐': 0,
                    '其他': 0
                }
                data[['景点','美食','娱乐','其他'][props.type - 1]]+=1;
                return data;
                
            },
            clusterReduce: (accumulated, props) =>{
                for(var key in props){
                    accumulated[key] += props[key];
                }
            },
            renderClusterStyle: {
                type: Cluster.ClusterRender.DOM,
                inject:(props)=>{
                    var reduces = props.reduces;
                    var size = Math.round(25 + Math.pow(props.pointCount / props.allCount, 1 / 8) * 80);
                    var reduce_text = '';
                    if(reduces){
                        for(var key in reduces){
                            reduce_text +=
                            '<img' + " src="+icons[key] + " class=" + (key === "其他"?"icon2":"icon") + ' />'
                            + reduces[key];
                        }
                        if(reduce_text.length > 0){
                            size = 12 * Math.max((reduce_text).length , 2) + 20;
                        }
                    }
                    var content = '<span class="clusterCount">'+ reduce_text +'</span>';
                    var text =  props.belongValue ? '<span class="clusterTitle">' + props.belongValue + '</span>' : '';
                    text += content;
                    
                    var div = document.createElement('div');
                    div.className = 'cluster-item';
                    div.innerHTML = text;
                    div.style.color = '#ffffff';
                    div.style.textAlign = 'center';
                    div.style.border = 'solid 1px rgba(8,60,156,1)';
                    div.style.borderRadius = size + 'px';
                    div.style.backgroundColor = 'rgba(8,60,156,.8)';
                    div.style.boxShadow = '0px 0px 5px rgba(0,0,0,0.8)';
                    div.style.cursor = 'pointer';
                    return div;
                }
            },
            renderSingleStyle:{
                type: Cluster.ClusterRender.WEBGL,
                style:{
                    width: 16,
                    height: 16,
                    icon: ['match',['get','type'],
                            1,icons['景点'],
                            2,icons['美食'],
                            3,icons['娱乐'],
                            icons['其他']
                        ]
                }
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
        cluster.setData(POIS2);
    }
    // 移除聚合数据
    function removeCluster() {
        cluster && cluster.destroy();
        cluster = null;
    }
    addCluster();
</script>
```
