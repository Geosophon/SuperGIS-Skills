# show-or-hide-entities

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/show-or-hide-entities/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);
</style>
<div id="cesiumContainer" class="fullSize"></div>
<div id="loadingOverlay"><h1>Loading...</h1></div>
<div id="toolbar"></div>
```

## 脚本

```js
import * as Cesium from "cesium";
import Sandcastle from "Sandcastle";

//Set the random seed for reproducible random colors.
Cesium.Math.setRandomNumberSeed(1234);

const viewer = new Cesium.Viewer("cesiumContainer", { infoBox: false });
const entities = viewer.entities;

//Create Entity "folders" to allow us to turn on/off entities as a group.
const spheres = entities.add(new Cesium.Entity());
const boxes = entities.add(new Cesium.Entity());
const ellipsoids = entities.add(new Cesium.Entity());

//Create the entities and assign each entity's parent to the group to which it belongs.
for (let i = 0; i < 5; ++i) {
  const height = 100000.0 + 200000.0 * i;
  entities.add({
    parent: boxes,
    position: Cesium.Cartesian3.fromDegrees(-106.0, 45.0, height),
    box: {
      dimensions: new Cesium.Cartesian3(90000.0, 90000.0, 90000.0),
      material: Cesium.Color.fromRandom({ alpha: 1.0 }),
    },
  });

  entities.add({
    parent: ellipsoids,
    position: Cesium.Cartesian3.fromDegrees(-102.0, 45.0, height),
    ellipsoid: {
      radii: new Cesium.Cartesian3(45000.0, 45000.0, 90000.0),
      material: Cesium.Color.fromRandom({ alpha: 1.0 }),
    },
  });

  entities.add({
    parent: spheres,
    position: Cesium.Cartesian3.fromDegrees(-98.0, 45.0, height),
    ellipsoid: {
      radii: new Cesium.Cartesian3(67500.0, 67500.0, 67500.0),
      material: Cesium.Color.fromRandom({ alpha: 1.0 }),
    },
  });
}

viewer.zoomTo(viewer.entities);

Sandcastle.addToolbarButton("Toggle Boxes", function () {
  boxes.show = !boxes.show;
});

Sandcastle.addToolbarButton("Toggle Ellipsoids", function () {
  ellipsoids.show = !ellipsoids.show;
});

Sandcastle.addToolbarButton("Toggle Spheres", function () {
  spheres.show = !spheres.show;
});
```
