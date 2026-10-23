# basic/ui-control/ui-geo-infownd-bind-mvvm-component

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/ui-geo-infownd-bind-mvvm-component/index.html`

## 页面

```html
<script src="https://unpkg.com/vue@2.6.10/dist/vue.min.js"></script>
<div id="app">
  <div ref="map" class="container"></div>
  <div v-show="show">
    <div ref="infowindow_content">
      <h2>{{name}}</h2>
      <input type="text" v-model="name" />
      <h4>count:{{count}}</h4>
      <button @click="add">count++</button><br /><br />
      <button v-for="item in btns">{{item}}</button>
    </div>
  </div>
</div>
```

## 脚本

```js
// eslint-disable-next-line no-unused-vars
const vm = new window.Vue({
  el: "#app",
  data: {
    show: false,
    count: 1,
    name: "Hello Maptalks",
    btns: [1, 2, 3, 4, 5, 6, 7, 8, 9],
  },
  watch: {},
  methods: {
    add: function () {
      this.count++;
    },
  },
  mounted: function () {
    const map = (this.map = new maptalks.Map(this.$refs.map, {
      center: [-0.113049, 51.498568],
      zoom: 14,
      // devicePixelRatio: 2,
      baseLayer: new maptalks.TileLayer("base", {
        urlTemplate: "{urlTemplate}",
        subdomains: ["a", "b", "c", "d"],
        attribution: "{attribution}",
      }),
    }));

    const layer = new maptalks.VectorLayer("layer").addTo(map);
    const marker = new maptalks.Marker(map.getCenter());
    marker.addTo(layer);
    marker.setInfoWindow({
      content: this.$refs["infowindow_content"],
    });
    marker.openInfoWindow();
  },
});
```
