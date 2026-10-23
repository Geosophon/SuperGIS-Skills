# 2_4_8_gradientline

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_4_8_gradientline.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,hotline"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <script src="../data/coords.js"></script>
    <style>
        .color-pan {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
            width: 300px;
            height: 350px;
        }
        .color-pan aside {
          padding: 10px;
        }
        .color-pan aside label {
            display: flex;
        }
        .color-pan aside label span {
            width: 100px;
            display: flex;
            justify-content: flex-end;
        }
        .color-pan aside label div {
            width: 200px;
            display: flex;
            justify-content: end;
            align-items: center;
            padding-left: 18px;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>

<script>
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.osmTileLayer({layerGroup: "normal"}).addTo(map);

    var hotlineLayer = L.hotline(coords, {
      min: 150,
      max: 350,
      palette: {
        0.0: '#008800',
        0.5: '#ffff00',
        1.0: '#ff0000'
      },
      weight: 5,
      outlineColor: '#000000',
      outlineWidth: 1
    }).addTo(map);

    var bounds = hotlineLayer.getBounds();
    map.fitBounds(bounds);

    L.Control.ColorPan = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'color-pan');
        var template = `<aside id="maptools">
                        <label>
                            <span>线宽度:</span>
                            <div>1 <input id="weight" type="range" min="1" max="16" value="5"/> 16</div>
                        </label>
                        <br/>
                        <label>
                            <span>轮廓宽度:</span>
                            <div>0 <input id="outlineWidth" type="range" min="0" max="8" value="1"/> 8</div>
                        </label>
                        <br/>
                        <label>
                            <span>轮廓色:</span>
                            <div><input id="outlineColor" type="color" value="#000000"/></div>
                        </label>
                        <br/>
                        <label>
                            <span>最小值:</span>
                            <div>100 <input id="min" type="range" min="100" max="250" value="150" steps="5"/> 250</div>
                        </label>
                        <br/>
                        <label>
                            <span>最大值:</span>
                            <div>250 <input id="max" type="range" min="250" max="500" value="350" steps="5"/> 500</div>
                        </label>
                        <br/>
                        <label>
                            <span>调色板颜色1:</span>
                            <div><input id="paletteColor1" type="color" value="#008800"/></div>
                        </label>
                        <br/>
                        <label>
                            <span>调色板颜色2:</span>
                            <div><input id="paletteColor2" type="color" value="#ffff00"/></div>
                        </label>
                        <br/>
                        <label>
                            <span>调色板颜色3:</span>
                            <div><input id="paletteColor3" type="color" value="#ff0000"/></div>
                        </label>
                        <br/>
                        <label>
                            <span>平滑度:</span>
                            <div>0 <input type="range" id="smoothFactor" value="1" min="0" max="10" /> 10</div>
                        </label>
                    </aside>`;
        setTimeout(function () {
          $(".color-pan").append(template);
        });
        return control_html;
      }
    });
    L.control.colorPan = function(opts) {
      return new L.Control.ColorPan(opts);
    };
    L.control.colorPan({ position: 'topleft' }).addTo(map);

    setTimeout(function () {
      L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);

      ['weight', 'outlineWidth', 'min', 'max', 'smoothFactor'].forEach(function (value) {
        $('#' + value).on('input', function () {
          var style = {};
          style[value] = parseInt(this.value, 10);
          hotlineLayer.setStyle(style).redraw();
        });
      });

      $('#outlineColor').on('input', function () {
        hotlineLayer.setStyle({ 'outlineColor': this.value }).redraw();
      });

      ['paletteColor1', 'paletteColor2', 'paletteColor3'].forEach(function (element) {
        $('#'+ element).on('input', updatePalette);
      });
      function updatePalette() {
        hotlineLayer.setStyle({
          'palette': {
            0.0: $('#paletteColor1').val(),
            0.5: $('#paletteColor2').val(),
            1.0: $('#paletteColor3').val()
          }
        }).redraw();
      }
    })
  }
</script>

</body>
</html>
```

