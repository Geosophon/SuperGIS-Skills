# 3_4_8_topologicalrelation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_4_8_topologicalrelation.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,turf"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../js/tools.js"></script>
    <style>
        .topological_relation {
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
            height: 50px;
            width: 300px;
            display: flex;
            justify-content: space-around;
            align-items: center;
        }
        #maptools div > span:nth-of-type(1) {
            display: flex;
            justify-content: flex-end;
            width: 70px;
            padding: 10px;
        }
        #maptools div > span:nth-of-type(2) {
            width: 200px;
        }
        #button {
            margin: 10px 0;
        }
        .k-notification-info {
            background-color: rgba(0, 0, 0, 0.5);
            border: none;
            padding: 8px 12px;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>
<div id="notification"></div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    let map = L.map("map", {
      center: [30.58, 114.49],
      zoom: 11,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerType: "vec",}).addTo(map);

    L.Control.TopologicalRelation = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'topological_relation');
        var template = `<div id="maptools">
                            <div>
                                <span>Geometry1</span>
                                <input id="geometry1" type="text">
                            </div>
                            <div>
                                <span>Geometry2</span>
                                <input id="geometry2" type="text">
                            </div>
                            <div>
                                <span>拓扑关系</span>
                                <input id="operator" type="text">
                            </div>
                            <button id="button">拓扑关系判定</button>
                        </div>
                        `;
        setTimeout(function () {
          $(".topological_relation").append(template);
        });

        return control_html;
      },

    });
    L.control.topologicalRelation = function(opts) {
      return new L.Control.TopologicalRelation(opts);
    };
    L.control.topologicalRelation({ position: 'topleft' }).addTo(map);

    var geometryA = {"type":"FeatureCollection","features":[{"type":"Feature","properties":{"options":{"stroke":true,"color":"#3388ff","weight":4,"opacity":0.5,"fill":true,"fillColor":null,"fillOpacity":0.2,"showArea":true,"clickable":true,"_dashArray":null}},"geometry":{"type":"Polygon","coordinates":[[[114.24896561,30.60113671],[114.24896561,30.69497956],[114.40108386,30.69497956],[114.40108386,30.60113671],[114.24896561,30.60113671]]]}}],"proj4":"+proj=longlat +datum=WGS84 +no_defs","prj":"GEOGCS[\"GCS_WGS_1984\",DATUM[\"D_WGS_1984\",SPHEROID[\"WGS_1984\",6378137.0,298.257223563]],PRIMEM[\"Greenwich\",0.0],UNIT[\"Degree\",0.0174532925199433],AUTHORITY[\"EPSG\",4326]]"};
    var geometryB = {"type":"FeatureCollection","features":[{"type":"Feature","properties":{"options":{"stroke":true,"color":"#3388ff","weight":4,"opacity":0.5,"fill":true,"fillColor":null,"fillOpacity":0.2,"showArea":true,"clickable":true,"_dashArray":null}},"geometry":{"type":"Polygon","coordinates":[[[114.5471323,30.46610894],[114.5471323,30.57124947],[114.7126095,30.57124947],[114.7126095,30.46610894],[114.5471323,30.46610894]]]}}],"proj4":"+proj=longlat +datum=WGS84 +no_defs","prj":"GEOGCS[\"GCS_WGS_1984\",DATUM[\"D_WGS_1984\",SPHEROID[\"WGS_1984\",6378137.0,298.257223563]],PRIMEM[\"Greenwich\",0.0],UNIT[\"Degree\",0.0174532925199433],AUTHORITY[\"EPSG\",4326]]"};
    var geometryC = {"type":"FeatureCollection","features":[{"type":"Feature","properties":{"options":{"stroke":true,"color":"#3388ff","weight":4,"opacity":0.5,"fill":true,"fillColor":null,"fillOpacity":0.2,"clickable":true,"radius":2936.0596984179588,"_dashArray":null}},"geometry":{"type":"Polygon","coordinates":[[[114.34253132,30.65731277],[114.34192543,30.65477921],[114.34103527,30.65230917],[114.33986942,30.64992644],[114.33843913,30.64765396],[114.33675818,30.64551361],[114.33484277,30.64352598],[114.33271133,30.6417102],[114.33038441,30.64008376],[114.32788438,30.6386623],[114.32523533,30.63745952],[114.32246274,30.63648698],[114.3195933,30.63575405],[114.31665462,30.63526778],[114.31367498,30.63503285],[114.31068304,30.63505154],[114.3077076,30.63532366],[114.3047773,30.63584659],[114.30192033,30.63661531],[114.29916419,30.63762243],[114.2965354,30.63885825],[114.29405929,30.64031088],[114.29175968,30.64196635],[114.28965872,30.64380872],[114.28777665,30.64582025],[114.28613161,30.64798159],[114.28473945,30.65027193],[114.28361359,30.65266921],[114.28276489,30.65515036],[114.28220156,30.65769148],[114.28192904,30.66026811],[114.28194997,30.66285542],[114.28226418,30.66542849],[114.28286867,30.66796254],[114.28375764,30.67043317],[114.28492253,30.67281655],[114.28635215,30.67508975],[114.28803274,30.67723084],[114.28994811,30.67921921],[114.29207983,30.68103568],[114.29440735,30.68266276],[114.29690826,30.68408477],[114.29955846,30.68528801],[114.30233241,30.68626088],[114.30520336,30.68699401],[114.30814366,30.68748033],[114.31112497,30.68771515],[114.31411853,30.68769623],[114.31709552,30.68742375],[114.32002722,30.68690033],[114.32288539,30.68613102],[114.32564249,30.68512324],[114.32827194,30.68388671],[114.33074842,30.68243334],[114.33304807,30.68077714],[114.33514874,30.67893407],[114.33703021,30.6769219],[114.33867437,30.67476],[114.34006539,30.67246921],[114.34118989,30.6700716],[114.34203707,30.66759026],[114.34259878,30.66504908],[114.34286965,30.66247255],[114.34253132,30.65731277]]]}}],"proj4":"+proj=longlat +datum=WGS84 +no_defs","prj":"GEOGCS[\"GCS_WGS_1984\",DATUM[\"D_WGS_1984\",SPHEROID[\"WGS_1984\",6378137.0,298.257223563]],PRIMEM[\"Greenwich\",0.0],UNIT[\"Degree\",0.0174532925199433],AUTHORITY[\"EPSG\",4326]]"};
    var geometryD = {"type":"FeatureCollection","features":[{"type":"Feature","properties":{"options":{"stroke":true,"color":"#3388ff","weight":4,"opacity":0.5,"fill":true,"fillColor":null,"fillOpacity":0.2,"clickable":true,"radius":7925.090020899701,"_dashArray":null}},"geometry":{"type":"Polygon","coordinates":[[[114.56882326,30.5271069],[114.5671764,30.52027299],[114.56476412,30.51361166],[114.56160979,30.50718698],[114.55774388,30.50106076],[114.55320369,30.49529193],[114.54803298,30.48993597],[114.54228155,30.48504438],[114.53600475,30.48066419],[114.52926298,30.47683752],[114.52212106,30.47360118],[114.51464765,30.47098627],[114.50691459,30.46901796],[114.49899618,30.46771517],[114.49096853,30.46709045],[114.48290877,30.46714983],[114.47489435,30.46789276],[114.46700229,30.46931213],[114.45930845,30.47139431],[114.45188681,30.47411932],[114.44480874,30.47746098],[114.43814234,30.48138719],[114.43195177,30.48586021],[114.42629665,30.49083703],[114.42123147,30.49626981],[114.41680507,30.50210629],[114.41306018,30.50829031],[114.41003297,30.51476237],[114.40775276,30.52146018],[114.40624164,30.52831924],[114.40551436,30.53527351],[114.40557807,30.54225601],[114.40643234,30.54919945],[114.40806911,30.55603695],[114.41047275,30.56270258],[114.41362025,30.56913211],[114.41748138,30.57526353],[114.42201904,30.58103773],[114.42718956,30.58639902],[114.43294315,30.59129569],[114.43922437,30.5956805],[114.44597267,30.59951118],[114.45312295,30.60275076],[114.46060624,30.60536799],[114.46835033,30.60733765],[114.47628048,30.60864073],[114.48432015,30.6092647],[114.49239174,30.60920354],[114.50041733,30.60845787],[114.50831949,30.60703492],[114.51602196,30.60494844],[114.52345043,30.60221859],[114.53053328,30.59887172],[114.53720221,30.59494014],[114.54339297,30.5904618],[114.54904594,30.5854799],[114.5541067,30.58004249],[114.55852658,30.574202],[114.56226311,30.56801475],[114.56528042,30.56154035],[114.56754961,30.55484121],[114.56904898,30.54798184],[114.56976425,30.54102833],[114.56882326,30.5271069]]]}}],"proj4":"+proj=longlat +datum=WGS84 +no_defs","prj":"GEOGCS[\"GCS_WGS_1984\",DATUM[\"D_WGS_1984\",SPHEROID[\"WGS_1984\",6378137.0,298.257223563]],PRIMEM[\"Greenwich\",0.0],UNIT[\"Degree\",0.0174532925199433],AUTHORITY[\"EPSG\",4326]]"};

    L.geoJson(geometryA,{color: 'red'}).addTo(map).bindPopup('geometryA');
    L.geoJson(geometryB,{color: 'gray'}).addTo(map).bindPopup('geometryB');
    L.geoJson(geometryC,{color: 'black'}).addTo(map).bindPopup('geometryC');
    L.geoJson(geometryD,{color: 'yellowgreen'}).addTo(map).bindPopup('geometryD');

    setTimeout(function () {
      // 初始化kendo容器
      $("#geometry1").kendoDropDownList({
        dataSource: [
          {text: 'geometryA', value: JSON.stringify(geometryA)},
          {text: 'geometryB', value: JSON.stringify(geometryB)},
          {text: 'geometryC', value: JSON.stringify(geometryC)},
          {text: 'geometryD', value: JSON.stringify(geometryD)},
        ],
        dataTextField: "text",
        dataValueField: "value",
        index: 0
      }).data("kendoDropDownList");
      $("#geometry2").kendoDropDownList({
        dataSource: [
          {text: 'geometryA', value: JSON.stringify(geometryA)},
          {text: 'geometryB', value: JSON.stringify(geometryB)},
          {text: 'geometryC', value: JSON.stringify(geometryC)},
          {text: 'geometryD', value: JSON.stringify(geometryD)},
        ],
        dataTextField: "text",
        dataValueField: "value",
        index: 1
      }).data("kendoDropDownList");
      $("#operator").kendoDropDownList({
        dataSource: [
          {text: '相交', value: 'intersect'},
          {text: '相等', value: 'equals'},
          {text: '相离', value: 'disjoint'},
          {text: '接触', value: 'touches'},
          {text: '相交', value: 'crosses'},
          {text: '内含', value: 'within'},
          {text: '包含', value: 'contains'},
          {text: '重叠', value: 'overlaps'},
        ],
        dataTextField: "text",
        dataValueField: "value",
        height: 500
      }).data("kendoDropDownList");
      $("#button").kendoButton().data("kendoButton");
      var notification  = $("#notification").kendoNotification({
        position: {
          pinned: true,
          bottom: 12,
          right: 12
        },
        autoHideAfter: 2000,
        stacking: "up",
        templates: [{
          type: "info",
          template: `<div>#= message #</div>`
        }]
      }).data("kendoNotification");

      L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);

      // 拓扑关系判断
      $("#button").on("click", function () {
        // 接口options
        var options = {};
        options.url = service_ip + "/KQGis/rest/services/jingjin4326";
        options.geometry1 = JSON.stringify(getGeomFromFeatureCollection(JSON.parse($("#geometry1").val())));
        options.geometry2 = JSON.stringify(getGeomFromFeatureCollection(JSON.parse($("#geometry2").val())));
        options.operator = $("#operator").val();
        options.checkGeo = true;

        var query = new L.kqmap.services.GeometryOperator(options);
        query.queryAsync(onsuccess, onfailed);

      });

      var onsuccess = function (response) {
        notification.show({
          message: "请求成功, 判定结果为" + JSON.parse(response).result[0].value
        }, "info");
      };

      var onfailed = function () {
        notification.show({
          message: "请求失败"
        }, "info");
      }
    });
  }
</script>
</body>
</html>
```

