# geojson

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/Leaflet/docs/examples/geojson/index.md`

## 示例

```md
---
layout: tutorial_v2
title: Using GeoJSON with Leaflet
---

<h2>Using GeoJSON with Leaflet</h2>

<p>GeoJSON is a very popular data format among many GIS technologies and services — it's simple, lightweight, straightforward, and Leaflet is quite good at handling it. In this example, you'll learn how to create and interact with map vectors created from <a href="https://tools.ietf.org/html/rfc7946">GeoJSON</a> objects.</p>

{% include frame.html url="example.html" %}

<h3>About GeoJSON</h3>

<p>According to <a href="https://tools.ietf.org/html/rfc7946">GeoJSON Specification (RFC 7946)</a>:</p>

<blockquote>GeoJSON is a format for encoding a variety of geographic data structures […]. A GeoJSON object may represent a region of space (a Geometry), a spatially bounded entity (a Feature), or a list of Features (a FeatureCollection). GeoJSON supports the following geometry types: Point, LineString, Polygon, MultiPoint, MultiLineString, MultiPolygon, and GeometryCollection. Features in GeoJSON contain a Geometry object and additional properties, and a FeatureCollection contains a list of Features.</blockquote>

<p>Leaflet supports all of the GeoJSON types above, but <a href="https://tools.ietf.org/html/rfc7946#section-3.2">Features</a> and <a href="https://tools.ietf.org/html/rfc7946#section-3.3">FeatureCollections</a> work best as they allow you to describe features with a set of properties. We can even use these properties to style our Leaflet vectors. Here's an example of a simple GeoJSON feature:</p>

<pre><code>const geojsonFeature = {
	"type": "Feature",
	"properties": {
		"name": "Coors Field",
		"amenity": "Baseball Stadium",
		"popupContent": "This is where the Rockies play!"
	},
	"geometry": {
		"type": "Point",
		"coordinates": [-104.99404, 39.75621]
	}
};
</code></pre>

<h3>The GeoJSON layer</h3>

<p>GeoJSON objects are added to the map through a <a href="/reference.html#geojson">GeoJSON layer</a>. To create it and add it to a map, we can use the following code:</p>

<pre><code>new GeoJSON(geojsonFeature).addTo(map);</code></pre>

<p>GeoJSON objects may also be passed as an array of valid GeoJSON objects.</p>

<pre><code>const myLines = [{
	"type": "LineString",
	"coordinates": [[-100, 40], [-105, 45], [-110, 55]]
}, {
	"type": "LineString",
	"coordinates": [[-105, 40], [-110, 45], [-115, 55]]
}];
</code></pre>

<p>Alternatively, we could create an empty GeoJSON layer and assign it to a variable so that we can add more features to it later.</p>

<pre><code>const myLayer = new GeoJSON().addTo(map);
myLayer.addData(geojsonFeature);
</code></pre>

<h3>Options</h3>

<h4>style</h4>

<p>The <code>style</code> option can be used to style features two different ways. First, we can pass a simple object that styles all paths (polylines and polygons) the same way:</p>

<pre><code>const myLines = [{
	"type": "LineString",
	"coordinates": [[-100, 40], [-105, 45], [-110, 55]]
}, {
	"type": "LineString",
	"coordinates": [[-105, 40], [-110, 45], [-115, 55]]
}];

const myStyle = {
	"color": "#ff7800",
	"weight": 5,
	"opacity": 0.65
};

new GeoJSON(myLines, {
	style: myStyle
}).addTo(map);</code></pre>

<p>Alternatively, we can pass a function that styles individual features based on their properties. In the example below we check the "party" property and style our polygons accordingly:</p>

<pre><code>const states = [{
	"type": "Feature",
	"properties": {"party": "Republican"},
	"geometry": {
		"type": "Polygon",
		"coordinates": [[
			[-104.05, 48.99],
			[-97.22,  48.98],
			[-96.58,  45.94],
			[-104.03, 45.94],
			[-104.05, 48.99]
		]]
	}
}, {
	"type": "Feature",
	"properties": {"party": "Democrat"},
	"geometry": {
		"type": "Polygon",
		"coordinates": [[
			[-109.05, 41.00],
			[-102.06, 40.99],
			[-102.03, 36.99],
			[-109.04, 36.99],
			[-109.05, 41.00]
		]]
	}
}];

new GeoJSON(states, {
	style(feature) {
		switch (feature.properties.party) {
			case 'Republican': return {color: "#ff0000"};
			case 'Democrat':   return {color: "#0000ff"};
		}
	}
}).addTo(map);</code></pre>

<h4>pointToLayer</h4>

<p>Points are handled differently than polylines and polygons. By default simple markers are drawn for GeoJSON Points. We can alter this by passing a <code>pointToLayer</code> function in a <a href="/reference.html#geojson">GeoJSON options</a> object when creating the GeoJSON layer. This function is passed a <a href="/reference.html#latlng">LatLng</a> and should return an instance of ILayer, in this case likely a <a href="/reference.html#marker">Marker</a> or <a href="/reference.html#circlemarker">CircleMarker</a>.</p>

<p>Here we're using the <code>pointToLayer</code> option to create a CircleMarker:</p>

<pre><code>const geojsonMarkerOptions = {
	radius: 8,
	fillColor: "#ff7800",
	color: "#000",
	weight: 1,
	opacity: 1,
	fillOpacity: 0.8
};

new GeoJSON(someGeojsonFeature, {
	pointToLayer(feature, latlng) {
		return new CircleMarker(latlng, geojsonMarkerOptions);
	}
}).addTo(map);</code></pre>

<p>We could also set the <code>style</code> property in this example &mdash; Leaflet is smart enough to apply styles to GeoJSON points if you create a vector layer like circle inside the <code>pointToLayer</code> function.</p>

<h4>onEachFeature</h4>

<p>The <code>onEachFeature</code> option is a function that gets called on each feature before adding it to a GeoJSON layer. A common reason to use this option is to attach a popup to features when they are clicked.</p>

<pre><code>function onEachFeature(feature, layer) {
	// does this feature have a property named popupContent?
	if (feature.properties &amp;&amp; feature.properties.popupContent) {
		layer.bindPopup(feature.properties.popupContent);
	}
}

const geojsonFeature = {
	"type": "Feature",
	"properties": {
		"name": "Coors Field",
		"amenity": "Baseball Stadium",
		"popupContent": "This is where the Rockies play!"
	},
	"geometry": {
		"type": "Point",
		"coordinates": [-104.99404, 39.75621]
	}
};

new GeoJSON(geojsonFeature, {
	onEachFeature: onEachFeature
}).addTo(map);</code></pre>

<p><strong>Security note.</strong> <code>bindPopup</code> renders its string argument as HTML. If your GeoJSON comes from untrusted sources (user uploads, third-party APIs, etc.), sanitize <code>popupContent</code> with a library like <a href="https://github.com/cure53/DOMPurify">DOMPurify</a>, or build a DOM element via <code>textContent</code> and bind that instead:</p>

<pre><code>const el = document.createElement('div');
el.textContent = feature.properties.popupContent;
layer.bindPopup(el);</code></pre>

<h4>filter</h4>

<p>The <code>filter</code> option can be used to control the visibility of GeoJSON features. To accomplish this we pass a function as the <code>filter</code> option. This function gets called for each feature in your GeoJSON layer, and gets passed the <code>feature</code> and the <code>layer</code>. You can then utilise the values in the feature's properties to control the visibility by returning <code>true</code> or <code>false</code>.</p>

<p>In the example below "Busch Field" will not be shown on the map.</p>

<pre><code>const someFeatures = [{
	"type": "Feature",
	"properties": {
		"name": "Coors Field",
		"show_on_map": true
	},
	"geometry": {
		"type": "Point",
		"coordinates": [-104.99404, 39.75621]
	}
}, {
	"type": "Feature",
	"properties": {
		"name": "Busch Field",
		"show_on_map": false
	},
	"geometry": {
		"type": "Point",
		"coordinates": [-104.98404, 39.74621]
	}
}];

new GeoJSON(someFeatures, {
	filter(feature, layer) {
		return feature.properties.show_on_map;
	}
}).addTo(map);</code></pre>

<p>View the <a href="example.html">example page</a> to see in detail what is possible with the GeoJSON layer.</p>
```

## baseball-marker.png

```text
�PNG

   IHDR       %   iu  �PLTE   DDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDD��>�*�����~��\�狻�q��x��o��u������䬱�p��z��t����|��]��w����������h��{��j��v��z��O�洬�Z��l��g��l����葖�C��D�좵�d��D��p��s��b��X��`���ߟ����闲�^�띖�B�����ͪ�Z��C��S����蹖�A��N����ߗ�C��Y��[��{��c�㫚�E�ߝ��l��F��w�⨩�e��T��j��G��S��M��v��Y�躓�?��F��X��E��[��H��Y��C�ޚ����L��g��J��R��P�������q��e��T��t�鼕�B��|��Z��G�ԓ�   tRNS 8&$
 ,4":02.*#"rz  �IDATx^��e��0��@�M�w�3�ef�Cfffff��}���R��=}5�OM�x,ˊ����F�K�,!�e������Xx��&�N�D6'���u�'k�-/���孑]�-/R"�Y� I㫑s�3�S2�X���\���9�߶lס5mN�����*�U�c�18���	���gGx�fF]3A_x��-ޅA�f���� >N}��������s��_�T�ۧ�ڙ{�U�|���"ػ��4�\�Op�X���������>��;#8˼Ό�j4��v̟.1_��M��=OD����]�~=&��M�&h(��̸~��&�˒W���b^�w���myi���`��~,���<^Zy�gfk�Z�9^क़fg�o.�ʆ��\�z�<�׆(��V�,oO�H#�*�{�����Ż�Ml&��v�sz�����4<00Le?�EG-E��ƨ���n������E)pݠ��\��RI�t�/hX���)�    IEND�B`�
```

## example.md

```md
---
layout: tutorial_frame
title: GeoJSON Example
---
<script src="sample-geojson.js" type="text/javascript"></script>

<script type="module">
	import {LeafletMap, TileLayer, Marker, Icon, GeoJSON, CircleMarker} from 'leaflet';

	const map = new LeafletMap('map').setView([39.74739, -105], 13);

	const tiles = new TileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
		maxZoom: 19,
		attribution: '&copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>'
	}).addTo(map);

	const baseballIcon = new Icon({
		iconUrl: 'baseball-marker.png',
		iconSize: [32, 37],
		iconAnchor: [16, 37],
		popupAnchor: [0, -28]
	});

	function onEachFeature(feature, layer) {
		let popupContent = `<p>I started out as a GeoJSON ${feature.geometry.type}, but now I'm a Leaflet vector!</p>`;

		if (feature.properties && feature.properties.popupContent) {
			popupContent += feature.properties.popupContent;
		}

		layer.bindPopup(popupContent);
	}

	/* global campus, bicycleRental, freeBus, coorsField */
	const bicycleRentalLayer = new GeoJSON([bicycleRental, campus], {

		style(feature) {
			return feature.properties && feature.properties.style;
		},

		onEachFeature,

		pointToLayer(feature, latlng) {
			return new CircleMarker(latlng, {
				radius: 8,
				fillColor: '#ff7800',
				color: '#000',
				weight: 1,
				opacity: 1,
				fillOpacity: 0.8
			});
		}
	}).addTo(map);

	const freeBusLayer = new GeoJSON(freeBus, {

		filter(feature, layer) {
			if (feature.properties) {
				// If the property "underConstruction" exists and is true, return false (don't render features under construction)
				return feature.properties.underConstruction !== undefined ? !feature.properties.underConstruction : true;
			}
			return false;
		},

		onEachFeature
	}).addTo(map);

	const coorsLayer = new GeoJSON(coorsField, {

		pointToLayer(feature, latlng) {
			return new Marker(latlng, {icon: baseballIcon});
		},

		onEachFeature
	}).addTo(map);
</script>
```

## sample-geojson.js

```js
const freeBus = {
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "geometry": {
                "type": "LineString",
                "coordinates": [
                    [-105.00341892242432, 39.75383843460583],
                    [-105.0008225440979, 39.751891803969535]
                ]
            },
            "properties": {
                "popupContent": "This is a free bus line that will take you across downtown.",
                "underConstruction": false
            },
            "id": 1
        },
        {
            "type": "Feature",
            "geometry": {
                "type": "LineString",
                "coordinates": [
                    [-105.0008225440979, 39.751891803969535],
                    [-104.99820470809937, 39.74979664004068]
                ]
            },
            "properties": {
                "popupContent": "This is a free bus line that will take you across downtown.",
                "underConstruction": true
            },
            "id": 2
        },
        {
            "type": "Feature",
            "geometry": {
                "type": "LineString",
                "coordinates": [
                    [-104.99820470809937, 39.74979664004068],
                    [-104.98689651489258, 39.741052354709055]
                ]
            },
            "properties": {
                "popupContent": "This is a free bus line that will take you across downtown.",
                "underConstruction": false
            },
            "id": 3
        }
    ]
};

const lightRailStop = {
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "properties": {
                "popupContent": "18th & California Light Rail Stop"
            },
            "geometry": {
                "type": "Point",
                "coordinates": [-104.98999178409576, 39.74683938093904]
            }
        },{
            "type": "Feature",
            "properties": {
                "popupContent": "20th & Welton Light Rail Stop"
            },
            "geometry": {
                "type": "Point",
                "coordinates": [-104.98689115047453, 39.747924136466565]
            }
        }
    ]
};

const bicycleRental = {
    "type": "FeatureCollection",
    "features": [
        {
            "geometry": {
                "type": "Point",
                "coordinates": [
                    -104.9998241,
                    39.7471494
                ]
            },
            "type": "Feature",
            "properties": {
                "popupContent": "This is a B-Cycle Station. Come pick up a bike and pay by the hour. What a deal!"
            },
            "id": 51
        },
        {
            "geometry": {
                "type": "Point",
                "coordinates": [
                    -104.9983545,
                    39.7502833
                ]
            },
            "type": "Feature",
            "properties": {
                "popupContent": "This is a B-Cycle Station. Come pick up a bike and pay by the hour. What a deal!"
            },
            "id": 52
        },
        {
            "geometry": {
                "type": "Point",
                "coordinates": [
                    -104.9963919,
                    39.7444271
                ]
            },
            "type": "Feature",
            "properties": {
                "popupContent": "This is a B-Cycle Station. Come pick up a bike and pay by the hour. What a deal!"
            },
            "id": 54
        },
        {
            "geometry": {
                "type": "Point",
                "coordinates": [
                    -104.9960754,
                    39.7498956
                ]
            },
            "type": "Feature",
            "properties": {
                "popupContent": "This is a B-Cycle Station. Come pick up a bike and pay by the hour. What a deal!"
            },
            "id": 55
        },
        {
            "geometry": {
                "type": "Point",
                "coordinates": [
                    -104.9933717,
                    39.7477264
                ]
            },
            "type": "Feature",
            "properties": {
                "popupContent": "This is a B-Cycle Station. Come pick up a bike and pay by the hour. What a deal!"
            },
            "id": 57
        },
        {
            "geometry": {
                "type": "Point",
                "coordinates": [
                    -104.9913392,
                    39.7432392
                ]
            },
            "type": "Feature",
            "properties": {
                "popupContent": "This is a B-Cycle Station. Come pick up a bike and pay by the hour. What a deal!"
            },
            "id": 58
        },
        {
            "geometry": {
                "type": "Point",
                "coordinates": [
                    -104.9788452,
                    39.6933755
                ]
            },
            "type": "Feature",
            "properties": {
                "popupContent": "This is a B-Cycle Station. Come pick up a bike and pay by the hour. What a deal!"
            },
            "id": 74
        }
    ]
};

const campus = {
    "type": "Feature",
    "properties": {
        "popupContent": "This is the Auraria West Campus",
        "style": {
            weight: 2,
            color: "#999",
            opacity: 1,
            fillColor: "#B0DE5C",
            fillOpacity: 0.8
        }
    },
    "geometry": {
        "type": "MultiPolygon",
        "coordinates": [
            [
                [
                    [-105.00432014465332, 39.74732195489861],
                    [-105.00715255737305, 39.74620006835170],
                    [-105.00921249389647, 39.74468219277038],
                    [-105.01067161560059, 39.74362625960105],
                    [-105.01195907592773, 39.74290029616054],
                    [-105.00989913940431, 39.74078835902781],
                    [-105.00758171081543, 39.74059036160317],
                    [-105.00346183776855, 39.74059036160317],
                    [-105.00097274780272, 39.74059036160317],
                    [-105.00062942504881, 39.74072235994946],
                    [-105.00020027160645, 39.74191033368865],
                    [-105.00071525573731, 39.74276830198601],
                    [-105.00097274780272, 39.74369225589818],
                    [-105.00097274780272, 39.74461619742136],
                    [-105.00123023986816, 39.74534214278395],
                    [-105.00183105468751, 39.74613407445653],
                    [-105.00432014465332, 39.74732195489861]
                ],[
                    [-105.00361204147337, 39.74354376414072],
                    [-105.00301122665405, 39.74278480127163],
                    [-105.00221729278564, 39.74316428375108],
                    [-105.00283956527711, 39.74390674342741],
                    [-105.00361204147337, 39.74354376414072]
                ]
            ],[
                [
                    [-105.00942707061768, 39.73989736613708],
                    [-105.00942707061768, 39.73910536278566],
                    [-105.00685214996338, 39.73923736397631],
                    [-105.00384807586671, 39.73910536278566],
                    [-105.00174522399902, 39.73903936209552],
                    [-105.00041484832764, 39.73910536278566],
                    [-105.00041484832764, 39.73979836621592],
                    [-105.00535011291504, 39.73986436617916],
                    [-105.00942707061768, 39.73989736613708]
                ]
            ]
        ]
    }
};

const coorsField = {
    "type": "Feature",
    "properties": {
        "popupContent": "Coors Field"
    },
    "geometry": {
        "type": "Point",
        "coordinates": [-104.99404191970824, 39.756213909328125]
    }
};
```

## thumbnail.png

```text
�PNG

   IHDR  �  �   �E�(  @PLTE>GK�V�;GJ9FI�W��V��W��V��V�<FJ�$3FG>FK?GK5FH1FF.EE7FH�"AGL�X��V�CGMFGN���,EDKGP?DL� HGO�U��"?BLWITQHR�U��MHQ?@LTHS�T��T�<JI�Mj\IV?>N_IW�T��S��R��R��)EC�Lh?;N�U�tJ_ZIU�R��Ou�Nn�Q}�Oy�Lg�S�qJ^�Ot�Le}Kb�T��P|�S��R��Ml�OwwJ`�S��#�Q�Li�$lI\�Kc:CG�OvnJ]zKa�Nq<EI�MmeJY:PH�%����S��Py;MI�Os�S��P{gJZ�&�No�KeOHQ����S��Q~���bIX7`C�Or�P{�(9TG5fB/;9XFiI[�Np1z<8[D4jA#�,�(=CK$�-.�8�8AF4>B,�8���2u>3q?%�/�S�6@D)�3.�:@6O*�4!�*3n?*�52;@'�1.8<!�*�Y��S�'�2&�/V^aJSVENQ���OX[-�7��ꉎ���咗�jK[������\cf���������#DA������emow}~qwy���krt���|��ahj������*49�U���������������U�;BH�A0�  ��IDATx����K[y�s~�]����l!���b�w�V�V!�QK��J��h+��̴�v:3����os����Q�u�} HH^�9���\-� 512Sݘ�@K��L�1#ŎA��m<{�����p"u�Q(�|�&�	���: �\�X(��kY��v�y�z�������p�k�u�ds�� '#�
>���
�H��u�9��r�l����G?l�o��:��=q΀$S衂%�q�n��^�˰��4
�=��X�����{o����6AN��C,jh��9�#:���ݸ�^~��+?�كo7�O��{���{�ˆr?�
�pj��X��&헰��_p2��3]!p�6_>��q��^�=���Q���'��pjW�z��`���g �b�eu�g�,
J��U�޽��
\����_�Ϗ���pjvyz�6��|�
 f#�ӎ.�Kƒ*\������^��BF�wB��/�� ���Z'M�Z�t��� @�{o��Ls��n��������O��o���<����]8�ߓ��2 �Dg��p4y׍H�F���Pq�(�VVۮ�"���Pu(l���������Trl� ���[�����3R�(� �6R�v��v�!��7�����#w�,��"�hM�C�%(��G̀L:�FaA¶�
��)̕K�@�<v:���Png��¥�<�e 	�2%�Gi�Q�2��kO�Iru̦�Y��%�d�lus+���c]�,g��J.�tCf�3��<��� c�J�$f\]�+��2\�,��p�$��'�׹
crݐ��$Z:cp�ԭ�ٕ�� �F����dFf����!wy��r\�����r�z�vKBL�p�j��ѿ�z^]���n�58O�Os+�7�u��L��I|z;W�y �H�����J�Q��R���D�]�r�x�ʳw f�}~b�ء��]ݻ*1�}M�A��#���`�1w��Q��d8T���Sp"XCu��~.�M�F�2+i�H�>�9܍�6;9��R*�җ0�#��q)`��*������Y��h݅3����I
 41Ǥ1JH���R�� @�e��r�L�2?�f�H�-��]2os ��T�E�\ɫl�#���� �����Q8/[��V^�n��.��j�s��l	Y�
$�gr�N��z�<�8@KK�z^�XOҀ���ɵU� v��8����Y�u(7�DM�B���pnԽ�+���7�� g��3W.��E��0��j�aE�I"�x�]{�cMQ��%V��j���x�l�Q�Rt 7z��(1�d�.��=y�/�dC����C�;gt�t2Η�	bM"�iӸS�*JMKa|�I)RZ�E�&�k��i7$���  ��s\����M8O/��5������b�������\C��p�NR�k�-���H\�-7�U�Mq����a�$��Қ��{�mA }��cC1�sts{��ϯ��V�"�O��g�1�1��^��i��٥�����$���1�
W2�&��j�Q�0���/���;(�3gwo��X#>���vTu3�%S�ݵ-�ˇٽV�� ��ss�K.Ò��c���$ ����.���JS�&�A�s����M1�>�ꯁOuA����W��U��:-��+�"E
΃]�8]�V幇��8x4����: �hc����[�n��",\Y� `R>�!F�4��7�Z�U�4-���߮+��R=�8�%��]�P ������#��w�>{�@Taኣa����%V��Լˤ~��� �e���3�O�#*��@�8@��8������߂ \}�隰IdZ�!��d�����R� *!:!��#�?n�����Pο'c���8�u�7�	 15�h�W�J!�9/�z{�(���@���ޒ�'��P@�zf�� aZ���/�L��� q�I;�f���q.�r�g1��Qp���pP�C��� )N)�b"��a(��a��M7o�(�Y�M5N�_�=������ Ȅ�(�K����}�A�㨻/���e��p<gZQ�)�7�n&(�x��P�P���i��g?��Q�y��秿�e�y���k �2Gv7"�.|
bQ��t�F�"}1v�:�\���ম6���@�)T��FD_8#R<���-��ڸ<�����I���*�-�(w�`u�+�m���rz��?�Z��'MA�|F�$���I�@�G7��$�ν���6�|��N�`{mOGm:^8��!֚`'���M<�Q8���w;��&B�\�g8�B�RS���j����]�W���/�^�[A��pS[�U.���������
~���-�a����\'�#�P��\v�"36X/��@8%2,q>Ku����E���l����� �W��5�y(W���s�QA�U�=KL��A8��!����R�ԍ�Z���V^���"*��gn�є�?�핋1ˌ�T��O��]8�GL��P�,7�¨[o����)n���KL45�	 u���UC f�;�j�o���OcU ��;��}����I�ЦiI�MI)��
�B	��C�()PF"+��4F�1Qu�ʿMzZT|$�����0��NO��=S:�T"C�>�����7o�r�ܿ����׳����>d�������Aw��Ӻ�kܯ�����;�ߴ���ӿ[�D�����x������5�7��W/���M"N�xB�'����_}��~1'�k:�!��Xm�M'�:Dg�(��&<�������?\�KMd1
�i$�y�K1<$�������vQH���0��O7u���B�Oh�=�ԥ�(C�b���'�LP��3�!0�V� WC�D�حd
�y�Jg��ĉY�)�_�q'�A�_�Eƻ����v1��W<�l�^��nv_����SM_KD�	��=�W�C��x3���e�xЁ��l@���iz�ؑ���	T�����7¯M.�z����A^�Us�9^z�Zy�K�jz��,GU1`Ȍz�i�L�|��SY����Dl� Z,I-3�r,}���#�W2�+Qp�����s��6�s՝��6G7��2� `��z���*� ���:I�m�Fh_f��O: p������E�ʇ�~ڂ@�,+Dm�hPS*;N ��B
�Lbԁ��L��};�}����M���i��s	D��	���j���[_��ߌ�v]�I:V2��Dcs��ռ�!�VO��h{x�fw��������B�?�����8��uƲͩ���1����[��%�ى+�h���N��*�4���x��0�ͩlHl�)"�+�#gs��X:�@`H�f%2����S�2�>)���oǧ�B�V���xj4�@L�Fm��f,d ����E�0��%�<%f[ ^�e1�8w��j� D���W
��f�y�X}w:�2�o��avT��L.�5j'����g��c�ɷ����f�λ�]
��Tv�� =i�8�o3��,�2�x�~��x��jG�2�y3
J�����E)�o����VQ�d��X�c.D�i���o�)1]q�P��<�[��w<xZ�gR�'9.�f�{S"_��s��Q���o�^�vqކ�P[q>������ ��o0j�\����{B+�y��f��@�N}R�
���{.gLf[��S߽�s�)�$G�!@;��V��i��,���h�Ǜ��A"ǌ�\0��W��o$y.յn-�(�n's�NyěW�(r��4J��Jwe�"Vzi�v���j@��L �(dUJ�æ���SVb&4L��	Ι�`r=��9:ll9$�?�&�4B� ��#�7��>L�p�>c�Ԍ�Y�X{k���g�3�����1�u ���oK�����T2�7��Y�U�+#fD����JBu�����0�\LW+^77%&fl ���䖺i#����=��k!Zrb�a�^�j�S��!��P�3]c�j[3.��;�mAay6O�¨�\���3u��X�A˃q(�:�b��qz��r�V) )r�`|�y{k�.��;<�X1�fF͍ӂ	ы�tq�8�~#�x��!�E���I}鵄��Ÿ�wb��@E��B���R�vT'`vR
�) �'�������r'��\a���1�8g�r�P �Tٱ����!�֭�x������@z6$�J���,5���=A��g��N\��̺\r>h/��ڸi.1Y#��q1�]$��ܻ��[ԶטX�o�3��{e���ϱ���D>x,�ۛ^G���q@�}��]�wZG�3ްMkQ�K����Bm�����TJ	��<�%���`�?C���u��<q�y�� �{1��	���q!���OL�.O�/P�ɠ?��ʕM������b9r��)�G�v���3�����ڗ���S ���8<�0p�U�1��#{[�o#ɝm)�<h��ߎ�Qό��\��V�s��I�cj ���,8ɢ��h|��D��2�8͹z#`n�Bq�����>��m�\���emwѩ)����u��\���_d�jtرC`3v�j��~� խ�ԡ������2�Q�2�����8��nɵ�Q�Z�)1�5IW�d����
�E�2Fg�6�\W��c	��R&j�~���y[Yڈ��ē��1J:��F���	����Z
�\�:��5&�4r�,����/7|��;-���ĉ�V��B4�R,D�W��A��sL�4����xB�e��j���=�����
%�8LSam��(�cX���o-a��w=xTZ�	&��;��S��4F�!�[' ��g&{Ș��_,�%`$s�\��5�V�y�?�|���_3����o7t��B..��Q�y|�W�u�/
�����=
�c"V砘�.���%��a�]F�0r��v��7�*�jk�Z[�L�����N�j���h�0�K��c�̔�e�ċR����2(�-d��`t�.�0��fWW[��,���=��q�2�������u�C6�yF��.���qZ��ʆ��7�H,�՟˲�$�!b����&��j���aU~�����7K�7���ƕ�'��mm�$�X�ӭ���l|4���jX..[�ȨC�Z�ݧ�&�(�Q�=D�l"O�!��dJ��[o�,���Mu���X%���Ί: i��x-�JP���A3��
�aLd4��h�Ll�A�ǂ~�X�o��I��V��7dlI��p�d_ ��!x���"���ڲz#�v;a��A&�3e��_�?�r�-]�u+�����&X-��;ފS����$ۧd���u�\m�	O+�d�b���@�zO)|��;�5T�������A�����C���Dޛ�(�[ �}�b/��|�؏�/Y�i���^6�9�׶�:��Pہ�+K��F�vB0`U�W�?)y��vhP����O�\�>{���tr��A@+H�Z��ޔrW�[��1�E�>3c��"rK�ş���ͳ�ׇ��0"Ԑ�ݢ �.�P�X���#GW�%��}�\6v�$8�<{�꼺6�b,%�	=��ԙ��y}��1n����z�Yz��9w:��W��A�Lް�G�#�,�i ���ȥ+qcwܳ
�2⃳��~J!C.]7��y{_F+s��H�d�|m����o6�����}E��3��+Ԝw��)�͑�Ac��ď�] �7��Z~#>�X�пl�)�����������RŇ��>�*q~�.C%���}c�%t]�>���l������,��9�QT#�ѽq-�8
wB�����^*��Em+� �It�!����[� ���a-o���-�Z.pd(�wm�cz�5!6B���ʄp�7|t3.s�^�)<�F�RЀ���5�pį��E�1�/����ay8�5c �졺����?���q>:h�!1ۆ�Al���Еͩ�AlJ9�l_�!%�{/�6Fws��9���׀�����]
����
����OS������vw�;��C-�/bd$;XȚ=��[�X= gQ.�M�<3�#�V{if�"�𿈱�~9�����_��[B�GC��d�>�8V���8|��A��$����E���[W��_��5I���dd4�YL�;����+i�?�N��f�@��y"I���ǝ~I(��}��+ͬH\����d�������\�-��T*���A�?c��ޙ��ufa�=�~u��uǖlɶ,۲��n�E K@
�E@ >�ω�!�XU��%j�δ�}�v����M�F�3��6��UY�ژ������<��x���c(M���L�ezl����_�	e;yf�D��)	�G#w�EbWŁ*eIՐ;�x{�ꊂ.A��s��"m0ٟ�t��=������R�۸���� �O���k$��t��D��+on��F���PƢ��B�k���t�6@a��#k;!�f\�jﺫ�F���׆�F :���zG�O�bߚ\�M�� �P��b�������k�צø��Uޘ��ЫF�Ӛfۂ�m�#)��8r����T֜�0�@ؚ�f�)�CJaHGf���F�e�d+z� �m��B�7#��Ϗ�E���qa'��#
������ؤ VB(���:�bT4�Z:�[��-�F��AZ����m �*2�&��y�+aZ#��A��Gz�N����f9���yH���s��(8��I�V���2��M?�~=i{7��8��RQh��D.���n�G�������ٲ�.����I� ]�TH�p�s�	wR�#�W�ի
j,������=5፼�J�O�2�5L�����]��1�m�z=��j�o7�c,Q�<Z��}��6��X�X���ϻ� &��aӚ�hVw';���"�^�ӱ�?�EW����]���<�rJ�=�RB­jL��\܉i�J�������_}ro�E�>��B�{6��J`�J�5
nI&:\Tg��Nֺ䁻��֚R/�H��EW`+�5t7~�!���?��w߼wGCD.����`w��`�h�k���R�c~�lrq����@1E^ �)kKb�1��͛l�0���R�� �K�_8�>�D�+���E����9?�S@�����{��ݯ���.A��a�]��ӄ�Hx���+���ضg�3�R�$�k
�t�`t\�3�a�sw�t��:M�M]p� l'�B���X 5bM	.�m� ����(ؓ�^���>�~������^
�F�G�P]qW��F����
�M��������m���8��R]X���N�K���ߒ�m��a68�%\̈h�o&���i,�èm۫���v�Y@���2�}��ƕ+����}�RH���FH��-wqg}l5�fjU{���Fp�ɾQj�D��*�zqpK�E�����V��d� ����_�$~ڗ]��z�W���3���9�qj���=l��Ov��Qc�3	"?d^�<�~�\岕�	^��.w%��j�GR)ێ��*��G���c+ɮ�B&k�^뉋
!#�����������ڶ#�Z�� X~��k��щk)綘��	TZ&;�Pp�lS��v�E���K�[���޽~�/�A/ų}���]���%Q}���:^�9�By!�5��J8�5Qv�q�E
!��H � N3�cN|���X���Q�k�t�(^~��F6{S����R.7?��P��G�1��Ks�����sI���oKޡ ���.��;���w�df�x�N�_td��Ch�B� ���d��!�}
�W��h�J���4+��-���o����3�ú�
�T��ȯ]0��֣O����K
38��5�"u�J1ۂ��a],��Pxy�gj�pD�y,��UIMr��BHG>��:�L�k��&���B��M���toSJVGj�VcÑL،R.�1j����&�u�޿�]��K���ߍ�$���͂�})�]UЫ�Fl`{V��y�һ��41n�[e/P�� |S1RG8c2O��͡#鲂��!�����#�I13ѳ��5lkEK8�Sy��\����n_�5[<]�5�J�ɡ-��㮈Y�jl���e��Ź�օ�� ��w6ҽ���1��~�U �B$Ǆ��5D&�RLt7o��G]J t���d��t�v�f�Ա��8��l0�������\E�A��(�/��tq&#���(��B$�sqT?�@�H�
�A�:I���Nl�KK��!�:��H����p����9Rw��
ГXc�2���J��n���
�����h'(t��Wp��ỿ}�HC��c�����TV�>�;����/ae��5Vηq�J��TE�e��M�;Y���}�RF}ќ�Z�\V�7Em��\��}�����
���0z|N�Q�f&6ú��N��`Cq��լ�����x���>U.շ��"��HFU��5�0�b�����_Z],�6:�so�"��h�qQ=�I����3B��'���v�������)�(^Ą� �A���@����������W6�����~���Wn����;�2�p�k�8pTџ�7<rO0���AT+�;@5�E�����ͤ�I�F��ܝ�o/[�#ǧ��8����	Q��'������B�ōr$L$�aЫE7I+��WO�+
��/��p8���:a1�|5�1���t�tTO0��	�:'�s�ډo'%��MMώ��nF��E�`;|kI���	(z?
z�77�O�~�ry:�U\�xŞԗ+>�y& ��������T�tee��u$��H������q���9���d�z܌�F�db�a��A����R#3:��/�z��s;KC�5����p�ƕ}y�7�!�tE�Z��X���X��B�:�7K� 0�����}�*�/�ud���=�@���OLt����iU<��{%�*GT�P��x|��㿾�~$���v��T�
�Ӻ26��a�99bd�9�l3ܟCA���ѝwo�:bt�#�~S$�!�:�8L�o{�����'*�ɡ�r��w>}��O�auI� Qڝ�,lD�}).n7,�(1\�=�^��J������Tr���fG�9��x���ϟ����a.:ƽ��f.�s(��]��W��;���#�6�t�a��U�A����������� �2 �b��cexh�V�%�A��k`�ne�d�^j�ʝ'w�T��p����v�%`��H%� |� �M��F>�	��1"�E.���P��LT��"ٜN�؉�K���X[���?�;`����j���k?pJ�L�T5y������+7�����e��| :E��JT���Z�۩@���(�z!e'*a��D،����׺���[P�*S���u`0�to�{�R�����i5�.��f�X@7;J/���G����c���Ф�3m ���Y[Bt�[9(���Q�J\�(�TF;�ߋ�c��J�׭�_ߊ5���KF����4emB0:L*;���a�����'j(V��u?֚�kv�^ĵ�������z��ٮu��� PV1��y�� }�߾A"���*'��Lz�+� U�/�����-n!�c
�<?>��}�ҕE3-k�v+��Ms�&�@th��щBt5�p�R���-����_���7���+�`'V�ˡv"1�R��	�-O����6�W���8�le���Q8X#��R1�`�������~��W#!ɒ�n�D�H�� ���Q�� �B�*���w�(�QC �e��Gߞ���\Co#�|���������[z� �[��ݰ�j^�s�͚��a0�)��������t���<A������^w@W-��֫�$�H#����FpE���c"c��SG�$�/�H�FB�+,v�ބ���~����~���o����/?�r��]UC��2ѭ�jԆ,c ,:�n�6B8�Ja�r+U"�&b=���>5$u"ظ�Q��������0��a�ZX-Μ�N�5
w�ֶ_"}y<	Q���N˛�GA�`�8�w���������0	�\�ˍ��?|��ۘ�\{��ͳJ�
��航�ۅ��&��f'��ų�&�*
�T<ϙ�M"([����7����&��`�>�f��z.ܺ��y @m8X���/���AQ-�_��3�	a�hf�d��9�'$$��D�C/}�͎�� �;W���ƕ3�~�nB����g��g7Qpj�?��M�)g @�~M� `�ߒ��,����p���{�>d@xZns���(���x-o1��(�6��B����u�1�S}ں��, �LP�B:t�{6�a
���έ�"�^0�{:#k)=������n^9{��6&�������?��^��O�/����R�l�Ľr�DH�F@2�/vz�P��!�T�+�(k�ɴ7�m�`�`��I9ڍ�G*� �3����OP#��;%=
�p�fT��=K���ٜ��3{��󾤮�d?�Y���hV,������� �IP��z��+���'�&3��M=Swm�Q�E�g�c�ٹl�55/1X��ɲI!^�u5�}[Ѝ��r�w�L0&�#�M��q0���%d�2�s�йӐp�����Ҷ����40ځ����/��o�1��H���A�s�_0Y8�+9�r�7�m㳛I�<���a���^9��_����_������s�D�N����P/9��Α�����n�������!����װ�7֕-ќw�8��{_���pt�Q�����) �p�s�D�lؼ�����W2{����|���g,���6?#����f���|�]����Y[���6���;_޽r󧿣�^� HH���d�Er��Vܛ�m �w:���O8������M���1�v3�����p(͔b*��*G��_t#���06ёB�|�z8��LJ�ԣ6��Ky�ɇ7�ܼ��Gw�����޸y����Q��[���M�#@��n�3Hw~ްX�l�;b�����ж�#kM0'��7�����v=�����]+Sh�1�ZQ�ӁN���H�]hQ��.1��ݝ��`�bi�.�!ګb����G^��_��Ѯ!��gW�|��[��o��͒��D��N�w��OF�/x�m�*p�6�Pޒl#�+��a�H��褉�9w�kPˉ��Q��Y�参����x;,k������T�HoC�aw ::ƻ��Ҫ��#_(��^��W<ǅ+7����6�e�v��o������?�˧
z]�x��^B����Ͱ�#�y)E��c�\d ���	��V�y2
���HI�{�:Jh�P2Ұ!�*$�������8��wXb3�5&��}�{s�S	�*ƩqɶIua�������^-�o�����?K����ԓ�w=ˉ�7���[	&��A���^rĀE�[���H�J|&�����\�hR�Z�$S��h7"��힞�$j(87�)�(��������R���8�3c��$��TBx �)˜\��S��F^>���'�������7n\��������-������^����)$s���\��1ǿ��"�!��f���]�ȝ:�F/z⪆���m1s�����0w�de!w��6�̌��m���	` ��:�i�eX{�n����k������%Ȫ�č�a���������൵pp��1��s����2��S3R:��C�ˀ�v4�Ba��x�f ��pNӟ���DbG{���{f�x��B*D�r��݀��+2���ܶ!:ü��F���t�8e�aV����1��>��SI���*oi���?��LA�����е��_��ؽ��łD^�����t����vO��BH/l�R�!`��|��&�K��8@,�,JG���
#Y�0ӛ�T3��>�)H=�$e��zg���������F��� @���W��ݑ���$¨F��g@m>{��+_��ת��u�Z��� ��HK8U"� �t��1�#BF8@QE8er�i�xuhT�Lo2d�</����&;�}��Z������(�]�������ۑ��2�
BVF��AF���{0�<��e�^Y� ��^�^]�rۙ).���NO�G�������_~t���gv�� ~�K�a_i��D�q
��\D{MD�g f�Ӂ�#�{����^�[����ij������F�w�J�3*����f��I��K�Z�oa$����O0�v-_Mj������u�}����Y#d4O���<�L�OKyj��M��b�����#Y���S�#}�63T�:���?2&)�N�^ۖ3gl�;3����W}����>b&'g�����rNE+&4�jWs%PY���p�(���0S��a>!),.��@b��B�w$jo.��w�\{�,u����;O�7�޿}�M8�_�����vP� @���K� �OY�#�l�B�p�V���J�4�\��TT���t6V�HqcK٩�{+A���8�TW�oPU�[��~?G�pn~�2a�0G1:g�*xl_YҚ�a/CQ�|k=��G7������?�����H�����������Z����[X���=�V�*��	����<H��O�h�_��PHp�Ō����L��n���4ޚ2���3� P�,H�GG�;?XRQk�fLض������+�?���g��2��|w��������X���ņzwWr�p�2� �su��Jd����3v���<F(�&/���\	=6�m���	o������T/���]�Vu5�?��
�L�<U4RC�0N �-�Z�����,4����5So��þ�����_���,}���/�<��27���g�e���Ȣ`�'!�
�1�D��p���=w��R.���N�
 l��I������<�|�]A�%0'�Ld�3%�Tea$�?Z��E#=ٽ�s�s6�}q"hO�~������"VOFA�6��^ƣ}u��͏?�s�)���|[�7QT�i����>��� �'6z��g�*���>R�ZN��R���E�6)���9�I'@0��刡�Fb-��V�҂�=�c,�<����+��e;jS��W���6���;����>�-0h��/����|����T�e���M4e�t�5��A�s�l�	J{�@$VbVE># 個P����x����k�NǢe@m~�8�����ɱ�c'�71�F2�U�I�RBҡҲ! �(�6wF��:B�@��E�e������;��GOy����W���wo��PWOa�Eσ�W'��
&�{�J�ݕ����OR⎄W����Y�4�9$���#l�j����\����V�Մ������f4�� �x�ܱ1����`^>;��J����7��u�����70uGH%���`�Y=)�'Nu?�F'�/V�@����%R5���|�^�KK]�g���灆1��6D8�D�̀����z���Ӝ�gCX[��Y6UK����@�e�OCz�i�:}�7�FZ�}��~���j:��e��`ܵb��U�&������=m �������τ�ۂ�ׂ9P��g��.�����ӕ�������h���{ xoR'�EJ���8<��vP��#G�ŭFA�5]P������p��쿾�Wj�d�8��A�mt��h՟�q��!T!�)�*��)k������b�@Dm'��	�R`41�Nm	���*L��U�ȟɑ��*�;PХh#��P��v�����p��b�v
J��ä�� ٞU�ˀ����Ir [:��Ĳ�
��H�8�X�3ᄔ�]m��)q<O�q�gp��gj���B(�������>�~���Yo���7�Ck='��N<��y���ϴ�V�g:f2Z��e��FFQ-R `v�i?�,ӭT��t� ��l������f�,gl%e���L'�B��᫠ų��ՅAq���&'�W�S�Y���ޗ���n��
��H2>�7�q��}u[T����!���G��yw���]�i�W�L����ju8�T]{�qX�����jEe�z{��L��*�G�z:��SG&b�R/��L��f��	n&�WѣO�E0ѭs){0#yo�R������s�/D����(<���Ĉe� U���v*7?ߵG�v���'�9�	�[��YU�%JOW�Hj[�Bಗc�(��o�,�����Hܱay�sm�����r/ǩ�l��3�f�HL�Âu��3S����E�<��\T(c�1�3�A�8�	���[j������C��IYxfb�w*c�\��&;)���4�E�	��e���:�X�����@Wu��0�x��s1ڥ#���]��ep�⪁^-�~jzd ��۴t��7F:���AG�e�M�-q��CG�fpx�ɇoܚ�&������&(��bE9����;��9d2ԟ�.nG%_u=��Ύm��Rد��F �F����_�י{�Þ����T�X��Rٱ]r�����H�,e[RA/'�.������ڄ�YK�\�=Ԭ��a���5�1��H�;�	�w�]I.햢�M�����HF�R��ь��+~��C��/��	���k��W?�M�z�FK���p�zQAp�����=#�TAu��j�'����?Bi�ɋ#G����?�!s�E�Ģ��%�k���8������9*�e� l'$����(۶?s(�����}��{�b�N��\TG�M��`�t��&atmqX5��1<;�U	[狳�l�����̹A3� ]����L,�2/}2{K���xq��; ��i�ܖN 0ֹ1�M�@�3(YgLC�dBB��;Mq�$P;z>�J�m�.5�W'��|��4p:�D�i��f"�V��eg8Ř��(8������Y��@W"��A�V�>�Xlc�y�܃����7��`_�cATOp��6\0k��e���.#�a�g������������ׂ��(ɕ6jSM]�*3 N0��ֺ������;b�R�Cd�Ct}�瓕�x#zk�Cz�@u%��W�s�$Y�2��2���0U���fB[|��|(��>���]�
	��Yg�@�/0:gV���bGF��>)9P����������`��9.9�O� cyF��i��=�Ps��(�.[��q�6RF�1(�mK	�-���bw(�6�.��k9��Pr���˹�ڮ�!E��c������u�Jbކo�4���#��fd[�ߟ	��ic��Xqu���� H�L�h��WƶF�1IYqw�����4�u��.7�5��<��P�+���WOA0t�"��K�֜W�.��_�'�7���k'7s��h�F�s�X�\&��L)�LEl�M��H3		���٥�
�'?�ڐ>%�9d6O���6껳�RM�X ;c��s��9�����
�Anm��^�km�a���Ma�\���5e�κ���]�p�YXO��2FHC����;�����H�c�9v<�^:^zG�_#f���Q���1�B�y�̆qUA�M���I	w�u$��:�`�@5�5jr�4�#����՜��Ew0B5�?t���}����S��]���񊖲�w�#��o �l36��>?M�57��S؞�&��Kܫ��<n�՚��g�{�饙�������-wW]�j�"�j8��>���X�rdm2��X5I߬x�{F83��%��@B��C�w��,�v����?X��
f�,W5��P~�3dG����3{&��7|;��X��#��w���'_����0���ʞ]�t�ˁء�i�qe��M��8ܷ��h'��B~_� �����c�1&sM���`���
[���|�|�x�<�y%@����������O_^�+��
:���v�|T�%��KU�%��,��m1�[�K��?!�:G�=��$9[|�����V�p��w��ő��\�z�)qzJ��U����3���]z�[����ꊺAiY1	Ұ�La0�ε�bH���dȈĆƁ��\L�b5�YWR�h�ȡ��x�`�[}5�%�iN�_N��DL��n-,���G��I���8������Bq����p}��)�H;	�F9ݮ<����Y뛳�k��h7�$w�sC1�D6(?�/����z�q��p��?�=`t�����>R�a�Lں�0~޳ޫ�]�{�[�%�B�2�@6��da� ���S��(ҏU�Jm5�6M&�t�Y�Qg�׆{m�$�iY3�}I�#��7��9�y�g2��z�$0�@gr�ŝ[��~j���U����]��2�3�@X���c��[�^?��*:�[lW$���<���S'���c�n*ź��j9���3NrƲ���� �J��T,�@����(?=L�=t�yzZ3���-�X��yq��`�(��`�R&�\�@q"m��b����P.L�] �W��90aQ8���P��P�i��bJod�;�!O�#���+׾�b�ѹ��d,.�FN�f�~���WO^�����C�٭*R!	���i���'�a�E�3+�Z5ƅ(dw���ꊋ(e��m�=1k2"�~46���X���� =!k���񨮣~S�Z&�,��������_� ��G� ?��Ͼ��{.
0X���l1�}�_C�Y�ػ��}��7�Y�z"	h�b�Ys6�pt��}C���a �h�j��g���nߍi����D�94�%F���ODjR��C/�����S���z|jf���L���C:�����q�ot���w��X��)9������Q���`)q�+�(�E�-G�*�����l`�*��������A�r;=���k�\�8�$�J��S�au��_�O�>%[��2Rr[B,N�Hυ����X�4�w�+&o��!�O�M��"�8d���ĲY�1:F�Q�s1\�r{9�ʇ�B�؛2o��(��ZvS ��J_�Ȭn�w�W8lFN)�ۏg�DN �"'jf�� �,
lMND�fEFF`Ub��.u8-�1��xlN����@*�G�B���r�;Y&�ŋ7ЭFYۦ`?,
M�",�25�س *z��gϿ���{���1F)/���yթ�\G��Bb ��^.�7��B:�wߢ�1��@6�m���6UO�sH{����1QΜՋ1�{���L�D%�n1Q���ܓkM�k�A`�������k~5��ŷ/~��c�N\�p��bm7áls�M_�q�`�1�$D,S�ay|�"|L�ٽ��B�Λ\&Z�-�!�0p. ��(@��y΅��I��'�֚�\�����$)�f�Aj�QiE���qEzd��4�ޒ�����?��YX���,�S��''��-1.F���Q�s&K��
�ӭJ}�
�bt�(�F�F�c�F�$`�-տ;���8@G%������S�vN�+&������K�vRv� '����M�����Z�*��x���\���t��c�p��D����3n$������x>tCF6��w&{� 4<ٙ��ݕ�����SVŵS�}B=kvI� �+��aJ+}����u�#=�9k:DdK��%�qAC㵳�������<�܏��-������j����	�[�,t��98�J�-��Ġ�#s�3i��6 ����+.�z���ӂ�*����s[���9�	��]���R��(�ɘ�^?[ă2�޽�ki|M�?{�v~��=t&���*�ZL��A�	1�ıe�L z�d)έ��8��Oe�B����X�%GG(	*w+ŠN�L�U���֊։���F�pb�DW�7Š?��j[B�	�q��"���Y��r��l���vcnҮ����y�������82i����_���t����HCn|��,+�4&�!�� �uG��r���t���CڶH�c9�7��ӓ�Fٔ󌌫r��� �S�nI� �z�1�%D��Y'�%��"g��zҥΎ�.�q6�z��~��O�W@��T$5T�nVS�m��߃�����Dg�-�~�B�A��[���bT%���W�����	vۚE��1»�
��zƂc�T/� �����t��@ɥ���5�K-�{��d�T�����=ɑ�i}M�u�t\{��?}��ޯ������[VX�+z�04�{�[@�o�h|c ����-�	�/�xN�z���#�,{�󾄁���%B�M�o7�E�FĶ츓��h]8�|��U�1K~$G��@��t��F�{DAAJ��F!΀�u�}�kM͙ȿ��fXC^\���S1���n��7�G�<����',�E�RvHRE�rʛ5�b� ���l�n�̀��.&�ɮL��y�����j�.b	]x��b�۬��Í���aY"���J0������c=!�����S�1Dn�p��6�}9|�4H��YY��R��n�$B ��0���tȒ�6�Sv�����^O��=�&r�3�"���X���@)g��l� cb�I	x���U���L~�,{����Z	�Ǣ 	�n��M�`o@�>&���+��y�>�<������Z�ó��ZHp���j�9ƘMiTN'Mt�\��C��.3<>�[h�?z�#c��i��zؖ�o�����m�=�>��ɀ�n��N����� �ȳ�ݔ~	���d<�\���ތ����Ԏ�����mQ�(Ӡy�8Ćˇyp�"������ϧ(�����A��N֓#�7�$�Z�Y��񱥗���3K�H<R�ڽ����[R�����[_zP�"Б:ٕ�gy�``�eM�I��#s �����,�}�Id�h�����ǀ��x0�5?������7�bx}S	�S�)��0VTNvA$���d11����k�9"TOזx~�5L�J��a�Y��fk��.���M{'��Yg��� e�)��w��5&m�^S��Ʋ��;yhX�4�Lj���i��Ô~�]�`ѐHg%1�;�7
ќv$u��$��=@��Lʁ��wCH���c�����j;����)t���ڲ��|3B����M+����/�l��j̲8c��F���W
������eN�V���5�k��g���<�"�X�������L�/�.3)���"��~��Ü�ڬ��@�\�b0�-e!I�ݚp�<p�Dη�G3v�GY��N�M�Ub�-K�5�KEi&�sM̢�l��!�>+�)�>��Ё�̜$�6em��$5�p[{o��`ҋ���1خ����\���;~sc����:zgǒ�WWpUȌ��z�e��($�&�&.�c@v�q�zHU8�/�0�׼(����`tlY6X��2Yu^�L�C�	+o�K��o���ܲ���y�su���b�� NĶ�|���:^t��d$��S
3WTj�ϙI���.�ł�������֬𬊐g�h�����ŀ��v���ˡ'z��ri���;�f��ܗ��.������Z��W���f�j�qb���PތYC���llN�S�Y��gPJ���ǰ+�9�1gx�h�C��NU�(�1���0�U �������|�ro�)��E���;J�-N6 ���[�d��mّu��pG�"D�tȃ�>�T����t�����?]���R�!����Yjc�f��H&�c*���y0�\����LILl�/�hTby�{��>�E�Ft=�[od�a_����I�-8�i� ;�EeԱ���܂Ќ���I��A�`��ݘ��0�ǑU��8�gW���v��YW8\�+���4�����K��#�wbp�}����4�ɇԤ'�������]XuM��ra��l�Ldy78[�:�Nl����΁T�ɕU�<�sZ@άx���|x6��BԂ�5��,�F�Gd'tk��.&tem���s�0ꕽ�)	�t0�ȃ��]XW�p���������'�b��[V��ײ2�>i���(�G;���.U�ʗ�8]1����8�;��Vb� x}����R�`q�TD��]89]\_]�$�p��D1l(���ԩ����F���)F!K��z�6�x[�lț6�Ĺ��l�E����n�4�U�{d��1rq����DwT�N�褁�r�)`�DYPJ�t����^sϹ�$$�DŘ��fh*a��8�z��51o�Po$��7�l<����LTGg:���&�q�9�#�d�1�b}ئ��+\t����N g0�tD-��$�j|]kf�s�}?��
SQI�E��/gXʎ�X*(�^Rѷ>TX�>��0�ի�cҘH`��@J����N�Fo�$�ٱ���&���Eʲ��,*��5xY�g�?u4z�0:Yp��SRSdN��!�>��u�8�Y1qu[wrt�������%�����g�t���z�v�ɋ��ݖ�E��M�Ŀlӥȍ��ù�,�8kȮ�F4�;�d�+S!1:��wIG��Ʃ�M1��2�$�-+[��y6�O�`?�Kn/3Yt��*z�<{VF���N**���k��3&��sY�r������i���Ŀ�ab�&��UP�c{�QZ҈#됤T�NkI���柳ig�y$
0�u$�jX��z�At�a,
V���՛���ٻ���*��8ΰ,���	��B%(\a6J֣��V�;]X7T<��
�'���M|��h�j��׌+�mہ-y��oә��%
0$��
���ry瞷yf-�2�a=�kZ�O��r��*�`oXuW�e�?�֏�r���ꎿ	f���
9[�!�T,yet�`�4F<����Y����t�FTwc4`��_K��Ԝ�#�`O�x.$A���s�pت\}��ag��.ԏTt5�|&�����`ͦ�,pe��.-�)�T�_/�-���}L��9��g��ʁb~{NG!*
��k��{]�C�wc�Rk�2�EGGt}:�ӻZR��*��D*��:���̬����z��T �U�i�O��B��b�����М��b�#�b��`����Ú�p��x	�H��g���e���߻]{�f�E$A��0���t���O��pX��9Q'Y�Bj�o��C��F���P��T@��F�٠��ڜ�}��(�����B)�DD���rZ�p�Z�_������>G7�;�ށ��d� v�����aU�E�UC��H�Ȃ � �G���߅-���;�M����t6�Yl�X4�f�|�Z�� �{�S�`��0\��O��y�󻯞}�nz��@�g���d�U��ǵ����1�@K����R�BtBN�2��M<�!q���Q��cH��?fY�1;��O�2��^�Q�K��٫�O�Q�q)q�?���jm���u����naө��_�]��H���-уF�k��kzRp��K��Bx��I�=VZ�G����5IN��b�����r����&�(��w���8��]���s����:���دC��Rp\92m��s��p�r�&F�ts�1�	:
x���ѓ+B��e���5�m�&0V�pX����u���I�G+����3�>EQH�XzV==���H�R�:�����.�ُ���	�}����cZ���ѽ���f�v��a��!]��ֽ&��{H.{=o���*{ӌ��!1:U+��Yl�xn}�fZ�6�N�L��ix�cZ>*n����_��5��R��W������7�h歜W�L��	�a�N�t�pXoF��i	���jF���G��D���"G�Ơ�ѼlN�M�S`}��hH��������q"5��L8���^���C�������ﾻ}cWwW8�[<��j�h��	��؛�W88ɥ�������O���	&�\�.�̋����ɇ@-��%θh2�p�I\H���\�p��<n���o=��ys��X8|�%���6�fc�$�>/:�1CE��&q�@ +�R�m���1@|�&�?R7_l���V����N�	������� ����� �������[/���F˼�N@:(��Z���4W��G'��m�[� l�@ݑ�z�
��8L�@�wk��`��ml];���	��)����ķ�n�v?�,���­�'��s����L0	X��j�9*D�@'Ps6�Vi�!B#H�neLǖ��s�ȯ�᳊����	,.�|�ڪ�"�4�.�@@�÷O|����Ol��ir!sQ��7s�����u2�W�4}k��dڂغ���}�?����v�ːu*�ISA�>���ۂ�f�{����ч6�����I�˩	y�ʿ�Yi��ݠ`T�L<������B*#��<6�M=��ZT\�W|��s����U�S8Lt�V���)/�-i��{�G�A,WĿ��_�"~
���� ��?z�@kn�:�%��W���?�W�B!AG8��d�c�Qśpde��{���'�� 1<��m���}ĕ�/��:z�(�94`���˗{���jZ�?<x���_��ШH�!b�˂��ï�m>��O%HT��5A�`�[��z�	��T�q��0��
{U�m	!���?�oo��v�x������_��=T����㝣����'[��X�f`u*�ۛ�*�5���µۿ��~�afZe�� 9�ݛ��-�o�go�>��W/���_j+|���p�c}ck�ߩ�J����\��%�4Z�	�De��lt����>�W	�=L�$���?}w�|�)�?�Em��w�Z�Cu铿|����Z[:���h4=�k"�mЈ�H�^��e���!�2��*r���T�	��ؐ��x�����`�Νgg����^,ܺsX��}\;�<!�kM����l�d6���EpӤ߂Y�J�ͣ�<��G�u՗�0��r�*�� �v�3A��������l�?����Γ���O��8��������G���Ң��j��#!):�ފ\��5�xo��jz�����K�.i��?Q,_���ρDKwt�����G��+��_�Yx��j޻_[��v*)��ȳ�������B�����蠼�K�H���A�ML
�z�+�'��������%�s��ؑѬ��{e�3�g_N�>�����9;[+�����4(Q
,> �hRAoC�a|?b�Ys��8�zsDb��SaeG�Z>��]���$ѹ!�>Sq4�Ҳ��T��r1�ǈ��v^��CS�;O��@�"u�Do�<�Y�Oo1ڡj�%JK��o�2�,���@���/U��F;	B&���-V��g�,��0>������:���/^|]+�3!�ZK{&m���]aus���-���g#�y���;9XZ�撴8E����Z��=
��@�p��H=���QBT�������??��׏gUt��?l��Y���p8��h����t��N9�%�f�C��E {#�ZS;m�t� �^\���"�=� bDA��,�.����HW�q*e��,b��|���>��������O�ڹ������a��h1�h�bt���/��r��y5�����}�[�:��cL�Gc�z��5�I�o�;��_Z���l]�Ww�,<�����S�'?���������˜؛���5�߶���	���]��ڧ��.��>j1'�.=��F7�T����98w뺯�ی0:��[/��{uW����^=���˝[���&�9���GS�@)�������W�9�{���l΄	a��>,}����#m<��'�=�^��g�,𢡊�S�}_��,<x��p��׵��\��%j_Da���A��&�)��~�勽�^n��V��� ep�=q��]� b܃�C6�ұ�c}�00�H����:<?�T~z�28T��ŋkk�9�{Z�m�h��וUJ���j����ǘm�f�K ����E���F���glԋT�ߖhO=9�q���Pf�}�s(v?�%�����:ts��ǵ��|��0���$���������}���&GI���+�p���\�h>��I��ݼ�'S]��7�\?
�LTA��t�UC�'�|���/ΰ%��釗��,�X�N=/ꇭGa�[�$)�z�M7B�I��ӑ����'�����e�82M!���l���y}Mp���k c����D���н�w������u�t���wn����yv~�{c��c��]u�лmk���n�i$�+9ty�n5��T�oX�]��q�5����:�b�Q����v�F+Hٍk�\��p�Ν��������<����0g8g0sF+闥r����ݮ��ؒ�5�� 0��Q j�h�q�Y��=[`*��`W/��5�R�n�&��?�bg���Z�~�xG���I�\�|���{C��!� @�����C'1�d ����≃�.K@���j�&	G�ʅ�/R6�	E�R�RY�f_�=G���Z��?J��í}@���_�p؝��=��Q����S���X*�48���������r��DF��>�X�k���b��C���7�h�S���n�j,�|kJA$�b�8ʡ+����k�p�8��Ҧ��۳�ˎ��䍪�
�P|	.I,d˂��"\e��}G��mM�{��f����2�6e�H'�6W�]�������y�X��{\ о> ڼ�K�2F���\�V,:@����NEW�+��YxU�^,ZY�dV���y&��%��d��B�N�'Z�e[���D��S 4�̏`�4�mF�=-:��m�hFGW�,�ŭ���Z�K�;џ.Ύ)�<�9t�\O�7�F��y"���9i3>�9mF�h�[��Ib�'#b&v��S�Vр�ă.��?�ܺ��V헃�L\���g,�ckňD���t?�9��L��)�s3;���9���!$�!�#U�:���Jj�AkX�]"}��PGv��Z�_��#2	N^N[�R>�i������ܱjV���ۇFZM�yȖ���LY�F���'���M��������8�Yf#���r���Ν�z���kr���B�rJX��T��%�Ԉ�*��(��V[{���T ��82�"�b��5q=�F<�@�+j��N"�[��x��j�7�J�����T���Ʌ_���.b����!jEyO��Q:(�8�_e=+��AfY��Ӌ�3I�[���`�u��Y��{�&I-'6��4����n ���pc�v�ww�E#��˅/k�a�Fv���{#f�ڀ�x��.�7��Ⱓ6 ��Gzu]��B� �3���u�).�3A�o�Uqc>i���\��:1Af�`b�=lZ-*�T��o��O곟_��f����q+
����r�ز�4�)�"%"!A���@P��T�"xb�[��}��V����W]���vBӍ�0��=1�dFH�˹�~���LL��� �̠�|�k�J��B4E�l�]��ޯN���ms��qii���)��|"VW9M���KE&�BѹNO��#g�1�%�"�s�딕ң:��<��}��CV���q�.�� �)�0�VbC�VTr�� �h��U�o�X��rG�|�[ �S����T���laD2U�$�=]ۖ�/)�o8�[}�#[i�o��w?
v�7M<_��^�<cٞ�^����݄��Q�vF�=1�H�ޛ���Դ�;�>R�(�3�d�BvWw�n++�ۊ�֧��f��R7,��+��'�-ø�o-������=g0�i�?�J�p	D�\Ϧ���$u.X����|%���V<��%�(�X��Z��^�	�N�B0�_J3:��ӥåf���w�(H=]]��PnZw�� 2���j	��t�&���X]8q�pԋ��w�����&ьs�Xy�G�ǝG ��E�c�!/�d��ֺ�xE���j^��W[�N?���2���>:�sӌ�����r�?\*�  Ɠ8���W�}�PhE�n��S�K�����H>��k�����,�ٳ���T�{ �uy��Ѷ%!������L���~a�Ci��=X��I<(�[��� X��8��v��
�ʇ�	o5��'�z�ڃ�ꔉn��Hm
�U�N���>��設9�5�-&;��d	� P*�F��Pڃ�@w	6U.�wǝq�?Ix��-�bp����@���$9���lY�������h�.���O3�H��������G��FG��08����&�D�%]WP�yP�
����l�V��Ͳ9SC��5%�`�����Y.����@�3�:Bm0�:F׍��Ӽ�ό�4��櫢c;���mԶ8s�2���Mԏ�nlH��nϓ�HiȜKH�(ܝ�π�%׆�Vz��.��.��.��4��f�=� `+�G�'�J�܈��.k@B1�wnY[�W3�W>�P��S�s�I-��.�A�X���q����[
1��^u�N2UNϺ,�#��X3ljH]���=���:ȕG��.,�n?��;Fin�	T����C!u�dӭŉ�W��"@-��95�x���i��\����(�R�*���$���R�����u�ݴЍ�a}�|��]��6����+=9)�=D�p<aD��7��j��p���)B����qu�q]P��bR9�jݛ�B�Gd�s��\`�qQO ��o(�[�H��-c���o�Qʤ\!����B(��0�6���]�0�~=����z���|�/뾇���a�PQ����,H�.>�Ay_�D��,��>8\Y����&Г���YʋÝ��l"���Ne�V{u�w�]�q|ys�HmA�:}��v�<01�4�~��g�E���ⅎ�x���-Q����
�{�V����K��vu���c �p��|�`�Dxk�V 6�����a`�h57������<�{��{_��C]n�n��a��1��X���բ���a0�|�%�R#}ݑ0��k���R��/�Q/�dq�Q�$I"���)T�P7����}�н?'���+�聤���㉙�W����!�͙�P_#�jc0�;��"F�D�	]?��rk{ڙOb��6��F�@�tnοޖ��^��o�����?L�}wմ���҂E�v�Wf�`�B�tk� -Yŏ��t1ib���������ވ�Č��%3FW���&���������2g�� �+�%_����	�ۨ�9#!�#�a%��4��s+!w���d�����If������� ����zc�u�7K�B�D2!�mӀS9`��6L��*^x��^|����7UdL�O���>$�7W�<���,���R���ւ[�֫s��Ԧ�k��Q>�����,X�ȯ��OjW8����k/>��ۏ\=�X1� c�q�N$X�oj��N��ci��J���o"\ ���9o��=v���f�v��aJ�E�(h�.���X/����\@��C*��@(Ғ ����������82�x�����Ū>� ���qx�@�����uW��py�T����j)�mW�>r�6��Ǖg_@�]�~)@lF��� o��R�D�&
��~m� �HN�;q�p�$�p]����c�������Cj�_#s14�Z���w�_��\�* pa�覛~��̹͟���|�V���t�M���@N@~uA��{�N��ki��_��of��c�$#�+Zw��������ض��:�H������,�ƒz0&rk�V}��`b�r����?�R �:R�֓DG� �`Dȕ�b|��}W���#6ȝ(R2u�ؤ��rs 90�p�l]oF?�48|n3���~F�+��=�d�$c�8F�Z�^^���q���{����at�@)a/(�Lo���r��B:��@_v����l{��8��d��T��X���6�����z���Xa}.IP�< ��QH�(�z�g}���S(�֑�϶�y����;`�@����ǵ�<�{���[W�=bE���F쳸׺��8����m�r&�p�0����R��,�
�ǰ�R�-��#𓤉�呷���|��r��c�c�����3a�C����;���Qp,����<��|�;�!��a�ߝ<󲻸?����@H8�>���L�z�^���|py���p��G�!G(�|�����7|�ч�}�>�AH��F@�BCi�7�[��7�9jS~B�J��[&�F�>�赇���9ԡcA=*ߟrp_u����#��2~0�U�	�@�{Lt�<���>��s�|�g����)L��4��d���r�p�U���>��^�S�G���G�����[�y`�R%��yV碾�"M�Z�ί~��E�i8)�}�6�Z����/������bX�UX�i�3V^ZZ?Iwݿ^f�执WT��	�������$��luw�N����%��C]_ �B1aK���E���	<!(���t�;>r�߅�F��Bt��Ok�v�6Oﭨw�>o$-a�Ud���ױ�ՠRdw��r��.�&���[�����$����7^��$)n������њ��G��>�ޯǦ�$*�'��X�NSw��l�݁�#%�}><�� �ka�=6	Rͻ�|[}����
�k�̖A���7�k�%����v�,�S�;�8w�o���8��P� ���C��0�wR��x%Nn�t��m�s
ve��dy�b�dZ@W-��6l�歉!+8��U��	Q:t{v����%˭"�`Gf[�����n�I���_�����2-������H��b,	�ԩm������ة�U��P Jaz��($9*�Q~��W�+�_�Jfgj�,+�x�]�ZH��6"7�67(�|9��)H-�(�Ahl3����n��x����1�b���?DU/f�ѕN���`�w��ɊBT��	�����3�YU���6z���{�Wʔ��ѮwEGD%�z1���Nb��hz>�z�4�t^��EH��Cfm{2�UY;M�n�G�����:^|7���:�X�L�ȴ �k�w�c��ɵ�T�z�ڰm(�nBy
�!���$li��10�s�!�r�����;M�ۃ�)Z�y���Ҝ:FP����{��������?<K�K�כ��6��:p ���+'Za��k/m��*���%l �Eb����o�v�!����e_26`�$�i��֩�/�i	Ö)8W�	J��f]'f�@?�2>�\�ꂮ*�a	�����z�_V2�U�5@����2B��C�I�����n>�?�������r?�t/e��	)Oܷ�&$ �JE&���n\�e�n��Z蔂��k	H\+-`�6�TF%�;B�p21�<�-�ڨ��\�U���,#�����Z��nf-!�A_v���!�^�]�K&��R]y��鿅�C%�,���(0(�Q��÷�;�k���c�Pr�^#c@<e;���ʏ�X�@k)B"O�N�Q�-F3j�N��ڻ�I*�M�X��io(����ISU�)�X'Q����!��O+j��x�,Ugl)������G4:Zw}���	'�Ih�0�Ƕi�9�+ґKxW2X
#�<'1�mn5Vd[0�w�C�ɬ�fuT4Nۥ0�Ek�4 �C�~�Sh����qꔕ��w�����h�_A�*��� �t�sv�ǀ�X?:���j��J�U�4k`�i�1�6�j~��^�pȹ�)�LK����- ����y�F���>�[����-�z&��� �T�p�9
�k����ݕ�����;T�-�h�57ӗ���ً��5NQ���c������s�wh��a��~P��>H'�K8¶��ۯ����)�Tʾ@p���Am�vn#��1�~v���7m�PȎ�u��i)ֈ���q�-ےR(���D�����Ι�?�IV����"�9|�4߹����N�̡ݓ��"���������х�,R܀�"Љ!�
b#�n9F8ޗ��s�F����v�L��v>�:�E{��K\&z�G$��v�L0�YOm�CțĽ9��]�=(���Աջ�:�ՃYF�y�#���C|�U`��e����Q���NN���00�;W� b(X�o?J���\�;�X�mf� ӧzT�ɻ>���1�r���>A�l���c������Ӕ/,�"�p�9�L��P��������W-􏢠68��Gr&K�a�s���-f�{�f�cm�?�N���l�վ��up3rM���c�0��֧z R��:\��{�9G8��۵�s	�[�bڡs�������̤nMP(wM�*���[���y݌��qm��4�I0�G�vK&�F�Edv]�m=+9^��f���@׈ڱ$���w2:�/� v��#�\{��	祩w��Ҝ���	6�{�2��( �Lj���f�\ձm�_�a�N!��bl& NM�n�=�%Z������A6�r�)%(匦��������j�0=��5����a����h��p���,sf����.iN���M�oB����Ƭ��Z="�.�Պ�t�����=���1Y���;9��M�+�'����~��,�Lܢ^/q^��\&�����>
r�"��IAc��!7H~�`)�����M���X)����Vw]1}bY��8��r1pv�/�:�W�Z�]�x��T5$PE'�	[T�Ċ�\�j�n��a�����a��ḅ�u�C���M��u���� M�q�/�I�
T��W���:�ӆ`���6�Q|%a�Ӄ����,{�xjZ2�篚���D�lͺ��<��/�vҍt:���.���
�$2��Z����x1i?=�"�"|]j2�;���L`�yj}��M����kŌ\k��Y��U�L��\��
�:��S�1���(�b���?�#��"�#29�H8��H�~�Z���D�#mxZB_\	�5Wj'_�Mt�~0O�^��4�s�o��U�wH���I&��Dl�t���.l������9g��wY{���J����_:b�vE#��6�h��~t _�#�r�'��zi"���c��� ��!c��L�����߭��͜6�5���!棨�.��]m����
kM��͹�Չ����M�3���|�'<��}�%1�=_�ߗ��R����(@��D������<q�y�&6J|$Gm
�(�����)�HQ'�2�%N'�z�s�C��2x�3 �n9R�C�|]��{��I��L��C� �I�Q�O)��kNQXX�8۝N���+C�� a{� 7`P5���I���W)-�G�\���ۉ���&�2у||w�կ��$�N�+�FF��c=56?�2�V�`�F�Q���+�ǟ���g�}8(����� Eun��&�Ŀ������|�y����	,�M��у�ONL��sqt�h���{o}��s��=���-�`3�~�.�u����QC�Z�x/���;]r�l����D
]��9��]3�?��C<�Ћ�{��ӝV���A������*J�!	)���,:��+�+S�e�vNΫ��|�o����-����go?�C��˟އ� �v��C�����ȫ=z4��	�ӣ�K���_Ѿ+Lۦ=�O�z���]CHY���PU��#���'_z�{�}��7GW@t6B���wy�T\<���2���k�����G?��W�G{[ #�� �Ϗ�%[
ct�(�?�������{`�2�5$�6��lp(j��4�����F#X�gpHšy	�-�̈́��d̹����_���(��_�P@���ͥdl{b�@tͷ��B.�;�u�Q��#'�����)�I���͓���ݗSyU35t]<��[�������,�
�O�6�Ҧ�Vl�cٴ��_V(�`D�n�q�4�1/�n�/\��J�4P�N4	�.�x�Ň�}��ϟy�I�hxh�$l� !�=��	�v�9H+��4��d�mCb���n�Ã��V����7U�]�u��=�7�������=�/����ZNT4\��IK���p��B^�3g����A5��]
��I
�hl9?3����c����&��B	���������w�Պ��[8�bL8���"ceP�~�a��	��'4��I�Īawe��;;0x\�_������_���?�|�ޝ�6�q ��;�=�f�6` -���HJbS[��x��ژ�bSl�J�d�+>�Gj��O�s'��
��B#�J����d2l���)�9�u��6��F��������Hl���;�c@˭��X��r�\
�xd��6�趉���G/�_U{���L&�<˘�q���^��[�s�Um�k�pI�] ��QGf�����`֫���'� ��|�@�w������O��p#�`#:��xҖ�29i���.(R�V�wVa�y���h��(��`�1����a}Y˦:�����joW�-'��e��uD��ڡ��Q"E-V��z�w;���	�M{�`t
#�C'���=��@�?�N��zpn"�HU���ERx?;ZkP�`�{p8�|��7wըȖ�A]'(���׬~:�	��VJ��Z��L��0����SC�O�.��k�R��Z?ct���ol�Ǜ ��f����r�-7nc(Ź ���6M��ԑ/X ���z [�*r�R�p��Ç\�k��S���&��+Pvpmi��(Ն���INg@c���S���z%�)���:�+]'K��/������j\�k�i�,h3}�EWK�8�d��5�(A��(��N��'��H��`b"�K�఼����,�"�ig|�`�X?MT�r!���GMb�Fi�tQ^��#�<!dX5Wмj�T�����(�SN���%6�]�Ia�å���Q��0�*6�+�m��5�b�FxgC01�2����i�ZqyvD��`W�e�j4W�o�e"��1�z7�=6f��@�Fz.ИR����w��S�,�YҠ��	{��!��4�����/6\>t���e4��C}q�������\�֊�� �����>M ���Q1���n�(�q��ՊqBe����w�'��$�N�i�:~����x	u4��N21�^@m��^��T_9)]��d��k��x�R=� ��t;�w�A:��C;c��oz֟~���N��U�!�l?��܃�`hy,?��c)����~�#�Unߟ홽2�շu�����׮�"E�^��dJ��i��#U����f@g,���[_�x=Iw�]�:�������n�.�~`e{���8���QK$���ѱ�W�!h9�7_�7ʞ��/�m���X���s��ۏ��@�f�����'�A�.
�=3&��Il�A�r���Oo�n] �~A{z��e��9��c� �x~d9ρ�~��ʛ��Wz�T�n����s�w���HQ��w?�M�a��	o@�^L19�
��&=�ŋ ��j`���:�vn.Y��sØ��_�i�X��v���3]�������)��ӓ�o��o�ܸ���78��8� ����?1��j��]w���u)����?�fP�L\�������.��r��ͳ#�8���K���]�&�Q��lP�\���{w���yF�*�qvJ���FAt�"\#�9��Y��=h��D���X0c7�E�T�����h-�-��8�����z��S�R��b�UK�kn��qz^t�!���R
��:����ލm��Hba@(�����U�V����i�2�F ��JϦ"1
�*�����OTt�Í��B�����8�jc� B�떥S����/��G�ܥ�B|QfE��e$@(h����m�å��r���y&�DVf��B2� .�(�o�&�0?Wt�-00�)}��e>2+�sk�U��W����|$�b�ǩ�t�(Õ�K�[v�&H�L�b���p���&fs�ߤcoи�̎ݿ���u/-��������[5��Iq=�#o�2Z���Ҁ�xP�-�V�M�ҩnY�F}W�;
# RrM�7�Kp$�\�Y�_���9�{ϋ	���FUU�|�S͛}N,?d��S�Ī��7����>
�g��2��m����a�U�%�Zj�{����$?�R�#ѕi^��L��e���� �l֠��F��{C�i^m��߷�*��S���������K��k���# �����a��LEc�ܣ ���7�agݝ��URk'�Bj��7�ѝ̿��Ź� R$��e���%sϖ2؟D���syq����evs�n��\�Y\�"�U �E �FH�l�pȣ�&�CC��Z���(*�������޶3��\���t���=9�r���|�㧿��[������?����編U"�Ȣ�r�	�s��7Ӑ�3�<`'w���í�4���d��使�畮����>>�#�F`:9�u� o�&] �t���
} g��]sy������o���7��-�֣t�xpЄ����,b��g>8lH�r< �,^sy������<�����V)�Y68�����h����"�-k�c �Y�(��<>��/ԟ������`�����������*�|�$
{��x�l��h-��<�����~���~���+�l����,݃p-}>�&��OE�M<M��UD��H���÷����t�1d�f�럥���2����S�� Ķ���.����H�����
���_P�����2�n�!�M@�; �/�m$������R���u���y�n7ɓ<�����a�{�k�q
s�3 ��kөI��יe�bt�ώ!#����=m&:/yi��� �p�xn��K @6L"���|��m���A�= �������R)u^�������%��`:������2̐�Y� fRs���;�X�C����y�˂��Wn����-%n�@���zP�N	�����@�"���1�SF[���Q 
����A�>F���wa$��c/!��8P�f�@��1�9�n�=s1
�)����:U7g�ڋ�|x�NQ���I`�z�y��t]�:G.4X`-�e�Y8�F��g��a����)ψ�7'���Ni|ulvVv�8������yɋA.lBՋ���� �o�b[�\�=�&��Ǻ5��a�DQ�j@���p@�]���D�%/�Z���PD�;
�����U�8 �����w\�iW% ,)!����|/D@��ҿ��5&]
��ög�d�4�~Ulb `�� �X�(Ξy���mBs ��t{z�B��K^�ɤ�,gI�Ź��~���SK�;S��qg��mܶ��Wô�y8�S���S�yɋ�Ji�$v�b�˧�s��OoO��}���ףF0䬩�ϔ��w��yG����:/yIп����Ii�;-������zjL��p��l,B���A�Y�dcnZs[��!��K^8��<`Ճ����X�É��/,X�[���A9�h�`z6��y�Tf�1p'�^�)��c�W�����
`\�M�@��x����������� a@}�K|�Gw�a��^u^�ұ�[o�P�Ԛ��7|F�ceF�����5"��,�9Z�C�k�ܴ�k���m�u^��f���eRs��p����l׬���D{����m|���~�Y�k���0=4^}������/�9L��*��	���G�D-�n"��>"DҞ�Q�K�ڏ�z��>Iwjm����4x��|q��xX�+�M�+��[1PB���Eo�.��8�|��q��;���J#("p��9�vt^�b����dŞN"��є��Fn��� ��$Q����h�39�ʐ#��j�{�z���yɗ��.h��w�ҕԵ���tn�=s�;�
��$fΪ����L:C�}B�A ߻�7�:/�R1Mr�F1�ը�-g!�q��َ�������E�c�nb�I�i�@��Rb'��Sg�i����u^��c&� Dc����&��()�l�0��*|�^E�qE�*�.�N`�҂4؇ ���M���6'W��K^�t�3�9�ab�R{�(GT��b�HM��JRB�>�5�j�s��I��g�
�ޓhas{ӫ��:/yP����N�>܍���AV$�S��<t�[����65zC�qv|�U�@b��l� �T��F6!��7ɕ�R���(��i5--K�̛��p%��%hb�)bzW��"o��SM�wꙕ�h��0��s�m8�����:/��1������U�p[��mw�)%�J!8�~�Znc�%ݕ�xh�&���������� ��Z��:/yM�է�a�;:�MB����g������˔;w]�q3R�uu�P�C.�x<��r�y�k"hw(r��$�U�6�N�󛻌ҍ"��L��["��{2�x����?��W�ag�v��s�8�|%	�i1� 8�\�ja�2����=dSy��t���2�����y�+��z�:��65�*|9���W+&n�S�T�jm���/���qG��k�2:/y-��2q�_�
�� �:/��T�p<�JCV�P=�U1 ��9�O��P�:/y��d�x}c�+ gاqG��uM�NL�䌭�W{�yɫ@�
�2�Rb�c �.3T����t�1K�Ҡ�� )��~�"[�o�O��F�����^^�4 :	�-�\��.:�el˖�ul�Ob��m����M۴���~�zd{�[��ݣ���	�h����o^�KJ����~�W	c���d�'�� "��1 �jJ;�z�A'�D'�A592�ܗ��z7>�����tJ'�6S�5Skz�:��G�V��X�ƃV3��3澤(�mt�� �rnL��dj��s�������R�e9,�A<��R��}I�:�Z�Dq��bvF)�tD��i<���T-�86%9�/)Z�N�
LU1H{ފ�vЗC p+����[m܎��Y�6����2�㸂���z(֋i�!gV_@6������f�z0(1uCӲ��澤l}��x3؞���T���	�
{�܇�Q��t^'�����U�C^�}��Cu� �v3��N�Bo�������ٓ��]�����k���V�ݦ�� ���Rp����bj0�h�R�����|��O�]sD����H�P�8��\�ܗ��R���Dp�����|��'�%�!TK�7J�G=�`��
"`W��[�KJm��ݕB��]\>������k��61��]GE�ZR��ZFy��\��������^��6���o_���}yw:c6^�j�F�͐ņB��
04t�O�.XS�t�ܗ�jO��Fv|��ۧ�����}��V\��väb�ayi��I>^�����d������釟_�33�&�u�ϴ,��I/��_0��r�ܗ��'���<���r7��*��nA�p�� �,uY�ȭ�r\�r_R
�^<+ny������g��n�Sѻ���D���NnC-EY>�%��ٯ�m3�g����@�5�p��UHw���ݥN�eo����u�63���d�)��X<->��݋'���Ŝ9�S&�\ X�45-�9`���^���,�m�v�s_2;�~{Z<}v���'wͅ����c��LHU����&����s�s\�(``�w�F�c|�Kf��7�]��~�'m���75{��)�g�����p�t���/k0���|�<}ˋ�D%���/�!�p��]���F��s�U���~�.��a��7�n�j�/5�����X���)A*���٣p�����܅9o��[�m��F7�;(�b�\!.[\�ᢒB�����@ u�����f�ے��/�)
O>!w�7D��v�K���-�C���ĉ�HNwA�R�g�s�]��ݦ�D���r_R"�x�Pe^����7��9)Ub�=!��<�iɞ;j���=�����G!�i{�AG��9I�ͽ�ܙ4��Q��Ѫ@60q$^q���#��#Wi.�%%@+T{��ǭ X�����a�7�a\�7SV���N�z��bXQ�dm(�/9*���}��(��ب�MӢA�k(�I���E��,��^<5"�`Y1J�jm��Èm�NNB�f=n徤�_ʆne_4PU����ӈ��aS��wOjv+���m�f�+]�h�#�4H�f��C/u[������R@���� �{�����S��?�(j���M�!�z���_�C�v1��łaC�����Ƙ����μ^I')���R�r�����'
���p�m�(����	��z7m&S�5�%�5��t�t�ٰ��	* �C�Q:D+���8�P�¨ۼ��U��jL+7�z!��KR��}Ɍ��R��,�lҹJPG ��s�^q���{S��a��<x˩���m���ZFy0�����ܗ�<;y�\c�a�!zP�`J�Ղ�(�f(<���O�x�O9��c3�����iU�D�KJmq��݈�zs� ���b�$,�j���.���:�����ن�^h9�����|�:�/)t����мQ3�z�V�qDE1���Q�����4�mv�t�a�A��T5�ܗ��T{�Ƕ��3��rK-�>!�Q�l4�޺V�j���r�l(�hue
W�/)�m��v��t��;�m~L���u���&*���:��R5T����7�i�ٞ��}I�8��K#�ְj�z��Z��D�[ �����!7�J3����j��Z��eB�Ɨ_�H��}IiѦ�8��	�G��p��hg����^3�y j���SNZ�	��(J�U��/������$+侤�����Q���F��P��K6��T+,T`Q���|�����<��c����z/�}�����}������bڥ�QRk�2�o=�Z�NMBű����9�ѻY^��]g�P1{r+@H�X�����O�o/�yw�����C�*bԯ��4ۤ�x�_}U��W��C���&%������6�mg�i�\��W9԰߼�pY|v��������ʁ��V̯� �������_��`̏���Uپ�V�ᄬ �����O�:=�|��HD�KJ %5LX:8�Y j�*.Q=T��n����z�o�+�ZԵ�����ꍷ�>{}����?�$	ft��    IEND�B`�
```
