# 使用要素服务执行编辑

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/utility-network/feature-service/`

## 片段 1

```javascript
const featureService = new FeatureService({
        url: "https://test.cn/server/rest/services/testService/FeatureServer"
    });
    await featureService.load();
```


## 片段 2

```javascript
const layer = new FeatureLayer({
        url: "https://test.cn/server/rest/services/testService/FeatureServer/5"
    });
    layer.load();
    const edits =
    {
        id: layer.layerId,
        identifierFields: { globalIdField: "GLOBALID", objectIdField: "OBJECTID" },
        addFeatures: [
            new Graphic({ attributes: { GLOBALID: "{C6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" }, visible: true }),
            new Graphic({
                geometry: new Polygon({
                    hasZ: true,
                    hasM: true,
                    rings: [
                        [
                            // first ring
                            [-97, 32, 35, 4],
                            [-97, 32, 35, 4],
                            [-97, 32, 35, 4],
                            [-97, 32, 35, 4] // same as first vertex
                        ],
                        [
                            // second ring
                            [-97, 32, 35],
                            [-97, 32, 35],
                            [-97, 32, 35],
                            [-97, 32, 35] // same as first vertex
                        ]
                    ],
                    spatialReference: {
                        wkid: 26911,
                        latestWkid: 26911,
                        vcsWkid: 115702,
                        latestVcsWkid: 115702
                    }
                }),
                attributes: { GLOBALID: "{A6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" },
                visible: true
            })
        ]
    }
```


## 片段 3

```javascript
const layer = new FeatureLayer({
        url: "https://test.cn/server/rest/services/testService/FeatureServer/5"
    });
    await layer.load();
    await featureService.applyEdits([
        {
            id: layer.layerId,
            identifierFields: { globalIdField: "GLOBALID", objectIdField: "OBJECTID" },
            addFeatures: [
                new Graphic({ attributes: { GLOBALID: "{C6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" }, visible: true }),
                new Graphic({
                    geometry: new Polygon({
                        hasZ: true,
                        hasM: true,
                        rings: [
                            [
                                // first ring
                                [-97, 32, 35, 4],
                                [-97, 32, 35, 4],
                                [-97, 32, 35, 4],
                                [-97, 32, 35, 4] // same as first vertex
                            ],
                            [
                                // second ring
                                [-97, 32, 35],
                                [-97, 32, 35],
                                [-97, 32, 35],
                                [-97, 32, 35] // same as first vertex
                            ]
                        ],
                        spatialReference: {
                            wkid: 26911,
                            latestWkid: 26911,
                            vcsWkid: 115702,
                            latestVcsWkid: 115702
                        }
                    }),
                    attributes: { GLOBALID: "{A6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" },
                    visible: true
                })
            ]
        }
    ],
    {
        gdbVersion: layer.gdbVersion,
        globalIdUsed: false,
        honorSequenceOfEdits: false,
        usePreviousEditMoment: false,
        returnServiceEditsInSourceSR: false
    });
```


## 片段 4

```javascript
const mockAttachment: Attachment = {
        globalId: "123456789",
        name: "example.pdf",
        contentType: "application/pdf",
        data: "testData"
    };
    const mockFeatureIdentifier: FeatureIdentifier = {
        objectId: 2,
        globalId: "testGlobalId"
    };
    const attachmentEdit: AttachmentEdit = {
        feature: mockFeatureIdentifier,
        attachment: mockAttachment
    };
    await featureServiceGlobal.applyEdits([
        {
            id: layer.layerId,
            identifierFields: { globalIdField: "GLOBALID", objectIdField: "OBJECTID" },
            addFeatures: [
                new Graphic({ attributes: { GLOBALID: "{C6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" }, visible: true }),
                new Graphic({ attributes: { GLOBALID: "{A6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" }, visible: true })
            ],
            updateFeatures: [
                new Graphic({
                    attributes: { GLOBALID: "{A6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" },
                    geometry: new Polyline({
                        hasZ: true,
                        hasM: true,
                        paths: [
                            [477710.14010000043, 3630581.9410999995, 0, null],
                            [477899.40060000028, 3630521.2847000007, 0, null]
                        ],
                        spatialReference: {
                            wkid: 26911,
                            latestWkid: 26911,
                            vcsWkid: 115702,
                            latestVcsWkid: 115702
                        }
                    })
                }),
                new Graphic({
                    attributes: { GLOBALID: "{A6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" },
                    geometry: new Polyline({
                        hasZ: true,
                        hasM: true,
                        paths: [
                            [477710.14010000043, 3630581.9410999995, 0, null],
                            [477899.40060000028, 3630521.2847000007, 0, null]
                        ],
                        spatialReference: {
                            wkid: 26911,
                            latestWkid: 26911,
                            vcsWkid: 115702,
                            latestVcsWkid: 115702
                        }
                    })
                })
            ],
            deleteFeatures: [
                new Graphic({ attributes: { GLOBALID: "{A6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" }, visible: true })
            ],
            addAttachments: [attachmentEdit, attachmentEdit],
            updateAttachments: [attachmentEdit, attachmentEdit],
            deleteAttachments: ["myAttachment", "myOtherAttachment"]
        }
    ],
    {
        gdbVersion: layer.gdbVersion,
        globalIdUsed: true,
        honorSequenceOfEdits: true,
        usePreviousEditMoment: true,
        returnServiceEditsInSourceSR: true
    });
```


## 片段 5

```javascript
await featureServiceGlobal.applyEdits([
        {
            id: 0,
            identifierFields: { globalIdField: "GLOBALID", objectIdField: "OBJECTID" },
            addFeatures: [
                new Graphic({ attributes: { GLOBALID: "{C6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" }, visible: true })
            ]
        },
        {
            id: 1,
            identifierFields: { globalIdField: "GLOBALID", objectIdField: "OBJECTID" },
            addFeatures: [
                new Graphic({ attributes: { GLOBALID: "{C6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" }, visible: true })
            ]
        },
        {
            id: 2,
            identifierFields: { globalIdField: "GLOBALID", objectIdField: "OBJECTID" },
            addFeatures: [
                new Graphic({ attributes: { GLOBALID: "{C6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" }, visible: true })
            ]
        },
        {
            id: 3,
            identifierFields: { globalIdField: "GLOBALID", objectIdField: "OBJECTID" },
            addFeatures: [
                new Graphic({ attributes: { GLOBALID: "{C6CBBA9B-7B61-43A6-B81E-E82CA9723BC7}" }, visible: true })
            ]
        }
    ],
    {
        gdbVersion: layer.gdbVersion,
        globalIdUsed: false,
        honorSequenceOfEdits: false,
        usePreviousEditMoment: false,
        returnServiceEditsInSourceSR: false
    });
```

