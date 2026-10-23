# cesium/example/query/clientQuery/static-monomer-m3d1.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/query/clientQuery/static-monomer-m3d1.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>M3D(1.0)静态单体化</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>

    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer, innerLayer

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加M3D1.0数据
        addM3DModelCacheLayer()
        //初始化查询操作
        initQuery()
      }

      //构造三维视图类（视图容器div的id，三维视图设置参数）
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

      //添加M3D1.0数据
      function addM3DModelCacheLayer() {
        let url =
          'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D//1.0/景观示例/景观_建筑模型_1.mcj'
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/M3DModelCacheLayer.html
        let m3dLayer = new zondy.layer.M3DModelCacheLayer({
          url: url,
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(m3dLayer)
        // 图层加载完毕
        m3dLayer.on('layerview-created', function (result) {
          // 获取图层
          innerLayer = sceneView.getInnerLayer(result.layer)
        })
      }

      // 初始化查询操作
      function initQuery() {
        // 创建OID提示框
        let nameOverlay = document.createElement('div')
        viewer.container.appendChild(nameOverlay)
        nameOverlay.className = 'backdrop'
        nameOverlay.style.display = 'none'
        nameOverlay.style.position = 'absolute'
        nameOverlay.style.bottom = '0'
        nameOverlay.style.left = '0'
        nameOverlay.style.padding = '4px'
        nameOverlay.style.backgroundColor = 'white'
        nameOverlay.style.width = '400px'
        nameOverlay.style.maxHeight = '200px'
        nameOverlay.style.overflow = 'auto'

        // 设置点击函数
        viewer.screenSpaceEventHandler.setInputAction(function onLeftClick(
          movement
        ) {
          // 根据鼠标点击拾取要素
          let pickedFeature = viewer.scene.pick(movement.position)
          if (pickedFeature) {
            // 获取要素上的OID，该属性绑在name变量上XX_0_OID
            let title = pickedFeature.getProperty('name')
            // 分割字符串
            let values = title.split('_')
            // 获取OID
            let OID = parseInt(values[2])

            let condition =
              '${name} === ' + `'${pickedFeature.getProperty('name')}'`

            // 为要素添加高亮样式
            innerLayer.style = new Cesium.Cesium3DTileStyle({
              color: {
                conditions: [[condition, "color('red', 0.8)"]]
              }
            })

            // 获取高亮要素的属性字段列表
            const propertyNames = pickedFeature.getPropertyIds ? pickedFeature.getPropertyIds() : pickedFeature.getPropertyNames()

            // 更新要素属性数据
            if (propertyNames) {
              nameOverlay.style.display = 'block'
              nameOverlay.style.bottom =
                viewer.canvas.clientHeight - movement.position.y + 'px'
              nameOverlay.style.left = movement.position.x + 'px'
              let innerHTML = '<table><tbody>'
              propertyNames.forEach(function (propertyName) {
                innerHTML += '<tr><th>' + propertyName + '</th><td>' + pickedFeature.getProperty(propertyName) + '</td></tr>'
              })
              innerHTML += '</tbody></table>'
              nameOverlay.innerHTML = innerHTML
            }
          }
        },
        Cesium.ScreenSpaceEventType.LEFT_CLICK)
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
  </body>
</html>
```
