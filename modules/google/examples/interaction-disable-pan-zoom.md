# interaction-disable-pan-zoom

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/js-samples/samples/interaction-disable-pan-zoom/index.ts`

## 脚本

```ts
/**
 * @license
 * Copyright 2019 Google LLC. All Rights Reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

// [START maps_interaction_disable_pan_zoom]
function initMap(): void {
  const center = { lat: -25.363, lng: 131.044 };
  const zoom = 4;

  // [START maps_interaction_disable_pan_zoom_mapoptions]
  new google.maps.Map(document.getElementById("map")!, {
    zoom,
    center,
    gestureHandling: "none",
    zoomControl: false,
  });
  // [END maps_interaction_disable_pan_zoom_mapoptions]
}

declare global {
  interface Window {
    initMap: () => void;
  }
}
window.initMap = initMap;
// [END maps_interaction_disable_pan_zoom]
export {};
```
