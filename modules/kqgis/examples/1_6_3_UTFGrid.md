# 1_6_3_UTFGrid

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_6_3_UTFGrid.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include=""
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <script src="../js/demo_setting.js"></script>
    <link rel="stylesheet" href="../css/example.css"/>
    <script src="../data/china.js"></script>

    <style>
        html, body {
            height: 100%;
            margin: 0px;
        }

        #map {
            width: 100%;
            height: 100%;
        }

        .info {
            right: 70px;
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
    </style>

</head>
<body onload="onload()">

<div id="map"></div>
<script type="text/javascript">

    function onload() {
        // 天地图矢量图层
        let vec = L.tileLayer('http://t{s}.tianditu.com/DataServer?T=vec_w&X={x}&Y={y}&L={z}&tk={key}', {
            key: "4e24b7fcda0189ad1cda9167dcac5126",
            subdomains: [0, 1, 2, 3, 4, 5, 6, 7],
            maxZoom: 18,
        });

        // 天地图注记图层
        let cva = L.tileLayer('http://t{s}.tianditu.com/DataServer?T=cva_w&X={x}&Y={y}&L={z}&tk={key}', {
            key: "4e24b7fcda0189ad1cda9167dcac5126",
            subdomains: [0, 1, 2, 3, 4, 5, 6, 7],
            maxZoom: 18,
        });

        // 属性瓦片图层
        let utfGrid = L.kqmap.mapping.utfGrid('../data/ecoregions/{z}/{x}/{y}.json', {
            useJsonP: false,
        });

        // 监听mouseover事件
        utfGrid.on('mouseover', function (e) {
            info.update(e.data);
        });

        // 创建信息展示控件
        let info = L.control();

        info.onAdd = function (map) {
            this._div = L.DomUtil.create('div', 'info');
            this.update();
            return this._div;
        };

        info.update = function (data) {
            if (data) {
                this._div.innerHTML = '<h4>中国行政区信息:</h4>' + (data ?
                    "NAME:        " + data.NAME + '<br />' +
                    "CODE:        " + data.CODE + '<br />' +
                    "NAME_ENG:        " + data.NAME_ENG + '<br />' +
                    "NAME_PY:     " + data.NAME_PY
                    : '无效数据');
            } else {
                this._div.innerHTML = '<h4>中国行政区信息:</h4> 悬停在行政区查看信息';
            }
        };

        let map = L.map('map', {
            maxZoom: 7
        }).setView([30, 114], 5)
            .addLayer(vec)
            .addLayer(cva)
            .addLayer(utfGrid);

        info.addTo(map);


        function getColor(size) {
            return size > 5000 ? '#EE1289' :
                size > 2500  ? '#EE3B3B' :
                    size > 2000  ? '#EE3B3B' :
                        size > 1500  ? '#EEA2AD' :
                            size > 1000  ? '#EECBAD' :
                                size > 500   ? '#EED5D2' :
                                    size > 100   ? '#EEE8CD' :
                                        '#F0F0F0';
        }

        function style(feature) {
            return {
                weight: 2,
                opacity: 1,
                color: 'white',
                dashArray: '3',
                fillOpacity: 0.7,
                fillColor: getColor(feature.properties.size)
            };
        }

        function highlightFeature(e) {
            var layer = e.target;

            layer.setStyle({
                weight: 5,
                color: '#666',
                dashArray: '',
                fillOpacity: 0.7
            });

            if (!L.Browser.ie && !L.Browser.opera && !L.Browser.edge) {
                layer.bringToFront();
            }

        }

        var geojson;

        function resetHighlight(e) {
            geojson.resetStyle(e.target);
        }

        function zoomToFeature(e) {
            map.fitBounds(e.target.getBounds());
        }

        function onEachFeature(feature, layer) {
            layer.on({
                mouseover: highlightFeature,
                mouseout: resetHighlight,
                click: zoomToFeature
            });
        }

        geojson = L.geoJson(china, {
            style: style,
            onEachFeature: onEachFeature
        }).addTo(map);

    }

</script>
</body>
</html>
```

