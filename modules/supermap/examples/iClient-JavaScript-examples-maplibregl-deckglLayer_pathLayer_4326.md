# iClient-JavaScript/examples/maplibregl/deckglLayer_pathLayer_4326.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/maplibregl/deckglLayer_pathLayer_4326.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入 
* deck.gl (https://github.com/visgl/deck.gl)
* maplibre-gl-enhance (https://iclient.supermap.io/web/libs/maplibre-gl-js-enhance/5.9.0-1/maplibre-gl-enhance.js)
*********************************************************************-->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
    <title data-i18n="resources.title_mb_deckglLayer_pathLayerWGS84"></title>
    <script type="text/javascript" include="jquery" src="../js/include-web.js"></script>
    <style>
      body {
        margin: 0;
        padding: 0;
      }

      #map {
        position: absolute;
        top: 0;
        bottom: 0;
        width: 100%;
      }
      .maplibregl-marker {
        width: 10px;
        height: 10px;
        background: red;
        margin-top: -5px;
        margin-left: -5px;
        border-radius: 5px;
        cursor: pointer;
      }
    </style>
  </head>

  <body>
    <div id="map"></div>
    <script
      type="text/javascript"
      include="maplibre-gl-enhance,deck"
      src="../../dist/maplibregl/include-maplibregl.js"
    ></script>
    <script type="text/javascript">
      var host = window.isLocal ? window.server : 'https://iserver.supermap.io';
      var map = new maplibregl.Map({
        container: 'map',
        style: {
          version: 8,
          sources: {
            'raster-tiles': {
              type: 'raster',
              tiles: [host + '/iserver/services/map-world/rest/maps/World'],
              rasterSource: 'iserver',
              tileSize: 256
            }
          },

          layers: [
            {
              id: 'simple-tiles',
              type: 'raster',
              source: 'raster-tiles',
              minzoom: 0,
              maxzoom: 22
            }
          ]
        },
        crs: 'EPSG:4326',
        center: [-122.28293365065224, 37.924513609424366],
        zoom: 11
      });
      $.get('../data/deck.gl/bart-lines.json', function(features) {
        addLayer(features);
      });

      function addLayer(features) {
        deckglLayer = new maplibregl.supermap.DeckglLayer('path-layer', {
          data: features,
          props: {
            widthScale: 20, //线宽比例
            widthMinPixels: 2, //线宽最小像素值
            coordinateSystem: 3,
            onHover: function(feature) {
              console.log(feature);
            }
            //该类型可配置的其他参数有：
            //widthMaxPixels  线宽最大像素值，默认为 Number.MAX_SAFE_INTEGER；
            //rounded  节点是否绘制为弧形，可选参数，默认为 false；
            //miterLimit  节点相对于线宽的最大范围，默认为 4，仅在 rounded 为 false 时有效；
            //fp64  否应以高精度64位模式呈现图层，默认为 false；
            //dashJustified 是否虚线形式显示，默认为 false，仅在 getDashArray() 回调函数被指定时有效；
          },
          callback: {
            getPath: function(d) {
              return d.path;
            },
            getColor: function(d) {
              return d.color.colorRgb();
            },
            getWidth: function(d) {
              return 5;
            }
          }
        });
        map.addLayer(deckglLayer);
      }

      var reg = /^#([0-9a-fA-f]{3}|[0-9a-fA-f]{6})$/;
      /*16进制颜色转为RGB格式*/
      String.prototype.colorRgb = function() {
        var sColor = this.toLowerCase();
        if (sColor && reg.test(sColor)) {
          if (sColor.length === 4) {
            var sColorNew = '#';
            for (var i = 1; i < 4; i += 1) {
              sColorNew += sColor.slice(i, i + 1).concat(sColor.slice(i, i + 1));
            }
            sColor = sColorNew;
          }
          //处理六位的颜色值
          var sColorChange = [];
          for (var i = 1; i < 7; i += 2) {
            sColorChange.push(parseInt('0x' + sColor.slice(i, i + 2)));
          }
          return sColorChange;
        } else {
          return sColor;
        }
      };
    </script>
  </body>
</html>
```
