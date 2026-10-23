# iClient3D-for-WebGL/supermap-plugin-for-cesium/examples/webgl/敏感点范例.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/examples/webgl/敏感点范例.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=Edge,chrome=1" />
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, minimum-scale=1, user-scalable=no" />
    <title>插件3D Tiles</title>
  <!-- 引入原生Cesium和SuperMap插件 -->
    <link href="../../Build/Cesium-1.133/Cesium/Widgets/widgets.css" rel="stylesheet" />
    <script src="../../Build/Cesium-1.133/Cesium/Cesium.js"></script>
    <script src="../../Build/SuperMapCesiumPlugin/SuperMapCesiumPlugin.js"></script>
    <script src="./js/jquery.min.js"></script>
    <link href="./css/pretty.css" rel="stylesheet">
  </head>

  <body>
    <div id="cesiumContainer"></div>
    <div id="loadingbar" class="spinner">
      <div class="spinner-container container1">
        <div class="circle1"></div>
        <div class="circle2"></div>
        <div class="circle3"></div>
        <div class="circle4"></div>
      </div>
      <div class="spinner-container container2">
        <div class="circle1"></div>
        <div class="circle2"></div>
        <div class="circle3"></div>
        <div class="circle4"></div>
      </div>
      <div class="spinner-container container3">
        <div class="circle1"></div>
        <div class="circle2"></div>
        <div class="circle3"></div>
        <div class="circle4"></div>
      </div>
    </div>

    <div id="toolbar" class="param-container tool-bar">
      <div class="param-item">
        <button type="button" id="getSlope" class="button black">获取坡度坡向</button>
        <button type="button" id="refresh" class="button black">刷新</button>
        <button type="button" id="removeMap" class="button black">移除</button>
        <br />
        <b>透明度：</b>
        <input
          type="range"
          id="layerAlpha"
          min="60.0"
          max="100.0"
          value="60.0"
          step="0.1"
          style="margin-left: 15px; width: 250px"
        />
        <br />
      </div>
    </div>

    <script>
     async function onload(Cesium, SuperMapCesiumPlugin) {
        if (SuperMapCesiumPlugin === undefined) {
          return;
        }

        var viewer = new Cesium.Viewer("cesiumContainer",{
              terrainProvider: new SuperMapCesiumPlugin.SuperMapTerrainProvider({
                    url: 'http://YOUR_SUPERMAP_HOST:8090/iserver/services/3D-ZhuFengDiXingYingXiang/rest/realspace/datas/srtm_54_07@zhufeng',
                    requestVertexNormals: true,
                    isSct: true,
                    invisibility: true
                }),
        });
        var scene = viewer.scene;
        scene.logarithmicDepthBuffer = true;
        scene.globe.show = true;
        viewer.camera.sensitivePositionRatio = 0.5;
        var layer = viewer.imageryLayers.addImageryProvider(await SuperMapCesiumPlugin.SuperMapImageryProvider.fromUrl(
          "http://YOUR_SUPERMAP_HOST_2:8090/iserver/services/3D-ZhuFengDiXingYingXiang/rest/realspace/datas/image"
        ));
        viewer.scene.camera.setView({
                destination: new Cesium.Cartesian3(241830.8920343938, 5722393.397545987, 2936224.94997604),
                orientation: {
                    heading: 5.6241836733355735,
                    pitch: -0.5416393851933043
                }
            })
        var tile_lay = new Cesium.TileCoordinatesImageryProvider({});
        viewer.imageryLayers.addImageryProvider(tile_lay);
        $("#loadingbar").remove();

        viewer.scene.globe.depthTestAgainstTerrain = true;

        //可视化敏感点位置，用于开发测试
        $("#getSlope").on("click", function () {
          viewer.entities.removeAll();
          viewer.entities.add({
                  position: viewer.camera._sensitivePosition,
                  point: {
                      color: Cesium.Color.RED, //设置文字填充的颜色
                      pixelSize: 20,
                  },
              });
      })


      }
      if (typeof Cesium !== "undefined") {
        //window.startupCalled = true;
        onload(Cesium,SuperMapCesiumPlugin);
      }
    </script>
  </body>
</html>
```
