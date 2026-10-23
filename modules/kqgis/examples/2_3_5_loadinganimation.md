# 2_3_5_loadinganimation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_3_5_loadinganimation.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,magic-marker"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <style>
        .leaflet-div-icon {
            background: none;
            border: none;
        }
        .magictime span {
            display: none;
        }
    </style>

<body onload="onload()">

<div id="map"></div>

<script>
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [29, 114],
      zoom: 6,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    setTimeout(function () {
      new L.marker.magic([29.543, 114.397], {
        html: '<div><span>MagicMarker</span></div>',
        iconUrl: '../images/loadinganimation/men3.png',
        magic: 'vanishIn',
        title: 'MagicMarker'
      }).addTo(map);
    }, 1000);

    setTimeout(function () {
      new L.marker.magic([30.543, 107.397], {
        html: '<div><span>twisterInDown</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'twisterInDown',
        title: 'twisterInDown'
      }).addTo(map);
    }, 2000);

    setTimeout(function () {
      new L.marker.magic([30.543, 108.397], {
        html: '<div><span>twisterInUp</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'twisterInUp',
        title: 'twisterInUp',
      }).addTo(map);
    }, 3000);

    setTimeout(function () {
      new L.marker.magic([30.543, 109.397], {
        html: '<div><span>swap</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'swap',
        title: 'swap',
      }).addTo(map);
    }, 4000);

    setTimeout(function () {
      new L.marker.magic([30.543, 110.397], {
        html: '<div><span>puffIn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'puffIn',
        title: 'puffIn',
      }).addTo(map);
    }, 5000);

    setTimeout(function () {
      new L.marker.magic([30.543, 111.397], {
        html: '<div><span>vanishIn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'vanishIn',
        title: 'vanishIn',
      }).addTo(map);
    }, 6000);

    setTimeout(function () {
      new L.marker.magic([30.543, 112.397], {
        html: '<div><span>openDownLeftReturn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'openDownLeftReturn',
        title: 'openDownLeftReturn',
      }).addTo(map);
    }, 7000);

    setTimeout(function () {
      new L.marker.magic([30.543, 113.397], {
        html: '<div><span>openDownRightReturn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'openDownRightReturn',
        title: 'openDownRightReturn',
      }).addTo(map);
    }, 8000);

    setTimeout(function () {
      new L.marker.magic([30.543, 114.397], {
        html: '<div><span>openUpLeftReturn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'openUpLeftReturn',
        title: 'openUpLeftReturn',
      }).addTo(map);
    }, 9000);

    setTimeout(function () {
      new L.marker.magic([30.543, 115.397], {
        html: '<div><span>openUpRightReturn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'openUpRightReturn',
        title: 'openUpRightReturn',
      }).addTo(map);
    }, 10000);

    setTimeout(function () {
      new L.marker.magic([30.543, 116.397], {
        html: '<div><span>perspectiveDownReturn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'perspectiveDownReturn',
        title: 'perspectiveDownReturn',
      }).addTo(map);
    }, 11000);

    setTimeout(function () {
      new L.marker.magic([30.543, 117.397], {
        html: '<div><span>perspectiveUpReturn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'perspectiveUpReturn',
        title: 'perspectiveUpReturn',
      }).addTo(map);
    }, 12000);

    setTimeout(function () {
      new L.marker.magic([30.543, 118.397], {
        html: '<div><span>perspectiveLeftReturn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'perspectiveLeftReturn',
        title: 'perspectiveLeftReturn',
      }).addTo(map);
    }, 13000);

    setTimeout(function () {
      new L.marker.magic([30.543, 119.397], {
        html: '<div><span>perspectiveRightReturn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'perspectiveRightReturn',
        title: 'perspectiveRightReturn',
      }).addTo(map);
    }, 14000);

    setTimeout(function () {
      new L.marker.magic([30.543, 120.397], {
        html: '<div><span>slideDownReturn</span></div>',
        iconUrl: '../images/loadinganimation/men1.png',
        magic: 'slideDownReturn',
        title: 'slideDownReturn',
      }).addTo(map);
    }, 15000);

    setTimeout(function () {
      new L.marker.magic([28.543, 107.397], {
        html: '<div><span>slideUpReturn</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'slideUpReturn',
        title: 'slideUpReturn'
      }).addTo(map);
    }, 16000);

    setTimeout(function () {
      new L.marker.magic([28.543, 108.397], {
        html: '<div><span>slideLeftReturn</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'slideLeftReturn',
        title: 'slideLeftReturn',
      }).addTo(map);
    }, 17000);

    setTimeout(function () {
      new L.marker.magic([28.543, 109.397], {
        html: '<div><span>slideRightReturn</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'slideRightReturn',
        title: 'slideRightReturn',
      }).addTo(map);
    }, 18000);

    setTimeout(function () {
      new L.marker.magic([28.543, 110.397], {
        html: '<div><span>swashIn</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'swashIn',
        title: 'swashIn',
      }).addTo(map);
    }, 19000);

    setTimeout(function () {
      new L.marker.magic([28.543, 111.397], {
        html: '<div><span>foolishIn</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'foolishIn',
        title: 'foolishIn',
      }).addTo(map);
    }, 20000);

    setTimeout(function () {
      new L.marker.magic([28.543, 112.397], {
        html: '<div><span>tinRightIn</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'tinRightIn',
        title: 'tinRightIn',
      }).addTo(map);
    }, 21000);

    setTimeout(function () {
      new L.marker.magic([28.543, 113.397], {
        html: '<div><span>tinLeftIn</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'tinLeftIn',
        title: 'tinLeftIn',
      }).addTo(map);
    }, 22000);

    setTimeout(function () {
      new L.marker.magic([28.543, 114.397], {
        html: '<div><span>tinUpIn</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'tinUpIn',
        title: 'tinUpIn',
      }).addTo(map);
    }, 23000);

    setTimeout(function () {
      new L.marker.magic([28.543, 115.397], {
        html: '<div><span>tinDownIn</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'tinDownIn',
        title: 'tinDownIn',
      }).addTo(map);
    }, 24000);

    setTimeout(function () {
      new L.marker.magic([28.543, 116.397], {
        html: '<div><span>boingInUp</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'boingInUp',
        title: 'boingInUp',
      }).addTo(map);
    }, 25000);

    setTimeout(function () {
      new L.marker.magic([28.543, 117.397], {
        html: '<div><span>spaceInUp</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'spaceInUp',
        title: 'spaceInUp',
      }).addTo(map);
    }, 26000);

    setTimeout(function () {
      new L.marker.magic([28.543, 118.397], {
        html: '<div><span>spaceInDown</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'spaceInDown',
        title: 'spaceInDown',
      }).addTo(map);
    }, 27000);

    setTimeout(function () {
      new L.marker.magic([28.543, 119.397], {
        html: '<div><span>spaceInLeft</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'spaceInLeft',
        title: 'spaceInLeft',
      }).addTo(map);
    }, 28000);

    setTimeout(function () {
      new L.marker.magic([28.543, 120.397], {
        html: '<div><span>spaceInRight</span></div>',
        iconUrl: '../images/loadinganimation/men2.png',
        magic: 'spaceInRight',
        title: 'spaceInRight',
      }).addTo(map);
    }, 29000);

  }
</script>

</body>
</html>
```

