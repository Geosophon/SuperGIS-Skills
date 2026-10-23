# cesium/example/visualization/EChart/echart-big-line.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/visualization/EChart/echart-big-line.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>渐进线-纽约街道</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--引入echarts-->
    <script type="text/javascript" src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/echarts/echarts.min-5.0.js"></script>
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
      // 定义三维视图的主要类
      let map, sceneView, viewer
      // 数据一共28片
      let CHUNK_COUNT = 32
      // echarts实例
      let innerLayer = null

      //初始化
      function init() {
        // 初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        // echarts
        initEcharts()
      }

      // 初始化球体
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
        // 添加天地图
        addTDTLayer()
      }

      function addTDTLayer() {
        // 添加天地图
        const tdtUrl = 'https://t{s}.tianditu.gov.cn/';
        // 服务负载子域
        const subdomains=['0','1','2','3','4','5','6','7'];
        // 叠加影像服务
        const tdtProvider = new zondy.cesium.UrlTemplateImageryProvider({
            url: tdtUrl + 'DataServer?T=img_w&x={x}&y={y}&l={z}&tk=' + getTDTToken(),
            subdomains: subdomains,
            tilingScheme : new Cesium.WebMercatorTilingScheme(),
            maximumLevel : 18
        });
        viewer.imageryLayers.addImageryProvider(tdtProvider)
      }

      //飞到指定视角
      function flyTo() {
        //飞到指定视角
        sceneView.goTo({
          center: [-74.04327099998152, 40.86737600240287, 200000.0]
        })
      }

      // 循环请求对应的网络数据，数据格式是Int32Array,并解析对应的二级制流
      function fetchData(idx) {
        if (idx >= CHUNK_COUNT) {
          return
        }
        let dataURL = `http://YOUR_MAPGIS_HOST:8200/Vector/bin/bigLine/links_ny_${idx}.bin`
        httpGetPromise(dataURL).then((res) => {
          let rawData = new Float32Array(res)
          let data = new Float64Array(rawData.length - 2)
          let offsetX = rawData[0]
          let offsetY = rawData[1]
          let off = 0
          for (let i = 2; i < rawData.length; ) {
            let count = rawData[i++]
            data[off++] = count
            for (let k = 0; k < count; k++) {
              let x = rawData[i++] + offsetX
              let y = rawData[i++] + offsetY
              data[off++] = x
              data[off++] = y
            }
          }
          innerLayer.chart.appendData({
            seriesIndex: 0,
            data: data
          })
        })
        fetchData(idx + 1)
      }

      //echarts
      function initEcharts() {
        // options参数请参考百度echarts-options
        // https://echarts.apache.org/zh/option.html#title
        let option = {
          progressive: 2000, // 一次渲染20000点
          cesium: {
            roam: true
          },
          animation: false,
          postRender: true,
          series: [
            {
              type: 'lines',
              coordinateSystem: 'cesium', // 设置cesium坐标系
              blendMode: 'lighter',
              dimensions: ['value'],
              data: new Float64Array(), // 关键点： 数据必须处理成Float64Array格式，否则超出浏览器内存
              polyline: true,
              large: true,
              lineStyle: {
                color: 'red',
                width: 0.5,
                opacity: 0.3
              }
            }
          ]
        }
        // 声明echarts图层并将其显示到三维球上
        const layer = new zondy.layer.EchartsLayer({
          echartsOptions: option
        })
        map.add(layer)
        //图层添加完毕事件
        layer.on('layerview-created', function (result) {
          innerLayer = sceneView.getInnerLayer(result.layer)
          fetchData(0)
          // 图层视图加载完毕之后，飞到指定视角
          flyTo()
        })
      }

      // 发送请求获取数据
      function httpGetPromise(url) {
        return new Promise(function (resolve, reject) {
          const handler = function () {
            if (this.readyState !== 4) {
              return
            }
            if (this.status === 200) {
              resolve(this.response)
            } else {
              reject(new Error(this.statusText))
            }
          }
          const client = new XMLHttpRequest()
          client.open('GET', url)
          client.onreadystatechange = handler
          // 数据类型arraybuffer
          client.responseType = 'arraybuffer'
          client.send()
        })
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
  </body>
</html>
```
