# 追踪公共设施网络

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/utility-network/tracing/`

## 片段 1

```javascript
view.when(async () => {
        // Check if webMap contains utility networks.
        if (webMap.utilityNetworks.length > 0 ) {

        // Assigns the utility network at index 0 to utilityNetwork.
            utilityNetwork = webMap.utilityNetworks.getItemAt(0);

            // Triggers the loading of the UtilityNetwork instance.
            await utilityNetwork.load();

            // Loop through the shared named trace configuarations
            utilityNetwork.sharedNamedTraceConfigurations.forEach((namedTraceConfig) => {
                // Print to the console the globalIds and their corresponding trace configuration name
                console.log(namedTraceConfig.globalId + " - " + namedTraceConfig.title);
            });
        }
    });
```


## 片段 2

```javascript
const unTraceConfiguration = new UNTraceConfiguration({
        domainNetworkName: "Electric",
        tierName: "Electric Distribution",
        subnetworkName: "RMT003",
        includeContainers: true,
        validateConsistency: true,
        // Traversability
        conditionBarriers: [{
            name: "E:Device Status",
            type: "networkAttribute",
            operator: "equal",
            value: 1,
            combineUsingOr: false,
            isSpecificValue: true
        }],
        traversabilityScope: "junctionsAndEdges"
    });
```


## 片段 3

```javascript
view.when(async () => {
    // Check if webMap contains utility networks.
    if (webMap.utilityNetworks.length > 0 ) {

        // Assigns the utility network at index 0 to utilityNetwork.
        utilityNetwork = webMap.utilityNetworks.getItemAt(0);

        // Triggers the loading of the UtilityNetwork instance.
        await utilityNetwork.load();

        // Get shared named trace configurations from your Utility Network
        const sharedNamedTraceConfigurations = utilityNetwork.sharedNamedTraceConfigurations;

        // Find a shared named trace configuration from the GlobalId and use it to create a new UNTraceConfiguration object
        const traceConfiguration = sharedNamedTraceConfigurations.find((sharedNamedTraceConfig) => sharedNamedTraceConfig.globalId === "{537295F6-BFE2-4E0F-AD0D-DA7F7719F9DD}");
        const unTraceConfiguration = new UNTraceConfiguration(traceConfiguration.traceConfiguration.toJSON());

        // Overwrite the subnetwork name property
        unTraceConfiguration.subnetworkName = "myNewSubnetwork";
    }
    });
```


## 片段 4

```javascript
// Fires after a user clicks on the view.
    view.on("click", async (mapEvent) => {
        // Prevent the event bubbling up the event chain.
        mapEvent.stopPropagation();

        // Check to see if any graphics in the view intersect the given screen x, y coordinates.
        const hitTestResult = await view.hitTest(mapEvent);

        // Get Electric Distribution Line features only by using the GlobalId.
        const electricLines = hitTestResult.results.filter((result) => result.graphic.layer.globalId === "{537295F6-BFE2-4E0F-AD0D-DA7F7719F9DD}");

        // Get the GlobalID of the feature where the trace will start traversing the Utility Network.
        myGlobalId = electricLines[0].graphic.attributes.globalid

        // Define percentage along line to place trace location.
        const myPercentageAlong = 0.5;

        // Create trace location (starting point).
        const startingPoint = new TraceLocation({
            globalId: myGlobalId,
            percentAlong: myPercentageAlong,
            type: "starting-point"
        });
    });
```


## 片段 5

```javascript
// Get named trace configurations.
    const sharedNamedTraceConfigurations = utilityNetwork.sharedNamedTraceConfigurations;

    // Find a specific named trace configuration from a GlobalId
    const namedTraceConfiguration = sharedNamedTraceConfigurations.find((traceConfig) => traceConfig.globalId === "{537295F6-BFE2-4E0F-AD0D-DA7F7719F9DD}");

    // Define an array with starting points, barriers.
    const myTraceLocations = [startingPoint, barrier];

    // Define how the trace will be executed.
    const traceParameters = new TraceParameters({
        namedTraceConfigurationGlobalId: namedTraceConfiguration.globalId,
        traceLocations: myTraceLocations
    });
```


## 片段 6

```javascript
// Execute a trace to get a TraceResult.
    const traceResult = await trace.trace(utilityNetwork.networkServiceUrl, traceParameters);

    if (traceResult.aggregatedGeometry) {
        // Display results on the map.
        if (traceResult.aggregatedGeometry.multipoint) {
            const multipointGraphic = new Graphic({
                    geometry: {
                    type: "multipoint",
                    points: traceResult.aggregatedGeometry.multipoint.points,
                    spatialReference: utilityNetwork.spatialReference
                },
                symbol: myPointSymbol
            });

            traceResultsGraphicsLayer.graphics.add(multipointGraphic);
        }
    }
```

