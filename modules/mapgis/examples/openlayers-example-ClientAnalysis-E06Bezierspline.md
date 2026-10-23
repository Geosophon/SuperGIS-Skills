# openlayers/example/ClientAnalysis/E06Bezierspline.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/openlayers/example/ClientAnalysis/E06Bezierspline.htm`

## 页面

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title></title>
    <!--当前示例页面样式表引用-->
    <link rel="stylesheet" href="./static/modules/openlayers/example/style.css" />
    <script include="jquery,turf" src="./static/libs/include-openlayers-local.js"></script>
    <script type="text/javascript">
      var map = null;
      function init() {
          //初始化地图容器
          map = new ol.Map({
              target: 'mapCon',     //地图容器div的ID
              controls: ol.control.defaults({
                  attributionOptions: ({
                      collapsible: true
                  })
              }),
              view: new ol.View({
                  center: [19,-75],  //地图初始中心点
                  maxZoom: 28,     //最大瓦片显示级数
                  minZoom: 1,      //最小瓦片显示级数
                  zoom: 7,         //地图初始显示级数
                  projection:"EPSG:4326"
              })
          });

          map.addLayer(new ol.layer.Tile({
                source: new ol.source.TileImage({
                    url:'http://wprd0{1-4}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=7&x={x}&y={y}&z={z}'
                })
          }));

          var posArr = [[18.427501,-76.091308],[18.729501,-76.695556],[19.40443,-76.552734],[19.134789,-74.61914],[20.07657,-73.652343],[20.210656,-73.157958]];
          var linOri = turf.lineString(posArr);
          var linDes = turf.bezierSpline(linOri);

          let oljson = new ol.format.GeoJSON();
          var  oriFeature = oljson.readFeature(linOri);
          oriFeature.set("type","ori");
          var  desFeature = oljson.readFeature(linDes);
          desFeature.set("type","des");
          var styles = {
              'ori': new ol.style.Style({
                  stroke: new ol.style.Stroke({
                      width: 2,
                      color: [0,255,255, 0.6]
                  })
              }),
              'des': new ol.style.Style({
                  stroke: new ol.style.Stroke({
                      width: 3,
                      color: [255, 0, 0, 0.6]
                  })
              })
          };
          var vectorLayer = new ol.layer.Vector({
              source: new ol.source.Vector({
                  features: [oriFeature, desFeature]
              }),
              style: function (feature) {
                  return styles[feature.get('type')];
              }
          });
          map.addLayer(vectorLayer);
      }
    </script>
</head>

<body onload="init()">
    <div id="mapCon">
    </div>
</body>

</html>
```
