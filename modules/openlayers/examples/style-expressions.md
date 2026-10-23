# style-expressions

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/style-expressions.html`

## 页面

```html
---
layout: example.html
title: Style Expressions
shortdesc: Demonstrates rule based styling.
docs: >
  To style all features in a layer in the same way, you can use a symbolizer object with literal values
  as shown below for the land layer.  In this case, all features have the same fill color.

  To style features in a layer based on a feature property, an expression can be provided in a symbolizer
  instead of literal values.  In the first populated places layer below, the circle radius is based on the
  `scalerank` property.

  To conditionally apply different symbolizers based on a feature property, a list of rules can be provided.
  Each rule can have a `filter` expression.  If this expression evaluates to true, the rule's `style` is
  applied.  A rule with `else: true` applies if no previous rules have applied.  The populated place labels
  are rendered with a list of rules given to the third layer.
tags: "vector, style, expression"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import GeoJSON from '../src/ol/format/GeoJSON.js';
import Layer from '../src/ol/layer/Vector.js';
import Source from '../src/ol/source/Vector.js';

const format = new GeoJSON();

const map = new Map({
  layers: [
    new Layer({
      background: '#1a2b39',
      source: new Source({
        url: 'https://d2ad6b4ur7yvpq.cloudfront.net/naturalearth-3.3.0/ne_110m_land.geojson',
        format,
      }),
      style: {
        'fill-color': 'darkgray',
      },
    }),
    new Layer({
      source: new Source({
        url: 'https://d2ad6b4ur7yvpq.cloudfront.net/naturalearth-3.3.0/ne_50m_populated_places_simple.geojson',
        format,
      }),
      style: {
        'circle-radius': ['get', 'scalerank'],
        'circle-fill-color': 'gray',
        'circle-stroke-color': 'white',
        'circle-stroke-width': 0.5,
      },
    }),
    new Layer({
      source: new Source({
        url: 'https://d2ad6b4ur7yvpq.cloudfront.net/naturalearth-3.3.0/ne_50m_populated_places_simple.geojson',
        format,
      }),
      declutter: true,
      style: [
        {
          filter: ['>', ['get', 'pop_max'], 10_000_000],
          style: {
            'text-value': [
              'concat',
              ['get', 'adm1name'],
              ', ',
              ['get', 'adm0name'],
            ],
            'text-font': '16px sans-serif',
            'text-fill-color': 'white',
            'text-stroke-color': 'gray',
            'text-stroke-width': 2,
          },
        },
        {
          else: true,
          filter: ['>', ['get', 'pop_max'], 5_000_000],
          style: {
            'text-value': ['get', 'nameascii'],
            'text-font': '12px sans-serif',
            'text-fill-color': 'white',
            'text-stroke-color': 'gray',
            'text-stroke-width': 2,
          },
        },
      ],
    }),
  ],
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 1,
  }),
});
```
