# 4_6_3_poisearch

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_6_3_poisearch.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <script>
            window.lib_path = '../libs/kqwebclient/leaflet/3rd_libs';
        </script>
        <script type="text/javascript" include="leaflet.easybutton,fontawesome,turf" src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
        <script src="../js/kqcloud.api.js"></script>
        <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
        <link rel="stylesheet" href="../css/demo.css" />
        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
        <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
        <script src="../js/terraformer.js"></script>
        <script src="../js/terraformer-wkt-parser.min.js"></script>
        <link rel="stylesheet" href="../libs/layui/css/layui.css" />
        <script type="text/javascript" src="../libs/layui/layui.all.js"></script>
        <style>
            #results {
                position: absolute;
                width: 320px;
                height: 520px;
                float: left;
                margin-top: 2px;
                margin-left: 20px;
                background: #fff;
                z-index: 999;
                color: #484545;
                border: 1px solid #c7c1c1;
            }

            li {
                border-bottom: 1px solid #d6d2d2;
                padding: 10px;
                cursor: pointer;
            }

            li:hover {
                background: rgba(230, 228, 228, 0.4);
            }

            .icon {
                line-height: 36px;
            }

            .info {
                font-size: 12px;
                margin-top: 2px;
                color: #999;
                font-family: Tahoma;
            }

            .marker-icon {
                width: 25px;
                height: 25px;
                display: block;
                position: relative;
                border-radius: 10px 15px 0;
                transform: rotate(45deg);
                border: 1px solid #ffffff;
                color: #fff;
                font-size: 16px;
            }

            .li-leftrow-before {
                top: 0px;
                left: 5px;
                background-color: #556ff1;
            }

            .li-leftrow-after {
                top: 0px;
                left: 5px;
                background-color: red;
            }

            .marker-click-before {
                background-color: #556ff1;
                left: -15px;
                top: -15px;
            }

            .marker-click-after {
                background-color: red;
                left: -15px;
                top: -15px;
            }

            .address {
                position: absolute;
                color: #fff;
                font-size: 16px;
                width: 24px;
                text-align: center;
            }

            .address-right {
                top: -4px;
                left: 6px;
            }

            .address-right-number {
                top: -13px;
                left: -14px;
            }

            .leaflet-div-icon {
                background: unset;
                border: none;
            }

            #list {
                overflow-y: auto;
                height: 483px;
                max-height: 483px;
            }

            #demo {
                height: 30px;
                width: 320px;
                background-color: #d2e2de;
            }

            .layui-laypage {
                height: 30px;
                margin: 0px 0;
                float: right;
            }

            .layui-laypage a,
            .layui-laypage span {
                background-color: #d2e2de;
            }

            #content {
                position: absolute;
                width: 360px;
                float: left;
                padding: 4px;
                margin-top: 2px;
                margin-left: 20px;
                background: #fff;
                z-index: 999;
                color: #484545;
                border: 1px solid #c7c1c1;
            }

            .labeltxt {
                width: 75px;
                display: inline-block;
                text-align: right;
                margin-right: 5px;
            }

            #key {
                background-color: #e0dce2;
                height: 28px;
                width: 240px;
                text-indent: 5px;
                border: none;
                outline: none;
            }

            .mark {
                margin-top: 5px;
                margin-bottom: 5px;
                float: left;
                width: 100%;
            }

            .mark img {
                float: left;
                margin-top: 10px;
            }

            .mark ul {
                width: calc(100% - 80px);
                float: right;
            }

            .mark li {
                padding: 4px 8px;
                display: inline-block;
                margin: 4px 4px;
                float: left;
                border-radius: 6px;
                border: 1px solid #3f7087;
            }

            .mark li:hover {
                cursor: pointer;
                background: rgba(165, 160, 160, 0.2);
            }

            .liSelected {
                background: rgba(165, 160, 160, 0.2);
            }

            .label {
                text-align: right;
                vertical-align: middle;
                float: left;
                font-size: 12px;
                line-height: 0;
                padding: 10px 2px 10px 0;
                box-sizing: border-box;
                width: 45px;
                margin-top: 10px;
            }

            .k-button {
                padding: 2px 1px;
            }

            .back {
                margin: 5px 15px;
                color: #556ff1;
                border-bottom: 1px solid;
            }

            .ambitus {
                background: #556ff1;
                color: #fff;
                border: none;
                height: 24px;
                margin-right: 10px;
                padding: 0px 2px;
            }
            .markdowm_list {
                position: absolute;
                top: 30px;
                left: 0px;
                width: 368px;
                background: #fff;
                display: none;
            }
        </style>
    </head>

    <body onload="onload()">
        <div id="map"></div>
        <div id="notification"></div>
        <div id="content">
            <div>
                <span class="labeltxt">关键字搜索</span>
                <input id="key" type="text" value="" />
                <button id="search">搜索</button>
            </div>
            <div>
                <div class="mark">
                    <img src="../images/热门.png" /><label class="label">热门：</label>
                    <ul>
                        <li onclick="typeSelect('餐饮服务')">餐饮服务</li>
                        <li onclick="typeSelect('住宿服务')">住宿服务</li>
                        <li onclick="typeSelect('购物服务')">购物服务</li>
                        <li onclick="typeSelect('风景名胜')">风景名胜</li>
                        <li onclick="typeSelect('商务住宅')">商务住宅</li>
                        <li onclick="typeSelect('生活服务')">生活服务</li>
                        <li onclick="typeSelect('体育休闲服务')">体育休闲服务</li>
                    </ul>
                </div>
                <div class="mark">
                    <img src="../images/行业.png" /><label class="label">行业：</label>
                    <ul>
                        <li onclick="typeSelect('交通设施服务')">交通设施服务</li>
                        <li onclick="typeSelect('医疗保健服务')">医疗保健服务</li>
                        <li onclick="typeSelect('金融保险服务')">金融保险服务</li>
                        <li onclick="typeSelect('科教文化服务')">科教文化服务</li>
                        <li onclick="typeSelect('汽车服务')">汽车服务</li>
                        <li onclick="typeSelect('汽车维修')">汽车维修</li>
                        <li onclick="typeSelect('汽车销售')">汽车销售</li>
                        <li onclick="typeSelect('摩托车服务')">摩托车服务</li>
                    </ul>
                </div>
                <div class="mark">
                    <img src="../images/组织.png" /><label class="label">组织：</label>
                    <ul>
                        <li onclick="typeSelect('公司企业')">公司企业</li>
                        <li onclick="typeSelect('政府机构及社会团体')">政府机构及社会团体</li>
                        <li onclick="typeSelect('事件活动')">事件活动</li>
                    </ul>
                </div>
                <div class="mark">
                    <img src="../images/标志.png" /><label class="label">标志：</label>
                    <ul>
                        <li onclick="typeSelect('地名地址信息')">地名地址信息</li>
                        <li onclick="typeSelect('室内设施')">室内设施</li>
                        <li onclick="typeSelect('道路附属设施')">道路附属设施</li>
                        <li onclick="typeSelect('通行设施')">通行设施</li>
                        <li onclick="typeSelect('公共设施')">公共设施</li>
                    </ul>
                </div>
            </div>
        </div>
        <div id="results" style="display: none">
            <div class="back" onclick="goBack()"><i class="layui-icon layui-icon-return" style="font-size: 24px"></i></div>
            <ul id="list"></ul>
            <div id="demo"></div>
        </div>
    </body>
    <script>
        var map, notification;
        var markers = [];
        var total = 0;
        var lastMarker = null;
        var lastLi = null;
        function onload() {
            // 初始化地图
            map = L.map('map', {
                center: [39.7284109997679, 116.32706500044947],
                zoom: 11,
                zoomControl: false,
                crs: L.CRS.TianDiTu_WGS84CRS
            });
            layergroup = L.layerGroup();
            layergroup.addTo(map);
            // // 添加天地图中文矢量注记
            L.kqmap.mapping.tiandituTileLayer({ layerType: 'vec', isDegree: true }).addTo(layergroup);
            L.kqmap.mapping.tiandituTileLayer({ layerType: 'cva', isDegree: true }).addTo(layergroup);

            notification = $('#notification')
                .kendoNotification({
                    position: {
                        pinned: true,
                        bottom: 12,
                        right: 12
                    },
                    autoHideAfter: 2000,
                    stacking: 'up',
                    templates: [
                        {
                            type: 'error',
                            template: `<div>#= message #</div>`
                        }
                    ]
                })
                .data('kendoNotification');
            initMarkword();
        }

        // 关键字搜索
        $('#search').kendoButton({
            click: function () {
                init();
                const params = {
                    serviceid: kqcloud.dlbmId,
                    keyword: $('#key').val(),
                    querytype: 'default_'
                };
                kqcloud
                    .apiGetPOISearch(params)
                    .done(function (data) {
                        if (data && data.code === 200) {
                            total = data.content.count;
                            layui.laypage.render({
                                elem: 'demo',
                                count: total,
                                groups: 3,
                                layout: ['page'],
                                jump: function (obj, first) {
                                    if (!first) {
                                        $('#list').empty();
                                        markers.forEach(function (mark) {
                                            map.removeLayer(mark.obj);
                                        });
                                        changeNum(obj);
                                    }
                                }
                            });
                            var results = data.content.data;
                            setData(results);
                        } else {
                            notification.show({ message: '关键字搜索' }, 'error');
                        }
                    })
                    .fail(function (err) {
                        console.log(error);
                        notification.show({ message: '关键字搜索' }, 'error');
                    });
            }
        });

        // markdown提示词
        function initMarkword() {
            var wrap = document.getElementById('content');
            var list_wrap = document.createElement('ul');
            list_wrap.className = 'markdowm_list';
            wrap.appendChild(list_wrap);
            $('#key').on('input', function (value) {
                console.log(value);
                markWord($('#key').val(), list_wrap);
            });
        }

        function createMarkwordElem(lists, list_wrap) {
            $('.markdowm_list').show().html('');
            for (var i = 0; i < lists.length; i++) {
                var searchKey = lists[i]['location'] + lists[i]['poiname'];
                var item = document.createElement('li');
                item.className = 'item';
                item.innerHTML = searchKey;
                list_wrap.appendChild(item);
            }
            $('.markdowm_list .item').click(function () {
                $('.markdowm_list').hide();
                $('#key').val($(this).text());
                $('#search').trigger('click');
            });
        }

        function markWord(searchKey, list_wrap) {
            const params = {
                serviceid: kqcloud.dlbmId,
                keyword: searchKey
            };
            kqcloud
                .apiGetMarkWord(params)
                .done(function (data) {
                    if (data && data.code === 200) {
                        createMarkwordElem(data.content, list_wrap);
                    } else {
                        notification.show({ message: '联想词搜索' }, 'error');
                    }
                })
                .fail(function (err) {
                    console.log(error);
                    notification.show({ message: '联想词搜索' }, 'error');
                });
        }
        // 结果处理
        function setData(results) {
            $('#content').css('display', 'none');
            $('#results').css('display', 'block');
            for (var i = 0; i < results.length; i++) {
                var row =
                    "<div class='layui-row'><div class='layui-col-xs2 icon'><span id='li-" +
                    i +
                    "' class='marker-icon li-leftrow-before'></span><span class='address address-right'>" +
                    [i + 1] +
                    "</span></div><div class='layui-col-xs10'><p>" +
                    results[i].name +
                    "</p><p class='info'>地址：" +
                    results[i].formatedAddress +
                    '</p></div></div>';
                $('#list').append('<li index=' + i + '>' + row + '</li>');
                var json = Terraformer.WKT.parse(results[i].location); // wkt转成geojson格式
                if (json.type === 'Point') {
                    var flip = turf.flip(json);
                    const markerIcon = L.divIcon({
                        assName: 'my-icon',
                        iconAnchor: [0, -10],
                        html: `<span class="marker-icon marker-click-before"></span></i><span class="address address-right-number">${i + 1}</span>`
                    });

                    const marker = L.marker(flip.coordinates, { index: i, icon: markerIcon })
                        .addTo(map)
                        .bindPopup(
                            "<div style='font-size: 14px;'>" +
                                results[i].name +
                                "</div><div><button class='ambitus' onclick='searchRadius()'>搜周边</button>：<input type='number' min='0' value='500' id='radius' style='height: 20px;width: 65px; margin-right: 5px;' />米</div>"
                        )
                        .on('click', function (e) {
                            if (lastMarker) {
                                const markerIcon = L.divIcon({
                                    className: 'my-icon',
                                    iconAnchor: [0, -10],
                                    html: `<span class="marker-icon marker-click-before"></span><span class="address address-right-number">${lastMarker.options.index + 1}</span>`
                                });
                                lastMarker.setIcon(markerIcon);
                            }

                            if (lastLi) {
                                lastLi.removeClass('li-leftrow-after').addClass('li-leftrow-before');
                            }

                            const index = marker.options.index + 1;
                            const Icon = L.divIcon({
                                iconAnchor: [0, -10],
                                html: `<span class="marker-icon marker-click-after"></span><span class="address address-right-number">${index}</span>`
                            });
                            marker.setIcon(Icon);
                            map.setView(marker.getLatLng());
                            lastMarker = marker;
                            $('#li-' + marker.options.index)
                                .removeClass('li-leftrow-before')
                                .addClass('li-leftrow-after');
                            lastLi = $('#li-' + marker.options.index);
                        });
                    markers.push({ obj: marker, index: i });
                } else {
                    const center = turf.center(json);
                    const flip = turf.flip(center);
                    const marker = L.marker(flip.coordinates)
                        .addTo(map)
                        .bindTooltip(
                            "<div style='font-size: 14px;'>" +
                                results[i].name +
                                "</div><div><button class='ambitus' onclick='searchRadius()'>搜周边</button>：<input type='number' min='0' value='500' id='radius' style='height: 20px;width: 65px; margin-right: 5px;' />米</div>"
                        );
                    markers.push({ obj: marker, index: i });
                }
            }
            $('#list li').on('click', function () {
                const num = $(this).index(); // 获取当前li元素下标
                if (lastMarker) {
                    const markerIcon = L.divIcon({
                        iconAnchor: [0, -10],
                        html: `<span class="marker-icon marker-click-before"></span><span class="address address-right-number">${lastMarker.options.index + 1}</span>`
                    });
                    lastMarker.setIcon(markerIcon);
                }
                if (lastLi) {
                    lastLi.removeClass('li-leftrow-after').addClass('li-leftrow-before');
                }
                $('#li-' + num)
                    .removeClass('li-leftrow-before')
                    .addClass('li-leftrow-after');
                lastLi = $('#li-' + num);

                const marker = markers[num].obj;
                const Icon = L.divIcon({
                    iconAnchor: [0, -10],
                    html: `<span class="marker-icon marker-click-after"></span><span class="address address-right-number">${num + 1}</span>`
                });
                marker.setIcon(Icon);
                marker.openPopup();
                map.setView(marker.getLatLng());
                lastMarker = marker;
            });
        }

        // 类型搜索
        function typeSelect(val) {
            init();
            const params = {
                serviceid: kqcloud.dlbmId,
                type: val,
                querytype: 'default_'
            };
            kqcloud
                .apiGetPOISearch(params)
                .done(function (data) {
                    if (data && data.code === 200) {
                        total = data.content.count;
                        layui.laypage.render({
                            elem: 'demo',
                            count: total,
                            groups: 3,
                            layout: ['page'],
                            jump: function (obj, first) {
                                if (!first) {
                                    $('#list').empty();
                                    markers.forEach(function (mark) {
                                        map.removeLayer(mark.obj);
                                    });
                                    changeType(obj, val);
                                }
                            }
                        });
                        var results = data.content.data;
                        setData(results);
                    } else {
                        notification.show({ message: '类型搜索失败！' }, 'error');
                    }
                })
                .fail(function (err) {
                    console.log(error);
                    notification.show({ message: '类型搜索失败！' }, 'error');
                });
        }

        // 搜索周边范围
        function searchRadius() {
            const lat = lastMarker._latlng.lat;
            const lon = lastMarker._latlng.lng;
            const radius = $('#radius').val();
            const params = {
                serviceid: kqcloud.dlbmId,
                querytype: 'radii',
                queryparam: { lon: lon, lat: lat, queryradius: radius }
            };
            init();
            kqcloud
                .apiGetPOISearch(params)
                .done(function (data) {
                    if (data && data.code === 200) {
                        total = data.content.count;
                        layui.laypage.render({
                            elem: 'demo',
                            count: total,
                            groups: 3,
                            layout: ['page'],
                            jump: function (obj, first) {
                                if (!first) {
                                    $('#list').empty();
                                    markers.forEach(function (mark) {
                                        map.removeLayer(mark.obj);
                                    });
                                    changeRadius(obj, lat, lon, radius);
                                }
                            }
                        });
                        var results = data.content.data;
                        setData(results);
                    } else {
                        notification.show({ message: '周边范围搜索失败！' }, 'error');
                    }
                })
                .fail(function (err) {
                    console.log(error);
                    notification.show({ message: '周边范围搜索失败！' }, 'error');
                });
        }

        // 关键字分页查询
        function changeNum(obj) {
            init();
            const params = {
                serviceid: kqcloud.dlbmId,
                keyword: $('#key').val(),
                querytype: 'default_',
                pagenum: obj.curr
            };
            kqcloud
                .apiGetPOISearch(params)
                .done(function (data) {
                    if (data && data.code === 200) {
                        var results = data.content.data;
                        setData(results);
                    } else {
                        notification.show({ message: '关键字搜索失败！' }, 'error');
                    }
                })
                .fail(function (err) {
                    console.log(error);
                    notification.show({ message: '关键字搜索失败！' }, 'error');
                });
        }

        // 类型分页查询
        function changeType(obj, type) {
            init();
            const params = {
                serviceid: kqcloud.dlbmId,
                querytype: 'default_',
                pagenum: obj.curr,
                type: type
            };
            kqcloud
                .apiGetPOISearch(params)
                .done(function (data) {
                    if (data && data.code === 200) {
                        var results = data.content.data;
                        setData(results);
                    } else {
                        notification.show({ message: '类型搜索失败！' }, 'error');
                    }
                })
                .fail(function (err) {
                    console.log(error);
                    notification.show({ message: '类型搜索失败！' }, 'error');
                });
        }

        // 周边分页查询
        function changeRadius(obj, lat, lon, radius) {
            init();
            const params = {
                serviceid: kqcloud.dlbmId,
                querytype: 'radii',
                pagenum: obj.curr,
                queryparam: { lon: lon, lat: lat, queryradius: radius }
            };
            kqcloud
                .apiGetPOISearch(params)
                .done(function (data) {
                    if (data && data.code === 200) {
                        var results = data.content.data;
                        setData(results);
                    } else {
                        notification.show({ message: '周边搜索失败！' }, 'error');
                    }
                })
                .fail(function (err) {
                    console.log(error);
                    notification.show({ message: '周边搜索失败！' }, 'error');
                });
        }

        function goBack() {
            $('#results').css('display', 'none');
            init();
            $('#content').css('display', 'block');
        }

        function init() {
            $('#list').empty();
            lastMarker = null;
            lastLi = null;
            markers.forEach(function (mark) {
                map.removeLayer(mark.obj);
            });
            markers = [];
        }
    </script>
</html>
```

