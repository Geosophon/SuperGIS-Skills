# locale-switching

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/locale-switching.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Locale switching</title>
    <meta property="og:description" content="Show how localization can be applied manually to UI elements. Hover over a control to see the translated tooltip." />
    <meta property="og:category" content="Internationalization" />
    <meta property="og:created" content="2025-10-11" />
    <meta charset='utf-8'>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel='stylesheet' href='../../dist/maplibre-gl.css' />

    <style>
        body { margin: 0; padding: 0; }
        html, body, #map { height: 100%; }
    </style>
</head>
<body>
<div id="map"></div>

<script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

    /* cSpell:disable */
    const spanishLocale = {
        'AttributionControl.ToggleAttribution': 'Alternar atribución',
        'AttributionControl.MapFeedback': 'Comentarios del mapa',
        'FullscreenControl.Enter': 'Entrar en pantalla completa',
        'FullscreenControl.Exit': 'Salir de pantalla completa',
    };
    /* cSpell:enable */

    const map = new maplibregl.Map({
        container: 'map',
        style: 'https://demotiles.maplibre.org/style.json',
        center: [-74.5, 40],
        zoom: 4,
        locale: spanishLocale,
    });

    const fullscreenControl = new maplibregl.FullscreenControl();
    map.addControl(fullscreenControl, 'top-left');
</script>
</body>
</html>
```
