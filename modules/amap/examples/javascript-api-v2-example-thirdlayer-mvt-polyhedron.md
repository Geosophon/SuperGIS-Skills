# MVT多面体

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/thirdlayer/mvt-polyhedron`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>MVT图层</title>
  <script src="https://webapi.amap.com/maps?v=2.0.6.4&key=YOUR_TOKEN&plugin=AMap.MapboxVectorTileLayer"></script>
    <style>

        html,
        body,
        #container {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
        }
    
</style>
      <!-- 重要，请到 https://console.amap.com 申请 JS API 的 key和密钥 -->
      <script> 
        window._AMapSecurityConfig = {
          securityJsCode: 'YOUR_SECURITY_CODE',
        }
      </script>
      
</head>
<body>
<div id="container"></div>
<script>

    var map = new AMap.Map('container', {
      	center: [116.468662, 39.986784],
      	zoom: 15,
      	pitch: 62,
        mapStyle: 'amap://styles/grey',
        showBuildingBlock: false,
        showIndoorMap: false,
        showLabel: false,
        viewMode: '3D',
   	});
    var mvtLayer = new AMap.MapboxVectorTileLayer({
        zIndex: 9,
        opacity: 1,
        url: 'https://restapi.amap.com/rest/lbs/geohub/tiles/mvt?key=<mvtkey/>&z=[z]&x=[x]&y=[y]&size=512&id=eeec9e44-bcaf-4a75-84f3-0498c7d3669a',
        dataZooms: [2, 20],
      	styles: {},
      });
 	var updateStyle = (hightlightIds = []) => {
        mvtLayer.setStyle({
          polyhedron: {
            sourceLayer: 'default',
            topColor: 'rgba(248,184,184,0.9)',
            sideCOlor: 'rgba(247,108,99,0.9)',
            visible: true,
            injection: hightlightIds,
            topColor: function ({ gid }, injection) {
              return injection.includes(gid) ? 'rgba(248,184,184,0.9)' : 'rgba(123,175,249,0.9)';
            },
            sideColor: function ({ gid }, injection) {
              return injection.includes(gid) ? 'rgba(247,108,99,0.9)' : 'rgba(6,66,238,0.9)';
            }
          },
          polygon: {
            sourceLayer: 'default',
            color: 'rgba(62,110,255,0.3)',
            borderColor: '#3E6EFF',
            borderWidth: 2,
            visible: true
          },
          line: {
            visible: false
          },
          point: {
            visible: false
          }
        })
    }
    updateStyle();
    map.add(mvtLayer);
  
    var getMvtIds = (features) => {
      const ids = new Set();
      for (const key in features) {
        const curFeature = features[key];
        if (curFeature.length > 0) {
          curFeature.forEach((item) => {
            ids.add(item.properties.gid);
          });
        }
      }
      return Array.from(ids);
    };
  	mvtLayer.on('click', (e) => {
      const ids = getMvtIds(e.features);
      updateStyle(ids);
    });


</script>
</body>
</html>
```

