# wmts-capabilities

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/wmts-capabilities.html`

## 页面

```html
---
layout: example.html
title: WMTS Capabilities Parsing
shortdesc: Example of parsing a WMTS GetCapabilities response.
docs: >
  This example shows the contents of the result object from parsing a WMTS capabilities response.
tags: "wmts, capabilities, getcapabilities"
---
<pre class="log-container"><code id="log"></code></pre>
```

## 脚本

```js
import WMTSCapabilities from '../src/ol/format/WMTSCapabilities.js';

const parser = new WMTSCapabilities();

fetch('data/WMTSCapabilities.xml')
  .then(function (response) {
    return response.text();
  })
  .then(function (text) {
    const result = parser.read(text);
    document.getElementById('log').innerText = JSON.stringify(result, null, 2);
  });
```
