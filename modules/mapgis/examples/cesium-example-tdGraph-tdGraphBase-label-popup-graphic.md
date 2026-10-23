# cesium/example/tdGraph/tdGraphBase/label-popup-graphic.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/tdGraph/tdGraphBase/label-popup-graphic.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>气泡弹窗</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>

    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer
      let graphicsLayer
      //鼠标事件
      let handler = null
      //dom的pop
      let domPopup = null
      //click添加的pop
      let clickPopups = []

      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加天地图
        addTDT()
        //初始化标绘图层
        addGraphicLayer()
        //直接弹出存在于dom节点上的气泡框
        addPopupByDom(114.285992, 30.585234)
      }

      //初始化标绘图层
      function addGraphicLayer() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/GraphicsLayer.html
        graphicsLayer = new zondy.cesium.GraphicsLayer(viewer, {})
      }

      function activeClickAdd() {
        if (!handler) {
          handler = new Cesium.ScreenSpaceEventHandler(viewer.scene.canvas)
          handler.setInputAction(function (event) {
            let cartesian = viewer.camera.pickEllipsoid(event.position)
            let cartographic = Cesium.Cartographic.fromCartesian(cartesian)
            let lon = Cesium.Math.toDegrees(cartographic.longitude) // 经度
            let lat = Cesium.Math.toDegrees(cartographic.latitude) // 纬度
            addPopupByHtml(lon, lat)
          }, Cesium.ScreenSpaceEventType.LEFT_CLICK)
        }
      }

      function disActive() {
        if (handler) {
          handler.removeInputAction(Cesium.ScreenSpaceEventType.LEFT_CLICK)
          handler = null
        }
      }

      function addPopupByHtml(lon, lat) {
        let html = `
            <div class="box" id="clickPopups-${clickPopups.length}" style="display: block">
              <div class="pine"></div>
              <div class="box-wrap">
                <div class="adorn big"></div>
                <div class="adorn middle"></div>
                <div class="adorn small"></div>
                <div class="close-btn" onclick="removeClickPopup(${clickPopups.length})"></div>
                <div class="station-popup-content">
                  <div class="station-name-div">江汉路地铁站</div>
                  <div class="one-ls-div">
                    <div class="ls-name" style="color:#EB81B9">2号线</div>
                    <div class="one-s-div">
                      <span>开往&nbsp;</span><span class="station-name-span">光谷广场</span><span>首 06:00</span><span>&nbsp;&nbsp;末 23:18</span>
                    </div>
                    <div class="one-s-div">
                      <span>开往&nbsp;</span><span class="station-name-span">天河机场</span><span>首 06:02</span><span>&nbsp;&nbsp;末 23:02</span>
                    </div>
                  </div>
                  <div class="one-ls-div">
                    <div class="ls-name" style="color:#018237">6号线</div>
                    <div class="one-s-div">
                      <span>开往&nbsp;</span><span class="station-name-span">东风公司</span><span>首 06:07</span><span>&nbsp;&nbsp;末 23:00</span>
                    </div>
                    <div class="one-s-div">
                      <span>开往&nbsp;</span><span class="station-name-span">金银湖公园</span><span>首 06:04</span><span>&nbsp;&nbsp;末 23:06</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>`
        let popupGraphic = new zondy.cesium.Graphic({
          //标绘类型
          type: 'div',
          //标绘位置
          positions: [Cesium.Cartesian3.fromDegrees(lon, lat, 0)],
          //标绘样式
          style: {
            //html字符串
            html: html,
            pixelOffset: new Cesium.Cartesian2(8, 56)
          }
        })
        //将标绘添加入标绘图层
        let graphic = graphicsLayer.addGraphic(popupGraphic)
        clickPopups.push(graphic)
      }

      function removeClickPopup(index) {
        clickPopups[index].remove()
        document.getElementById(`clickPopups-${index}`).remove()
      }

      function addPopupByDom(popupLon, popupLat) {
        let popupDiv = document.getElementById('popupDiv')
        popupDiv.style.display = 'block'
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/Graphic.html
        let popupGraphic = new zondy.cesium.Graphic({
          //标绘类型
          type: 'div',
          //标绘位置
          positions: [Cesium.Cartesian3.fromDegrees(popupLon, popupLat, 0)],
          //标绘样式
          style: {
            //dom对象
            html: popupDiv,
            pixelOffset: new Cesium.Cartesian2(8, 56)
          }
        })
        //将标绘添加入标绘图层
        domPopup = graphicsLayer.addGraphic(popupGraphic)
        //飞到指定视角
        sceneView.goTo({
          center: [popupLon, popupLat, 5000]
        })
      }

      function removeDomPopup() {
        domPopup.remove()
        document.getElementById('popupDiv').remove()
      }

      function initViewer() {
        //初始化图层管理容器
        map = new zondy.Map()
        //初始化地图视图对象
        sceneView = new zondy.cesium.SceneView({
          //视图id
          viewId: 'mapgis-3d-viewer',
          //图层管理容器
          map: map
        })
        //获取视图对象
        viewer = sceneView.getInnerView()
      }

      function addTDT() {
        let TDTLayer = new zondy.layer.WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/img_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(TDTLayer)
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: 200px">
      <button
        type="button"
        class="layui-btn layui-btn-sm layui-btn-normal"
        onclick="activeClickAdd()"
      >
        激活点击添加
      </button>
      <button
        type="button"
        class="layui-btn layui-btn-sm layui-btn-normal"
        onclick="disActive()"
      >
        取消激活
      </button>
    </div>
    <div id="popupDiv" class="box">
      <div class="pine"></div>
      <div class="box-wrap">
        <div class="adorn big"></div>
        <div class="adorn middle"></div>
        <div class="adorn small"></div>
        <div class="close-btn" onclick="removeDomPopup()"></div>
        <div class="station-popup-content">
          <div class="station-name-div">循礼门地铁站</div>
          <div class="one-ls-div">
            <div class="ls-name" style="color: #3080b7">1号线</div>
            <div class="one-s-div">
              <span>开往&nbsp;</span
              ><span class="station-name-span">汉口北</span><span>首 06:04</span
              ><span>&nbsp;&nbsp;末 23:21</span>
            </div>
            <div class="one-s-div">
              <span>开往&nbsp;</span><span class="station-name-span">径河</span
              ><span>首 06:00</span><span>&nbsp;&nbsp;末 22:59</span>
            </div>
          </div>
          <div class="one-ls-div">
            <div class="ls-name" style="color: #eb81b9">2号线</div>
            <div class="one-s-div">
              <span>开往&nbsp;</span
              ><span class="station-name-span">光谷广场</span
              ><span>首 06:00</span><span>&nbsp;&nbsp;末 23:18</span>
            </div>
            <div class="one-s-div">
              <span>开往&nbsp;</span
              ><span class="station-name-span">天河机场</span
              ><span>首 06:02</span><span>&nbsp;&nbsp;末 23:02</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </body>
  <style>
    .box {
      width: 300px;
      position: relative;
      bottom: 0;
      left: 0;
      font-size: 12px;
      display: none;
      pointer-events: auto;
      font-family: 'Microsoft YaHei';
    }

    .box-wrap {
      position: absolute;
      left: 45px;
      top: 0;
      width: 100%;
      min-height: 1rem;
      border-top: 1px solid #4ae6ff;
    }

    .station-popup-content {
      width: 100%;
      height: 100%;
      background-color: rgba(18, 59, 68, 0.8);
      box-sizing: border-box;
      padding: 8px;
      text-align: left;
      color: #fff;
      font-size: 12px;
    }

    .one-ls-div {
      padding: 3px 15px 0 15px;
    }

    .ls-name {
      margin-bottom: 4px;
      font-style: italic;
      font-weight: bold;
    }

    .station-name-div {
      width: 100%;
      padding: 4px;
      box-sizing: border-box;
      text-indent: 8px;
      background-color: rgba(18, 59, 68, 1);
      margin-top: 5px;
    }

    .station-name-span {
      font-weight: bold;
      width: 112px;
      display: inline-block;
    }

    .pine {
      position: absolute;
      border-top: 1px solid #42c9df;
      width: 75px;
      height: 75px;
      left: -30px;
      box-sizing: border-box;
      transform-origin: top right;
      transform: rotateZ(-45deg);
    }

    .adorn {
      background-color: rgba(74, 230, 255, 1);
      position: absolute;
      height: 8px;
      transform: skewX(45deg);
    }

    .adorn.big {
      width: 19px;
      right: 22px;
    }

    .adorn.middle {
      width: 8px;
      right: 11px;
    }

    .adorn.small {
      width: 4px;
      right: 4px;
    }

    .close-btn {
      position: absolute;
      right: 0;
      top: 0;
      transform: translate(50%, -50%);
      width: 15px;
      height: 15px;
      border: 1px solid #00fbff;
      border-radius: 50%;
      color: #00fbff;
      line-height: 8px;
      text-align: center;
      cursor: pointer;
      z-index: 111;
      background: #00253f;
    }

    .close-btn::before {
      content: '\2715';
      font-size: 12px;
      line-height: 13px;
    }
  </style>
</html>
```
