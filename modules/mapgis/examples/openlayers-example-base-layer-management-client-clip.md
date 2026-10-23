# openlayers/example/base/layer-management/client-clip.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/openlayers/example/base/layer-management/client-clip.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  
<head>
  <title>图层裁剪(客户端)</title>
  <!--引入当前页面样式表-->
  <script src="./static/libs/include-openlayers-local.js"></script>
  <script type="text/javascript">
    //定义地图文档图层和地图
    var map, currentLayer
    //设置裁剪区默认值
    var multiPolygonCoords = {
      type:'MultiPolygon',
      coordinates:[
        [[[70,60],[104,50],[138,60],[138,10],[104,0],[70,10],[70,60]]]
      ],
    }
    var wuhanCoordinates = []
    var { protocol, ip, port } = window.webclient

    function init() {
      // 初始化地图容器
      map = new ol.Map({
        target: 'mapCon',
        view: new ol.View({
          center: [114, 31],
          zoom: 8,
          projection: 'EPSG:4326',
        }),
      })
      // 获取裁剪区域坐标参数
      getClippingAreaCoords()
    }

    // 切换图层
    function changeLayer(value){
      var value = document.getElementById('layers').value; 
      if (currentLayer) {
        removeLayer(currentLayer)
      }
      if (value === 'Doc') {
        addDoc()
      } else if (value === 'MapDocTileLayer') {
        addMapDocTileLayer()
      } else if (value === 'TileLayer') {
        addTileLayer()
      }
    }

    // 切换裁剪区域
    function changeClippingArea(value){
      var value = document.getElementById('clippingArea').value; 
      debugger
      if (value === 'Wuhan') {
        multiPolygonCoords = {
          type:'MultiPolygon',
          coordinates:wuhanCoordinates,
        }
      } else if (value === 'Polygon') {
        multiPolygonCoords = {
          type:'MultiPolygon',
          coordinates:[
            [[[70,60],[104,50],[138,60],[138,10],[104,0],[70,10],[70,60]]]
          ],
        }
      } else if (value === 'Globe') {
        multiPolygonCoords = {
          type:'MultiPolygon',
          coordinates:[
            [[[-180,90],[180,90],[180,-90],[-180,-90],[-180,90]]]
          ],
        }
      }
      // 重新设置图层裁剪区域
      currentLayer.setClippingArea(multiPolygonCoords)
      // 需刷新地图，才能显示重设的裁剪区域效果
      map.render()
    }

    // 加载地图文档图层
    function addDoc(){
      currentLayer = new Zondy.Map.Doc('MapGIS IGS MapDocLayer', 'WorldJWVector', {//SampleDoc
          ip: `${ip}`,
          port: `${port}`,
          clippingArea: multiPolygonCoords,
      })
      map.addLayer(currentLayer)
    }

    // 加载动态裁图的矢量地图文档图层
    function addMapDocTileLayer(){
      currentLayer = new Zondy.Map.MapDocTileLayer('MapGIS IGS MapDocLayer', 'WorldJWVector', {
        ip: `${ip}`,
        port: `${port}`,
        clippingArea: multiPolygonCoords,
      })
      map.addLayer(currentLayer)
    }

    // 加载MapGIS瓦片地图服务图层
    function addTileLayer(){
      currentLayer = new Zondy.Map.TileLayer('MapGIS IGS TileLayer', 'WorldJWTile', {
        ip: `${ip}`,
        port: `${port}`,
        clippingArea: multiPolygonCoords,
      })
      map.addLayer(currentLayer)
    }

    // 移除图层
    function removeLayer(layer){
      map.removeLayer(layer)
      layer = null
    }

    // 获取裁剪区域参数
    function getClippingAreaCoords(){
      fetch('http://YOUR_MAPGIS_HOST:8200/Vector/json/populationSizeGeoJson_2017.json')
      // fetch('https://file.geojson.cn/china/1.5.2/china.json')
        .then(response => {
          if (!response.ok) {
            throw new Error('网络请求失败');
          }
          return response.json(); 
        })
        .then(geojson => {
          // 处理返回的数据
          var coordinates = []
          geojson.features.forEach(feature => {
            if(feature.geometry.type.toLocaleLowerCase()==='polygon'){
              coordinates = coordinates.concat([feature.geometry.coordinates])
            }if(feature.geometry.type.toLocaleLowerCase()==='multipolygon'){
              coordinates = coordinates.concat(feature.geometry.coordinates)
            }
          });
          wuhanCoordinates = coordinates
          multiPolygonCoords = {
            type:'multipolygon',
            coordinates: coordinates
          }
          // 添加初始图层
          addMapDocTileLayer()
        })
        .catch(error => {
          // 处理错误
          console.error('There was a problem with the fetch operation:', error);
        });
    }
  </script>
</head>

<body onload="init()">
  <div id="mapCon" class="mapCon"></div>
  <div id="menuContain" class='menuContain'>
    图层
    <select id="layers" onchange="changeLayer()">
      <option value="Doc">Doc</option>
      <option value="MapDocTileLayer" selected>MapDocTileLayer</option>
      <option value="TileLayer">TileLayer</option>
    </select>
    裁剪区域设置
    <select id="clippingArea" onchange="changeClippingArea()">
      <option value="Wuhan">武汉区域</option>
      <option value="Polygon">六边形区域</option>
      <option value="Globe">全球区域</option>
    </select>
  </div>
</body>
<style>
  .mapCon {
    width: 100%; height: 100%; position: absolute;
  }
  .menuContain {
    position: absolute;
    left: 80px;
  }
</style>
</html>
```
