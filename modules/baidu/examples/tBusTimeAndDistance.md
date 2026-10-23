# tBusTimeAndDistance

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://lbsyun.baidu.com/jsdemo/demo/tBusTimeAndDistance.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script type="text/javascript" src="//api.map.baidu.com/api?type=webgl&v=1.0&ak=YOUR_TOKEN"></script>
	<script src="https://code.bdstatic.com/npm/jquery@1.12.4/dist/jquery.min.js"></script>
    <title>公交换乘的时间和距离</title>
    <style>
        html,body{
            width: 100%;
            height: 100%;
            padding: 0;
            margin: 0;
        }
        #container{
            width: 100%;
            height: 100%
        }
        #result{
            position: fixed;
            top: 10px;
            width: 600px;
            height: 30px;
            padding: 7px;
            background: #fff;
            box-shadow: 0 2px 6px 0 rgba(27, 142, 236, 0.5);
            border-radius: 7px;
            z-index: 99;
            line-height: 30px;
            display: none;
        }
    </style>
</head>
<body>
    <div id='container'></div>
    <div id='result'></div>
    <script>
        var map = new BMapGL.Map('container');
        map.centerAndZoom(new BMapGL.Point(116.404, 39.915), 12);
        var output = '从上地到西单坐公交需要：';
        var transit = new BMapGL.TransitRoute(map,{
            renderOptions: {map: map},
            onSearchComplete: function(results){
                if (transit.getStatus() != BMAP_STATUS_SUCCESS){
                    return ;
                }
                var plan = results.getPlan(0);
                output += '总时长：' + plan.getDuration(true) + '&nbsp;&nbsp;&nbsp;&nbsp;';  //获取时间
                output += '总路程：' + plan.getDistance(true);  //获取距离
                $('#result').css('display','block');
                $('#result').html(output);
            },
        });
        var start=new BMapGL.Point(116.404844,39.911836);
        var end=new BMapGL.Point(116.308102,40.056057);
	    transit.search(start, end);
    </script>
</body>
</html>
```
