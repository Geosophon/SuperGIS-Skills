# icon-scale

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/icon-scale.html`

## 页面

```html
---
layout: example.html
title: Icon and Label Scale
shortdesc: Example of scaling icons and labels.
docs: >
  Icons and labels can be scaled in both dimensions if required. A negative value will flip the image
  or text around its anchor point (reversed text is <b>not</b> suitable for line placement).
tags: "vector, style, icon, label, scale"
---
<div id="map" class="map"></div>
<table class="controls">
  <tr>
    <th>
      Image
    </th>
    <th></th>
    <th style="visibility: hidden;">-0.00 π</th>
    <th>&nbsp;&nbsp;&nbsp;&nbsp;</th>
    <th>
      Text
    </th>
    <th></th>
    <th></th>
  </tr>
  <tr>
    <td><label for="rotateWithView">Rotate with view</label>&nbsp;&nbsp;</td>
    <td>
      <input id="rotateWithView" type="checkbox" />
    </td>
    <td><span id="rotateWithViewOut"></span></td>
    <td></td>
    <td><label for="textRotateWithView">Rotate with view</label>&nbsp;&nbsp;</td>
    <td>
      <input id="textRotateWithView" type="checkbox" />
    </td>
    <td><span id="textRotateWithViewOut"></span></td>
  </tr>
  <tr>
    <td><label for="rotation">Rotation</label></td>
    <td>
      <input
        id="rotation"
        type="range"
        min="-1"
        max="1"
        step="0.05"
        value="0.25"
      />
    </td>
    <td><span id="rotationOut"></span> π</td>
    <td></td>
    <td><label for="textRotation">Rotation</label></td>
    <td>
      <input
        id="textRotation"
        type="range"
        min="-1"
        max="1"
        step="0.05"
        value="0.25"
      />
    </td>
    <td><span id="textRotationOut"></span> π</td>
  </tr>
  <tr>
    <td><label for="scaleX">Scale X</label></td>
    <td>
      <input
        id="scaleX"
        type="range"
        min="-2"
        max="2"
        step="0.1"
        value="1"
      />
    </td>
    <td><span id="scaleXOut"></span></td>
    <td></td>
    <td><label for="textScaleX">Scale X</label></td>
    <td>
      <input
        id="textScaleX"
        type="range"
        min="-2"
        max="2"
        step="0.1"
        value="1"
      />
    </td>
    <td><span id="textScaleXOut"></span></td>
  </tr>
  <tr>
    <td><label for="scaleY">Scale Y</label></td>
    <td>
      <input
        id="scaleY"
        type="range"
        min="-2"
        max="2"
        step="0.1"
        value="1"
      />
    </td>
    <td><span id="scaleYOut"></span></td>
    <td></td>
    <td><label for="textScaleY">Scale Y</label></td>
    <td>
      <input
        id="textScaleY"
        type="range"
        min="-2"
        max="2"
        step="0.1"
        value="1"
      />
    </td>
    <td><span id="textScaleYOut"></span></td>
  </tr>
  <tr>
    <td><label for="anchorX">Anchor X</label></td>
    <td>
      <input
        id="anchorX"
        type="range"
        min="0"
        max="1"
        step="0.01"
        value="0.5"
      />
    </td>
    <td><span id="anchorXOut"></span></td>
    <td></td>
    <td><label for="textAlign">Align</label></td>
    <td>
      <input
        id="textAlign"
        type="range"
        min="0"
        max="2"
        step="1"
        value="1"
      />
    </td>
    <td><span id="textAlignOut"></span></td>
  </tr>
  <tr>
    <td><label for="anchorY">Anchor Y</label></td>
    <td>
      <input
        id="anchorY"
        type="range"
        min="0"
        max="1"
        step="0.01"
        value="1"
      />
    </td>
    <td><span id="anchorYOut"></span></td>
    <td></td>
    <td><label for="textBaseline">Baseline</label></td>
    <td>
      <input
        id="textBaseline"
        type="range"
        min="0"
        max="2"
        step="1"
        value="0"
      />
    </td>
    <td><span id="textBaselineOut"></span></td>
  </tr>
  <tr>
    <td><label for="displacementX">Displacement X</label></td>
    <td>
      <input
        id="displacementX"
        type="range"
        min="-100"
        max="100"
        value="0"
      />
    </td>
    <td><span id="displacementXOut"></span></td>
    <td></td>
    <td><label for="textOffsetX">Offset X</label></td>
    <td>
      <input id="textOffsetX" type="range" min="-100" max="100" value="0" />
    </td>
    <td><span id="textOffsetXOut"></span></td>
  </tr>
  <tr>
    <td><label for="displacementY">Displacement Y</label></td>
    <td>
      <input
        id="displacementY"
        type="range"
        min="-100"
        max="100"
        value="0"
      />
    </td>
    <td><span id="displacementYOut"></span></td>
    <td></td>
    <td><label for="textOffsetY">Offset Y</label></td>
    <td>
      <input id="textOffsetY" type="range" min="-100" max="100" value="0" />
    </td>
    <td><span id="textOffsetYOut"></span></td>
  </tr>
</table>
```

## 脚本

```js
import Feature from '../src/ol/Feature.js';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import Point from '../src/ol/geom/Point.js';
import TileLayer from '../src/ol/layer/Tile.js';
import VectorLayer from '../src/ol/layer/Vector.js';
import OGCMapTile from '../src/ol/source/OGCMapTile.js';
import VectorSource from '../src/ol/source/Vector.js';
import Circle from '../src/ol/style/Circle.js';
import Fill from '../src/ol/style/Fill.js';
import Icon from '../src/ol/style/Icon.js';
import Stroke from '../src/ol/style/Stroke.js';
import Style from '../src/ol/style/Style.js';
import Text from '../src/ol/style/Text.js';

const iconFeature = new Feature({
  geometry: new Point([0, 0]),
});

const iconStyle = new Style({
  image: new Icon({
    anchor: [0.5, 1],
    src: 'data/world.png',
  }),
  text: new Text({
    text: 'World\nText',
    font: 'bold 30px Calibri,sans-serif',
    fill: new Fill({
      color: 'black',
    }),
    stroke: new Stroke({
      color: 'white',
      width: 2,
    }),
  }),
});

const pointStyle = new Style({
  image: new Circle({
    radius: 7,
    fill: new Fill({
      color: 'black',
    }),
    stroke: new Stroke({
      color: 'white',
      width: 2,
    }),
  }),
});

iconFeature.setStyle([pointStyle, iconStyle]);

const vectorSource = new VectorSource({
  features: [iconFeature],
});

const vectorLayer = new VectorLayer({
  source: vectorSource,
});

const rasterLayer = new TileLayer({
  source: new OGCMapTile({
    url: 'https://maps.gnosis.earth/ogcapi/collections/NaturalEarth:raster:HYP_HR_SR_OB_DR/map/tiles/WebMercatorQuad',
    crossOrigin: '',
  }),
});

const map = new Map({
  layers: [rasterLayer, vectorLayer],
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 3,
  }),
});

const textAlignments = ['left', 'center', 'right'];
const textBaselines = ['top', 'middle', 'bottom'];
const controls = {};
const controlIds = [
  'rotation',
  'rotateWithView',
  'scaleX',
  'scaleY',
  'anchorX',
  'anchorY',
  'displacementX',
  'displacementY',
  'textRotation',
  'textRotateWithView',
  'textScaleX',
  'textScaleY',
  'textAlign',
  'textBaseline',
  'textOffsetX',
  'textOffsetY',
];
controlIds.forEach(function (id) {
  const control = document.getElementById(id);
  const output = document.getElementById(id + 'Out');
  function setOutput() {
    const value = parseFloat(control.value);
    if (control.type === 'checkbox') {
      output.innerText = String(control.checked);
    } else if (id === 'textAlign') {
      output.innerText = textAlignments[value];
    } else if (id === 'textBaseline') {
      output.innerText = textBaselines[value];
    } else {
      output.innerText = control.step.startsWith('0.')
        ? value.toFixed(2)
        : String(value);
    }
  }
  control.addEventListener('input', function () {
    setOutput();
    updateStyle();
  });
  setOutput();
  controls[id] = control;
});

function updateStyle() {
  iconStyle
    .getImage()
    .setRotation(parseFloat(controls['rotation'].value) * Math.PI);

  iconStyle.getImage().setRotateWithView(controls['rotateWithView'].checked);

  iconStyle
    .getImage()
    .setScale([
      parseFloat(controls['scaleX'].value),
      parseFloat(controls['scaleY'].value),
    ]);

  iconStyle
    .getImage()
    .setAnchor([
      parseFloat(controls['anchorX'].value),
      parseFloat(controls['anchorY'].value),
    ]);

  iconStyle
    .getImage()
    .setDisplacement([
      parseFloat(controls['displacementX'].value),
      parseFloat(controls['displacementY'].value),
    ]);

  iconStyle
    .getText()
    .setRotation(parseFloat(controls['textRotation'].value) * Math.PI);

  iconStyle.getText().setRotateWithView(controls['textRotateWithView'].checked);

  iconStyle
    .getText()
    .setScale([
      parseFloat(controls['textScaleX'].value),
      parseFloat(controls['textScaleY'].value),
    ]);

  iconStyle
    .getText()
    .setTextAlign(textAlignments[parseFloat(controls['textAlign'].value)]);

  iconStyle
    .getText()
    .setTextBaseline(textBaselines[parseFloat(controls['textBaseline'].value)]);

  iconStyle.getText().setOffsetX(parseFloat(controls['textOffsetX'].value));
  iconStyle.getText().setOffsetY(parseFloat(controls['textOffsetY'].value));

  iconFeature.changed();
}
updateStyle();

// change mouse cursor when over marker
map.on('pointermove', function (e) {
  const hit = map.hasFeatureAtPixel(e.pixel);
  map.getTargetElement().style.cursor = hit ? 'pointer' : '';
});
```
