# 3_6_6_timeline

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_6_6_timeline.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <script>
            window.lib_path = '../libs/kqwebclient/leaflet/3rd_libs';
        </script>
        <link rel="stylesheet" href="../libs/layui/css/layui.css" />

        <script type="text/javascript" include="timeline" src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
        <script src="../js/demo_setting.js"></script>
        <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
        <link rel="stylesheet" href="../css/demo.css" />

        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
        <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>

        <style>
            #maptools {
                position: absolute;
                width: 100%;
                bottom: 0px;
                font-size: 12px;
                z-index: 99999;
                margin: 100px auto;
                display: flex;
            }
            #timeline {
                height: unset;
            }
        </style>
    </head>
    <body onload="onload()">
        <div id="map"></div>
        <div id="maptools">
            <div id="timelinebox">
                <div id="namePanel">
                    <label id="name">当前图层名：</label>
                    <label id="nameValue">影像2020</label>
                </div>
                <div id="timelinePanel">
                    <div id="timelinebuttons">
                        <label id="jg">间隔：</label>
                        <input id="timeinput" type="text" />
                        <label id="m">秒</label>
                        <div id="play">
                            <div id="solid-play" class="solid-start"></div>
                        </div>
                    </div>
                    <div id="prev">
                        <div class="leftbtn"></div>
                    </div>
                    <div id="timeline">
                        <ul id="dates">
                            <li>
                                <a href="">影像2020</a>
                            </li>
                            <li>
                                <a href="">影像2021</a>
                            </li>
                            <li>
                                <a href="">影像2022</a>
                            </li>
                        </ul>
                    </div>
                    <div id="next">
                        <div class="rightbtn"></div>
                    </div>
                </div>
            </div>
        </div>
        <script type="text/javascript">
            function onload() {
                // 设置resolutions
                var res = [];
                for (var i = 0; i < 18; i++) {
                    res.push(156543.03392828687 / Math.pow(2, i));
                }

                // 初始化地图
                map = L.map('map', {
                    zoomControl: false,
                    center: [24.58, 101.65],
                    zoom: 6,
                    crs: new L.Proj.CRS('EPSG:3857', {
                        origin: [-20037508.3427892, 20037508.3427892],
                        resolutions: res,
                        bounds: L.bounds([-20037508.3427892, -20037508.3427892], [20037508.3427892, 20037508.3427892])
                    })
                });

                layergroup = L.layerGroup();
                layergroup.addTo(map);

                L.kqmap.mapping.tiandituTileLayer({ layerType: 'img' }).addTo(map);
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'cia' }).addTo(map);

                var yunnan4490Url = service_ip + '/KQGis/rest/services/yunnan_image4490/MapServer/WMS';

                var yunnan2020 = L.kqmap.mapping.wmsLayer(yunnan4490Url, {
                    layers: [3],
                    transparent: true
                });
                var yunnan2021 = L.kqmap.mapping.wmsLayer(yunnan4490Url, {
                    layers: [2],
                    transparent: true
                });
                var yunnan2022 = L.kqmap.mapping.wmsLayer(yunnan4490Url, {
                    layers: [1],
                    transparent: true
                });

                $('#timeline').timelinr({
                    //autoPlay: 'true',
                    timeinput: '#timeinput',
                    playButton: '#play',
                    containerDiv: '#timeline',
                    datesDiv: '#dates',
                    prevButton: '#prev',
                    nextButton: '#next'
                });

                $('#dates a').click((e) => {
                    $('#nameValue').text(e.target.innerHTML);
                    if (e.target.innerHTML === '影像2020') {
                        yunnan2020.addTo(map);
                        yunnan2021.remove();
                        yunnan2022.remove();
                    }
                    if (e.target.innerHTML === '影像2021') {
                        yunnan2020.remove();
                        yunnan2021.addTo(map);
                        yunnan2022.remove();
                    }
                    if (e.target.innerHTML === '影像2022') {
                        yunnan2020.remove();
                        yunnan2021.remove();
                        yunnan2022.addTo(map);
                    }
                });
            }
        </script>
    </body>
</html>
```

