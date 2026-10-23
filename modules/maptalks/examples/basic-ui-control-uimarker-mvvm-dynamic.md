# basic/ui-control/uimarker-mvvm-dynamic

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/uimarker-mvvm-dynamic/index.html`

## 页面

```html
<script src="https://unpkg.com/vue@2.6.10/dist/vue.min.js"></script>
<div id="app">
  <div ref="map" class="container"></div>
</div>
```

## 脚本

```js

function randomCoordinates(map) {
  var coordinates = [];
  var center = map.getCenter();
  var x = center.x, y = center.y;
  while (coordinates.length < 5) {
    var lng = x + Math.random() - 0.5, lat = y + Math.random() * 0.6 - 0.3;
    coordinates.push([lng, lat]);
  }
  return coordinates;
}

const vm = new window.Vue({
  el: "#app",
  data: {

  },
  watch: {},
  methods: {

  },
  mounted: function () {
    const map = (this.map = new maptalks.Map(this.$refs.map, {
      center: [-0.113049, 51.498568],
      zoom: 10,
      doubleClickZoom: false,
      baseLayer: new maptalks.TileLayer("base", {
        urlTemplate: "{urlTemplate}",
        subdomains: ["a", "b", "c", "d"],
        attribution: "{attribution}",
      }),
    }));



    randomCoordinates(map).map((c, index) => {
      var Profile = Vue.extend({
        template: `<div class="profile">  
                    <input type="checkbox" v-model='checked'/><label>show btns</label><br>
                     <button @click="add">++1</button><br>
                    count:{{btns.length}}<br>
                    <button v-if="checked" v-for="item in btns">{{item}}</button>
                    
            </div>`,
        data: function () {
          return {
            count: 1,
            checked: true,
            btns: new Array(Math.ceil(Math.random() * 5)).fill(0)
          }
        },
        methods: {
          add() {
            // this.count++;
            this.btns.push(1);
          }
        }
      });
      const profile = new Profile().$mount();
      console.log(profile);
      var uiMarker = new maptalks.ui.UIMarker(c, {
        content: profile.$el,
        verticalAlignment: 'top',
        collision: true,
        collisionFadeIn: true
        // eventsPropagation: false
      });
      uiMarker.addTo(map);

    });
  },
});
```
