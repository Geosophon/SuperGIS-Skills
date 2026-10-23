# user-editable-shapes

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/js-samples/samples/user-editable-shapes/index.ts`

## 脚本

```ts
/**
 * @license
 * Copyright 2019 Google LLC. All Rights Reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

// [START maps_user_editable_shapes]
// This example adds a user-editable rectangle to the map.
function initMap(): void {
  const map = new google.maps.Map(
    document.getElementById("map") as HTMLElement,
    {
      center: { lat: 44.5452, lng: -78.5389 },
      zoom: 9,
    }
  );

  // [START maps_user_editable_shapes_rectangle]
  const bounds = {
    north: 44.599,
    south: 44.49,
    east: -78.443,
    west: -78.649,
  };

  // Define a rectangle and set its editable property to true.
  const rectangle = new google.maps.Rectangle({
    bounds: bounds,
    editable: true,
    draggable: true,
  });

  // [END maps_user_editable_shapes_rectangle]
  rectangle.setMap(map);

  // listen to changes
  ["bounds_changed", "dragstart", "drag", "dragend"].forEach((eventName) => {
    rectangle.addListener(eventName, () => {
      console.log({ bounds: rectangle.getBounds()?.toJSON(), eventName });
    });
  });
}

declare global {
  interface Window {
    initMap: () => void;
  }
}
window.initMap = initMap;
// [END maps_user_editable_shapes]
export {};
```
