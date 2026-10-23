# 2_1_13_generatepanorama

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_1_13_generatepanorama.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome,pannellum"
          src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/demo_setting.js"></script>
  <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css"/>
</head>
<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">
  function onload() {
    pannellum.viewer("map", {
      "default": {
        "author": "KQGIS",
        "firstScene": "pond",
        "sceneFadeDuration": 2000
      },
      "scenes": {
        "pondCube": {
          "title": "山水全景图",
          "type": "cubemap",
          "cubeMap": [
            "../images/pannellum/examplepanocube0.jpg",
            "../images/pannellum/examplepanocube1.jpg",
            "../images/pannellum/examplepanocube2.jpg",
            "../images/pannellum/examplepanocube3.jpg",
            "../images/pannellum/examplepanocube4.jpg",
            "../images/pannellum/examplepanocube5.jpg"
          ],
          "hotSpots": [
            {
              "pitch": -12,
              "yaw": 170,
              "type": "info",
              "text": "水"
            },
            {
              "pitch": -10,
              "yaw": -50,
              "type": "info",
              "text": "山"
            },
            {
              "pitch": 0,
              "yaw": -60,
              "type": "scene",
              "text": "切换视图",
              "sceneId": "pond"
            }
          ]
        },
        "pond": {
          "title": "山水全景图",
          "panorama": "../images/pannellum/examplepano.jpg",
          "hotSpots": [
            {
              "pitch": 0,
              "yaw": 100,
              "type": "scene",
              "text": "切换视图",
              "sceneId": "pondCube"
            }
          ]
        }
      }
    })
  }
</script>
</body>
</html>
```

