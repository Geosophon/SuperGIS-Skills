# iClient3D-for-WebGL/supermap-plugin-for-cesium/docs/Documentation/scripts/linenumber.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/docs/Documentation/scripts/linenumber.js`

## 脚本

```js
(function() {
    var counter = 0;
    var numbered;
    var source = document.getElementsByClassName('prettyprint source');

    if (source && source[0]) {
        var linenums = config.linenums;

        if (linenums) {
            source = source[0].getElementsByTagName('ol')[0];

            numbered = Array.prototype.slice.apply(source.children);
            numbered = numbered.map(function(item) {
                counter++;
                item.id = 'line' + counter;
            });
        } else {
            source = source[0].getElementsByTagName('code')[0];

            numbered = source.innerHTML.split('\n');
            numbered = numbered.map(function(item) {
                counter++;
                return '<span id="line' + counter + '"></span>' + item;
            });

            source.innerHTML = numbered.join('\n');
        }
    }
})();
```
