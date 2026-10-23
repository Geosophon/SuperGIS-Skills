# export-kml

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/export-kml/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);
</style>
<div id="cesiumContainer" class="fullSize"></div>
<div id="loadingOverlay"><h1>Loading...</h1></div>
<div id="toolbar">
  <div id="propertiesMenu"></div>
</div>
```

## 脚本

```js
import * as Cesium from "cesium";
import Sandcastle from "Sandcastle";

const viewer = new Cesium.Viewer("cesiumContainer", {
  shouldAnimate: true,
});

const modelCzml = [
  {
    id: "document",
    name: "CZML Model",
    version: "1.0",
  },
  {
    id: "truck model",
    name: "Cesium Milk Truck",
    position: {
      cartographicDegrees: [-77, 37, 0],
    },
    model: {
      gltf: "../../SampleData/models/CesiumMilkTruck/CesiumMilkTruck.glb",
    },
  },
];

function downloadBlob(filename, blob) {
  const elem = window.document.createElement("a");
  elem.href = window.URL.createObjectURL(blob);
  elem.download = filename;
  document.body.appendChild(elem);
  elem.click();
  document.body.removeChild(elem);
}

function reset() {
  viewer.trackedEntity = undefined;
  viewer.dataSources.removeAll();
}

// We fetch the resources that will be embedded in the KMZ file.
const daeModelPromise = Cesium.Resource.fetchBlob({
  url: "../../SampleData/models/CesiumMilkTruck/CesiumMilkTruck.dae",
});

const texturePromise = Cesium.Resource.fetchBlob({
  url: "../../SampleData/models/CesiumMilkTruck/CesiumMilkTruck.jpg",
});

// This callback allows us to set the URL of the model to use
// a COLLADA version of the model instead of the glTF version.
// It also lets us specify the files that will be embedded in the exported KMZ.
function modelCallback(modelGraphics, time, externalFiles) {
  const resource = modelGraphics.uri.getValue(time);

  if (resource.url.indexOf("CesiumMilkTruck") !== -1) {
    externalFiles["model/CesiumMilkTruck.dae"] = daeModelPromise;
    externalFiles["model/CesiumMilkTruck.jpg"] = texturePromise;

    return "model/CesiumMilkTruck.dae";
  }

  throw new Cesium.RuntimeError("Unknown Model");
}

let filenameToSave = "";
let dataSourcePromise;

Sandcastle.addToolbarMenu(
  [
    {
      text: "Satellites",
      onselect: function () {
        reset();
        filenameToSave = "Satellites.kmz";
        dataSourcePromise = Cesium.CzmlDataSource.load(
          "../../SampleData/simple.czml",
        );
        viewer.dataSources.add(dataSourcePromise);

        viewer.camera.flyHome(0);
      },
    },
    {
      text: "Model",
      onselect: function () {
        reset();
        filenameToSave = "Model.kmz";
        dataSourcePromise = Cesium.CzmlDataSource.load(modelCzml);
        viewer.dataSources.add(dataSourcePromise).then(function (dataSource) {
          viewer.trackedEntity = dataSource.entities.getById("truck model");
        });
      },
    },
  ],
  "propertiesMenu",
);

Sandcastle.addToolbarButton("Download", function () {
  dataSourcePromise
    .then(function (dataSource) {
      return Cesium.exportKml({
        entities: dataSource.entities,
        kmz: true,
        modelCallback: modelCallback,
      });
    })
    .then(function (result) {
      downloadBlob(filenameToSave, result.kmz);
    })
    .catch(console.error);
});
```
