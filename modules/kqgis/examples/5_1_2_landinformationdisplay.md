# 5_1_2_landinformationdisplay

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_1_2_landinformationdisplay.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,leaflet.heatmap"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>

    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>

    <style>
        .info {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            background: white;
            background: rgba(255, 255, 255, 0.8);
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            border-radius: 5px;
        }

        .info h4 {
            margin: 0 0 5px;
            color: #777;
        }

        .legend {
            text-align: left;
            line-height: 18px;
            color: #555;
        }

        .legend i {
            width: 18px;
            height: 18px;
            float: left;
            margin-right: 8px;
            opacity: 0.7;
        }

        .legend br {
            clear: both;
        }

    </style>
</head>
<body onload="onload()">
<div id="map"></div>
<script type="text/javascript">

    var map, layergroup;

    function onload() {
        // 初始化地图
        var map = L.map('map', {
            center: [22.37, 114.14],
            zoom: 11,
            zoomControl: false,
        });

        // // 添加谷歌矢量图层
        // L.kqmap.mapping.googleTileLayer({
        //     layerType: "vec",
        // }).addTo(map);

        // 添加天地图 矢量图层
        L.kqmap.mapping.tiandituTileLayer({
            layerType: "vec",
        }).addTo(map);

        let china_data = [];
        china_data.push({name: '北京', value: Math.round(Math.random() * 1000)});

        // 每个地区的值的 json 数组
        // 数组元素是 {name: 'Islands', value: 806.98} 的形式,
        // 其中 name 是和 geoJson 数据中的地区属性 name 进行匹配
        let xiang_gang_data = [
            {name: '中西区', value: 20057.34},
            {name: '湾仔区', value: 15477.48},
            {name: '东区', value: 31686.1},
            {name: '南区', value: 6992.6},
            {name: '油尖旺区', value: 44045.49},
            {name: '深水埗区', value: 40689.64},
            {name: '九龙城区', value: 37659.78},
            {name: '黄大仙区', value: 45180.97},
            {name: '观塘区', value: 55204.26},
            {name: '葵青区', value: 21900.9},
            {name: '荃湾区', value: 4918.26},
            {name: '屯门区', value: 5881.84},
            {name: '元朗区', value: 4178.01},
            {name: '北区', value: 2227.92},
            {name: '大埔区', value: 2180.98},
            {name: '沙田区', value: 9172.94},
            {name: '西贡区', value: 3368},
            {name: '离岛区', value: 806.98},
        ];

        // 值的等级的数组
        // 数组元素是整数, 类似 0 100 200 的形式
        // 用于指示色阶的范围, 值从小到大排列, 显示效果: 0-10  10-20
        let value_grades = [0, 1000, 2000, 4000, 6000, 10000, 30000, 60000];

        // 色阶
        // 数组元素是表示颜色的字符串, 类似 '#FD8D3C' '#E31A1C' 的形式
        // 用于显示色阶的图例
        let color_levels = [
            '#FFEDA0',
            '#FED976',
            '#FEB24C',
            '#FD8D3C',
            '#FC4E2A',
            '#E31A1C',
            '#BD0026',
            '#800026',
        ];

        $.get('../data/HK.json', function (area_data) {
            let chart = L.kqmap.overlay.chartDistribution({
                isTooltipInfo: true,                  // 通过 Tooltip 方式显示图层的信息显示
                title: '香港人口密度分布',             // title

                // geoJson 数据对象
                // geoJson 数据中的地区属性需要有 name 属性来表示地区名,
                // 用来匹配用户传入的地区的数值
                geoJsonObj: area_data,
                valueDataArray: xiang_gang_data,    // 各个区域的值的数组
                valueGrades: value_grades,          // 值的等级
                colorLevels: color_levels,          // 色阶
            });

            chart.addTo(map);
            L.control.layers({}, {人口分布图: chart}).addTo(map).setPosition("topleft");
        })
    }

</script>

</body>
</html>
```

