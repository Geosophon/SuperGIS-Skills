# MVT图层

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developer.amap.com/demo/javascript-api-v2/example/thirdlayer/mvt-layer`

## 页面

```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>MVT图层</title>
  <script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_TOKEN&plugin=AMap.MapboxVectorTileLayer"></script>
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
      	center: [120.101743, 30.241665],
      	zoom: 10.5,
        mapStyle: 'amap://styles/whitesmoke',
        showBuildingBlock: false,
        showIndoorMap: false,
        showLabel: true,
        viewMode: '3D',
   	});
    var mvtLayer = new AMap.MapboxVectorTileLayer({
        zIndex: 9,
        opacity: 1,
        url: 'https://restapi.amap.com/rest/lbs/geohub/tiles/mvt?key=<mvtkey/>&z=[z]&x=[x]&y=[y]&size=512&id=0eaa4f40-b0be-11ec-a2c0-8dc57681093d',
        dataZooms: [1, 18],
        tileSize: 256,
        styles: {
          polygon: {
            sourceLayer: 'default',
            color: 'rgba(62,110,255,0.3)',
            borderColor: '#3E6EFF',
            borderWidth: 2,
            visible: 1
          },
          line: {
            sourceLayer: 'default',
            color: '#3E6EFF',
            lineWidth: 2,
            visible: 1
          },
          point: {
            sourceLayer: 'default',
            radius: 6,
            color:  '#3E6EFF',
            borderColor: '#FFFFFF',
            borderWidth: 2,
            visible: 1
          }
        },
      });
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
  	mvtLayer.on('mousemove', (e) => {
      const ids = getMvtIds(e.features);
      const injection = [ids, '#3E6EFF', 'rgba(62,110,255,0.3)', '#FC3E3E', 'rgba(252,62,62,0.3)'];
      function color({ gid }, injection) {
        return injection[0].includes(gid) ? injection[3] : injection[1];
      }
      mvtLayer.setStyle({
        point: {
          injection,
          color
        },
        line: {
          injection,
          color
        },
        polygon: {
          injection,
          color: function ({ gid }, injection) {
            return injection[0].includes(gid) ? injection[4] : injection[2];
          },
          borderColor: color,
        },
      })
    });


</script>
</body>
</html>
```

