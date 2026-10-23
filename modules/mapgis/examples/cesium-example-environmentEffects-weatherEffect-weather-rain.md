# cesium/example/environmentEffects/weatherEffect/weather-rain.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/environmentEffects/weatherEffect/weather-rain.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta
      name="viewport"
      content="initial-scale=1,maximum-scale=1,user-scalable=no"
    />
    <title>雨天气和地面积水</title>
    <!--加载Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/Cesium.js"></script>
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/Widgets/widgets.css"
    />
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!--示例公共样式-->
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"
    />
  </head>

  <body>
    <div id="mapgis-3d-viewer"></div>
    <script type="module">
      'use strict'
      import { Pane } from 'http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/tweakpane/tweakpane.min.js'

      // 定义视图等变量
      let map,
        sceneView,
        viewer,
        pane,
        puddle,
        rainStage,
        puddleControls,
        rainControls

      const defaultPuddleControls = {
        // 积水效果
        showPuddle: true,
        puddleAlpha: 0.5,
        puddleSize: 0.5,
        showRipple: true,
        rippleNumber: 0.5,
        rippleSize: 0.5,
        showReflection: true,
        reflectionAlpha: 0.5
      }
      //添加雨的参数
      let defaultRainControls = {
        alpha: 0.3, //透明度[0,1]
        angle: 0, //倾斜角度[-30,30],sin(angle)
        speed: 15, //雨丝速度[0,∞],推荐使用[0-20]
        rainLength: 0.0, //附加长度，雨丝本身具有一定长度
        factor: 0.1, //混合度[0,1],
        viewer: viewer
      }
      async function init() {
        initViewer()
        await addModel()
        addTDT()
        initRain()
        initPuddle()
        initUI()
      }
      init()

      // 初始场景
      function initViewer() {
        map = new zondy.Map()
        sceneView = new zondy.cesium.SceneView({
          viewId: 'mapgis-3d-viewer',
          map: map,
          initGoto: false,
          extensionOptions: {
            timeline: true
          }
        })
        viewer = sceneView.getInnerView()
        viewer.scene.globe.depthTestAgainstTerrain = true
      }
      // 添加模型
      async function addModel() {
        const tileset = await Cesium.MapGISM3DSet.fromUrl(
          // 服务基地址
          'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D/2.0/OSGB-大雁塔_m3d_meshopt_ktx2/OSGB-大雁塔_m3d_meshopt_ktx2.mcj'
        )
        viewer.scene.primitives.add(tileset)
        // sceneView.on('loaded', () => {
        //   viewer.zoomTo(tileset)
        // })
        viewer.zoomTo(tileset)
      }
      // 添加天地图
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
      function initRain() {
        //特效对象
        rainStage = null
        rainStage = zondy.cesium.PostProcessStageLibrary.createRainStage({
          viewer
        })
        viewer.scene.postProcessStages.add(rainStage)
      }
      //移除雨
      function removeRain() {
        viewer.scene.postProcessStages.remove(rainStage)
        rainStage = null
      }
      function initPuddle() {
        let rectangle = Cesium.Rectangle.fromDegrees(
          108.95755019953876,
          34.21755995121934,
          108.96125447118449,
          34.22169909914171
        )
        puddle = new zondy.cesium.Puddle({
          viewer,
          rectangle
          // show: true,              // 显示积水效果
          // alpha: 0.9,            // 设置积水透明度为0.7
          // puddleSize: 0.8,         // 设置水坑大小为0.8
          // showRipple: true,        // 开启涟漪效果
          // rippleNumber: 0.9,       // 设置涟漪数量为0.6
          // rippleSize: 0.9          // 设置涟漪大小为0.4 });
        })
      }

      // 初始化UI组件
      function initUI() {
        if (pane) {
          pane.dispose()
        }
        pane = new Pane({
          title: '积水特效操作面板'
        })

        const rainFolder = pane.addFolder({
          title: '降雨控制'
        })

        const puddleFolder = pane.addFolder({
          title: '积水控制'
        })

        puddleControls = Object.assign({}, defaultPuddleControls)
        rainControls = Object.assign({}, defaultRainControls)

        rainFolder
          .addBinding(rainControls, 'alpha', {
            label: '降雨透明度',
            min: 0,
            max: 1
          })
          .on('change', (e) => {
            if (rainStage) {
              rainStage.uniforms.alpha = e.value
            }
          })

        rainFolder
          .addBinding(rainControls, 'angle', {
            label: '倾斜角度',
            min: -30,
            max: 30
          })
          .on('change', (e) => {
            if (rainStage) {
              rainStage.uniforms.angle = e.value
            }
          })

        rainFolder
          .addBinding(rainControls, 'speed', {
            label: '雨丝速度',
            min: 0,
            max: 50
          })
          .on('change', (e) => {
            if (rainStage) {
              rainStage.uniforms.speed = e.value
            }
          })

        rainFolder
          .addBinding(rainControls, 'rainLength', {
            label: '附加长度',
            min: 0,
            max: 1
          })
          .on('change', (e) => {
            if (rainStage) {
              rainStage.uniforms.rainLength = e.value
            }
          })

        rainFolder
          .addBinding(rainControls, 'factor', {
            label: '混合度',
            min: 0,
            max: 1
          })
          .on('change', (e) => {
            if (rainStage) {
              rainStage.uniforms.factor = e.value
            }
          })

        // 积水控制
        puddleFolder
          .addBinding(puddleControls, 'showPuddle', {
            label: '显示积水'
          })
          .on('change', (e) => {
            puddle.show = e.value
          })

        puddleFolder
          .addBinding(puddleControls, 'puddleAlpha', {
            label: '积水透明度',
            min: 0,
            max: 1
          })
          .on('change', (e) => {
            puddle.alpha = e.value
          })

        puddleFolder
          .addBinding(puddleControls, 'puddleSize', {
            label: '积水大小',
            min: 0,
            max: 1
          })
          .on('change', (e) => {
            puddle.puddleSize = e.value
          })

        puddleFolder
          .addBinding(puddleControls, 'showRipple', {
            label: '显示波纹'
          })
          .on('change', (e) => {
            puddle.showRipple = e.value
          })

        puddleFolder
          .addBinding(puddleControls, 'rippleNumber', {
            label: '波纹数量',
            min: 0,
            max: 1
          })
          .on('change', (e) => {
            puddle.rippleNumber = e.value
          })

        puddleFolder
          .addBinding(puddleControls, 'rippleSize', {
            label: '波纹大小',
            min: 0,
            max: 1
          })
          .on('change', (e) => {
            puddle.rippleSize = e.value
          })

        puddleFolder
          .addBinding(puddleControls, 'showReflection', {
            label: '显示反射'
          })
          .on('change', (e) => {
            puddle.reflection.show = e.value
          })

        puddleFolder
          .addBinding(puddleControls, 'reflectionAlpha', {
            label: '反射透明度',
            min: 0,
            max: 1
          })
          .on('change', (e) => {
            puddle.reflection.alpha = e.value
          })
        puddleFolder
          .addButton({
            title: '重置'
          })
          .on('click', () => {
            puddle.destroy()
            initPuddle()
            removeRain()
            initRain()
            initUI()
          })
      }
    </script>

    <style>
      /* tweakpane样式 */
      .tp-dfwv {
        position: absolute;
        top: 15px;
        /* left: 10px; */
        width: 240px;
      }
    </style>
  </body>
</html>
```
