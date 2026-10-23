# SDK 中的 3D 对象工作流

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/3d-object-workflows/`

## 片段 1

```javascript
const view = new SceneView({
    container: "viewDiv",
    map: new WebScene({
        portalItem: {
            // Replace with PortalItemID.
            id: "replaceMe"
        }
    })
});
```


## 片段 2

```javascript
const scene = new WebScene({
        basemap: new Basemap({
            portalItem: { id: "03af6dc44c1e4c948eb87bbaef248f7a" },
        }),
    ground: {
        layers: [
            new ElevationLayer({
                // LV95 Swiss Terrain 3D.
                portalItem: { id: "0eab5ffc50da4cd2afe767c2f2851e30" },
            }),
        ],
    },
    layers: [
        new SceneLayer({
            // Replace with 3D Object (Scene) Layer portal item ID.
            portalItem: { id: "replaceMe" },
        }),
    ],
    });

    const view = new SceneView({
        // spatialReference: { wkid: 2056 },
        // viewingMode: "local",
        container: "viewDiv",
        map: scene,
    });
```


## 片段 3

```javascript
// Create an editor widget
    const editor = new Editor({
    view: view,
    });

    // Add it to the UI
    view.ui.add(editor, {
    position: "top-right",
    });
```


## 片段 4

```javascript
// Choose where to place the model (abs. coordinates).
    const placeTo = new Point({
    // Always specify SR! Otherwise WGS84 is assumed.
    // We are using the LV95 SR.
    spatialReference: { wkid: 2056 },
    x: 2687807.511,
    y: 1250185.242,
    z: 435,
    });

    // Replace with the URL of your 3D model.
    const model3DURL = "replaceMe.gltf";

    const mesh = await Mesh.createFromGLTF(placeTo, model3DURL, {
    // Using "georeferenced" as we are working in a PCS.
    // vertexSpace: "georeferenced",
    });

    // Wait for the mesh to load.
    await mesh.load();
```


## 片段 5

```javascript
const mesh = await sceneLayer.convertMesh( [file], { location: placeTo } );
```


## 片段 6

```javascript
// A GraphicsLayer displays all Graphics within it.
    const graphicsLayer = new GraphicsLayer();
    view.map.add(graphicsLayer);

    // This symbol will not alter the mesh's appearance.
    const emptySymbol = new MeshSymbol3D({
    symbolLayers: [new FillSymbol3DLayer()],
    });

    const graphic = new Graphic({
    geometry: mesh,
    symbol: emptySymbol,
    });

    graphicsLayer.add(graphic);
```


## 片段 7

```javascript
// SketchViewModel operates on GraphicsLayer allowing
    // interactive manipulation of Graphics within it.
    const sketchVM = new SketchViewModel({
    layer: graphicsLayer,
    view: view,
    // Enables tooltips (like in Scene Viewer).
    tooltipOptions: { enabled: true },
    // Enables snapping ...
    snappingOptions: {
        enabled: true,
        // ... on geometry of the 3D object layer.
        featureSources: [{ layer: sceneLayer }],
    },
    });
```


## 片段 8

```javascript
const graphic = new Graphic({
    geometry: mesh,
    symbol: emptySymbol,
    });

    graphicsLayer.add(graphic);
    // Select the graphic with the 3D manipulator.
    sketchVM.update(graphic);
```


## 片段 9

```javascript
// Automatically creates a Graphic
// and adds it to the graphics layer.
sketchVM.place(mesh);
```


## 片段 10

```javascript
sketchVM.on("create", function (event) {
    if (event.state === "complete") {
        // Retrieve the final (placed) position of the mesh
        const mesh = event.graphic.geometry;
        const placedLocation = mesh.origin;
    }
    });
```


## 片段 11

```javascript
// Take the first graphic from the GraphicsLayer
    const [graphic] = graphicsLayer.graphics;

    // Use addFeatures property as we are adding a mesh.
    const edits = { addFeatures: [graphic] };

    try {
    const result = await sceneLayer.applyEdits(edits);
    console.log("Edits applied successfully:", result);
    } catch (err) {
    // Deal with the error.
    }
```


## 片段 12

```javascript
// Load the scene layer to check its capabilities.
    await sceneLayer.load();
    // Check if the layer is capable of returning mesh geometry.
    if (sceneLayer.capabilities.query.supportsReturnMesh) {
    console.log("The associated FL exists and can be queried.");
    }
```


## 片段 13

```javascript
const query = sceneLayer.createQuery();
    // Replace with feature's objectId (non-zero integer).
    query.objectIds = [2];

    try {
    const response = await sceneLayer.queryExtent(query);
    // Change the view to the selected object's extent.
    await view.goTo({ target: response.extent, tilt: 60 });
    } catch (err) {
    // Deal with the error.
    }
```


## 片段 14

```javascript
var polygon = new Polygon({
    rings: [
        [
        // First ring.
        [x1, y1, z1], // Point 1.
        [x2, y2, z2], // Point 2
        // Other points ...
        ],
        [
        // Second ring.
        // Other points ...
        ],
    ],
    spatialReference: { wkid: 2056 },
    });
```


## 片段 15

```javascript
var query = sceneLayer.createQuery();
    query.geometry = polygon;
    query.spatialRelationship = "intersects";

    try {
    const response = await sceneLayer.queryObjectIds(query);
    // Use IDs for something ...
    } catch (err) {
    // Deal with the error.
    }
```


## 片段 16

```javascript
const query = sceneLayer.createQuery();
    query.returnGeometry = true;
    // Replace with feature's ObjectID (non-zero integer).
    query.objectIds = [2];

    try {
    const response = await sceneLayer.queryFeatures(query);
    const mesh = response.features[0].geometry;
    // Use the mesh ...
    } catch (err) {
    // Deal with the error.
    }
```


## 片段 17

```javascript
// Returns the xy footprint of each feature in the result.
query.multipatchOption = "xyFootprint";
```


## 片段 18

```javascript
view.on("click", async (event) => {
    const hitTestResults = await view.hitTest(event);
    if (!hitTestResults) {
        return;
    }

    // Filter Graphic objects.
    const graphicHits = hitTestResults.results.filter((result) => result.type === "graphic");
    if (graphicHits.length === 0) {
        return;
    }

    // Get the Graphic closest to the camera (the first one).
    const userGraphic = graphicHits[0].graphic;
    // Get the attribute name that refers to the object ID.
    const { objectIdField } = sceneLayer;
    // Get the feature's objectId
    const objectId = userGraphic.attributes[objectIdField];
    console.log(`Object with objectId: ${objectId}`);
    });
```


## 片段 19

```javascript
sketchVM.on("update", async (event) => {
    // When the model is selected.
    if (event.state === "start") {
        const [graphic] = event.graphics;
        // Get the attribute name that refers to the object ID.
        const { objectIdField } = sceneLayer;
        // Hide the object with the same objectId.
        sceneLayer.excludeObjectIds.add(graphic.attributes[objectIdField]);
    }
    });
```


## 片段 20

```javascript
// Using updateFeatures property as we are updating
    // a mesh that already exists in the feature layer.
    const edits = { updateFeatures: [graphic] };

    try {
    const response = await sceneLayer.applyEdits(edits);
    console.log("Update applied succesfully:", response);
    } catch (err) {
    // Deal with the error.
    }
```


## 片段 21

```javascript
// Using deleteFeatures property as we are deleting
    // data that already exists in the feature layer.
    const edits = { deleteFeatures: [graphic] };

    try {
    const response = await sceneLayer.applyEdits(edits);
    console.log("Features deleted succesfully:", response);
    } catch (err) {
    // Deal with the error.
    }
```

