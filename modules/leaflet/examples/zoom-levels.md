# zoom-levels

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/Leaflet/docs/examples/zoom-levels/index.md`

## 示例

```md
---
layout: tutorial_v2
title: Zoom Levels
---

<style>
.tiles img {
    border: 1px solid #ccc;
    border-radius: 5px;
    margin: 5px;
}
.tiles.small img {
    border: 1px solid #ccc;
    border-radius: 5px;
    margin: 1px;
    width: 64px;
    height: 64px;
}
.tiles {
    line-height: 0;
}
.tiles.legend {
    line-height: 1;
}
</style>

## Zoom Levels

Leaflet works with [latitude](https://en.wikipedia.org/wiki/Latitude), [longitude](https://en.wikipedia.org/wiki/Longitude) and "zoom level".

Lower zoom levels means that the map shows entire continents, while higher zoom
levels means that the map can show details of a city.

To understand how zoom levels work, first we need a basic introduction to <i>geodesy</i>.

## The Shape of the Earth

Let's have a look at a simple map locked at zoom zero:

	const map = new LeafletMap('map', {
		minZoom: 0,
		maxZoom: 0
	});

	const cartodbAttribution = '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, &copy; <a href="https://carto.com/attribution">CARTO</a>';

	const positron = new TileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png', {
		attribution: cartodbAttribution
	}).addTo(map);

	map.setView([0, 0], 0);

{% include frame.html url="example-zero.html" %}

Notice that the "whole earth" is just one image, 256 pixels wide and 256 pixels high:

<div class='tiles' style='text-align: center'>
<img src="https://a.basemaps.cartocdn.com/light_all/0/0/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>

Just to be clear: the earth is not a square. Rather, the earth has an irregular shape that can be approximated to [something similar to a sphere](https://en.wikipedia.org/wiki/Geoid).

So we *assume* that the earth is mostly round. To make it flat, we put an imaginary cylinder around, unroll it, and cut it so it looks square:

<div class='tiles legend' style='text-align: center'>
<a title="By derived from US Government USGS [Public domain], via Wikimedia Commons" href="https://en.wikipedia.org/wiki/Map_projection#Cylindrical"><img width="512" alt="Usgs map mercator" src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Usgs_map_mercator.svg/512px-Usgs_map_mercator.svg.png"/>
<br/>
This is called a "cylindrical map projection".
</a>
</div>

This is not the only way of displaying the surface on the earth on a plane. There
are [hundreds of ways](https://en.wikipedia.org/wiki/Map_projection), each of them
with its own advantages and disadvantages. The following 6-minute video is a nice
introduction to the topic:

<center><iframe width="696" height="392" src="https://www.youtube.com/embed/kIID5FDi2JQ" frameborder="0" allowfullscreen></iframe></center>

Things like geodesy, map projections and coordinate systems are hard, *very hard*
(and out of scope for this tutorial). Assuming that the earth is a square is not
always the right thing to do, but most of the time works fine enough, makes things
simpler, and allows Leaflet (and other map libraries) to be fast.

## Powers of Two

For now, let's just ***assume*** that the world is a square:

<div class='tiles' style='text-align: center'>
<img src="https://a.basemaps.cartocdn.com/light_all/0/0/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>

When we represent the world at zoom level **zero**, it's 256 pixels wide and high. When we go into zoom level **one**, it doubles its width and height, and can be represented by four 256-pixel-by-256-pixel images:

<div class='tiles' style='text-align: center'>
<div>
<img src="https://a.basemaps.cartocdn.com/light_all/1/0/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/1/1/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>
<div>
<img src="https://a.basemaps.cartocdn.com/light_all/1/0/1.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/1/1/1.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>
</div>

At each zoom level, each tile is divided in four, and its size (length of the edge, given by the `tileSize` option) doubles, quadrupling the area. (in other words, the width and height of the world is <code>256·2<sup>zoomlevel</sup></code> pixels):

<table><tr><td>
<div class='tiles small' style='text-align: center'>
<img src="https://a.basemaps.cartocdn.com/light_all/0/0/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>
</td><td>
<div class='tiles small' style='text-align: center'>
<div>
<img src="https://a.basemaps.cartocdn.com/light_all/1/0/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/1/1/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>
<div>
<img src="https://a.basemaps.cartocdn.com/light_all/1/0/1.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/1/1/1.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>
</div>
</td><td>
<div class='tiles small' style='text-align: center'>
<div>
<img src="https://a.basemaps.cartocdn.com/light_all/2/0/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/1/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/2/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/3/0.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>
<div>
<img src="https://a.basemaps.cartocdn.com/light_all/2/0/1.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/1/1.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/2/1.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/3/1.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>
<div>
<img src="https://a.basemaps.cartocdn.com/light_all/2/0/2.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/1/2.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/2/2.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/3/2.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>
<div>
<img src="https://a.basemaps.cartocdn.com/light_all/2/0/3.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/1/3.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/2/3.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/><img src="https://a.basemaps.cartocdn.com/light_all/2/3/3.png?key={{site.cartocdn_key}}" class="bordered-img" alt=""/>
</div>
</div>
</td></tr>
<tr><td>Zoom 0</td><td>Zoom 1</td><td>Zoom 2</td></tr></table>

This goes on and on. Most tile services offer tiles up to zoom level 18, depending on
their coverage. This is enough to see a few city blocks per tile.

## A Note About Scale

One of the disadvantages of using a cylindrical projection is that the scale is not
constant, and measuring distances or sizes is not reliable, specially at low zoom levels.

In [technical terms](https://en.wikipedia.org/wiki/Map_projection#Projections_by_preservation_of_a_metric_property),
the cylindrical projection that Leaflet uses is <i>conformal</i> (preserves shapes),
but not <i>equidistant</i> (does not preserve distances), and not <i>equal-area</i>
(does not preserve areas, as things near the equator appear smaller than they are).

By adding a `ScaleControl` to a map, and panning to the equator and to 60° north,
we can see how the scale factor <b>doubles</b>. The following example uses
[javascript timeouts](https://developer.mozilla.org/docs/Web/API/WindowTimers/setTimeout)
to  do this automatically:

	new ScaleControl().addTo(map);

	setInterval(function(){
		map.setView([0, 0]);
		setTimeout(function(){
			map.setView([60, 0]);
		}, 2000);
	}, 4000);

{% include frame.html url="example-scale.html" %}

`ScaleControl` shows the scale which applies to the center point of the map.
At high zoom levels, the scale changes very little, and is not noticeable.


## Controlling the Zoom

A leaflet map has several ways to control the zoom level shown, but the most obvious
one is [`setZoom()`](/reference.html#map-setzoom). For example, `map.setZoom(0);`
will set the zoom level of `map` to `0`.

This example again uses timeouts to alternate between zoom levels `0` and `1` automatically:

	setInterval(function(){
		map.setZoom(0);
		setTimeout(function(){
			map.setZoom(1);
		}, 2000);
	}, 4000);

{% include frame.html url="example-setzoom.html" %}

Notice how the images shown at zoom levels 0 and one correspond with the images
shown in the previous section!

Other ways of setting the zoom are:

* [`setView(center, zoom)`](/reference.html#map-setview), which also sets the map center
* [`flyTo(center, zoom)`](/reference.html#map-flyto), like `setView` but with a smooth animation
* [`zoomIn()` / `zoomIn(delta)`](/reference.html#map-zoomin), zooms in `delta` zoom levels, `1` by default
* [`zoomOut()` / `zoomOut(delta)`](/reference.html#map-zoomout), zooms out `delta` zoom levels, `1` by default
* [`setZoomAround(fixedPoint, zoom)`](/reference.html#map-setzoomaround), sets the zoom level while keeping a point fixed (what scrollwheel zooming does)
* [`fitBounds(bounds)`](/reference.html#map-fitbounds), automatically calculates the zoom to fit a rectangular area on the map


## Fractional Zoom

Leaflet supports <em>fractional zoom</em>: the zoom level of the map is not limited to
integer numbers (`0`, `1`, `2`, and so on). You can also use fractional numbers like
`1.5` or `1.25`.

Fractional zoom is disabled by default. To enable it, use the
[map's `zoomSnap` option](/reference.html#map-zoomsnap).
The `zoomSnap` option has a default value of `1` (which means that the zoom level
of the map can be `0`, `1`, `2`, and so on).

If you set the value of `zoomSnap` to `0.5`, the valid zoom levels of the map
will be `0`, `0.5`, `1`, `1.5`, `2`, and so on.

If you set a value of `0.1`, the valid zoom levels of the map will be `0`, `0.1`,
`0.2`, `0.3`, `0.4`, and so on.

The following example uses a `zoomSnap` value of `0.25`:

	const map = new LeafletMap('map', {
		zoomSnap: 0.25
	});

{% include frame.html url="example-fractional.html" %}

As you can see, Leaflet will only load the tiles for zoom levels `0` or `1`, and will scale them
as needed.

Leaflet will <em>snap</em> the zoom level to the closest valid one. For example,
if you have `zoomSnap: 0.25` and you try to do `map.setZoom(0.8)`, the zoom will
snap back to `0.75`. The same happens with `map.fitBounds(bounds)`, or when ending
a pinch-zoom gesture on a touchscreen.

`zoomSnap` can be set to zero. This means that Leaflet will <strong>not</strong>
snap the zoom level.

There is another important map option related to `zoomSnap`: [the `zoomDelta` option](/reference.html#map-zoomdelta).
This controls how many zoom levels to zoom in/out when using the zoom buttons
(from the default [`ZoomControl`](/reference.html#control-zoom))
or the `+`/`-` keys in your keyboard.

For the mousewheel zoom, the [`wheelPxPerZoomLevel`](/reference.html#map-wheelpxperzoomlevel)
option controls how fast the mousewheel zooms in or out.

Here is an example with `zoomSnap` set to zero:

	const map = new LeafletMap('map', {
		zoomDelta: 0.25,
		zoomSnap: 0
	});

Try the following, and see how the zoom level changes:

* Pinch-zoom if you have a touchscreen
* Zoom in/out with your mousewheel
* Do a box zoom (drag with your mouse while pressing the `shift` key in your keyboard)
* Use the zoom in/out buttons

{% include frame.html url="example-delta.html" %}


That concludes this tutorial. Now play with your zoom levels in your maps!
```

## example-delta.md

```md
---
layout: tutorial_frame
title: No Zoom Snap Example
---
<script type="module">
	import {LeafletMap, TileLayer, Control, DomUtil} from 'leaflet';

	const map = new LeafletMap('map', {
		minZoom: 0,
		maxZoom: 18,
		zoomSnap: 0,
		zoomDelta: 0.25
	});

	const cartodbAttribution = '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, &copy; <a href="https://carto.com/attribution">CARTO</a>';

	const positron = new TileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png?key={{site.cartocdn_key}}', {
		attribution: cartodbAttribution
	}).addTo(map);

	class ZoomViewer extends Control {
		onAdd() {
			const container = DomUtil.create('div');
			const gauge = DomUtil.create('div');
			container.style.width = '200px';
			container.style.background = 'rgba(255,255,255,0.5)';
			container.style.textAlign = 'left';
			map.on('zoomstart zoom zoomend', (ev) => {
				gauge.innerHTML = `Zoom level: ${map.getZoom()}`;
			});
			container.appendChild(gauge);
			return container;
		}
	}

	const zoomViewerControl = (new ZoomViewer()).addTo(map);

	map.setView([0, 0], 0);
</script>
```

## example-fractional.md

```md
---
layout: tutorial_frame
title: Fractional Zoom Example
---
<script type="module">
	import {LeafletMap, TileLayer, Control, DomUtil} from 'leaflet';

	const map = new LeafletMap('map', {
		minZoom: 0,
		maxZoom: 1,
		zoomSnap: 0.25,
		dragging: false
	});

	const cartodbAttribution = '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, &copy; <a href="https://carto.com/attribution">CARTO</a>';

	const positron = new TileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png?key={{site.cartocdn_key}}', {
		attribution: cartodbAttribution
	}).addTo(map);

	function zoomCycle() {
		map.setZoom(0);
		const timeouts = [];
		timeouts.push(setTimeout(() => { map.setZoom(0.25); }, 1000));
		timeouts.push(setTimeout(() => { map.setZoom(0.50); }, 2000));
		timeouts.push(setTimeout(() => { map.setZoom(0.75); }, 3000));
		timeouts.push(setTimeout(() => { map.setZoom(1.00); }, 4000));
		timeouts.push(setTimeout(() => { map.setZoom(0.75); }, 5000));
		timeouts.push(setTimeout(() => { map.setZoom(0.50); }, 6000));
		timeouts.push(setTimeout(() => { map.setZoom(0.25); }, 7000));
	}
	zoomCycle();

	const zoomingInterval = setInterval(zoomCycle, 8000);

	class ZoomViewer extends Control {
		onAdd() {
			const container = DomUtil.create('div');
			const gauge = DomUtil.create('div');
			container.style.width = '200px';
			container.style.background = 'rgba(255,255,255,0.5)';
			container.style.textAlign = 'left';
			map.on('zoomstart zoom zoomend', (ev) => {
				gauge.innerHTML = `Zoom level: ${map.getZoom()}`;
			});
			container.appendChild(gauge);
			return container;
		}
	}

	const zoomViewerControl = (new ZoomViewer()).addTo(map);

	map.setView([0, 0], 0);
</script>
```

## example-scale.md

```md
---
layout: tutorial_frame
title: Zoom Scale Example
---
<script type="module">
	import {LeafletMap, TileLayer, ScaleControl} from 'leaflet';

	const map = new LeafletMap('map', {
		minZoom: 1,
		maxZoom: 1,
		dragging: false
	});

	const cartodbAttribution = '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, &copy; <a href="https://carto.com/attribution">CARTO</a>';

	const positron = new TileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png?key={{site.cartocdn_key}}', {
		attribution: cartodbAttribution
	}).addTo(map);

	const scaleControl = new ScaleControl({maxWidth: 150}).addTo(map);

	setInterval(() => {
		map.setView([0, 0], 0, {duration: 1, animate: true});
		setTimeout(() => {
			map.setView([60, 0], 0, {duration: 1, animate: true});
		}, 2000);
	}, 4000);

	map.setView([0, 0], 0);
</script>
```

## example-setzoom.md

```md
---
layout: tutorial_frame
title: Zoom Control Example
---
<script type="module">
	import {LeafletMap, TileLayer, Control, DomUtil} from 'leaflet';

	const map = new LeafletMap('map', {
		minZoom: 0,
		maxZoom: 1
	});

	const cartodbAttribution = '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, &copy; <a href="https://carto.com/attribution">CARTO</a>';

	const positron = new TileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png?key={{site.cartocdn_key}}', {
		attribution: cartodbAttribution
	}).addTo(map);

	setInterval(() => {

		map.setZoom(0);

		setTimeout(() => {
			map.setZoom(1);
		}, 2000);

	}, 4000);

	class ZoomViewer extends Control {
		onAdd() {
			const gauge = DomUtil.create('div');
			gauge.style.width = '200px';
			gauge.style.background = 'rgba(255,255,255,0.5)';
			gauge.style.textAlign = 'left';
			map.on('zoomstart zoom zoomend', (ev) => {
				gauge.innerHTML = `Zoom level: ${map.getZoom()}`;
			});
			return gauge;
		}
	}

	const zoomViewer = (new ZoomViewer()).addTo(map);

	map.setView([0, 0], 0);
</script>
```

## example-zero.md

```md
---
layout: tutorial_frame
title: Zoom Level Zero Example
---
<script type="module">
	import {LeafletMap, TileLayer} from 'leaflet';

	const map = new LeafletMap('map', {
		minZoom: 0,
		maxZoom: 0
	});

	const cartodbAttribution = '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, &copy; <a href="https://carto.com/attribution">CARTO</a>';

	const positron = new TileLayer('https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png?key={{site.cartocdn_key}}', {
		attribution: cartodbAttribution
	}).addTo(map);

	map.setView([0, 0], 0);
</script>
```

## thumbnail.png

```text
�PNG

   IHDR  �  �   �E�(  �PLTE�������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������������ɼ���������������������������ȹ�������̵����л�ķ������������������������诸������ο�������Ӷ����������������������������������������������������ؾ�ȧ��������tz����ywxgfe������������A������������뿡������}x��w���&wб���|�phs�����ə]���fj��rg������������z�����nf�= ~�����e���Ӟբz"������������z��㳆���˰��?���O��ۑuw���xygpd��������~�Ҵ�d������Wk�)hX�q"73���p)�/����̵w�������t�H	?���ќ���ܥ��}Ȓki,��䈲�y�ݶ���Ū�Ũ��hgt�gA���1W���o��R׊1K�󘗭ʤ��oO���<��,  ��IDATx���1AA_�6���e¹�[Z#K+U�_                         ����jG�]�d��ν�'�� c�w��+�� S|Ί�vqB�1*��T4��	AƸVЏ�s�I��pf��9�6�E�P�8II��-*ʩV����ԋ�ʤ7�]������O��Zj���<v�7^<�x��ƭ�.���CAͻA�u�Zw�{�кk�c��]�#��Z��_�
�B�u��������{m����9�ݕހ���īXA��]�w�; X�\����ݙ��/��Y�g��f���;(�<�� ��3��}���K����t�k��Nt_D50ĸ��J��,Uh$�úA	1*a8K# Zw�2�Cwi{��JA�ZU��<���ءM�3��\и�1��Uއ�?�NV�.���"͗f��p>'e�1!g3�[NpGnѺk�x���M����|=���>�~�>�a� cL)=�٩���*���Jh������+�{�����w9}d�:�>f瘐?���5G:�5�|��˶��C*;߂�D��C�t�>��:�D��� ��������� JwV��&.ٍT�La
�W��`�e3�7�<!!�+h6_�ٺ�Ѭ��:�;������D%�2�̀}_���E���^�J��V=��i&�:��픿Ѻk�%� ��=U�b�#�� Ft��VY�b�.��!/�n1���f��)0T��b��jܯ�׺k��U��S���+��HX�(ե�d���,9L\����ЪR���B��tߙ�=�`� 6��K����h�ݥ[,8U���.��'ۍ���q��!�A���Bm���<n�I�g�<�53݌�3�J5 ��YP�Rh���֛�n�{�{��C�y�;qG7��/c�7�1�|.�N�!Ƣ��k��}���x���a����K�i�c�����-��m� '�Q*w:��g!Y��i��!�
��hY����"�v�4���3���]6:����=f�Q3��������F!7&�xt*����R�k��cT�&%�G��wu��a �=���͒����Z�����|��f&~�Q��b7�Q�O:�aa���/w��*�J��"O���T49[��܍���^�^<�+g7A��5�αɐ�S�/dʹb:�����< x�V���J���Q�xR�7'���_@0�jϝ���������3ꦼ�r�{C��Φ�j��S|C�>g O�;�A�кǍ�;HX)�F�t��d}Ǟ�n,W�N,Hu��/�.��c��Mw�Eg£�ܖ/�8�q�~��y�����49���z�;��]�Գ���⍚����}4���T0�0%Swg��0~�v��ez��\�������������pѱ��@��S���٥jT�_��L@}X���ҽ��~�N]�������r�D3��j��	�	~rH��+����꜑�2�N�Qb �?a�fh���K��I�k�E����/�yYҽ�M��7���{6��W����L�d��얻�6J^ԝ�|�N5�kҝq���ej	�K}�9DN��tʜIѽt���h_�`��,�g�mZ��t�����ช3�`�;-W��ީ�$�L���1��\�63�..�tR�B�ؗ��hYk��#�T������c~�(���Qɯu�R�j<8�< /ҝ��^N��&	l�8r���ӝP���M���7�mK_�����BI�*0����X�s�!�-���1bS�a+�@���;�ݩ�_�T`R�{��(�<��E�	S�Z�;r��8Q|��gWc�ۀV���4���?�����ȟ
��fj��=6l��� ?C}.��E+J�]���v)~h�F�/ϕ���y�wc�u� �Uʸcỽ;W_m*� >�"�[�{���8���Jv���h|��geL�g�{���к�@-�3^e;5�Ʌ�kz�/+�Aqs8bܿx�h$��.k�YSxa"p�u�[��i� _�|0H�ے�sd��o�I%�	n�f<hJG_1��T���IޭlSB~4�^��LU��E�y�6v�w��=&l�� ^^����1���?㾅����Pc�����C���9$���"����$�B�����p>,���u�Ǉ������$`���wz�j���J���JctHe��K�n{�����R�����3|�+c7L�h��4�����@�{\���"��9m�s�>.���0��=�/?�hPB�N�!�T��"�Ӧ	��A�lR����v
��`��駂 ~���>�gm�{\�(��B��) 0`��������t�f�œ4 �v-�
�)���\Ԁ�Iw���y�7�d^�/��63 ����A�o��oE��y�ε��q��w�5��ӦNܐ8i��6	Q*@ @�R���B?�_��]�p����@��q]_}�������7��#]w�'s�F/,�e�����XU�N5ރ �P� j&;Y�����.����B$hV�y�����'�R��{t�B�|����;���p���~R���e��S ��Tw:�0	��p����2R�Pe�ŝ�0�����7ߴ�hzs��5p��ɠ��}�g|�#w�`mTꛏ��\�������M;[�cK�og��Q�Uä`)�]� a˹ T{�@ᴦ+
�����^�;@"�%L��OP�X�Ha��@Y��k�VP��55���Ɨ�]�uw����L�#qb�x�'�^q3�p�ٶ����S��Ua9Z�x,FYVf޴F$ ��1�Q��%��q,Q+�t�N��K�i]NЫ���l��h %V����ۯk�; ��jvr��FcG�
��ް�9��TMᾺT��OkvW�2�s�m��
�y3����GA������iMuwf-�o71�$�٥Ѵj$ht�7̒�����N�D��$�]c�R/X�'��v���n�l(�G��\"��v�v��b>S�����gfL�yuA�9AsX�6��Ʊ1�Y|dF6YD�F��{�I�U�[��4�)��3w�����S��V����A;�Hg��Q��2����撦�n\��吱e�&�ΖZ��rډ ��F�5u��jZ�l?����'U@�8Ȑ�>!��R�)�Lf�rQl熦K����w@��ݗ�da+�	�Z/Vı�����(WLK
��Sod@Dڃ��F]� ��'��Iho��;hlG �Z��cw��,�ԙX��"���Xcј<�`������p�&.���wBׂ	B~��۽t�
���؇ޟ�e�3�l&�J��<]�p�G��y��7,4�I5�{Sefr����E���g����N��s�2 ���tub���0(�����gl6�"�3w������;=�O��/>�	h��7��;GH��7�S�*�*�f3�:�kp��?x�G,{��ɋ{h��u@����u��R0��p��u�z��U���	f�~�uMw�뒣d�CHX�L5�1'�kZ/<�{�g�H��Yݤ���Cq)�8��ả]���rwW�+(^�VQ���Y�T̨�l��靸�S�1�5f��]w�P�̤N5s�>��������r�	s=n���N�U��O�v�2~�ƀjW��*�DTӏ�[a�\)J�(�p�G
���mD�m�����f�/u�գn����蚸S��Fz�c�"�%e�&���]���!��`y�g�����pׂ�w�q��r�7OMq�+�t����X�]�t����_!� 3��>����;՞48A�W��ċ�f-@�j5�ʅ���v�k,k����P���
2�
i��%��{u���-�$�K�ָ3F��*�k�;X�>A{c�00��{|��;�k# f�wEs�L�wU�b~���o=k)g��+>"��ݝ��ށ?����{��Uw� S�=�ڈW�E��[�;լ��t�.&�˗�>1�a��dc�}Yh��o`���Hc�Rc��ڇm�s4
0��n�zU��uI;O�FA��i��Ȳ� ��z	��S�_�m4�Pp�g����M�����}��īс�*É»��;tͺ/S�p����c���s�c���m!8�WP�q\�?k ������	��ƫ=/p�f��?��vEk��.�P��Fi)�I<[X���3AeN1�d�H��h4Pcŷ�]���W��5a-���DU�'�cTBy�2�>��"D��kL~�t/W���@{0+D�����l2 �Ek-��a{�x'��uH���b`*�}�Z�	�|Yn���}�����O4�.3��Lj���;��3��X�٫%����^����s���U�����|T+ǩ*lN�p�M��i������>'v!.B\k�Z��'J���Ϋ���������pj� l��VU\�R�,�t]�;�z �����*X�]E�p�X���$ү�;/�f$�9 eS���%�+���	J�����2͙���@A�Bާ-.�p����A��'5���h��<�8A/��ό��X6�����z>h�c=g{�e�+�&�	�t���;���C.<�g���~��E�'�?���
�'��x��)�;L��� ��ۤ9�� �``��.�,D�ϲ�8���."؈	$|K�K���WKZ����^ǖ9A���'�� 4��y�1~6��ɧv(���>�:���ksQa�|`TtU�G�7�7ܽ)������9�~r�����>����s���t&��zu�3�o��/���3wǨf�n���Yx�;[Ҭ��%,x*�	�'�L�̶��е�Td�ݾ��J�}��9�a��� ��gϩ�����lӅ˓ V�}����������Fz��M��,����N`�%3W /�5!�H`yW�&�V�aWO�5!�ks�����|4B;y�B!�Y���YO��4��{_�j����c(��Uw��h�@J�I��W��C�0u�V��/T9���7��-X����i�É��������\�(�r���駹R��1GXTk6�'�YǙ�J��E[�A/	p�HX3�o��N�[Af�����ms�dQΠg7�f������~5V��U}U���z-ĝ�g{��3���`d�fv��c������<X�mo,�N�Kir��|ŧ����v/pqP�ύdK��M2�%;�bN�ē��d�b&>���D�n��&���a6T�]�S^:�T�=P��+�m��ͅe��pj�Z�g�pP�_q����ǩ��s����iͅYy;{�lm홯H3<٠�D����דw����B7rw��sU5��F��{��SK�!��������ƺ���+E�����d�F��b�:ٜ�� ��^Os��ۤ9:�E�(K���M	���d�6�{\��	���Zpbыx�5$����Ok��3��K�$���7�)��b5���8��Q�J�{e��_��j/������������veu���SX�Qגc\9[��V|�Xq�a���N�~}�lҿ����-87���ۤ�-]��P2�=I�y	z�a�x���az@0B���j�Q����Ag�Q^���y�yA�^=Zr�\��OG�;8(���Z�8����N�-����G{��fL|��7�}�k� F�R�n��V��xb�,"�Q3�H�Y��x���mq���$Ҵ%�ٕ�Is�*�Z�����	�X�<Q�`Lp*���W��[�m��`��~m!NxC����E�Ji�O(Y�h��<mQd�]�_�WP�+�@���A�in������7`�>�Bvw��%�m��4w�卆�lp�I��E0���ZYN�z[�1&��]�x���I�xqC��ԭ
2��������#�F�m~�����Qe��u=��̊��yP6�&�ҽƳm�;F�d��u3輻��Q�M?�[�?	�"�C��:�/�'D<����ɏ�����j9�O��>M�1�������Id@��N�񗁾�g�ۣ����j�;$�I�E��*�c�#��d0��^��B^s�U��
s�V�)��;��T&�xe���U����ӏU�z�9����k�$�wВIg�7�~ Q����ܑҮ��>�#�
����xAe���2��J]]���a��n��w����(H�^E`<�;NeRd��N��
�6���b�op|<�Q
�lh֤,����v)7-&�E��TT�>O{{^l��˷�}�A����>Ø�!b�I�K�D�X3�Ɗ�CB��À��t<3�ۥ/��Z̶��%�T�����;12)D��%gB0A�aT�Ʊ�k��(�!�3��d�os�1!��[j���ƹ��2w	�Y��{�{�WQ��>�j������c��{O����n
^��~��V�u�W.�S'Ƈ〇݄T��n���s7���ToO��f�i��f�i�����aJ�����~�ۮ/�_t�Pg~���"�����}�!,�g~5��]�X�P�d���*�qu{��Ye��������KY���!o&Ó����d����Q︶p�K~V�6_���9 ��4~{OMl�	��?~.�:��յ�V�k4eR`��#g�Q��MFo-�q���R���E�!�o6��xs��dM=�S#�Ĉ�q��ˠ��2�z�ʇv�=No�<�tR=a��WNzd�i��u�Fx��8
n��g����а�.lh��QM/�7L��S �%��Y�%�8܇^���S���)tRo�{7���P�Mi>}�U��P�4��#X6=��-�wwD�QAgG�TM��I�[���R�Wp�k�: ����{o�p��(HO�"���c%NO�U�n�pY����lC��H�/��1��w~49!�.b��̤�'� �'v�����7�;��_w"����t©�H/�À7%�4���4��Ig�2h���.�J��b,K��W�@^m(�������	���!�J��`�5z1��E�X��� ��"�#�^���7��'k佇X���q���w��QWOW��^�g2�}�wi4�U��Юц�:�������`b��q�$>�|�-r� y�O�"]�=��,�D.����j�z~��[���j�\/�a���tD�Ø�ޤV&�?�~�߇]81~�e'�Y��_�cC&
9�ϵz
c�FUaa��c�-���'��0?PR��;�˻��G�$���>ɏa$J�J d;>0_<w$�np"=���ƻ=����D�l ��Y�(�4�f��i�'"�e�����""�¿%��T�̠����e�g����t�w�p�x�n���|�{���	����� ꍀ'\|�k%�$�����f���>����>N�¸��'Y���ۯ��2F�X6�2C"����ћ����
N<r��p?b����C��*��� w�%��4��c:zq�Z�:����b��x�X��}���� �S+�B��Swc��b�q%�YnE��&t��P�&��	:�sU9���i_�´ݳtm�,�����`��g�����:��"
��p7?pg��a�N�p3.�_��UCf�BHT$��2�;?�b&�'� �M��C��̆)!P���Pw�n�e��ȃ�0�rN�ԏ��?Z~�[�!�MKbU��_�	�G�ވ�w��}��K����/w3w_��Z�τ���O6))(�����w�:���ιԍ;`�J����B�9���0��(ȥ�\��Tؿ�A{��9^�T�(A�&����v6��t�!��d������En՚ b]����o	V���8���t��_
kj1��|Q�	�0�--K I��ذ,�ןŽ�eo��j�������K��aTV�o�S5�2�#��F��|V �����:kEq*�R;ڽ��]O ,��������Tw�x1�����l<��QvQow��� ��w�`�#T��y�y:��qG|v,�,[�E��b��1s���ddn��,�Gn���{gi���F�=����$�v�����B�����t�6��>��7��Oi �ʯ���� r���,�:7^"b��%gaK"����������`[x����%�?%���r>* _x-�Ip�S��F�p;f�(�g�K��1=-k«ս��X�fcc�7���6/��.�<�kybc����J��u�)䊧OG�%�nlUx���Y��#7�n!Ix���sI�N���3�M�Um����J!����{��z���٪{�W�$��\m�l�c+>*��#�QwȜ0K���ŗS�l��|
Rt��-�v'����spɲ����q۝���<��Ӫ�U=l<u9�Y�����t�n��������������U=l���BH6��؃���@��h���'����R��f3��j`�]AK���ڤ�tM���̍�$ٖ��X�}yu�j�u�T;w)���u�����^�J�P���6�܋�����A��uZ�;SX"��7��GF�+y��|2Yr�
�������妄�㮬/�Pǘ����%D.p�N�9��bL������Ί{@;CU2�Cb���(e�k��~�a �w�"b+s1�p~�Q�/���x�͑N��s�zǅ�0e��Pl�;����8<�7qs��>���T�~㿣e���@0�.��T�l×��o�v��k�]{HM۔�Ir���X1+Á͂33�~b�~T���x��bhrX	�]��n���dZά�vp�-�Mg���L�}�?�C��1�]�U��(�$t<G��1���|b��b5�a�АX��1���	y�
� ��;wKHV�EdUGH(��^��Tn���e��՛Uw�a0iփ�W�	$����G��W�;Bc��]����)���n��񬻄�~y�A��l�NL���JT����n¹$�����g��|��k*�uH�$�b����f���Z(�5��"�[/H�q(��Э�d�L���.��-ۗv�ͥUy�X�]r.��
T��ܯ�bw(?wlj���-� 0 �e��A5R@��R�8&�f�nI !�g}�+���;ޔ~q�hV�P�;O�"F�P[�o����Z��ŝ�W�v곪f=W��e��k)����@�Z^,��n:%�@;�v!�]���Lw�Ī1�JM��n�	$�����Vwa�B��V
,�|�ʎ�:��o,<o#�^�{��q�u�;:����z����Hc�芛t09�R�9?��8fF[k�T%ᛘP�b���T�I��j��Q�wp�Wm+ٻ�D �I#1H!o�ܹ#㒃�ԗ(lI������C��Tdӆݸ�Ly��������\��������ڡ�ެ1cE�Giޙs�~�H67f��K����z_���}A�� ܼ�͋،�������9[����ُ#"G�}!R���A���0Z�DY��ϱ�_Y����D~�$ZO �r�����2p����逃fJ)�D�nM�8lBH⋦t�.l�(�i}�]O4%�cU��¹7n�@������l�&O�s92��Ͱ|1Zx|���B<G���`�x$�"]��x�Ոw�6l�vF�y������;I::.l>���_F�&��_Fj�D����cߣ�q�M�Bh=�(�sMr@B8�2��_�1�є7�\z>��By����1��9� ��'�Zk#N�#�������H�N�7�����u����^X�H����̈�ccc�n�x<o���J�Y��%�x]d�C݇"`y#_K�U�ܯ&C5���v�����;�N�XrkoO*?�4���t�Z��ە���!��tܭ0kZ�We�fy����Q��\�z5x���l��؂�Au���3�4��2�+��&vzԝ�Q�ח���y�e=:rlLަ=:h=
g�n5�Y���~k��{�����Ĺ��1ⱺ�l��-ug��0O�E�w�?3���1ߡ�t��~5�0:� �G���~��j��}��A�&z��?�4�������v�1�,�����ԫ	5L��ǸK�O�������2�^)�tI
R7�Խ �[í�S�/���*�.ߖ�5f��(L�.u��������Nj!g���{&�n��!MN�h=Z'����7��K�Y�Ǹ{߸[�����<9$b�,h�#��6f�Q��NUlK����F��H��LދD�ݴa$E@;j����.f�qk�XoH?F1��7{pG������J�RC����.NŨe�j�"�e�1՚G�����!���L8e�֜����ۢ�ݾ�B��Ă��f�m��C�~�ڻ���g0DL�u�ꮂ-�%�A&�Gu�3S�AB]��.��+VCϭN�����X�z�1��7q��赏_��0�[Vyd��u�=��$�ڌ�V&3?<dn��g�x�k��j��x̄@H&��m��7X 3�����q�{�z�	�Ek�z�RC,���K�GB�|Z��l���<3��93��F,�_e���n_я$�}�G��,�bW� �|�O���.��x��|_�����8PӨ��i�	�sW�߹Z��5�AyB�4 ZֻDpw��"�Rw���'DB�Q_�8�W�R�B=��^�l���B����9&o4�>n"�#�����a-ZmV8����ÚA<��j �x�Aw�4�V!�h��>�7^`Pn*�m��XL?
�[W�]�^��Ba����;d���E���p�g��.&w�Mfm�]�xo?��'���17][]�T-��ʥ='����� b��˳��t,#S���1C�P��f����G��q:8
"��#��� ��".!&lR" K��t�
�%���WR��|���QIa�Y{?� q�G�Rn>���@ê�T���ʳZ3Z.�u��(���!uvBI�!����`�omM�'�F�wċ� ��~rs��!��>Z?��s�R���SS�L���^[b!gރ�5�Y�k�	t���(�Pp�&�V,�]9�Wm�%j��H�Ȑ������)>q�,���"�d��Qw�'�uǦ���`���T7�.���1̳�N�
D�)etfÍg�����������m_�r�/F�6�|\�l��~MBR�RSW��TSj��m	��W*���e �7+e�?�S�1�ipoj	S��s�Z]�q)@~��wF_Ⱦ��)���pi(=�VȐ*�����-i=�[֌]���s�gg J�V�m[4���r�a���zF�����3��Lҕ*B������JDB�6�O�T��Ħc�E��E#y�tu�D��v��n�������J��wo���������SƠD�h����C>6����f[��Ju�����l6ٝVd�z�����M���Q�W�al՘x)g͑\��:�����3!�a7!5�
OM�'�x�.OF(�pW�OѪԋ���ZV�0�5��T�w��洋ksT�m
٬��#g�^�A������C�j��l��Ɵr�R�T�?�J��J�CH�sK��K�>?a��P�B�z	� c�n����ś7�{kE.�������lWD�=fB\-K����xà�M�ޕ$[W=�v�Z� ����ڇQ.�x\C_�)�*��9�O��V�,fƔ�^4�m1�Z��k��y�R���]>: ��9<=?KF;!ѽ��݁Z NU���q�<ު5�*~_���h���w!��ٽc������F��E���Q�6N�k*)����K�吇s�"�P�!
�Z�Pj���Nm^�0�w�`i�Ͽ������_�(?�z���0�#H����*�(�HRg��:�>
W�a'�f
">z.L�!�M��("5��*@�s
ʄ�T?q��t>q���MD-W��ө�Pa6���&���Z�a�V!�	᎜(�S�z�;���]��'ٗF&��Z_�����6G�]�!uTH�$�A�v��ߖ�CH�&{�t����q�:BR1�;ꮯ��� H�y���yŃ�'��q)�:=k�p?=}F�%�;/wm���S[��'ۘ�uU����"����F��֢b�{�_J'��f���7>惁�ʻ�H��[ڵZ�"�aU)����z&gF�o���)�*�B�d�+RK�˒��d̻��=��_�2�;ө2Z�w��ҲJ�{*U+>r
D�{B��CC��k@��S�N��| i��3�6p璛eA�ؓ:�l��+
Vܕ�-��y�Pa���!�< O�Z���
��PH�.Y}ݰH(����&ݯU��Ԣ��+U�|��g��G_�I��&c1z���W*-���6 �����~����[_�i��+�8IJ�R�c�y�"�őѠ����_����M!˵䰏S8h�|N��<,��%��}���Fj8	Y#;E	[��g��Lv�;d�_��vwҙH���Pl���6F���uZ�6Pj��R�/:-�j���/���ڇ����ҍ�k!Tm���X�/�&g�ϗ���US[óH��^!Bn@��\ݹ�0z�H��g���^T�ڳ?�&���j�ƍq��\A�(��n�������=ѯn�g'���������iW*��T�1�	O����InJ�_u'fM {���tkD�tb7�rOm�QC
;'��v<�a*���!�t���������Q��;A_ ��Ar+��4=�P����ܰ���h��V�/*z��pQ���yK�h7g�t��e�G�S�P�-���ꡄ?Y�%я�UD=X��nͪ��īָ�����V~ �V��}�l_�;d��,�L`�>/r�!&#s�:�?Z��Ȯ�k�j���l��Nب~]CVlӬ4��N��-$�uy�Z�s�<��<39�1�l�\I��j&PX���0�S�?:��-�"���O�YA�`|��3��%�U~��y]8��N�ppUiuv�O���X��bs�b���]���#�(R�X����3��6��?�;�<�y2-��;�U����&��q�ŭ�״�	u���H�o�![ ^����=P����C��M���6��/�#6��5���R6v��<Ɓ��� �2��sf�x�9߿m>6ӑ\�-^��p��}�)��n?��Z(z���@
C�K���צ�;��4(���8���%rk�����U���!y}{uOʦ��j��s�4+:J_���3�s@61�����3n�������+W>���|�ˡ��[�w��߼3�;�ŕk��{o�ti둄gjk�=�xv� <��䛓;՜���ޚI??dtV��ٖ��}�+�;����r�V^��i�W�X~E��"(��Pă��llp]�6����T;A̏S��k��q���l ����,��.6l�9�'s�qG�.jܽ�N	�wW�v7��\�c7bS���;��Zr8�[�dy�:@lv��ev{��� `����R �E[�qi}5�u��LA��pG�Ta�Dc�����}�����X��������/���y�7����"��n]�K�����Q<�ۘ�
�	e��1p���M��9�J�C"8K?(�(�5���?�%��j�$O�n!Hjl9�,���AP3�6 ��9��<\� �P�ˏE����H.!��r�Rf��J��0&����w&e^b:\[���\�nC�)B7�؊��!�
�ĉVm�h��zI.�H�r�kC&����E���]�=�{,!����V~W���NX��T����'[�֌͏<^�t�O_�<�u���Z��b�'���ܺs�w�ε+w�ҏG�()��UX؜:�-t�����Q��12~�8���O��j��W^h ��3��CؿRwP5o{צ��g?��GU�RAQ�	Q��5��?~$�����ϋ����ҽ��v�� f�]k�ثN$b���SJ뤖Փ�y���5�4_�;�)G�_qlto�ˑu q#?�����K2_Hnch�~�;d2!��L�`�L�Qg���B�C$�ޞgfYB:(ˁ/�}���Lq��O�������Y}���X����'N��1�����[�v�{�]q\���q����ֻ�V S��5P��W�L�z�Fnp3(�3?F��_�H@�t�#�h��l�.w8���Q����{��߬=��PO��q5<`}g�oH8;�EJ�*��: <M���"����q��9Z/�YZ�C:�G���S��Q��AH�ɐ�."��%�e��}W����8ft�6�|�%�b�-�np�e�U$"ɓ�I5 ��<H����3�@1x�+-�33��r�'�#>����~�������v�����{_}u�}�nY߂_�^�2�S�wW��	��,��[�+���'Պ�����~�08"�6��j����Ѩ�{ե�'�A�Q��ΐ"p�[�dil�
�dɟ�j�G��7���H�Y2��iY�-����M鋗ZS��i(k.�Za���8d:�Z�Y2GS�����(6�\KR�Z��E;��Y��O��g㭩{.�4R�YJ��1�q�p
E�V%���[����lf��d:6�޻���]����;���w���>�w���>�r�����B�E�3k��A�����;��tv��������-W?������+����w��������h�I��mk��Z<��lxvY�'��f&���_|ԢSN��2���v�H��R��e�Γz��KU8H3 ������瀖1��>q~s؆�Υ	�vC�{��ٷ�;7�3 �t |�HJ��^� +
�""=}-�>���t�ɓ�OƯ��\��ݼ�b����7���O�׮�Ps���uM�lU����Ө�Qyĝ�wS(<zt�����&3^Z1�tI�Yy~X�Tڨ2e�;<�cf��#����.�7\�2�'A���Y�~r�Q8xN?He��g����Z�
�>�t`k��a��D|���>T��t!����˷�b���ݐ���{P������"H`hf=|WDCT~kCUi�T��t�p�|��v>���-�T�g��+�ɗ~^�P�Cp�>��++��^����=�:�����n����ɍ���@x}8��2CK�����g=��V��fZ��@��`�C�y�k�}،�������;}� �_��������F�olM�g��'�cb:�Q�Z6��\�1�����^|������ )P(}/(*d�z�n{�5��f��2������K��Ϧ����h6�(چ�ِ��g\�5u����`�l,��l�c  �S�>��*V��jPx�c��~hD]���g���/�{���V�NMJ3��įe�7��H�I�FM�	�ݑ'��u5�ڧ��O�P�]�� F�d3om��!`�(����ᝪ�XJgYu����&���E��ƙ������BؿD�}7 z��P������]ǝP��*
��'�{K�d,y�|�o3 l��S�Q�JL���{��uS�W�q��]iW[���;e�nZ�+	�B��W�Kl���Zlcc����Nڜ�9I�釞~ˇ���������ޙ{������b`t���>�λ>�ʸ�q��G��Mͭ��Ui"���� ��ETh���\w��ǂŸ�#&���3� ���m��m�y`��V�l�_�l��H	�NP���=�ǐ�C��M��h�o[�+D��"�/ĕ� ���?��0���� �Tv��� b��B����!S�]�w�`��������!�c�H^K*�/ʿ]C�[$3��	�
+�k��
����, _H!��jG *�WߏFȫ��ݥ�L^#��V�S��x��>�3֘Q��ɪv[,\H���3�[������VlψR��	w��q�Yg�6��SL��`�F��܈�9�����ܜ�=7R!	A"�zY��NP!q9�*I�E6�����1���SE7Q���kc_!��D�S#5�tvǄ� @�-u��tN_-z��G����[�J�Hk~jPH�UMG7s�������M����^@�֧��]~��#�#@LOFF�L˴Ov���!=U�gbk�i���vH5�=�d�S����n�-P�u��@2:� �޿2#fP�w��^�����K�!i���'��F$O�sb����*� ]�$�#qݺ�n�\Tg��_�b�3W�B=�gmQK�5$<�έ~�8�i�U�����fuฆE!�M vZ��� !�$8��<V�I:�?��@�z}��	�G���WI+���9����
��lC�A-��ti*�Z3d_�F;!��V�&�>p��j3���z����i�X1�B�,����}PJ��a�/,��du �8(G�S�彳; (�#4(qX"t�����[���?���X%�4m�e �����I؀�RYKp�Q�7ڬ�����Yq�=��8��UU��s��ꊋ( ���5��J�x���1��i�,*A'���%�ټ��H�`��������y�;R�}׭�e*�zE�`q�۶
,��WR%��6~ 5dw����.�^^��k�J�Q�{�(�+)�A'�^�.N_(��·S��<���V���өf�!��nA���y>5�'-�t4K�5�k��7�ace{�.yWn?a+��P�V�?�Y���C�w���� F�hY���SSw��5g�j���a���]
�tS�Ă����a��{�5��ܟ��hl�Soo\!<�߹���H3��8�tѿ�NW/ŕ1\	��b�8e^�E�|8e`HMfp������O�̲���y�Jč�T$�6n������{���ʐ^6�vuw�Z匣4�8/�GM+��8�6�̰@�ha�'�ğ|��d2���:�����/F>��N;9aQ��f�����ۀ��\���ț��[6�����ކ�/�,�~�<���0{w�H��~�-�Z4hnUSS�N��^	�r֎�>�i�{�X��{o\��1�ۯ(Y������Ҵ���gD�SG��ȯ�7�
��c��}�`��dw�����/������G�l�YYl�����/�u�-�o��j~�P�*EpQ����*��W�: �V�q�i��5��d�yj�D�l��|K���R�����42�2�mN�$vC�~,f���b�"ZO�*)��4�U�X4�o$;���Z6u��F<(=x���s����ჯW�m?�}�}G�pW�z�il!I�P�; �G���f�]�%���e�`��by�SS���2�\*��G{�LD!W���Ξ[fltO<n{Ґ$�J���%D8Wy��q���)��|�;��T�]T��K^��l���$|٩-#c��T�&2�v���� )u��
Hާ�j���@�)Y�~(Lwe5J�^FHv`,�Up:<�X�[��b/��[v�����v^���������iT��!M���4�/��k�놊�E�/=�0H���� iycy��Í�ۆN�s�V^/oN�G�jY��S�w��\��x|IxF#�uO7I��8Za~U���g�e��,�{_�	�����L�]�ܬB���J	O�3�n���Jw�]7⢬ҍgD������ˣ<cI�gXٴv�3�����HxL�u6Z
mݔy�Y��H+ {a,6���Y)��W����TU�kWYk��s`,�`�o�"Kk�tl��N2u:$Pи3�z����;��^|����O'e��v�mhe�37�~~�>��mc�ػk�9y�[Uq���q���G�o��sO��܆r����<��-S� 闓^�	�`�amm����V�7�7��VR���uM�D�3���nŰ{;�F"ݑYYVp�ϊB8���kTR��>��g�t�_��c��n3Xf;l��>ٽ�CXJ5g��֣M>�B���]V+#�"Q���ݝ�2��8���N��$�rA��ܥ��	M��,J;����;)�s�qG���[c '��̄{��h���P�f�}mn��1���Ă��#��/-/�}�"X�? ��t@)卉m��������Vڸ�����[n�z���_0�Z�X�/v�=��`��o] pw��l����:'�s��u��Q�+�*��e��ˬPm���(A�,�:�����,��멙�K�^��X�.�vC���s�~��g��J�*3fg|�h�x�C���e8��o.e]wG����>v� ALq	�oW[]�*xSN���1[�g�>��0r�_� �p���.4�n!\?����k���!����CĲ��}�+�G��F	���aBl�Ѿ�m��h�m�~a�e�c|�맄K=�z���ײ����"v�P��o��ܑ��7r�������Uu@ܙ��do?�t6�\���_ےb��<����wY���m�0�T\w�}��2¬Ȟ_Kt}��Q%P�o�}=��i�M\�Gul>�z�7{qU�&E��v�<E�)Lm�]Ϲ���Ζh��ƛ���i�52��6%4�Nd�l�S>�������t�j�R���}��w۷W2��vny������7���K,�=,��7�M��|Ѧ�����/��܍4�Tz���4�i-�<^��h�J�S�K�76K�h���`������8�Ȑ����减+�8	�ma��[����Ja5k��sa�!�1�RhWGِb�w|�H���;m�!$�Fl�2n	��3���mAՏy�ӊ?��/�,�~#��;����p��2��N|�ce_�`w�k��<�\�8�&+n�hďn��DM������C������x��r�>�w���48�wVU�5�;+yw^�ӥ�Z���s���~��rg���	Q��f���2n��,3P����7N�����"��3��o95�\�k�PY��O4g�;,e~��J�l6���=S���H7U�D�'C �^����+��h���%��
����������p&���ӆE�5�{��frak�7:x�!�:�s���s�i�i�1G�w����	ԩN��r��0��|�#T��7�x��
����O�iJ��=��0V㭾�[p`qk�i�������(���c1��Z������n"�=��Hb��[Z'�Wk���ް��_44L^��h.>2���]���U�oDjU&Q)�	�W�T$��m�1�B�C��1�2q�X0�iDH���猴��$�)o��K���;�S�$� '��15x[*[�=L�hVg LL��y:k8Ƥ���ȳ�e9�ܥ��e���{_��j�~�t|y��'J�������Yo�c㫷Ci��MlQ����d%����횃�ў���|���/�ҩ���i���G���Gxq\�h�|����}d�Ȏd`��a���y5�5dS�';�y$�o�)&r��T�%�4�j�;��z�8jw%���%�e�(D�eG���Q�U����Y`���v4
�e�BѶhߊ�d_)2��鿤CT��O��M�f�*�SETU�*<�Z`�����th��6k����#v�m�Mw�����g*h�N��?n��\y�Ch���m����O�~�����K���!;kVb吣+]=���u;z���j×��
ں��nt(=��^�:f/G7O$����V��	��d�T�s:�Ѯ�ސl<J�� 0=ߔ��m��Pnq�w�e'1��� #��}��l�B�2� tpY�ˣ�������:b�?�iuO�Zi�Nc��ק��X���H�VK&��۬]�٪2g�;�R`0ë�Re\���	
_f�G��RSqښ�AQ:�ȴ�/)T@W�E����w9�3/���������-kE�8���eᗡ��#mc����X�ptz�����d,�A�H:�� Iu�v�촻��� ���b���|$���F�f)�H�i~`ѣf���#6L��{�ƈù�E*���6źQ�
�j��B��cL*��TI��n�LU�X�ho(�%ůsw�\�.�� �4��Y�b�Z�$\,�!�/ga��^XX��3�0p�2/�� w`��u��P�nl����{B
�%X�m8�M-�xp�Naw��ՠ�'%e�S��eg����ç�����pA'�w��������$�����8��m���F֘���F��o�,��N�`�p�Њ���;R����SK���!a��ӶԖ����m�T7V��)�}�*�'I'�q���p7	h+p��{LV�G�*	w��xT@.I�>OR3�-Fi��9�u7�%5����F���:�~Z�q`�
S�:I������.Df�&��{��&C���!&z��jKja�LXb�G��O��٣.My�,�?���u|�H�U�_n����\�X֗�W76	�ڻgX᷏��
<��Z�zĹ�K]�հ�M��4]���R�� ��C]4�9�j�e�'C�';�is^mX��*|ru�!��F{������fJ�e�=�KPҝ�����>Xs�[�7����y+�P}���ӣ3tb;c9<@�i�!��@�t7.�B��:iwH�}_�@�/��@4��y��*-eu��w��L{v���ф�җw�D�Wí<~�p�{�����W���W���]=�"�0�k<
͏��nxF���wmZ�G�+g����N�E��J���Qҧ
%ʸ�|Tfwtw�;��X�(����Հ�*pc '���؝�����^�;����#��6�Z玡�Ep��I;�r�x��>�3�u���pa����@λ�,S�n�j8�SP���kwC�rw]+�ƁI�8�d=�#t�
V��=�q�i��.��D�C���5>�{e��5mfgl���>���<����a����*b?��y�:�u��MC1�4ޟ���sS�%����ɩB�hϰ��>ms��w�)�ӻ��T��ю�2��� A�&�Q;꒱���ƍ?����Δt,�����bwf��dGPz��ĻҺJ��ҺE�p5Dl���&g�@0dj22v`���zw��>Q_X��Z������-��Un��tu��^�Ȫq �Zz>M��N	���Y$@�㪛{���k�H}K����[�ZB�f�:��1��
�Sb�
�r'3�m"�~֥��r{�� L�-��
��&���?��᧗�x�ba��P��fyFE�g<_�����Լ��O4�B�'z�g`rp,u�FI��ǭ �%h�w��7Vϕ�h�8=�*U�М��d�Y�]� �!������A���yѠ�M��vx{��~���K^��`g�y���&'~>�\*@~�&��tt�����19h�����ǃ��i_�_#δ&P��L����S�
�}��h�K��1V.�Y���X#I��ܧ����B�~��t3m�)���̆35	���3?���yn���Ǳr���k���.�j���v�O�����W�=$.�ۯ���#I>��Y���W�J�I��Kk �ݏ[=��Sh<� �*up0�������t}b�NLL$XH*�"����Tۺ�0K<����w߿�N�~gp��RB�v��6�^���O�t��Q-��W�qs��֐č^�M�n٦�?B	8q�<���"fN�L�\o���$�ҹ���X֒�A$���=�hJ�9��%ݲ�=-I����_.�[r$DL������2��Ck(�r�My��=M�<{�ʘ�M#\W��e�YG��
�{��+��B|�l)�|]��[u7�6F�UشB�(Q"P��]���rv�}7��M-X�}�=Ͷ���I��V9��"��|�f{��w���K�6�Fn�0®�K����	Ƚ�ـ�z�`�dx��/7^n�,�Ą�v�:?�����?Q�`��8�M�텽魱�B�P}�m:BK!��:�t��ˉ��;��K���E��AcN'�S6��M�ܙ����:g`v~�n��V�ܷ%�KfwS*!bC�x�5�t�����6�	���Nmvfo��R:6�7��G�n�r���+F	n�7bן�{��A뿁	/9�e� ������QMO�l�Wͯ�z^���xtN$za��8Ӗ9�,n�+�լڽ�_VҜ.��r����;���Ά�����˕�߿x��y���@�V��#��N�{Wh]#�~�~�>m�1?���Rv�vtq�[#CN4��٢Z��vuWbj1���� v�U
^�	*�:-���x������ِ�}m�.Ѵ�2#�07dߚB	����_k�t@j���m��~��7�^�C��b�h_�ٸ���I<ܜ���L �#n�?�P�t����]|!}ݻ(����y���%�(�XǗ����	8nZ@U
_.D2�e��� ey�[JX��)�۱Ff�Gvω��|n.���;$쑝'��O��&��/������G��ncE�����[ck��Y���J;��#�Pd|�i��Ub�&�V���b3����ԇ3.:�z����Q���%4֓N;��L�lL4]n��fE�g�X[���f�,�2ߜ�~��zڑv�J���.x�!�*b�)p�,Uh�]���{���6�FϢ�2\~V%�6�1�����rt
�Cl��t)�7��9���3��7��{���Sα��Ő��w��pgh)�@�:7��@s�����E$� LjG�s��&��ٍRVBpq��D$v�oNL�`gl��Í��D�;���q�k�M[ރ-CW���b��ߛZ+o�ko��ޘ1IZ4gH����? C��[�9]GI���B}�!�Cq`�8ɤ�x瑥78���=����W�=I{{�O�ݎ����xwcw1������eP0���76��$>�S6��ڗw��XV�����Qa���"]�̮�
�"\p��4�Ŀ����b���|�݁y��k���8ጶ��l����[Ҳ1�孕�Ի|"5H� 6���r�M�8m�6�$�J���k�ò��_�l�x�����ˆĨܰ�+ykR�����ʧ�3*x;�]�^ܭ�r9\|~�?H����C)v�`���oT��t�5v����mu�N[�{w-��$@ŭ��+�u�M�����|�v���������u���~ƕ/[��u��Ϫ3z����hk�V�N�]�榒�+��g��4�H����E���?	����#�Z��̲�����B�<�y1��Muu$�.�����Lfxf���Z�N
��ZlU��܈��$^Nv�S��%d+��]J��9�R�/]Vx�-�`%Iak��c���Y-:}k�y�RljFv⤬\U+�k��t�[s*�~��#2֜i�h����U*w|f �n޵8��B����6��G-W��k����G����V���;��#k@0E��D��֣���B��;�o�if|��%�ˮ���0ËqLK��(=��w:��������.c���g�]�4٭�<p�W��G��� �8����^dY��\��kf8HAh��<W�}�����/���+�U�ͽZ��$�v�2���QD��#��O�W�����.�d+��2Em|��*7�Ko���Uo�L�<�&ؐ8B/��5�2޼P/�����j1�����j4�&����P�|�1@OF�[����:L )����5��g'��|�]3��*r��+�Q�8���o�.�F�R+��??R9;���A�����֍�8=��պ��a������	f�+.+"i��1Z�M߬ڋY_P�+s:B������:�/w䙲 9�Lpaa��t�`KK�Z�_�����_�}��+ҩ�F�h�+��
R���3a��Z�D���d��v�1�Li�9:x�H�S]���\��	�5J�_v�H�m��B�A9�"�4�֖V�������� }k�ڑ��h�0}���	��D[--b�J5�]��1���H=���t� 8u��2*]�c�O�?�~��N��;���%D��P�/�?��VJZ����Q�6պ������?���&�d���SO 0}mOg|�OͮT��&:3^�ӥ1Ĺo,3!m���m����t�������q1R�ZY1:7D^�m�o�ĉ_}׉ulR�O���^�@ 7�#V�������X~�����?5�1���L8 kE�55-�ǚn˧������I�'R�#�L�D�y�6�1�� R��ٳ^B�OH�c�H��"z�\N���M`�:k�x���Ǹ�_�%����Z��`�[���<��T�O�����.Bs��~�e�Ǥ�p$���\��#��9_P��7�f܉��Z�Ѷ�D�u'�}2��-���nG�3#	xmmQ�=��|
1�B���/�)�G���.k������M*2K{s���['���v����j�L��i2��y�<���l�]UT	���������^�5����pC�Vw�*�	�p ��	@�Lx�6�_�<,��r|�L5�=�qo�y_I%��K�����E˯KkOu�Gĺ��~�����/�P������;;��7Z�0�$/K��D��;�X��>�;�����W�����/Z~m/� 	T�F}��@+�����/n�6�����ߟ��a��頼��1@;U���ޏ{{�?.�T�����2�_���ﾔEz6�� �WO^��m2�3O���V@z"�ޘqy����� ��=abj�������ݱ�Zf>�	fR�[���{E�St@�a!��{!��j����`�q���(��v���^�0W�c]{�am�9Xo{�u���ӒG�W�Y��x�֖��۪C��4G'�����I�p�i�ty�n�����uJ+hq� I%D��
��d����o���B(y�Ub �c?}�6��W7cr�^
�D0��n�L�RL�oMLG_�K*X����2��
ż�W|��}J�r٭��7�LD"��D"º���e:[2ޗJh�wI���Qv��c"�����Wo�]7��X��ݽ�M	��Y�'��&�-�^�%�Ȳ�6v&Jh�6���F���Q�%M[|�2(C^�Ē�1�f�IE�W��ӗhS�Vvw�:��=y���,�ն�s�8,k@QB��'�NGo����z��n}}0(��EեZ�?�G��K/ˆU+�<��ͩT�z��JPՃ�L�/�(rf��^V����f�
k�gu��sm-|��%@��R�f
lU���AÅ���)���ziX	8��� S#����D��b�Iu1��Zz��M�������v�)�l��y!�j��ԁ��DոR��핶���7�����s�wV�<B�KsOJCe���^(
 :5J�Ҭ���R��'��?IG���l�m���W����W�k�Sk^L���^U@�]�v�����̉~�7��;��nl*�p���R��l��s�-�RB��ȏP�&��zI��5�nTk��J��MQ9�����\bF�u5�����D�g\��-�&���p�CI����{
����u����Ž ܭ;�z`V�6{�L��T� ��$y]���;�M���?�6@������Kv���'��ɘ�Eׯ�ٓ�.$r��;_>�>��k#�ꇍ�/�7^��G��ܟ�:�#��J"zɆ;�Oǉ#�/Y�.��:J�b��l����ӧ[Y���Ѷ5)�rw�<��k3#b� *p�����͘�~#7��Ec�?uq]��1^r�AVd�6��l�^1Q�y���;�=�U'���Dm>�*�J�� P�ezۀ�3��*�`.55] �3�|��� 76����?�{]-1�7/ƭ�Lւ��`Uus��^l��5G�T��ɐ�y8$U"� ➀�>y5���_Y��%��}U�5'�^��I�3w��������R�Ii��"���F�wޭ�e[e��v榼A��I��N[C�)��d$��O���+M=�/IkEibw-���T/��5 �>�x?�"/&j���9�	I:����O��G���prxX6��C!�Uu�N~ޯ+G���o���1)���.�A�0�9ֳnVQf� ަ�U�-�.�e�9��J��<��v`	`�PiԌ�S�l�/�`�[ �Z���I����UўE��Qi�������ݴA��WA�D��u�JRQ�WM��\�+�I�=�A��i���O��N�[��Y����m��@$qpj���������H4���3��<��P>���KHv�-�: �
�?��ʮ�p�B2�J7�=i�:�؜4���g��J%Tjnnxh�?x{M'��J͓�ǽ]��qE���heڋ��H�O��������=,.esH�/�>�$]*��w4�Ee�>�n ����fp�2�2Ab�Tߴ�����`p@bn5ǆS���S��]� M�hkՇ�tR&�:c좮�2�A0txg��=7˓W������a�
^7?���t�&��%���a2�tu Wn�#O�K�>�]�� ��h�X?ܴ?�ݴ��~]��[�G_���y���<\��n��m��eǓ��qv�`7$��x�����N&SǵW�n�5� ��w1/�e�;�qsjJr�.��狫�l1,��X,iB�"���-AP�{O�ݪ_�n{R��ڪ����RJ�^��t��:���5�d�j���+3N	�"��,�P��T�;�-4��ld|���M��������<_+n�$�E�����#p�՜�s�~�����������̼����߷<h���,v��7��-���b⇆߿~�sE�;ѽ~��l#M�^��_���ޯaB�Fbpt)��W~
�G~S��=�I�/�G����l�y%3ڳ�)�����׫��ݽ�O%`��k����cȕRܬ��Wu��RceIIO�l�Bp_���ܜ�^��mym��Q��Z�@;�ǁSQf�I���sbZo��3Z'���w�u��F����ɤC�=�ʊ[��<�5��u��o�;��q��쎠]�[���;�}r���7�&w�eiyC���|}���P�s�+3� ��f�Q�)G�(ڟ�U���W�'k[��~r@���jNSbԈ�M��\�t`_��`��nYY�[O��	j��Xz6L$�9��0�/�Vo"��zj���J�"_!��e��S;N �&-�����T�sV-v75����wr�%�\�+n���4P�t�ያ��P����8�{�D�q-��B	���� �s�]���'��?Ʊ�%�wY���>��&+2�P�ӷ���4�е�f\��8�#���I��҇z{�Iv��rq(S�/��q}b,��J���| h��y��%��R�'Sd�����k���@��D,]�b���vj.w�qsB����U{�S�~�\ipI�6vg�n���[�'<��2�63 �v���7WVvn�=:��� �!��j���ŷ�'�1ϯ�XūC
�n*�u��3��B|SuU�8���{���|�J��/F3J���NG��$�{E�l��m���+Y3�(6��� CS�ݡ�i�\�']��if��`e�sR�u�~}+?�b �WU��7p�7�C4D��ݲ�C�a�
�I���H�m ��3���d�@�*�ܥ���mN@`�������'z���/����',?DM�Θ����=pmeyv7��eJ)���-޻�4R-��TY�g�;��c��2��1~��]K+D�Vu����=���'�7,M8�<.&u����u`�B�߹��˚P���1��k�~2��'�	�;�TH˛��B(Ih�Ƞޢ���=k$�BC?�CEl��t����^J���u�"�칪!ܥW��^�;��b��lKIދ@#��k ǻT;�v�~� Tw���}�q��E����g�o�^�.Bv	0���ow' +m����i!��+��=d��R%����.�d%��� �YQ+��%��v}UO��0w�P��NGTEoew�͌De�f�X;ߺ�C�а��DN:x	.��ITL�{ն��K����T[�⚾$Y+��� g*
�CE���+h�Qro��:��6��C�a���jܤ�S��T��堊Φ̼=G6;�eꌉv�A���ю�j�Kx3��j��\���TM��[�\����C�����M�9⠹�y+ܡ=�p�2nSm֝����Ib%t=n�)�QJRŸ\C��
��
�wWs ��5;b �yٽRv+ܒ��.ZG�S��m�m�g��;|�۫i��q�*����xo\����ɺ���s�ݺ���zL��GD��w�*M*�J���j���I��\wogȻ��N�鹜n�s��!���8�ڷ~�9��t�ϛ37^��x��u6��ѫӂ1O��]hͨ���cJ�&3
x]-�}o;�#�U�`Cb����ͻ��9G�޼y���]����o��ٕ�>��������7��1��cG�ٹ�Z�1��ـ���]@ݘt�RiC��xY�J�U�c�oה@��mt��p磧�X�ϊ �p�kg�}�c�D&e�����R;���en⋵#$ʀ�ϛ��G�ةh7�$��X'E��Y�ۥ�b-�^�"Q��I%s���M���:x��͡����oV;xA�
�)NK�\�>�VU�Y�X!���}���{{�n�]�[����e;��,*���b/|���!���Q�Ĺ�bT�\�f[�JUD=�^�+�]N ��I,P�����}8IpK�F�y�"�0p.�2�@iM�d�9��3��S��=>>����Q_�^V	 T�P�&�Dn���n��{�y��.�g�l����M3gU�����lh��|&��qȬ�>��D�EG,i���h����gѻ)�c�l�b(7k����lU�<�Y�ez|j�pg,eE{j�b�ǁ$!���j�>QSuLd��u�tQ�;��>�=�)��<��xF�Xb���t�b&Y���x��p��p�д�AP��JR;����]������.�q��`NL���l&/���17����Q��z�}��0ᯖ$6Hq#�y���kA�Č/l��Ý^��
 2���e��W虋�����aJv�6f��55+2��HLɡ�8-:~�~A�]?�2�kĊ�K~F�+��m��0Suo[\��2c9.�TBV�1��3��`���ڌ�c�t�Eo`�I��آ��]�{P��!�.FK�L��F�W�f(琝�\+q;�26��F��l��2��1�v��l����p��:�r���1�wu���T�:q�E���m*��ezԾŅ~r-{1���Yٝ��N%9��׳�����צYu��A[M�ݏ��x�ߍ��&0�ķ�и��V5B�z�]u�����E�X�A�J��ތ[��7��H¯݌�υ�L>'ܑ=������\57\�b�q���P �P���*!����.w�[�Z]��/z�~�ׂ��:GD�����E�B(5�Ĭ>���*��2�=#��
!\�M��`�v��g�o �+g��V�*�1��--�'=�����Q8	B��4��l�!.�bw�O�w�f\���_�� ֮N;$˙q^vG�ˊXt߷m�w������C/6�V2/�֣���^�gQ��ע=�k�1��5�6\rY�eR!']N��H�aC�0��8ΣB���(3���D͞�g'=&�e��d�q���E���;�Y�)-]������VI*�d	'����>8�[3��]\����x�Zn-3�qU����]_�8�R���yD�'E��?���;}x���aJ���J%�Q 0p:��u&eC�,;�{"�m�e����ΆhK]w�o�6_�w_u��6X%��Erl���LS0���Sf*^`�)5��u�0��;�~���t&v�.F�Ԡvًܱ��6,8?��q_�f���0�X�[��lO�Dq�w�;C�벨��]����w���v�����s�7���*ݫF�l�s��rt���6�!����}���/��6v�'o?�=�Զ�y�Zu�-�cw9��LH⬟K�����S������ћ	��pG��?�[������>kŰ�����ۣ�:y<�,�9ַ��vwiRl iz�>ǡ�N���O���[H2@y���{�����e5�5�%�GmLBC���ɋ��}{i�!;A2tu���˶$=��ȝK�}�3ݛR�^]ʛ�)`ʙ�]|���=^��nEvH����_^�]������� ��;qs��֥9fTT�`���L�A�cXqY��(1,;d�c
�i�<��XM؝�����5�@�7����c�����7�7_�D��ፙ�_(��ʌ|)���]�5z,��j�l�9����3)�)�v?�V1���΅k3�*�H�w��	&�����x'�wew�<���[�A�`R�`���Rf �F��S%��o� ��L���'��뒲�Ȣ�$9�SuD�C���W'���u-���'q�:J������#"�QP
w�9����]���ȢwRf��.T���������<���V�\~Wa]��"[5Sf|���*;:~�����S&'�
�2��`pG��~j^2�X�xVm�k+@>	�/��jU0����W���c�����uIxWvd�n��b��.��B�l�=�(�>z5:��*?��A���_������9�[I������Ĕ���mP�AP��'�p�Y��b�3*3�KQfNew��a	�+D,]��v�w��� j��#t��J�]Ԡ������(��r��s��+L��/�.��J��26�rA��@�;����;U�Y��R(w��`T�P[U+�U��Hn�7W{v�Obw�%��/^���uIE���~~g�#)㐱�Y�=����(�e-�R%fU�P2NL��/\9[����L�-�mRh���f�y�`"�~�Ǵ��Rf�s�A7���j��$�r�U�U��� w�[�W:�%{�ᦖ&������m댨>�gȼmj��HKO���j����zH�����-8�u���] }̚x��q��f�s�Y�����G��,��*�ʮ��p��)+S���� �@?�Ԣ�KE�.�(3I���5��h	
����woj=mR,���{
ip�/���V�.� �j!2&��L""�Z~[���nEof��\������������o�AXgbw��a�S������VЪ������,�4ƽ��	�\�ZՇ�Bu�g�a��WلΆwL�>�p*-b�[�Pu��sý���/ � ��=;��OV��]���W���: �K6�m�Y�i�\���T��2Э��M���0���ڢދ���ՆY��pǄ\��7����ճ½l�<^ۥ��vREi�h��;�����[y����_�[�w�ޛ�$�3��r_�y�b��g����/`5���z3��v�'��u��gd�U�׿��Xf���Ue�k~v˃�YH��@�+��f��;��g�n�j�ah����o��[���_�o|�r��-�}��7;���w�j~܁)7���
�̇�;��D���܏�i���<� ��A�W�w��y,�b��X�Ӓ�Nnn�����z,�b!�
:�A���n���ײt|Pv����{����p����{���~x{����&
 ����I�WL�; b#	��17r����n]w�ݺ�L�8Ƕ�oT������� mu�
: :�s�Wݱ�wD�(^ZsM4d2����Š����Z}����6�2�w�e_>��>2ba߬<x87��$�x�##�}d�Q�rc3��z4c�8�I����>�=\�yp{gc��#ظ7�\y�1�z��k��7_g[؎��AJl�[E��GR������x�ꆒ�q�[zi2vK��L��c��
v%5i���Sq�*儡��j��?K����ϟ�<x���d��v�6�3�Z\�L�f�9 t�ѳ�Y��P�m �؝=�����?x�|����o��>Xy���7�<����C*�U��x�:4d�S���2�bViL�h����Ӧ����VDX�u�y,�F;t(2>!�I{*޶��S�b��;�� ��'o~�f��_�y���{�����2�<�����S�6?Q���$���n���_� xf�,//�{�����+��=������+��WFl��!�\[r:�ر�:���	%�Kʌ��eqJN���(p��8"���ή��-I��	��FIR/9(9w��e-�.oak��Y/����7��޻}��	���<e�����)O'���^�G�$@n�gc���l�܌��=��	�wcwXY6`n`��{0�>�G+++���[�3a��#���x_0����o�;�Rnm���*�+?�*����^��I.�k��u�Ԉ��Z��y��m��cG*��>?P���Tkv4�v�[�9���Q�Xtv���o�c�����H����s�۷��
l��x^~��5G�����N�����r]O�%H7�!���ݺ��m�9���9ܙ��v����wv;Z�E�[53��w��馁Ɩ[-ь;�lsf/��ֱL�[���9l�@�����HoG�4mT�t&eƓj|�A���^cO��ޛ~}��ϗ�>��Ͽ~��P�;��m���^Nʹ�����}�lf{�ý��2k�H��P���ٹ~�,���w�{�yF���g�(X�;O�p��]���O����xAE������r>vg�_�YW#Eǭ���ҝ�N21�=� 	$d"���**8�=Ȩ#��u��z�A|��?��o!U�1ai���3&9�Xt��?��n�[�J	F��51÷߼�����֭ݽ[o����ݻ�v?�tnm�y��V����ꁍ:A���&n��CIR2�^��������B�뎃���F��`��3�Cز9(��SQ�tO�$�1�r��>�c��B���}C������"�4?j|�iH:���F�s!��Ё`���lnIw���b�=�l �awW�=�hgҏ=���\�CãzA#in����)U�JQЊ�՟��	ˋ%��T<3ns��w�y:��5�ݖ�T��0�o�����y��[�[Z_�N��Gu��oӺ$�s����9�"�=ci{I���!��bd�rc:]���F�C̚����D�O�ݬ��_���Oܝ�����Ywwo�z��u�;�y��[?��Pt�fC�Q]�#U�ݽ�# zwgǃ�>��cÙᅴ��4N!B`M�,Lq0��}2���Xq�(89L�§�}j*m��|q�ə���CDvq�.���ڳ�r�z��[�Š�]��-<�ww�ګ��k�q=W[�&kٸHL,E�=����ErJ��: �%͕d�>>��9�=	�9ĮJY��,D>��7��M��;�mԹ��|�s��"t�}	��ezw�;�lr%7B,�!�`-����iMB��>4m�.�pN'ԥ��Lg���I40����O���윟�vp�s�'���܊�3�Ie:���|s���a|`QE�(Zq)�"Y��H dΏSM�ݚ���<�Sk�D�/uf zƾ� ^�JC|l8��X��]u�f�����'����Vu�㒳��tgGM���'� hG&4���MHQ 3��ֆ�!��4��wBĄ	��J�O$o~�ӜB�����j�<Z&�h{�2�t֋���*�o�Q��w�>Ζ�W��U�OBρDb𚢠\�c5/j�@�*�yf�!�*b��˛�ʳ���f��p��� ��޸{{e�F�������T��N&��*�f�;38 s}֩�Dg���n�(
޹3���t���/�n�h&����I����pG2�yz=Z�0������C�����f����Uы��xl��-��O��fLw��L�@�(旅��g���(
&�¿��೥o�+X˿�j�����/��� ����w���u�ڮ���G��H�ٓ��� LG�����>�a�XJ��4WmeÄd�XFs�j7Ӆ�W�q����o}��h�*_�ܾ�\��a'4������lu��S�V�"8�{�%�;����Λ���B$@==mC� 0� �<�C8e� 2��`����S�1� B�C�B�&���ф��3�j��&���+�x��7x�c]E���+O����웥�X���k�өHz{G���ڸ,�^e$F��,D��>�Ƞ��@��������6�;���]�o�;����I��
ڱ^�6R���F�h���6T�H.LgF�$�-�/��6Uu�#�*�'���:�J��N��FH�$�X�ի!c����,-?��Fa:֢�	f.*������0�E����{ww���ELq'Q,�2�'��L�#3
����9�ND��m���=�wwt���X.�brR1����93��R����k�k&b�s�S�� @���(7v����h��9��S���Z�uOq�TK��GI'T�v�W��T��qg��(�=�wB�Ζ/V�v=�iv�ݝ�
 ������������f�͏`�DJ�������kN�n�qW�*��ie�閻ON���
i �Y6��-�}�s1k�3DX�IA1���T�8_���;�Cu��p��_ ��~Ơn(w��ﳥ��(�!�������w?�	: ;�,����h @/�D�<�=Ew�p4'�3E%����[!@�7ܝ��/+Kw����WH li5����T��Ƌ��Fԫ�sw���s��k���x�3�����WJ��2�����+�A�������Y���ݝ�,6��$Gо�꣜�^�]֧�/��ܻ��Q/w�s���w��{k�=� 7\��P�ſ��?������Zq�cJO��2ָl��Ϙ5�W�K�X�����k�! wս
 �p�aP�@�*R/w��a�֑��1��+z�#���d�B����3w��׽{��!ϔ��a@�`8�1���n7�${nk+Ϝ�-Ｓ a ��m#�����Ij����긻�r�o_4UO]��Ԁ=���[,=��pJ䢠>Wz�`"G��z��W�c�<�NĢM�z緽��|�Ν�w�����F��|�ѽ{�Mn��w7�F<�*p�:��3����ιN�[Ǎ�x��{�]�&�b،Χ�y��3�^�N��C�r����6���~��{�x�U�����뻿�}����n�u��{w�fZ#���N������� `�t=��\�Z�`[T��� A�)��0w����AK-GL(>�d?cw�g�7��$G���~uy�_��:n@�&C4�~,��"o�������o���}�Ν�8�s�{����[{{_"h�x�;�� �����Ί�w�p$��S],��V��h���a��-,+����碈���Q��7���Z�d�ѫ?`_}��W_}�uz����?`_>�Kן�f�z��K���~�0F��@��0 L=J!`�/�]׶�ߡ3����%$<:�Uku�s����M��c�	M����njt�<�����Tv.��F�J�rK�\j��b���ޙ��Ot��@���Ȯҡ�����V��Х�qݨ�c��TX�M��z �dK��:�4�in�+��D+d���p6 &�UL�sI���]��:{dAo�2���6 �~t�	 X�~|DG �tw8,��ќ��'n3(2>b�Ҽ��dԊM'�ɉ��� 9�#�==di�'9�w�n5��!����-���S�o�j 5�������e�s��\@6v��!������p-&0U�<������Y�����ɮ�r@rL����R[��|5�]�&C���@�þ��I�;w=RUnP��E:ĥ)^,_�p.����̀�	i�re*	'��%nu9ౙH.�䘜�@9[G�¼���R��7��H;�~��"�	\�·���Ҋ\��JlܘA�׬�Ar,�O�r�
��&�v��[�����j�&�B�����W�[�Cdy6c0�vs�g��� ��������u�:.M�L��0�(��츻�+�K�����cy��p�I�|��}_z�-J��g����D����^u@�ь[�A=�*R�|QУ�K��6@x'�U��.�w'�`m(��9ƽ�W���sw `K�̋�dZ#DK���ڱ�9�yt�C������3�2��|�1D�_�g��GkCS
׋�����i�:d��ݗ��6�|�q&��'��.�'�����#O�l&��%$���e׊���1]��q|Ʀ�|!���|Q��.��|-W�� �P����.�; �j�w�1J�ڤ�IAN�"v��n��)}t�f�Ns�4=%֨DN��%\�$�F�I]��2�lIڽ�]�4%b	\�@�K���7����}<̀>W`�]���&�Su������2������	ٲY
;�c,4ѥ	���1���	��,�d;����Cy�Stҙ|�po-\ �	��_��e���8Հ,��R��HI:Es���t�O��6SB�w��09�����4pA_x�����f�
f�I	`���dm���T�i���!���Bҩ?v[�d4Ey��UA=vw�1�C5���>��q�#�8[J�&m���6��F�\NEoBE*r�`F_@p��R
wL�&��KJ�=�]I�;��9�>��Yݽږ�@�g���Q��6V2
�bf���14�Yѣ)A(��E�څ�U��V���q�W�J0�3>�Y��`�0Ğ0V���O��k
w-7�9B�	�YL�����$���A��%�/e�Y7�8a�1!^���+'+�c��?j���L��� 8�����cx$�vԌ���h�z6<�^)$��"��tqwf��[�`/�'w��`��b2���݇:�����*����1�;����D̩��9��s�$&۵$�0v�28�.�(�צ�7��n�qoq���X����Q�qwcu&��^'�a[�1pe'�%�p�d!4�hY�ՠ�� vR0c�k7�a>Z�:�y�^�;ը��|��S�]4y����k�n<�[Y_���0i�釛\)�q����6Ci�#貛�4�%	!��-����?L� P���5�%	W%��\8<�]�L/=W
Xx(9��jȋu�N�R�V����>!�ݧ8 t	�X}��+��|'k�@�����n�Z�Cf^�T�5��]��\op#���e����XO�s����~=�Q|��}'�*@����h��b\�G0U^���T�H`:�|*I)�L��	��]HQ�Q��NB;�u=��*�;������j��H���܍�tPP�4��i��&���4�ܷAl�V�STwfB���)��-9����[t"�9�)cќvCqKǹ{�L��yG$>�Q�BL�Ɲ������QGw7��\FJ$ٝ���r��k��>��w�#�o�RRW����}�}�ø���-T����u�݃׈���6 ���F\�A����vw2�-�*����Gtbp��ɏ��s�N��W�7��v�H��X�ـ���.�&�N�4�/u���!��I}8��?��gf���rL8�����/�cґN�A����1͌!����OƝ���L����Ʌ��]�HŇ�uHJp���b*�����K'�BӜ���!/�H�6��ݏ:���,�E�t2�輕��+�Q��!�����쐷��cL!��j���;��N���d*vS����xP�a"���;�	h����u�ݫfR��d)��z>w�Zr���	10�;���6�r2fAtl��f�[�����g�-�����|�����������࿏��v�����TG��Z�����6n����\Tۃ�&pVW�_����AI�/[��om��έOwo}�}}yo�{��״=v'�L���~1�����dEk.x��f|�dyö�-/T�-B�"G0fM�{'ܭ��s��OK��>Z�}��[_ު��������E��?pw�k��}w����I�1�c1����p��|kߖ�:���ꈵ�º<0-r\"���P�t����0�,�@����//��ƗvS5Lȿ��tD��4��ʌ/�� S��z\���XR0QQ��_,��$ѡ̀�ZxUăx;�RZ���X�N���	A�,���,M�[oab��=�"F���y�f����n���D3V�w��]�[�psF�"l��k(�w��W��$�� Otܴ����4"�A:���p�X&�������˅5��0=���7vǘ⩼�9`a����)U����i^��Od�K�k���l�uf:
�˸�# �`Ɵj��y��k\B���&�f�,	Y��Op�����h8m��ؔ�je ��LT���:��z�%d��ϙ��cw=|kSG�ܵ�;&S��G,���l�9���}ol�(e8�g���|r<�&W=g���ψ����kp���0@� ����5[2�	ߜ֫,?��Q�FJm,���όZ8����+�I~XMR���Um�.��1 x���qwB�z�EɆ
���FT�;����!U2R�b��f�+�;����q����Or�Cۋ��w��r�+܁EMs.���,ٗ�ݜ�MnX��ҫ��˻���[S�T=�睪�pXx�9��r�d!8�@0$�`m��s�����B�W��7{���4�a��}�v��!����i�*��	��J*�zAB�3w.��î�B���A󵇜����z=��5�p�S&��`�QE�"��v�R'��c���O��"~1vݛ�b��NR��*��>���g�f��]��}�ј��E�� �ݩ��Ѷ����]������T���{ln<��i����L�xwr��N��W�d��XNΆG�ˀ�$��˞�߉�T��O{'[*I���c�N���>�i!ue����]������e-1
�߾F�M���Y����|�N�����C-��.�,�{V��&5��[� �����0B���;e.�.�I�.�9ոx���ܮ��S������-�B���ݯ1R
�"F�~����i1�/�E�"tχ/��n�,֓|H���$�;�m����D�f�m��y�X������?��F�����J
��� 
��yF$Y~hf��+cL�*Ģt������Ldj�9���C��;�r�XH� L���#��k��0�U�wÔ+~0�H��%���t�`�#��b!�3�����k��[d�����o�k�c�no:E2ݏk���ݩ���D~�8�@��tw�})�A>�UZC��;,w�T'�t'J��?�Ŗ�+����w��F��; t�ې�j6Q���4�V�gÎ�vI���6�"�����I�;"*�4�����.��Ơ&�=�M��u�c���ъ��|dbV����wP�k��N����G�z�L:2�[�B/A��8����慑au�
~�Q�֝���槝N{ݜJ)�OJ��buG�g�*�(�*��u'G~)�a׍[/��ԧ�X�������B��;��|���ź�"�﷛N-�=�tV��; ,� ���u���w֝����;�\X���h�, ��'nԳ�S�;%"�	��ӖC��HwD�O���`i���N��|��4qm
*�~e��E;�NA��J��N�HΗ����?S�u����PNwRDB$R��x��!��f�nm�oXwJD��_u�����G��9�N��}fL�3��"���XwJD�ml�'&#��֭! "���7hXwJD�,^h��(��օ��u�M�YwJT1 v�,��0q�Y�+��� ��R(Ȑ��g���~=N�0f�y�j�>k��P�"�����o���}m��ػZ3�:/X�"��^Wg8�ݖ�A���YΪ��,�P�FA��jT �F�CE:�a�a�a�a�a����  �0 �¿d<p-Y[ xZ�1            �9��f'�(���u�^@o���@o��.���m�hȦi� !�P�O�"Ģ "��?U���U�o�v���2;�i΢�|�¼� ����{�I�����j�Ҽb����0F6���y&V�{��>�b];�!�l�����������^�%j��q(e���O:̠{{~���X �l�S/kѥq )y��9�9��@�'�`�X����7(X��=2 |�|B,�����BA��]	41>˳�"e����WYy&gZ,��������}h�?uvS>�te�!���[�ky�4��E�󒧬�,Ƞ��ճӌ��3�������B(�tNF��r�OX��41���<�����W�l��T -���b���X�w^c��D���G���|[�_�`�G�y+��7�c���#�b+Q<=�?p�i{�BN��e�*��W ��8��4p����	"R��!�̾А&�|G؉*&���QJ����p�&���Kkщ0+X���&։aAqo(�*2�Q���s��aq����1�g��$U?��^�C��Ow_tՅ���F��^u�"�����՝�rA�]0�Q]��hܥ�L�~��W����ݒ�m����B�*�23�C��&�݂K����U��{��J����R_���<�jPw�ݽ^j��u��t;�B�z��B$퓸!�-3�=���H�����n�1��uܐ�=�{��~ ��/y�t�?�Ļ�#~~��
:r�C�mUͮ���)%)�Su���w�J�&���B$������f��oU۪{9Yԑ��q���y��ãPJ�f4����A�����g[+�hFݓ�����8��%��5�]ݑX-X��AÎ'���v�I�f���z�9���n�ut��X9n:�$� � � � � ~��  0�v�d{(      f                         �qf���q�    IEND�B`�
```
