# 路径长度

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/calcutation/path-length`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>点到线的距离和最近点</title>
    <link rel="stylesheet" href="https://a.amap.com/jsapi_demos/static/demo-center/css/demo-center.css" type="text/css">
    <style>

      html,body,#container{
        height: 100%
      }
    
</style>
      <!-- 重要，请到 https://console.amap.com 申请 JS API 的 key和密钥 -->
      <script> 
        window._AMapSecurityConfig = {
          securityJsCode: 'YOUR_SECURITY_CODE',
        }
      </script>
      
</head>
<body>
<div id="container"></div>
<script type="text/javascript" src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN"></script>
<script>

    //初始化地图对象，加载地图
    var map = new AMap.Map("container", {
        resizeEnable: true,
        zoom: 13
    });
   
    function pathLength(){ 
        var arr=new Array();//经纬度坐标数组 
        arr.push(new AMap.LngLat("116.368904","39.913423")); 
        arr.push(new AMap.LngLat("116.382122","39.901176")); 
        arr.push(new AMap.LngLat("116.387271","39.912501")); 
        arr.push(new AMap.LngLat("116.398258","39.904600")); 
        arr.push(new AMap.LngLat("116.427097","39.912500"));
        
        //定义折线对象
        polyline=new AMap.Polyline({
            path:arr,     //设置折线的节点数组
            strokeColor:"red",
            strokeOpacity:1,
            strokeWeight:3,
            strokeDasharray:[10,5]
        }); 
        
        polyline.setMap(map);//地图上添加折线 
        
        var distance = Math.round(AMap.GeometryUtil.distanceOfLine(arr));
        var text = new AMap.Text({
            position: new AMap.LngLat(116.427097,39.912500),
            text: '折线长' + distance + '米',
            offset: new AMap.Pixel(-20, -20)
        })
        map.add(text);
        map.setFitView();
    }

    pathLength();


</script>
</body>
</html>
```

