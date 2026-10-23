# iClient-JavaScript/examples/component/components_tianditu_vue.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/component/components_tianditu_vue.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入 
* vue-iclient (https://github.com/SuperMap/vue-iclient)
* mapbox-gl-enhance (https://iclient.supermap.io/web/libs/mapbox-gl-js-enhance/1.12.1-13/mapbox-gl-enhance.js)
*********************************************************************-->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title data-i18n="resources.title_componentsTianditu_Vue"></title>
    <script type="text/javascript" include="vue" src="../js/include-web.js"></script>
    <script
      include="iclient-mapboxgl-vue,mapbox-gl-enhance"
      src="../../dist/mapboxgl/include-mapboxgl.js"
    ></script>
    <style>
      #main {
        margin: 0 auto;
        width: 100%;
        height: 100%;
      }
    </style>
  </head>
  <body style="margin: 0; overflow: hidden; background: #fff; width: 100%; height: 100%;">
    <div id="main">
      <sm-web-map :map-options="mapOptions"></sm-web-map>
    </div>
    <script>
      new Vue({
        el: '#main',
        data() {
          return {
            mapOptions: {
              center: [126.64318, 45.74141],
              zoom: 11,
              style: {
                version: 8,
                sources: {
                  baseLayer_img: {
                    type: 'raster',
                    tiles: [
                      'https://t0.tianditu.gov.cn/img_w/wmts?tk=YOUR_TOKEN&service=WMTS&request=GetTile&version=1.0.0&style=default&tilematrixSet=w&format=tiles&width=256&height=256&layer=img&tilematrix={z}&tilerow={y}&tilecol={x}'
                    ],
                    tileSize: 256
                  },
                  baseLayer_vec: {
                    type: 'raster',
                    tiles: [
                      'https://t0.tianditu.gov.cn/vec_w/wmts?tk=YOUR_TOKEN&service=WMTS&request=GetTile&version=1.0.0&style=default&tilematrixSet=w&format=tiles&width=256&height=256&layer=vec&tilematrix={z}&tilerow={y}&tilecol={x}'
                    ],
                    tileSize: 256
                  },
                  labelLayer_img: {
                    type: 'raster',
                    tiles: [
                      'https://t0.tianditu.gov.cn/cia_w/wmts?tk=YOUR_TOKEN&service=WMTS&request=GetTile&version=1.0.0&style=default&tilematrixSet=w&format=tiles&width=256&height=256&layer=cia&tilematrix={z}&tilerow={y}&tilecol={x}'
                    ],
                    tileSize: 256
                  },
                  labelLayer_vec: {
                    type: 'raster',
                    tiles: [
                      'https://t0.tianditu.gov.cn/cva_w/wmts?tk=YOUR_TOKEN&service=WMTS&request=GetTile&version=1.0.0&style=default&tilematrixSet=w&format=tiles&width=256&height=256&layer=cva&tilematrix={z}&tilerow={y}&tilecol={x}'
                    ],
                    tileSize: 256
                  }
                },
                layers: [
                  {
                    id: 'baseLayer_img',
                    type: 'raster',
                    source: 'baseLayer_img',
                    minzoom: 0,
                    maxzoom: 12
                  },
                  {
                    id: 'baseLayer_vec',
                    type: 'raster',
                    source: 'baseLayer_vec',
                    minzoom: 12,
                    maxzoom: 18
                  },
                  {
                    id: 'labelLayer_img',
                    type: 'raster',
                    source: 'labelLayer_img',
                    minzoom: 0,
                    maxzoom: 12
                  },
                  {
                    id: 'labelLayer_vec',
                    type: 'raster',
                    source: 'labelLayer_vec',
                    minzoom: 12,
                    maxzoom: 18
                  }
                ]
              },
              renderWorldCopies: false
            }
          };
        }
      });
    </script>
  </body>
</html>
```
