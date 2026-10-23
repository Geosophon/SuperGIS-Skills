# leaflet/example/visualization/clientThemeMap/graph.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/leaflet/example/visualization/clientThemeMap/graph.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta
      name="viewport"
      content="initial-scale=1,maximum-scale=1,user-scalable=no"
    />
    <title>统计专题图(旧版)</title>
    <!--该库集成了leaflet与MapGIS IGServer for JavaScript脚本库-->
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.css"
    />
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.js"></script>
    <!--plugin库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-leaflet-plugin.min.js"></script>
    <!--示例公共样式-->
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"
    />
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      //定义地图文档图层和地图、专题图图层
      let map, mapView, innerView, igsTileLayer, themeLayer
      const { Map } = zondy
      const { IGSTileLayer, IGSFeatureLayer } = zondy.layer
      const { MapView, GraphThemeLayer } = zondy.leaflet

      /** 初始化地图显示*/
      function init() {
        // 初始化三维球体
        initViewer()
        // 添加图层
        addIGSTileLayer()
      }

      //初始化三维球体
      function initViewer() {
        //初始化图层管理容器
        map = new Map()
        //初始化地图视图对象
        mapView = new MapView({
          //视图id
          viewId: 'leaf_map',
          //图层管理容器
          map: map
        })
      }

      function addIGSTileLayer() {
        igsTileLayer = new IGSTileLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Tile/湖北省_4326_normal_3-10/TileServer'
        })
        // 图层加载完毕
        igsTileLayer.on('layerview-created', function (result) {
          //视点跳转
          mapView.goTo({
            layer: result.layer
          })
          // 设置innerView
          innerView = mapView.getInnerView()
          // 初始化图标
          initGraphicToolBar()
        })
        map.add(igsTileLayer)
      }

      /** 初始化统计图图标*/
      function initGraphicToolBar() {
        var toolbar = L.control({ position: 'topright' })
        toolbar.onAdd = function () {
          var me = this
          me._div = L.DomUtil.create('div', 'editPane')
          me._div.style.width = '236px'
          me._div.innerHTML =
            "<button type='button' class='btn btn-default graph' id='bar' data-toggle='tooltip' data-placement='bottom' title='柱状图'></button>" +
            "<button type='button' class='btn btn-default graph' id='bar3d' data-toggle='tooltip' data-placement='bottom' title='三维柱状图'></button>" +
            "<button type='button' class='btn btn-default graph' id='line' data-toggle='tooltip' data-placement='bottom' title='折线图'></button>" +
            "<button type='button' class='btn btn-default graph' id='point' data-toggle='tooltip' data-placement='bottom' title='点状图'></button>" +
            "<button type='button' class='btn btn-default graph' id='pie' data-toggle='tooltip' data-placement='bottom' title='饼图'></button>" +
            "<button type='button' class='btn btn-default graph' id='ring' data-toggle='tooltip' data-placement='bottom' title='环状图'></button>"
          handleMapEvent(me._div, me._map)
          return me._div
        }
        toolbar.addTo(innerView)
        initGraphicStyles()
        bindEvent()
      }

      /** 图标事件绑定*/
      function handleMapEvent(div, innerView) {
        if (!div || !innerView) {
          return
        }
        div.addEventListener('mouseover', function () {
          innerView.dragging.disable()
          innerView.scrollWheelZoom.disable()
          innerView.doubleClickZoom.disable()
        })
        div.addEventListener('mouseout', function () {
          innerView.dragging.enable()
          innerView.scrollWheelZoom.enable()
          innerView.doubleClickZoom.enable()
        })
      }

      var chartsSettingForBarAddBar3DCommon
      var chartsSettingForPointOrLine
      var chartsSettingForPieOrRing
      var themeLayerOptions

      /** 初始化统计图样式*/
      function initGraphicStyles() {
        //Bar add Bar3D chartsSetting
        chartsSettingForBarAddBar3DCommon = {
          width: 260,
          height: 120,
          codomain: [0, 2800],
          xShapeBlank: [15, 15, 15],
          axisYTick: 4,
          axisYLabels: ['2800', '2240', '1680', '1120', '560', '0'],
          axisXLabels: ['13年', '14年', '15年', '16年'],
          backgroundRadius: [5, 5, 5, 5],
          backgroundStyle: {
            fillColor: '#d1eeee',
            shadowBlur: 12,
            shadowColor: '#d1eeee',
            fillOpacity: 0
          }
        }

        //Point add Line chartsSetting
        chartsSettingForPointOrLine = {
          width: 220,
          height: 100,
          codomain: [0, 2800],
          xShapeBlank: [10, 10],
          axisYTick: 4,
          axisYLabels: ['2800', '2240', '1680', '1120', '560', '0'],
          axisXLabels: ['13年', '14年', '15年', '16年'],
          backgroundStyle: { fillColor: '#d1eeee', fillOpacity: 0 },
          backgroundRadius: [5, 5, 5, 5],
          useXReferenceLine: true,
          pointStyle: {
            pointRadius: 5,
            shadowBlur: 12,
            shadowColor: '#D8361B',
            fillOpacity: 0.8
          },
          pointHoverStyle: {
            stroke: true,
            strokeColor: '#D8361B',
            strokeWidth: 2,
            fillColor: '#ffffff',
            pointRadius: 4
          }
        }

        //Pie add Ring chartsSetting
        chartsSettingForPieOrRing = {
          width: 240,
          height: 100,
          codomain: [0, 2800], // 允许图表展示的值域范围，此范围外的数据将不制作图表
          sectorStyle: { fillOpacity: 0.8 }, // 柱状图中柱条的（表示字段值的图形）样式
          sectorStyleByFields: [
            { fillColor: '#FFB980' },
            { fillColor: '#5AB1EF' },
            { fillColor: '#B6A2DE' },
            { fillColor: '#2EC7C9' },
            { fillColor: '#D87A80' }
          ],
          sectorHoverStyle: { fillOpacity: 1 },
          xShapeBlank: [10, 10, 10], // 水平方向上的空白间距参数
          axisYLabels: ['2800', '2240', '1680', '1120', '560', '0'],
          axisXLabels: ['13年', '14年', '15年', '16年'],
          backgroundStyle: { fillColor: '#CCE8CF' }, // 背景样式
          backgroundRadius: [5, 5, 5, 5] // 背景框圆角参数
        }

        //设置graphThemeLayer option参数
        themeLayerOptions = {
          map: innerView,
          isOverLay: true,
          attributions: ' ',
          themeFields: [
            '第一产业增加值2013',
            '第一产业增加值2014',
            '第一产业增加值2015',
            '第一产业增加值2016'
          ],
          opacity: 0.9,
          chartsSetting: {}
        }
      }

      /** 统计图事件绑定*/
      function bindEvent() {
        document.getElementById('bar').addEventListener('click', function () {
          initStatus()
          document.getElementById('bar').className += ' active '
          addThemeFeatures(createBarThemeLayer)
        })

        document.getElementById('bar3d').addEventListener('click', function () {
          initStatus()
          document.getElementById('bar3d').className += ' active '
          addThemeFeatures(createBar3DThemeLayer)
        })
        document.getElementById('line').addEventListener('click', function () {
          initStatus()
          document.getElementById('line').className += ' active '
          addThemeFeatures(createLineThemeLayer)
        })
        document.getElementById('point').addEventListener('click', function () {
          initStatus()
          document.getElementById('point').className += ' active '
          addThemeFeatures(createPointThemeLayer)
        })
        document.getElementById('pie').addEventListener('click', function () {
          initStatus()
          document.getElementById('pie').className += ' active '
          addThemeFeatures(createPieThemeLayer)
        })
        document.getElementById('ring').addEventListener('click', function () {
          initStatus()
          document.getElementById('ring').className += ' active '
          addThemeFeatures(createRingThemeLayer)
        })
      }

      /** 重置地图状态*/
      function initStatus() {
        removeClassAttribute('graph', 'active')
        if (themeLayer) {
          innerView.removeLayer(themeLayer)
          themeLayer = null
        }
      }

      /** 移除类属性*/
      function removeClassAttribute(className, att) {
        var eles = document.getElementsByClassName(className)
        if (eles != null && eles.length > 0) {
          for (var i = 0; i < eles.length; i++) {
            if (
              !!eles[i].className.match(new RegExp('(\\s|^)' + att + '(\\s|$)'))
            ) {
              eles[i].className = eles[i].className.replace(
                new RegExp('(\\s|^)' + att + '(\\s|$)'),
                ' '
              )
            }
          }
        }
      }

      /** 创建柱状图*/
      function createBarThemeLayer(data) {
        statisticsData = data
        var chartsSettingForBar = chartsSettingForBarAddBar3DCommon
        chartsSettingForBar.barStyle = { fillOpacity: 0.7 } // 柱状图中柱条的（表示字段值的图形）样式
        chartsSettingForBar.barHoverStyle = { fillOpacity: 1 } //  柱条 hover 样式
        //阴影样式
        chartsSettingForBar.barShadowStyle = {
          shadowBlur: 8,
          shadowOffsetX: 2,
          shadowOffsetY: 2,
          shadowColor: 'rgba(100,100,100,0.8)'
        }
        chartsSettingForBar.barLinearGradient = [
          ['#00FF00', '#00CD00'],
          ['#00CCFF', '#5E87A2'],
          ['#00FF66', '#669985'],
          ['#CCFF00', '#94A25E'],
          ['#FF9900', '#A2945E']
        ]

        themeLayerOptions.chartsSetting = chartsSettingForBar
        themeLayerOptions.calGravity = true
        //themeLayerOptions.fitZoom = 8;
        themeLayer = new GraphThemeLayer(
          'BarLayer',
          'Bar',
          themeLayerOptions
        ).addTo(innerView)
        themeLayer.addFeatures(data)
        themeLayer.on('mousemove', showInfoWin)
        themeLayer.on('mouseout', closeInfoWin)
        stopPressBar()
      }

      /** 创建三维柱状图*/
      function createBar3DThemeLayer(data) {
        statisticsData = data
        var chartsSettingForBar3D = chartsSettingForBarAddBar3DCommon
        chartsSettingForBar3D.useXReferenceLine = true
        chartsSettingForBar3D.xReferenceLineStyle = {
          strokeColor: '#008acd',
          strokeOpacity: 0.4
        }
        // 3d 柱条正面样式（3d 柱条的侧面和顶面会以 3d 柱条正面样式为默认样式）
        chartsSettingForBar3D.barFaceStyle = { stroke: true }
        // 按字段设置 3d 柱条正面样式
        chartsSettingForBar3D.barFaceStyleByFields = [
          { fillColor: '#FFB980' },
          { fillColor: '#5AB1EF' },
          { fillColor: '#B6A2DE' },
          { fillColor: '#2EC7C9' },
          { fillColor: '#D87A80' }
        ]
        // 3d 柱条正面 hover 样式（3d 柱条的侧面和顶面 hover 会以 3d 柱条正面 hover 样式为默认 hover 样式）
        chartsSettingForBar3D.barFaceHoverStyle = {
          stroke: true,
          strokeWidth: 1,
          strokeColor: '#ffff00'
        }

        themeLayerOptions.chartsSetting = chartsSettingForBar3D
        themeLayerOptions.calGravity = true
        //themeLayerOptions.fitZoom = 8;
        themeLayer = new GraphThemeLayer(
          'Bar3DLayer',
          'Bar3D',
          themeLayerOptions
        ).addTo(innerView)
        themeLayer.addFeatures(data)
        themeLayer.on('mousemove', showInfoWin)
        themeLayer.on('mouseout', closeInfoWin)
        stopPressBar()
      }

      /** 创建线状图*/
      function createLineThemeLayer(data) {
        statisticsData = data
        chartsSettingForPointOrLine.pointStyle.fillColor = '#9966CC'
        themeLayerOptions.chartsSetting = chartsSettingForPointOrLine
        themeLayerOptions.calGravity = true
        //themeLayerOptions.fitZoom = 8;
        themeLayer = new GraphThemeLayer(
          'LineLayer',
          'Line',
          themeLayerOptions
        ).addTo(innerView)
        themeLayer.addFeatures(data)
        themeLayer.on('mousemove', showInfoWin)
        themeLayer.on('mouseout', closeInfoWin)
        stopPressBar()
      }

      /** 创建点状图*/
      function createPointThemeLayer(data) {
        statisticsData = data
        chartsSettingForPointOrLine.pointStyle.fillColor = '#D8361B'
        themeLayerOptions.chartsSetting = chartsSettingForPointOrLine
        themeLayerOptions.calGravity = true
        //themeLayerOptions.fitZoom = 8;
        themeLayer = new GraphThemeLayer(
          'PointLayer',
          'Point',
          themeLayerOptions
        ).addTo(innerView)
        themeLayer.addFeatures(data)
        themeLayer.on('mousemove', showInfoWin)
        themeLayer.on('mouseout', closeInfoWin)
        stopPressBar()
      }

      /** 创建饼状图*/
      function createPieThemeLayer(data) {
        statisticsData = data
        themeLayerOptions.chartsSetting = chartsSettingForPieOrRing
        themeLayerOptions.calGravity = true
        //themeLayerOptions.fitZoom = 8;
        themeLayer = new GraphThemeLayer(
          'PieLayer',
          'Pie',
          themeLayerOptions
        ).addTo(innerView)
        themeLayer.addFeatures(data)
        themeLayer.on('mousemove', showInfoWin)
        themeLayer.on('mouseout', closeInfoWin)
        stopPressBar()
      }

      /** 创建环状图*/
      function createRingThemeLayer(data) {
        statisticsData = data
        chartsSettingForPieOrRing.innerRingRadius = 20
        themeLayerOptions.chartsSetting = chartsSettingForPieOrRing
        themeLayerOptions.calGravity = true
        //themeLayerOptions.fitZoom = 8;
        themeLayer = new GraphThemeLayer(
          'RingLayer',
          'Ring',
          themeLayerOptions
        ).addTo(innerView)
        themeLayer.addFeatures(data)
        themeLayer.on('mousemove', showInfoWin)
        themeLayer.on('mouseout', closeInfoWin)
        stopPressBar()
      }

      var popup = null

      /** 设置弹框*/
      function showInfoWin(e) {
        // e.target 是图形对象，即数据的可视化对象，柱状图中是柱条;
        // 图形对象的 refDataID 属性是数据（feature）的 id 属性，它指明图形对象是由那个数据制作而来;
        // 图形对象的 dataInfo 属性是图形对象表示的具体数据，他有两个属性，field 和 value;
        if (e.target && e.target.refDataID && e.target.dataInfo) {
          closeInfoWin()
          // 获取图形对应的数据 (feature)
          var fea = themeLayer.getFeatureById(e.target.refDataID)
          var info = e.target.dataInfo
          // 弹窗内容
          var contentHTML = "<div style='color: #000; background-color: #fff'>"
          contentHTML +=
            '行政区：' + '<br><strong>' + fea.attributes['NAME'] + '</strong>'

          contentHTML += "<hr style='margin: 3px'>"
          switch (info.field) {
            case '第一产业增加值2013':
              contentHTML +=
                '2013年第一产业增加值： <br/><strong>' +
                info.value +
                '</strong>'
              break
            case '第一产业增加值2014':
              contentHTML +=
                '2014年第一产业增加值： <br/><strong>' +
                info.value +
                '</strong>'
              break
            case '第一产业增加值2015':
              contentHTML +=
                '2015年第一产业增加值： <br/><strong>' +
                info.value +
                '</strong>'
              break
            case '第一产业增加值2016':
              contentHTML +=
                '2016年第一产业增加值： <br/><strong>' +
                info.value +
                '</strong>'
              break
            default:
              contentHTML += 'No Data'
          }
          contentHTML += '</div>'

          var tempPoint = innerView.mouseEventToLatLng(e.event)
          popup = L.tooltip({ direction: 'top' })
            .setContent(contentHTML)
            .setLatLng([tempPoint.lat, tempPoint.lng])
            .addTo(innerView)
          return
        }
      }

      /** 移除地图弹窗*/
      function closeInfoWin() {
        if (popup) {
          popup.remove(innerView)
        }
      }

      var statisticsData = null

      /** 添加专题图要素*/
      function addThemeFeatures(onsuccess) {
        if (statisticsData) {
          onsuccess(statisticsData)
        } else {
          startPressBar()
          const layer = new IGSFeatureLayer({
            url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/%E6%B9%96%E5%8C%97%E7%9C%814326/FeatureServer/0'
          })
          layer
            .queryFeatures({
              sublayerId: '0'
            })
            .then((data) => {
              stopPressBar()
              statisticsData = data
              onsuccess(statisticsData)
            })
        }
      }

      /** 删除专题图*/
      function deleteTheme() {
        if (innerView != null && themeLayer != null) {
          innerView.removeLayer(themeLayer)
        }
      }

      /** 开始进度条动画*/
      function startPressBar() {
        document.getElementById('preview').style.display = ''
      }

      /** 停止进度条动画*/
      function stopPressBar() {
        document.getElementById('preview').style.display = 'none'
      }
    </script>
  </head>
  <style>
    body {
      height: 700px;
    }

    .editPane {
      position: absolute;
      right: 155px;
      text-align: center;
      background: #fff;
      z-index: 1000;
      border-radius: 4px;
    }

    .tooltip-inner {
      width: 68px;
      background-color: transparent;
      color: #515151;
    }

    .graph {
      margin: 5px;
      width: 26px;
      height: 26px;
      border: none;
      border-radius: 4px;
      background-size: 100%;
    }

    #bar {
      background-image: url('./static/assets/graphic-image/bar.png');
    }

    #bar3d {
      background-image: url('./static/assets/graphic-image/bar3D.png');
    }

    #line {
      background-image: url('./static/assets/graphic-image/ling.png');
    }

    #point {
      background-image: url('./static/assets/graphic-image/point.png');
    }

    #pie {
      background-image: url('./static/assets/graphic-image/pie.png');
    }

    #ring {
      background-image: url('./static/assets/graphic-image/ring.png');
    }

    .btn-default.active {
      color: rgb(51, 51, 51);
      background-color: rgb(230, 230, 230);
      border-color: rgb(173, 173, 173);
      background-image: none;
    }

    .btn.active {
      background-image: none;
      box-shadow: rgba(0, 0, 0, 0.121569) 0px 3px 5px inset;
      outline: 0px;
    }

    .btn-default {
      color: rgb(51, 51, 51);
      background-color: rgb(255, 255, 255);
      border-color: rgb(204, 204, 204);
    }

    .btn {
      display: inline-block;
      margin-bottom: 0px;
      font-size: 14px;
      font-weight: 400;
      line-height: 1.42857;
      text-align: center;
      white-space: nowrap;
      vertical-align: middle;
      touch-action: manipulation;
      cursor: pointer;
      user-select: none;
      background-image: none;
      padding: 6px 12px;
      border-width: 1px;
      border-style: solid;
      border-color: transparent;
      border-image: initial;
      border-radius: 4px;
    }
  </style>
  <body onload="init();">
    <div
      id="preview"
      style="
        display: none;
        text-align: center;
        padding-top: 250px;
        font-weight: bold;
      "
    >
      <img src="./static/assets/graphic-image/39-1.gif" alt="" /><br />
      <br />
      <span>正在操作，请稍候</span>
    </div>
    <div id="leaf_map" style="width: 100%; height: 95%"></div>
  </body>
</html>
```
