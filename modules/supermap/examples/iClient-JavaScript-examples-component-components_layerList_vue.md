# iClient-JavaScript/examples/component/components_layerList_vue.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/component/components_layerList_vue.html`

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
  <meta charset="UTF-8">
  <title data-i18n='resources.title_componentsLayerList_Vue'></title>
  <script type="text/javascript" include="vue" src="../js/include-web.js"></script>
  <script include="iclient-mapboxgl-vue,mapbox-gl-enhance" src="../../dist/mapboxgl/include-mapboxgl.js"></script>
  <style>
    #main {
      margin: 0 auto;
      width: 100%;
      height: 100%;
    }
  </style>
</head>

<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
  <div id="main">
    <sm-web-map server-url='https://iportal.supermap.io/iportal' map-id="801571284" style="position: absolute;">
      <!-- 图层列表组件：sm-layer-list -->
      <sm-layer-list position="top-left" :collapsed="false" :attributes="attributes"></sm-layer-list>
    </sm-web-map>
  </div>
  <script>
    new Vue({
      el: '#main',
      data() {
        return {
          attributes: {
            enabled: true,
            position: 'bottom',
            style: {
              width: '100%',
              height: '40%'
            },
            associateWithMap: {
              enabled: true,
              zoomToFeature: true,
              centerToFeature: true
            }
          }
        }
      }
    })

  </script>
</body>

</html>
```
