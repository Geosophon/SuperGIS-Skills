# 2_4_10_realtimeline

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_4_10_realtimeline.html`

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
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <style>
        #maptools {
            margin: 8px 7px;
            position: absolute;
            left: 0px;
            top: 0px;
            font-size: 12px;
            z-index: 99999;
        }

        #maptools .k-button {
            width: 80px;
            box-shadow: 2px 2px 2px #888888;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>
<div id="maptools">
    <button id="removebtn">Remove</button>
</div>
<script>

  function onload() {
    //  添加图层
    var map = L.map("map", {
      center: [34.543, 104.397],
      zoom: 5,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    // 点图标
    var Icon = L.icon({
      iconUrl: '../images/bike.png',
      iconSize: [25, 40],
      iconAnchor: [12.5, 40],
    });

    // 模拟数据
    var mockData = [
      [39.904, 116.408], [36.663, 117.009], [32.048, 118.769], [31.213, 121.445],
      [30.319, 120.165], [26.071, 119.303], [23.108, 113.265], [25.051, 102.702],
      [30.67, 104.071], [36.068, 103.751], [34.285, 108.969], [30.573, 114.279]
    ];
    // 模拟指针
    var index = 0;
    // 间隔时间(传的interval要一样)
    var interval = 1000;
    // 实时添加的全程线数据(初始一定为空数组)
    var realtimeLine = [];

    var realtimePolyline = L.kqmap.realtimePolyline();

    // init()
    // 参数： source(func)
    // 参数： options(obj) -- interval间隔时间
    realtimePolyline.init(function () {
            // 模拟点数据
            let source = mockData[index];

            // 动态画线draw() options中为可传参数，其他参数为必传参数
            // 参数：source(arr)--实时得到的点数据
            // 参数：realtimeLine(arr)--全程线数据
            // 参数：options(obj)--color画线颜色,icon(运动过程中icon),interval
            // 参数：map
            realtimePolyline.draw(source, realtimeLine, {
                color: 'yellowgreen',
                icon: Icon,
                interval
            }, map);

      index++;

      if (index === mockData.length) {
        let timer = this._timer;
        // 停止stop() options中为可传参数，其他参数为必传参数
        // 参数：timer 定时器
        // 参数：realtimeLine(arr)--全程线数据
        // 参数：options(obj)--icon(终点icon),interval
        // 参数：map
        // 定时器
        realtimePolyline.stop(timer, realtimeLine, {
          icon: Icon,
          interval,
        }, map);
      }
    }, {
      interval
    });


    var Icon1 = L.icon({
      iconUrl: '../images/animationpoint/unique.png',
      shadowUrl: '../images/animationpoint/unique-shadow.png',
      iconSize:     [33, 44],  // size of the icon
      shadowSize:   [38, 25],  // size of the shadow
      iconAnchor:   [17, 44],  // point of the icon which will correspond to marker's location
      shadowAnchor: [6, 25],   // the same for the shadow
      popupAnchor:  [0, -46],  // point from which the popup should open relative to the iconAnchor
    });
    var mockData1 = [
      [30.573, 114.279], [34.758, 113.641], [34.285, 108.969],
      [29.581, 106.549], [28.197, 112.967], [23.108, 113.265]
    ];
    var index1 = 0;
    var interval1 = 500;
    var realtimeLine1 = [];
    var realtimePolyline1 = L.kqmap.realtimePolyline();

    realtimePolyline1.init(function () {
      let source = mockData1[index1];

      realtimePolyline1.draw(source, realtimeLine1, {
        color: 'red',
        icon: Icon1,
        interval: interval1
      }, map);

      index1++;

      if (index1 === mockData1.length) {
        let timer = this._timer;

        realtimePolyline1.stop(timer, realtimeLine1, {
          icon: Icon1,
          interval: interval1,
        }, map)
      }
    }, {
      interval: interval1
    })

      $("#removebtn").kendoButton().data('kendoButton');
      $("#removebtn").on("click", function () {
        console.log("stop btn click")
          realtimePolyline.remove();
          realtimePolyline1.remove();
      });
  }

</script>

</body>
</html>
```

