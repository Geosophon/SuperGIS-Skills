# iClient3D-for-WebGL/supermap-plugin-for-cesium/docs/Documentation/theme/theme/theme.js

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient3D-for-WebGL/supermap-plugin-for-cesium/docs/Documentation/theme/theme/theme.js`

## 脚本

```js
function toStyleVariable(variable) {
  return '--' + variable.replace(/[A-Z]/g, '-$&').toLowerCase();
}

var isBrowser = typeof window !== 'undefined';
var isNativeSupport = isBrowser && window.CSS && window.CSS.supports && window.CSS.supports('(--a: 0)');

function setRootStyle (theme) {
  var targetTheme = null;
  window.themeConfig.forEach(function (item) {
    if (item.label === theme) {
      targetTheme = item;
    };
  })
  var acceptedThemeStyle = targetTheme || window.themeConfig[1];
  var variables = {};
  var themeKeys = Object.keys(acceptedThemeStyle);
  themeKeys.forEach(function(key) {
    var varKey = toStyleVariable(key);
    variables[varKey] = acceptedThemeStyle[key];
  })
  var rootStyleSelector = ':root';
  var antdStyleId = 'sm-theme-style';
  var rootStyle = rootStyleSelector + ' ' + JSON.stringify(variables, null, 2)
    .replace(/(:.+),/g, '$1;')
    .replace(/"/g, '');
  var rootStyleTag = document.getElementById(antdStyleId);
  if (!rootStyleTag) {
    rootStyleTag = document.createElement('style');
    rootStyleTag.setAttribute('id', antdStyleId);
    rootStyleTag.setAttribute('type', 'text/css');
    document.head.insertBefore(rootStyleTag, document.head.firstChild);
  }
  var options = {
    include: 'style#sm-theme-style, link[href*=css]',
    silent: true,
    onlyLegacy: true,
    variables: {},
    watch: false
  };
  if (!isNativeSupport) {
    options.onlyLegacy = false;
    options.watch = true;
    options.variables = variables;
  }
  cssVars(options);
  rootStyleTag.innerHTML = rootStyle;
}

var getCookie = utils.getCookie;
document.addEventListener("DOMContentLoaded", function() {
  initSkin();
});

function initSkin() {
  var skin = getCookie('theme') || 'dark';
  var bodyElem = document.querySelector('body');
  bodyElem.classList.remove("light", "dark");
  bodyElem.classList.add(skin);
  setRootStyle(skin);
}
```
