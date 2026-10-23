# Client-side StreamLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-streamlayer-client/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Client-side StreamLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
    </style>
  </head>
  <body>
    <arcgis-map basemap="gray-vector" center="-118.4, 34.0573" zoom="15">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-popup slot="popup"></arcgis-popup>
    </arcgis-map>


    <script type="module">
      const [StreamLayer] = await $arcgis.import(["@arcgis/core/layers/StreamLayer.js"]);
      const viewElement = document.querySelector("arcgis-map");
      await viewElement.viewOnReady();


      // Create a client-side stream layer by setting its
      // required properties and additional desired properties
      const layer = new StreamLayer({
        // field schemas in the fields array should match the
        // feature attributes that will stream to the layer.
        // set the objectIdField and trackIdField in the fields
        fields: [
          {
            name: "OBJECTID",
            alias: "OBJECTID",
            type: "oid",
          },
          {
            name: "TRACKID",
            alias: "TrackId",
            type: "long",
          },
          {
            name: "STATUS",
            alias: "STATUS",
            type: "string",
          },
        ],
        // trackIdField is required and the field schema must exist
        // in the fields array
        timeInfo: {
          trackIdField: "TRACKID",
        },
        updateInterval: 100,
        geometryType: "polygon", // required property
        spatialReference: {
          wkid: 102100,
        },
        popupTemplate: {
          title: "Status: {STATUS}",
          content: "trackId: {TRACKID}, objectId: {OBJECTID}",
        },
        labelingInfo: [
          {
            symbol: {
              type: "text",
              color: "black",
            },
            labelPlacement: "always-horizontal",
            labelExpressionInfo: {
              expression: "$feature.STATUS",
            },
          },
        ],
        // set unique value renderer based on the status field
        renderer: {
          type: "unique-value",
          field: "STATUS",
          uniqueValueInfos: [
            {
              value: "blocked",
              symbol: {
                type: "simple-fill",
                color: [233, 116, 81, 0.5],
                outline: {
                  width: 1,
                  color: "white",
                },
              },
            },
            {
              value: "open",
              symbol: {
                type: "simple-fill",
                color: [34, 139, 34, 0.5],
                outline: {
                  width: 1,
                  color: "white",
                },
              },
            },
            {
              value: "unknown",
              symbol: {
                type: "simple-fill",
                color: [255, 191, 0, 0.5],
                outline: {
                  width: 1,
                  color: "white",
                },
              },
            },
          ],
        },
      });


      viewElement.map.add(layer);


      const status = ["blocked", "unknown", "open"];


      let objectIdCounter = 0;


      // call sendMessageToClient method every 1 second
      // to stream new features with different attributes
      setInterval(() => {


        // start streaming features to the stream layer
        // update the status attribute values
        // you must stream new features with different attributes
        layer.sendMessageToClient({
          type: "features",
          features: [
            {
              attributes: {
                TRACKID: 1,
                OBJECTID: objectIdCounter++,
                STATUS: status[Math.floor(Math.random() * status.length)],
              },
              geometry: {
                rings: [
                  [
                    [-13180792.01151011, 4037145.9303959487],
                    [-13180509.058277348, 4037145.9303959487],
                    [-13180509.058277348, 4036824.2921144445],
                    [-13180792.01151011, 4036824.2921144445],
                    [-13180792.01151011, 4037145.9303959487],
                  ],
                ],
              },
            },
            {
              attributes: {
                TRACKID: 2,
                OBJECTID: objectIdCounter++,
                STATUS: status[Math.floor(Math.random() * status.length)],
              },
              geometry: {
                rings: [
                  [
                    [-13180458.980453761, 4036356.2739379476],
                    [-13180207.564959718, 4036356.2739379476],
                    [-13180207.564959718, 4036190.056991914],
                    [-13180458.980453761, 4036190.056991914],
                    [-13180458.980453761, 4036356.2739379476],
                  ],
                ],
              },
            },
            {
              attributes: {
                TRACKID: 3,
                OBJECTID: objectIdCounter++,
                STATUS: status[Math.floor(Math.random() * status.length)],
              },
              geometry: {
                rings: [
                  [
                    [-13179890.918598393, 4036915.303683526],
                    [-13179661.411569001, 4036915.303683526],
                    [-13179661.411569001, 4036673.041598266],
                    [-13179890.918598393, 4036673.041598266],
                    [-13179890.918598393, 4036915.303683526],
                  ],
                ],
              },
            },
          ],
        });


      }, 1000);
    </script>
  </body>
</html>
```

