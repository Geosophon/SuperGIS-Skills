# 4_3_1_featureedit

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_3_1_featureedit.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.draw,leaflet.easybutton,fontawesome,turf"
    src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/kqcloud.api.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
  <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
  <link rel="stylesheet" href="../libs/layui/css/layui.css" />
  <script type="text/javascript" src="../libs/layui/layui.all.js"></script>
  <script src="../js/formatJson.js"></script>
  <script src="../js/tools.js"></script>
  <link rel="stylesheet" href="../css/loading.css">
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
      width: 70px;
      box-shadow: 2px 2px 2px #888888;
    }

    .k-notification-info {
      background-color: rgba(0, 0, 0, 0.5);
      border: none;
      padding: 8px 12px;
    }

    .leaflet-top {
      display: none;
    }

    #btn {
      height: 36px;
      text-align: center;
    }

    .layui-layer-title {
      background-color: rgba(0, 0, 0, 0.5);
      color: #fff;
    }

    .layui-layer-content {
      background-color: rgba(0, 0, 0, 0.5);
    }

    .layui-table-header {
      background-color: rgba(0, 0, 0, 0.5);
    }

    .layui-table td,
    .layui-table th {
      background-color: rgba(0, 0, 0, 0.5);
      color: #fff;
    }
  </style>
</head>

<body onload="onload()">

  <div id="map"></div>
  <div id="maptools">
    <button id="create" type="button">新增要素</button>
    <button id="add" type="button">要素入库</button>
    <button id="update" type="button">要素更新</button>
    <button id="delete" type="button">删除要素</button>
  </div>
  <div id="notification"></div>
  <div id="loading" style="display: none">
    <div class="loading-container">
      <p class="loadingText">Loading</p>
    </div>
  </div>
  <script type="text/javascript">
    function onload() {
      var fields, primaryKey, editLayer, layerIndex;
      var datasource = [];
      var num = 0;
      var props = {};
      // 初始化地图
      var map = L.map('map', {
        center: [30.1332272545, 111.820763328],
        zoom: 17,
        zoomControl: false,
        crs: L.CRS.TianDiTu_WGS84CRS
      });
      layergroup = L.layerGroup();
      layergroup.addTo(map);
      // // 添加天地图中文矢量注记
      L.kqmap.mapping.tiandituTileLayer({ layerType: "vec", isDegree: true }).addTo(layergroup);
      L.kqmap.mapping.tiandituTileLayer({ layerType: "cva", isDegree: true }).addTo(layergroup);

      var wmsUrl = kqcloud.kqcloud_ip + "/kqcloudserver/wms?&t=" + new Date().getTime();//
      // 添加wms图层  长株潭
      czt4490Layer = L.kqmap.mapping.wmsLayer(wmsUrl, {
        layers: kqcloud.ex_dltb,
        styles: "M-面-地类符号-无填充-s",
        version: "1.1.0"
      }).addTo(map);
      var layerId = kqcloud.ex_dltb.split(':')[1];
      // 初始化kendo容器
      $("button").kendoButton().data("kendoButton");
      var notification = $("#notification").kendoNotification({
        position: {
          pinned: true,
          bottom: 12,
          right: 12
        },
        autoHideAfter: 2000,
        stacking: "up",
        templates: [{
          type: "info",
          template: `<div class="new-mail">#= message #</div>`
        }]
      }).data("kendoNotification");

      // 获取属性字段
      function getColumns() {
        kqcloud.apiGetDbColumns(layerId).done(function (data) {
          if (data.code === 200) {
            fields = data.content.tableInfo;
            fields.forEach(function (field) {
              if (field.type !== 'geometry') {
                let map = { colName: field.name, colVal: null }
                datasource.push(map);
                props[field.name] = null;
              }
            });
          }
        }).fail(function (err) {
          Console.log(err);
        });
      }
      // 监听点击事件
      map.on('click', query);
      // 要素查询
      function query(evt) {
        if (editLayer) {
          map.removeLayer(editLayer);
          editLayer = null;
        }
        const latlng = evt.latlng;
        const point = `POINT(${latlng.lng} ${latlng.lat})`;
        const cql = ` INTERSECTS(the_geom, ${point})`;
        const params = {
          layerId: layerId,
          where: cql,
          maxFeatures: 10,
          startIndex: 0
        };
        $("#loading").css("display", "block");
        kqcloud.apiFeatureQuery(params).done(function (data) {
          $("#loading").css("display", "none");
          if (data.code === 200) {
            fields = data.content.tableInfo;
            primaryKey = data.content.primaryKeyColumn;
            const featureCollection = JSON.parse(data.content.geojson);
            editLayer = L.geoJSON(featureCollection, {
              style: function (feature) {
                return { color: 'blue', opacity: 0.8 };
              }
            }).addTo(map);
          } else {
            notification.show({
              message: data.message
            }, "info");
          }

        }).fail(function (err) {
          notification.show({
            message: "查询要素失败"
          }, "info");
          console.log(err);
        });
      }

      // 每次更新，都回到初始状态，清空绘制或已选择图层
      function init() {
        if (editLayer) {
          map.removeLayer(editLayer);
          editLayer = null;
        }
      }

      // 绘制多边形
      $("#create").on("click", function () {
        map.off('click', query);
        const polygon = new L.Draw.Polygon(map, {
          shapeOptions: {
            color: 'blue',
            opacity: 0.8
          }
        });
        polygon.enable();
        // 监听绘制事件
        map.on(L.Draw.Event.CREATED, function (e) {
          if (editLayer) {
            map.removeLayer(editLayer);
            editLayer = null;
          }
          num++;
          const geojson = e.layer.toGeoJSON();
          const coordinates = geojson.geometry.coordinates;
          const featureCollection = {
            "type": "FeatureCollection",
            "features": [
              {
                "type": "Feature",
                "id": "create_" + num,
                "properties": null,
                "geometry": {
                  "type": "MultiPolygon",
                  "coordinates": [coordinates]
                }
              }
            ]
          };
          editLayer = L.geoJSON(featureCollection, {
            style: function (feature) {
              return { color: 'blue', opacity: 0.8 };
            }
          }).addTo(map);
        });
        // 绘制结束，恢复地图点击事件
        map.on(L.Draw.Event.DRAWSTOP, function (e) {
          map.on('click', query);
          const geojson = editLayer.toGeoJSON();
          datasource = [];
          if (properties) {
            props = properties;
            for (i in properties) {
              let map = { colName: i, colVal: properties[i] }
              datasource.push(map);
            }
          } else {
            fields.forEach(function (field) {
              if (field.type !== 'geometry') {
                let map = { colName: field.name, colVal: null }
                datasource.push(map);
                props[field.name] = null;
              }
            });
          }
          //tableInfo();
        });
      });


      // 要素入库
      $("#add").on("click", function () {
        const geojson = editLayer.toGeoJSON();
        const params = {
          layerId: layerId,
          geoJson: JSON.stringify(geojson)
        };
        kqcloud.apiFeatureAdd(params).done(function (data) {
          init();
          if (data.code === 200) {
            notification.show({
              message: "要素入库成功"
            }, "info");
            // 拖拽地图来刷新要素
            setTimeout(function () {
              map.panBy([1, 0]);
            }, 100);
          }
        }).fail(function (err) {
          init();
          notification.show({
            message: "要素入库失败"
          }, "info");
          console.log(err);
        });
      });

      // 要素更新
      $("#update").on("click", function () {
        if (!editLayer) {
          notification.show({
            message: "请先选择需要更新的要素！"
          }, "info");
          return;
        }
        const geojson = editLayer.toGeoJSON();
        var features = geojson.features;
        if (features.length > 1) {
          notification.show({
            message: "请选择一条要素进行修改！"
          }, "info");
          return;
        }

        datasource = [];
        if (!fields || fields.length === 0) {
          getColumns();
        } else {
          const properties = features[0].properties;
          if (properties) {
            props = properties;
            for (i in properties) {
              let map = { colName: i, colVal: properties[i] }
              datasource.push(map);
            }
          } else {
            fields.forEach(function (field) {
              if (field.type !== 'geometry') {
                let map = { colName: field.name, colVal: null }
                datasource.push(map);
                props[field.name] = null;
              }
            });
          }
        }
        tableInfo();
      });

      function tableInfo() {
        if (layerIndex) {
          layer.close(layerIndex);
        }
        //表格
        layerIndex = layer.open({
          type: 1,
          title: "字段属性",
          content: `<table id="tblInfo" lay-filter="tblInfo"></table><div id="btn"><button style="padding:2px 10px;" id="updateProps">保存</button></div>`,
          offset: ['60px', '20px'],
          resize: false
        });
        // 填充数据表格
        layui.table.render({
          elem: '#tblInfo',
          width: '320px',
          height: '300px',
          cols: [[ //标题栏
            { field: 'colName', title: '字段名', width: 120 },
            { field: 'colVal', title: '字段值', width: 200, edit: 'text' }
          ]],
          data: datasource
        });
      }
      layui.table.on('edit(tblInfo)', function (obj) {
        props[obj.data.colName] = obj.value;
      });


      $(document).on('click', '#updateProps', function () {
        if (layerIndex) {
          layer.close(layerIndex);
        }
        update();
      });

      function update() {
        const geojson = editLayer.toGeoJSON();
        geojson.features[0].properties = props;
        const featureCollection = {
          "type": "FeatureCollection",
          "features": [
            {
              "type": "Feature",
              "id": geojson.features[0].id,
              "properties": props,
              "geometry": geojson.features[0].geometry
            }
          ]
        };
        const params = {
          layerId: layerId,
          geoJson: JSON.stringify(geojson)
        };
        if (geojson.features[0].id.indexOf('create') > -1) {
          kqcloud.apiFeatureAdd(params).done(function (data) {
            init();
            if (data.code === 200) {
              notification.show({
                message: "要素入库成功,请缩放图层来刷新要素！"
              }, "info");
              // 拖拽地图来刷新要素
              setTimeout(function () {
                map.panBy([1, 0]);
              }, 100);
            }
          }).fail(function (err) {
            init();
            notification.show({
              message: "要素入库失败"
            }, "info");
            console.log(err);
          });
        } else {
          kqcloud.apiFeatureUpdate(params).done(function (data) {
            init();
            if (data.code === 200) {
              notification.show({
                message: "要素更新成功,请缩放图层来刷新要素！"
              }, "info");

              // 拖拽地图来刷新要素
              setTimeout(function () {
                map.panBy([-1, 1]);
              }, 100);
            }
          }).fail(function (err) {
            init();
            notification.show({
              message: "要素更新失败"
            }, "info");
            console.log(err);
          });
        }
      }


      // 要素删除
      $("#delete").on("click", function () {
        let cql = `${primaryKey} in ( `;
        const geojson = editLayer.toGeoJSON();
        let lst = [];
        geojson.features.forEach(function (feature) {
          const id = feature.id;
          if (id.indexOf('create') === -1) {
            lst.push(id);
          } else {
            init();
          }
        });
        cql = cql + lst.join() + ' )';
        if (lst.length > 0) {
          const params = {
            layerId: layerId,
            where: cql
          };
          kqcloud.apiFeatureDelete(params).done(function (data) {
            init();
            if (data.code === 200) {
              notification.show({
                message: "要素删除成功,请缩放图层来刷新要素！"
              }, "info");
              // 拖拽地图来刷新要素
              setTimeout(function () {
                map.panBy([1, 0]);
              }, 100);
            }
          }).fail(function (err) {
            init();
            notification.show({
              message: "要素删除失败"
            }, "info");
            console.log(err);
          });
        }
      });
    }
  </script>
</body>

</html>
```

