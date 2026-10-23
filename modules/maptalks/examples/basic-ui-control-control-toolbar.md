# basic/ui-control/control-toolbar

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/control-toolbar/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div id="info"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

// horizonal one on top left
new maptalks.control.Toolbar({
  position: "top-left",
  items: [
    {
      item: "menu",
      click: function () {
        info("menu");
      },
      children: [
        {
          item: "child 1",
          click: function () {
            info("child 1");
          },
        },
        {
          item: "child 2",
          click: function () {
            info("child 2");
          },
        },
      ],
    },
    {
      item: "item 2",
      click: function () {
        info("item 2");
      },
    },
    {
      item: "item 3",
      click: function () {
        info("item 3");
      },
    },
  ],
}).addTo(map);

// horizonal one on bottom left
new maptalks.control.Toolbar({
  position: "bottom-left",
  reverseMenu: true,
  items: [
    {
      item: "menu",
      click: function () {
        info("menu");
      },
      children: [
        {
          item: "child 1",
          click: function () {
            info("child 1");
          },
        },
        {
          item: "child 2",
          click: function () {
            info("child 2");
          },
        },
      ],
    },
    {
      item: "item 2",
      click: function () {
        info("item 2");
      },
    },
    {
      item: "item 3",
      click: function () {
        info("item 3");
      },
    },
  ],
}).addTo(map);

// vertical one on top right
new maptalks.control.Toolbar({
  vertical: true,
  position: "top-right",
  items: [
    {
      item: "menu",
      click: function () {
        info("menu");
      },
      children: [
        {
          item: "child 1",
          click: function () {
            info("child 1");
          },
        },
        {
          item: "child 2",
          click: function () {
            info("child 2");
          },
        },
      ],
    },
    {
      item: "item 2",
      click: function () {
        info("item 2");
      },
    },
    {
      item: "item 3",
      click: function () {
        info("item 3");
      },
    },
  ],
}).addTo(map);

// vertical one on top left
new maptalks.control.Toolbar({
  vertical: true,
  position: { top: 120, left: 20 },
  reverseMenu: true,
  items: [
    {
      item: "menu",
      click: function () {
        info("menu");
      },
      children: [
        {
          item: "child 1",
          click: function () {
            info("child 1");
          },
        },
        {
          item: "child 2",
          click: function () {
            info("child 2");
          },
        },
      ],
    },
    {
      item: "item 2",
      click: function () {
        info("item 2");
      },
    },
    {
      item: "item 3",
      click: function () {
        info("item 3");
      },
    },
  ],
}).addTo(map);

function info(str) {
  document.getElementById("info").innerHTML = str + " is clicked";
}
```
