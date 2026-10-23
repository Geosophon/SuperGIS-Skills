# 2_5_7_drawBoundary

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_5_7_drawBoundary.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <script src="../data/hubei.js"></script>
</head>
<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [31.1572, 112.2363],
      zoom: 7,
      minZoom: 6,
      zoomControl: false,
      maxBounds: [[25,105],[40,120]]
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    readRegionGeoJson();

    //加载显示区域的边界
    function readRegionGeoJson() {
      var jhLine = L.geoJSON(hubei, {style: {color: "#6495ED",weight:8,fillColor:'',fillOpacity:0.00001}});
      jhLine.addTo(map);
      drawBoundary(hubei.geometry.coordinates);
    }

    //反选 添加外部边界
    function drawBoundary(blist) {
      /*画遮蔽层的相关方法
          *思路: 首先在中国地图最外画一圈，圈住理论上所有的中国领土，然后再将每个闭合区域合并进来，并全部连到西北角。
          *      这样就做出了一个经过多次西北角的闭合多边形*/
      //定义中国东南西北端点，作为第一层
      var pNW = { lat: 59.0, lng: 73.0 };
      var pNE = { lat: 59.0, lng: 136.0 };
      var pSE = { lat: 3.0, lng: 136.0 };
      var pSW = { lat: 3.0, lng: 73.0 };

      //向数组中添加一次闭合多边形，并将西北角再加一次作为之后画闭合区域的起点
      var pArray = [];
      pArray.push(pNW);
      pArray.push(pSW);
      pArray.push(pSE);
      pArray.push(pNE);
      pArray.push(pNW);

      //循环添加各闭合区域
      for (var i = 0; i < blist.length; i++) {
        var points = [];
        $.each(blist[i],function(k,v){
          points.push({lat:v[1],lng:v[0]});
        });
        //将闭合区域加到遮蔽层上，每次添加完后要再加一次西北角作为下次添加的起点和最后一次的终点
        pArray = pArray.concat(points);
        pArray.push(pArray[0]);
      }

      //添加遮蔽层
      var plyall = L.polygon(pArray, { color:'transparent',fillColor:'#C0C0C0',fillOpacity:0.9 }); //建立多边形覆盖物
      plyall.addTo(map);
    }
  }
</script>
</body>
</html>
```

