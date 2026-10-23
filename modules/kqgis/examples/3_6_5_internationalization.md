# 3_6_5_internationalization

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_6_5_internationalization.html`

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
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <style>
        .legend_query {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
            width: 300px;
            height: 200px;
        }
        #maptools {
            display: flex;
            flex-direction: column;
        }
        #maptools div {
            width: 300px;
            display: flex;
            flex-direction: column;
            justify-content: space-around;
            align-items: center;
        }
        #maptools div:nth-of-type(1) {
            margin-top: 5px;
            height: 150px;
        }
        #maptools div:nth-of-type(2) {
            margin-top: 10px;
            display: flex;
            flex-direction: row;
        }
        #maptools div > span:nth-of-type(1) {
            width: 100%;
            padding: 10px;
        }
        #result {
            width: 100%;
            height: 150px;
        }
        #result::-webkit-scrollbar {
            width: 5px;
        }
        #result::-webkit-scrollbar-track {
            display: none;
        }
        #result::-webkit-scrollbar-thumb {
            background-color: grey;
            border-radius: 2px;
        }
        #maptools button {
            width: 150px;
        }
        #maptools button:nth-of-type(1) {
            margin-right: 5px;
        }
        #maptools button:nth-of-type(2) {
            margin-left: 5px;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    let map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerType: "vec",}).addTo(map);

    L.Control.Internationalization = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'legend_query');
        var template = `<div id="maptools">
                            <div>
                                <textarea id="result" class="k-textbox" style="resize: none"></textarea>
                            </div>
                            <div>
                                <button id="chinese">中文</button>
                                <button id="english">英文</button>
                            </div>
                        </div>
                        `;
        setTimeout(function () {
          $(".legend_query").append(template);
        });

        return control_html;
      },

    });
    L.control.internationalization = function(opts) {
      return new L.Control.Internationalization(opts);
    };
    L.control.internationalization({ position: 'topleft' }).addTo(map);

    setTimeout(function () {
      // 初始化kendo容器
      $("#chinese").kendoButton().data("kendoButton");
      $("#english").kendoButton().data("kendoButton");

      $("#result").val('KQGIS 2D for Leaflet 是一套基于Leaflet库开发的WebGIS二次开发平台，支持访问 KQGis Server发布的地图、数据、GIS分析功能等资源，为用户提供了完整专业的 GIS 能力，同时提供了优秀的可视化能力和灵活的扩展能力。');

      L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);

      var zh = KQCommon.Lang["zh-CN"];
      var en = KQCommon.Lang["en-US"];

      zh['chinese_message'] = 'KQGIS 2D for Leaflet 是一套基于Leaflet库开发的WebGIS二次开发平台，支持访问 KQGis Server发布的地图、数据、GIS分析功能等资源，为用户提供了完整专业的 GIS 能力，同时提供了优秀的可视化能力和灵活的扩展能力。';
      zh['chinese_button'] = '中文';
      zh['english_button'] = '英文';
      en['english_message'] = 'KQGIS 2D for leaflet is a set of WebGIS secondary development platform based on leaflet library. It supports access to map, data, GIS analysis function and other resources published by KQGIS Server. It provides users with complete and professional GIS capabilities, as well as excellent visualization ability and flexible expansion ability.';
      en['chinese_button'] = 'Chinese';
      en['english_button'] = 'English';


      $("#chinese").on("click", function () {
        KQCommon.Lang.setCode('zh');
        $("#result").val(KQCommon.Lang.i18n('chinese_message'));
        $("#chinese").text(KQCommon.Lang.i18n('chinese_button'));
        $("#english").text(KQCommon.Lang.i18n('english_button'));
      });

      $("#english").on("click", function () {
        KQCommon.Lang.setCode('en');
        $("#result").val(KQCommon.Lang.i18n('english_message'));
        $("#chinese").text(KQCommon.Lang.i18n('chinese_button'));
        $("#english").text(KQCommon.Lang.i18n('english_button'));
      });
    });
  }
</script>
</body>
</html>
```

