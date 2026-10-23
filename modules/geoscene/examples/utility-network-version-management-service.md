# 版本管理服务

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/utility-network/version-management-service/`

## 片段 1

```javascript
// Will get versions owned by publisher1.
const versionInfos = await versionManagementService.getVersionInfos({
    ownerFilter: "publisher1",
    includeHidden: true
});
```


## 片段 2

```javascript
const versions = await versionManagementService.getVersionInfos(); // Will list all available versions in service.
```


## 片段 3

```javascript
versionIdentifier = {
    guid: "{422D1B63-D795-4478-A4B1-AD6109377075}",
    name: "versionOwner.versionName"
}
const versionInfoExtended = await versionManagementService.getVersionInfoExtended(versionIdentifier);
```


## 片段 4

```javascript
const defaultVersionIdentifier = versionManagementService.defaultVersionIdentifier;
```


## 片段 5

```javascript
const layer0 = new FeatureLayer({url: `https://sampleserver.myhost.cn/geoscene/rest/services/servicename/FeatureServer/0`});
    const layer1 = new FeatureLayer({url: `https://sampleserver.myhost.cn/geoscene/rest/services/servicename/FeatureServer/1`});
    const layers = [layer0, layer1];
    await versionManagementService.changeVersionWithResult(
        layers, // a webmap can also be passed here or a UtilityNetwork
        { name: layer0.gdbVersion, guid: "{BD3F4817-9A00-41AC-B0CC-58F78DBAE0A1}"}, // pass current layer gdbVersion and current guid of version
        { name: version.name, guid: version.guid } // pass an incoming version name and incoming version guid.
    );
```


## 片段 6

```javascript
await versionManagementService.createVersion({
        versionName: "versionOwner.versionName",
        description: "my New Version",
        access: "public"
    });
```


## 片段 7

```javascript
await versionManagementService.deleteVersion({
        name: "versionOwner.versionName",
        guid: "{BD3F4817-9A00-41AC-B0CC-58F78DBAE0A1}"
    });
```


## 片段 8

```javascript
await versionManagementService.alterVersion({
        name: "versionOwner.versionName", // current version name
        guid: "{49C6AC87-CDA8-46D4-A79B-449105981209}"}, // versionIdentifier
        {
            versionName: "newVersionName", // parameter to alter version name
            ownerName: "newOwner",
            description: "newDescription",
            access: "public"
        }
    );
```


## 片段 9

```javascript
await versionManagementService.startReadingWithResult(version);
    await versionManagementService.startEditingWithResult(version);
    featureService.applyEdits(...); // now perform an applyEdits call
    await versionManagementService.stopEditingWithResult(version, true); // if false edits will be discarded
    await versionManagementService.stopReadingWithResult(version); // all locks will be cleared
```


## 片段 10

```javascript
await versionManagementService.startReading(version);
    await versionManagementService.startEditing(version);
    featureService.applyEdits(...); // now perform an applyEdits call
    await versionManagementService.undo(version); // undos edits
    await versionManagementService.redo(version); // redos edits
```


## 片段 11

```javascript
const reconcileResult = await versionManagementService.reconcile(
        versionIdentifier,
        {
            abortIfConflicts: true,
            conflictDetection: "by-object",
            withPost: false
        }
    );
```


## 片段 12

```javascript
const postResult = await versionManagementService.post(versionIdentifier);
```

