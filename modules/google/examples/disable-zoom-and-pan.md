# disable-zoom-and-pan

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/js-samples/samples/disable-zoom-and-pan/index.ts`

## 脚本

```ts
/**
 * @license
 * Copyright 2019 Google LLC. All Rights Reserved.
 * SPDX-License-Identifier: Apache-2.0
 */

// [START maps_disable_zoom_and_pan]
function initMap(): void {
  const locationRio = { lat: -22.915, lng: -43.197 };
  // [START maps_disable_zoom_and_pan_script_snippet]
  const map = new google.maps.Map(
    document.getElementById("map") as HTMLElement,
    {
      zoom: 13,
      center: locationRio,
      gestureHandling: "none",
      zoomControl: false,
    }
  );

  // [END maps_disable_zoom_and_pan_script_snippet]
  new google.maps.Marker({
    position: locationRio,
    map,
    title: "Hello World!",
  });
}

declare global {
  interface Window {
    initMap: () => void;
  }
}
window.initMap = initMap;
// [END maps_disable_zoom_and_pan]
export {};
```
