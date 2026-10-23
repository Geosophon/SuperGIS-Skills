# wms

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/Leaflet/docs/examples/wms/index.md`

## 示例

```md
---
layout: tutorial_v2
title: WMS and TMS
---

<style>
iframe {
    border: 1px solid #ccc;
    border-radius: 5px;
}
</style>

<br/>

WMS, short for [*web map service*](https://en.wikipedia.org/wiki/Web_Map_Service), is a popular way of publishing maps by professional GIS software (and seldomly used by non-GISers). This format is similar to map tiles, but more generic and not so well optimized for use in web maps. A WMS image is defined by the coordinates of its corners - a calculation that Leaflet does under the hood.

TMS stands for [*tiled map service*](https://en.wikipedia.org/wiki/Tile_Map_Service), and is a map tiling standard more focused on web maps, very similar to the map tiles that Leaflet expects in a `TileLayer`.

WMTS, for [*web map tile service*](https://en.wikipedia.org/wiki/Web_Map_Tile_Service), is the standard protocol for map tiles and serves map tiles directly usable in a `TileLayer`.


## WMS in Leaflet

When somebody publishes a WMS service, most likely they link to something called a `GetCapabilities` document. For this tutorial, we'll use the WMS offered by [*Mundialis*](https://www.mundialis.de) at http://ows.mundialis.de/services/service? . The service capabilities are described at the following URL:

	http://ows.mundialis.de/services/service?request=GetCapabilities

Leaflet does not understand WMS `GetCapabilities` documents. Instead, you have to create a `WMSTileLayer` layer, provide the base WMS URL, and specify whatever WMS options you need.

The base WMS URL is simply the `GetCapabilities` URL, without any parameters, like so:

	http://ows.mundialis.de/services/service?

And the way to use that in a Leaflet map is simply:

	const map = new LeafletMap(mapDiv, mapOptions);

	const wmsLayer = new WMSTileLayer('http://ows.mundialis.de/services/service?', wmsOptions).addTo(map);

An instance of `WMSTileLayer` needs at least one option: `layers`. Be careful, as the concept of "layer" in Leaflet is different from the concept of "layer" in WMS!

WMS servers define a set of *layers* in the service. These are defined in the `GetCapabilities` XML document, which most times is tedious and difficult to understand. Usually it's a good idea to use software such as [QGIS to see what layers are available in a WMS server](https://www.qgistutorials.com/en/docs/3/working_with_wms.html) to see the layer names available:

![Discovering WMS layers with QGIS](qgis-wms-layers.png)

We can see that the *Mundialis* WMS has a WMS layer named `TOPO-OSM-WMS` with a basemap. Let's see how it looks:

	const wmsLayer = new WMSTileLayer('http://ows.mundialis.de/services/service?', {
		layers: 'TOPO-OSM-WMS'
	}).addTo(map);

{% include frame.html url="wms-example1.html" %}


Or we can try the `SRTM30-Colored-Hillshade` WMS layer:

	const wmsLayer = new WMSTileLayer('http://ows.mundialis.de/services/service?', {
		layers: 'SRTM30-Colored-Hillshade'
	}).addTo(map);

{% include frame.html url="wms-example2.html" %}


The `layers` option is a comma-separated list of layers. If a WMS service has defined several layers, then a request for a map image can refer to more than one layer.

For the example WMS server we're using, there is a `TOPO-WMS` WMS layer showing the world topography, and a `OSM-Overlay-WMS` WMS layer showing the names of places. The WMS server will compose both layers in one image if we request both, separated with a comma:

	const topographyAndPlaces = new WMSTileLayer('http://ows.mundialis.de/services/service?', {
		layers: 'TOPO-WMS,OSM-Overlay-WMS'
	}).addTo(map);

Note this will request *one* image to the WMS server. This is different than creating a `WMSTileLayer` for the topography, another one for the places, and adding them both to the map. In the first case, there is one image request and it's the WMS server who decides how to compose (put on top of each other) the image. In the second case, there would be two image requests and it's the Leaflet code running in the web browser who decides how to compose them.

If we combine this with the [layers control](/examples/layers-control.html), then we can build a simple map to see the difference:

	const basemaps = {
		Topography: new WMSTileLayer('http://ows.mundialis.de/services/service?', {
			layers: 'TOPO-WMS'
		}),

		Places: new WMSTileLayer('http://ows.mundialis.de/services/service?', {
			layers: 'OSM-Overlay-WMS'
		}),

		'Topography, then places': new WMSTileLayer('http://ows.mundialis.de/services/service?', {
			layers: 'TOPO-WMS,OSM-Overlay-WMS'
		}),

		'Places, then topography': new WMSTileLayer('http://ows.mundialis.de/services/service?', {
			layers: 'OSM-Overlay-WMS,TOPO-WMS'
		})
	};

	new LayersControl(basemaps).addTo(map);

	basemaps.Topography.addTo(map);

Change to the "Topography, then places" option, so you can see the places "on top" of the topography, but the WMS server is clever enough to display building labels on top of that. It's up to the WMS server how to compose layers when asked for many.

{% include frame.html url="wms-example3.html" %}


### Notes to GIS Users of WMS Services

From a GIS point of view, WMS handling in Leaflet is quite basic. There's no `GetCapabilities` support, no legend support, and no `GetFeatureInfo` support.

`WMSTileLayer` has extra options, which can be found in [Leaflet's API documentation](/reference.html#tilelayer-wms). Any option not described there will be passed to the WMS server in the `getImage` URLs.

Also note that Leaflet supports very few [coordinate systems](https://en.wikipedia.org/wiki/Spatial_reference_system): `CRS:3857`, `CRS:3395` and `CRS:4326` (See the documentation for `CRS`). If your WMS service doesn't serve images in those coordinate systems, you might need to use [Proj4Leaflet](https://github.com/kartena/Proj4Leaflet) to use a different coordinate system in Leaflet. Other than that, just use the right CRS when initializing your map, and any WMS layers added will use it:

	const map = new LeafletMap('map', {
		crs: EPSG4326
	});

	const wmsLayer = new WMSTileLayer('http://ows.mundialis.de/services/service?', {
		layers: 'TOPO-OSM-WMS'
	}).addTo(map);

{% include frame.html url="wms-example-crs.html" %}
	
	
## TMS in Leaflet

Leaflet doesn't have explicit support for TMS services, but the tile naming structure is so similar to the common `TileLayer` naming scheme, that displaying a TMS service is almost trivial.

Let's consider a TMS server with the following endpoint:

	http://base_url/tms/1.0.0

Checking the [MapCache help about TMS](http://mapserver.org/mapcache/services.html) and the [TMS specification](https://wiki.osgeo.org/wiki/Tile_Map_Service_Specification) you can see that the URL for a map tile in TMS looks like:

	http://base_url/tms/1.0.0/ {tileset} / {z} / {x} / {y} .png

To use the TMS services as a `TileLayer`, we can check the capabilities document (the same as the base endpoint, in our case [`http://base_url/tms/1.0.0`](http://base_url/tms/1.0.0)) to see what `tileset`s are available, and build our base URLs:

	http://base_url/tms/1.0.0/{example_layer}@png/{z}/{x}/{y}.png


And use the `tms:true` option when instantiating the layers, like so:

	const tms_example = new TileLayer('http://base_url/tms/1.0.0/example_layer@png/{z}/{x}/{y}.png', {
		tms: true
	}).addTo(map);


In Leaflet you also have the option to use `{-y}` in the URL instead of a `tms: true` option, e.g.:

	const layer = new TileLayer('http://base_url/tms/1.0.0/tileset/{z}/{x}/{-y}.png');

The `tms: true` option or `{-y}` are needed because the origin of coordinates of vanilla `TileLayer`s is the top left corner, so the Y coordinate goes *down*. In TMS, the origin of coordinates is the *bottom* left corner so the Y coordinate goes *up*.

Besides the difference in the `y` coordinate and the discovery of tilesets, TMS services serve tiles exactly in the way that `TileLayer` expects.
```

## qgis-wms-layers.png

```text
�PNG

   IHDR  �  )   �M�   sRGB ���   gAMA  ���a   	pHYs  �  ��o�d  (wIDATx��ۏ՝���F�n��a���<�U�D�
<��f��cp���a��H��'�iG��5� a�q�	D26xfl/�'����8
x|�沽���Z]�]�}N�磃�>}��9�߹|���~��    Tz�    �   �>   ������Ǐ9��WD��x�	  09} ā�}�~s<_  LH�O���<u��ѣG_������A�:�6O�   ��={��D;�|��.�����������:�6O� �O�f �A�� �r������W_��!�y9z�(� ��]�rD_~��zb�'`�! R�_�h3�   }�>@�  ����   $}p�[o}���:g�ߵ��3��kkj�@��?��E  � $}���(�_�p����QY���?���ӆ1έ��F�Kr�~G��B� @����-��Qƶ�7_ؖd����>��6�2*���>�����<U.&����������f����O7���  ���1��� ��+�4K�/lˊ5����Q�S����8�(������b��ʅ�ki��;�*�[Hm����(}m�]�>0���~��;�7��������g疔�B�-���7goo~$��]	}  ��Bv@�r�^|�@��m�^�&����ߓY?�_K۪�{[j�OT
G7��|�ʛ��6�9�yJ��pmmN��b��6��3z�i� ?P~���E�J�&�[�	� ��?{-�+�춁UR�7!�S	���OT]�}o���(�ڮl����7��6�:fA�z�6�p��OLv�lK���Ȼo��?�9��_^�����Dj�UiՖ��>  ����<(~@�3�Ԃ��˕�{d��/j��O���=��\�k������?����������B%����o�z�x-��T�yp�a.���oE�  } �ݏ�9��[��[����qo��{�喟�-�/��D��f^AO:a ��I,��g�e���@�n�}�R��Y᪕7���ކ��d��V����d�Wv����퀱�F'mޜ�.?R��Te|��>  ��p�M��n?<��z�<��}���S��nu�w�}P.���@��-_�r��}�B�Z�WTuS���SC�<�b����<�}igX�Ⅴ�
�9�*�|��D� ���ѽ�)ꃊ�x��=��4� ������KH��g���� @���Z��  �A�>���t	�_������<�� ��A}�?��.!�+���zb�'`�! O�ݻ7}�_�j   T�+�    ��t���   �>    �   �    }    �   @    �    �   �>    �   ���+++���
/   &�؂��ּ�B?~E  0-�;����>��   L������(�   L�������   0U<�   ���T��]  �)!6�n�ӻfgw���  �>�M��]K�w����쵌g��zbG�6$�p��  �$b#�Q����pj���֭��;O�/g�WC�h;˕  �:���?~�{���#�b#�Q��]M8�cvv��蟓����������,++����%�����e�奌�T[�n^9  @�x�wd� �E�YLl�>�Ѳ+	k�νv%��c�_��Z����sD���,G.%+#���,*H   Z��o�-d�׾�5�8��q� ��;D�I�;
��(.  �n�����%���e�V�oڴ}59����s��aszY�\F.yy_��]  �(b#�Q��]JX�v�KI����eo��Kr����-�4�,��d�n)�Ԯ
  �!�F�>�H8��M�ؐ�r���o	6m���%�c��2E�zVZ>��]  �Sx�    }�\�ҥK  `J���G} ��{   0%�F�>8r�(,�˻   0q�,6b���VWW_{�5�>�  ��[�؈�v�>���ٲ   &�؂+��I�   �   �    }    �   @   @��`ee�W^i�_�����a,�j_�0�M�e������ǏwAs;v���X `�q�����Y�Lż��B�t���b,�<���ӎ��)�L޼���Qg��`,02�t�&S1�������5�� ���O�m2�NT|�ʧ7�]���������M�e���Ѳ�@t�5���t,pz���ӌ,0�>��t�*O��3�ML���������w�O�杜>-�62�n��l}�Zs$���M������zE{�n|-L��$T+$fɍӼ�귀�A|<���5�1�Ac�h��o����1l�-����r�5�t��Qek�/;Ӱ�P�@�6,����&Bp�`v�ּ�]�%7��A��h>4�����>��:!}�����e����P�LL����Ѳ�G����ٝ�lٙ�;��ڹU�2s���:�&���=,����=��F� �^n*�J~^45I�L�%c�0Bl��L.������:Z���`6F~6_�J�
볍��胚�9f4)#(+�����4�,�&QM��1�f�|9,�e���Am<��Ri�K���J��e�b���bɄ����QC�wr�@�����1ۛ߯��凉�����r���'͜�YU��(Ǩ=��M����Ɖ[�v,}iv�x^�?��x���� ��^H��Y!1B�ٱ]<�mN�ի��#;d"?P��������6�[`}P����h1��fj"uP>}���z��U���1�ji5,&��/�-�A�u��뤠�V�eǰ�uF���\^���ke���Ѳ+#�u{�$s-���#��9ʷ��Y%��M���U�#w���+�X����H�m��Z�嵒�0���`٧��w�g����˕hLd��߳��-0�>�y�h��j"���j��I�����Hkr��9x���Z�"P> �dݶvV*�#�ʲ���5�Jyٯ#�wr�@���(��mھ��nߔ����>-G����r�Dt�5�G�����p~���ɻ���G������1QT����]<ȍ�e�+�v`Η|P\NFE�fqY`}P����k]Rz��.)�>�2k�r��d��#�$j�D����ǃ���d4B�.;���G�|a�ʾD%�ɼ���e�Fb%r����˽[���-YV��8Z�첒� ���,�n%���M���e�����g�fTr˦��8���D-`�Cn�4k%���x��S����½���>*�|Ɋ���Ul6u[`}P����Lْ�!sP=}"���X3�67N�<�M�Y�:���ۃ�Z�f_K�Y&/2Y��ˎi��-�T�u��R���e(�NTl�ʉ�%m�e���/7=|"/-���"#'�8�f{���R>�7�E�c�tW7����&��,�#�s�H�BL'u<���)X@ut�����hy���0�+�^jæf��3���(A��0U��ǾLX:��8s�6�V�|�3���2�ɦo�J"ז��������R>o��ꃀ����@ �H0x�<ݱɴ�;9}p�ҥ���3������]�\v��)&l�.��<���dZ杜>�� ���X t������6��y'��9"
��n����X Ԩ0�M�e�������^{M����LtPtSt`,P�>�tX��6��y'�+++B��i5��%��X ���ݴɴ�;Q}    A�>    �   �    }    �   W   �N|�8u�F�� �h�p1 sB�B5�����9M�>� * �w��I쀋�#�>��Pἵ�5쀋�#�>������\zP0��4n3&Fl��ZE�j���9�L���Y���;t]D��Ű���Zʳ[{[�M�w��^���~��zH���筮�J�����#�Duq�[�	�ߡ�s����٭[g�YPeR�3qZ;�|����@z0��T�}j�l��~���?l޼���o��c�-ἕ��V�;�-�Duq�[�L���#��U�V��L��N:��Ք������쎓Y�Փ;f�7����{!n��"'W8�ĉ��"I�*�QJj����i���P�r��	K{���W����}%��й9"}<����+�mzX&���l�F%�
���}B�K6m_Ͳ/�nߔ��b~���}��_�ME�����+W�|�M�V��̃˶2=�0>6�o^�&��b͉._�2q"td���!�ő��E�G|�o/���3�L^ ��zn��Q\Jٻ��eoz�i�J�}i%r|������2��fSsR�ٞ�ca`��p�`�.v�'s����{eI�x�H�kU4�O�^۹��G}���1=����,��Û��N#&����%[�&J���GI�����b��p"0G���a� �Ĉ^�����~Zf��C���Ŕg����Lz ��g��G��cǎI��Mt�b2ꓜ��(39��iGF��\\�/���#�*�,y�f!ͅ<O*�.�jE���8��pkE��U��B(Fsl����TQ'E �|���<���s�ܥ31�#�?e*����M"��i9Y:}а>x*������c\��&�Q��NL쀋�#�>ꃿB�I�=�p1 s��G}�P�.����0G�	|�{   `����   0U�   �>   �N냥m�#,nݽ���%d��΁]Թm���U��u������+����
Wl�� �`�A����@�� �ѮW�Ȏ��v��ݻ�Ɯ2�ѱ@�*ٟG�_�����AW�t B�������̊KI�v ����3����Y#�m���M�m#�/�dq�m��oI}c��� �2}p�x�_%�K�Ym%��K�Ch����#���|=�����vk߻)7%�/0�;�ю�֠W��X�ݽ�}�Or�7����ד�K�YXrE�� �>�$�@q�>�v�}g�%C���[gO��>>KRA�Y_����J¬Н��/��)^ٿ������eה�ŀ+j����A.���t���6ދO��zS�涥���Ya�KH���/n �;b
�썤bi�W���Y _$��8Ж~ �E���8��X��3J�Za�K�Sp)���.��n:��Wd5���!T�by� \}0�Z�O��-(_
hw��ce�kC߶y/�6� �%#�V�D_��@��6�w"fG��S��ڤ���k�� �A��?�C�K"�����P͗��;oXjL��S�
-9�s�����.��[�����M h?�,����| �1} �!�Ў���@� �V� �� �*�  }�>   @�   ��   �A����S�d�?�
W�_�1���%�n .��N�;[/��O"x��Ƥ�S���$���N�
���;D�]��z��q7�;ר��r��胊Q��>����Ỏ �C�%���.�y�!�3� �K�`x��>���ܲ�������޺����C�I�'��R��K-��Yn[�u�S��Q��F����G��eh�|+��lA\]?]L|��ơ�I��`,��l��(��;�)D�����p)�Q�rp��5?�W����wg:?~[�$ݱ(�v���U�븂fs�[t�>Et����!���;qu}u1���&�ĥ���њD6��6�kRy �A5���nع�����ulN������wnp:�I����,VѶ�=�J��o�
 }P�(�?�=g�_ۯ����:qu�u1���&���"Y��l���t���/� ��a�g�|[ي}�> `[�#�}��� } ��JG$i��o }�>   @�   ��   �>���}�y3�T>tG<�0��xz�%j�c���>���HKK����E���ܯ1���2a�r�t�K�ft �B{�r?��pn2�s����X�f�!O۹DmF � ��La˃:�;;+w���۷$f�٣N��n���w.Q����p�;������%�[��i��[3��_��a�r��%j��D�����4���;��������Ua��vq���9�Dm&j3����A@����e��yŘ��ؾ%1s����a�r��%js�V j3���������P�񝝑��@��w]�%�oI�\mi�j��\<}���O�f@����`��?�=��;4�qW�RL[3���U����0��x��%j3Q�}��a���B�si$ � } �H��\	�>@��03��H ��    }�>   @�   ��������^�S��A{��_q
�K�e�\�E���Txa��?� ��� ؿqҞ$c�[�Q���A~	���~b{� �A�� �٫<����\�m*��z�e�AM�!�3s �����&�� |s=.`�m���w2ȲW���k03l������ݻ%���m��3+wg���6��HXg�:� ��''��Hw����֯�� ��I�A��#ma��%���d�Ucl�ܨ�����DXg �AGB�����K�d9[��fZK*�PV �_�Z޵]Ѩ�<�"a��}�:� `}�6���wJV�NYHd%F���֘�c��:�i�:��g}ޟi�`�[��$����u5Ȳ/.־5�ş��Y����1Lԯl���� ֹOXg@�����|��a�ߚ��=��]�쉋-��u�-���6���D�w���i��\�M�u&�3�x~"����ɪ�Cm��<~�> @�+��^}�}| � � �iЪ��.��>    �   �    }�$�������;(��]V��j����^�k���$�F[�9#�>hx�ei8�sIIK��A!zK����c����D�ht ��]�B�e��w.)iY���5�&xtW�A3����@4��E�E�����<(���%!z]�������;75�M�h@4��ܡ`B��wPR��[%D���]I߹��D�h�<$�u�?X�;fv+��߹ʝ�"���������w�w ��ф������4߹R�,o���A��:���H��.�
���AC�l0����ή��x��B�:��G��B��H���6�����LfO(���f�/��B�:lO��*.?�sC��ф�� ��j����[1�� A��;7��}�> M߹ii@�h@�   ��   ��    }�y}�=�,����ĵ�1T�T����ĸ���o���h���J{���;����]�s	��>hf�1w!q�JR�0�4l�Ғ�:%�a,�B,9胰\�s	��>h��Z87J��^z\-���Py�xB�������}[\�w�SZ��1�FR!l���T>U�0���r��[��f	R��0�>�8D�| }P3�=���k���fI�[��j��d�bه̨��=i@�v}d���Ct.����/�!NWkH\������n�Ͳy�>`��b�Z-�5�%`n����Ǽ0�| }�<�}��z'ĺN�u�.�c����Xc��j͈��-��Ħ���K�e �A�+pPR�<$n�c{�ۥ%�=��/�B��j�m����9���\�/�j]�C�2�<$��W֮���V�kj�q��@#m!���~�"[��[ Wrq��%�2 �  �� �  �}| � �*��>    �   �    }0�0�_�;Ku.WWКn�����:�P� �Ɨ�� t~.=��w� ,�}�
{�\B5��^��U7����(��P��E��bϝ�> @LH � o�;�� �G��#�����:���Y L�ž;�P� �	(��f�񝝏���+��7��O�w�ϵ?���L�ž;�P� ���>q"O=���#��A����fX���?1wB$L'��'�%�3 �`�� H�?���%�n��B�Z;���bϝK(g �A�������;�U?q�n2k����w|�ޥ�<q���%�3 �`wp���?�{��':-�z۶Z�ܾ#�o{�/.�׹�r@  ��؊�  ����  $i@(g �   �    }    �)B|��w^�E!����|p�JFnO;\<u��VbO���W� �7���Z<��wۭĖ�A����F߹���������#M{�;���hW2����������0N�;�VbO�������&����=�K�����g6Ӷ3��1���}qn�n%�4�Z�������ζ�YCЬ��ؤ:�S�'2�;��VbO��#���&���7�����W�\���?�:�9D�{�m������u�~y�^�����5"�;��VbO��� ����&�s}�����q�;(k{�f����;7D�{�<? `��V�� �z3����>@  HҀ�Ӏ>F����G�/.�o�H$�D�p[�W?�Q�����I$�D"M%-�����`}��G}�D"�HSIb#�Q���������7~v�E��H����ͳ7x&NI���K_F���*^f}����C�ZUo�|����=�.��?vWQ�0�(N��ŷ��Xp�{�\���YZ_�]�i��^�ƻO�Pz�[}p���T��G���C����R������G���n���o�[����a���>��%�Bt|�]Z�D�̧�2�K���+�"*<�����G�_����r���ɰWl��LR��_}p���i���Y�Er����=���zr<�G�$Zx��)��s?;7����=�:� �Q�1��v��w_����I���+�N~�{ņZ�!5�<��\߸�A߃����,<�|r�+O�O�_Z�ԃ�~�Pk�L��4g��6߹x��O���^���O�Lr�2J�����W��̷f>��$5�Ʌ$3�9�H�2��u�9�8:�΃s�r]=�䁋�r����zi��I=����`�/����F5��^pu6���)��e�Ԫ�+��?l�H$=��S}pnc�z߃������מ������C�|`ُj����|��o������`�?���r���Yg����5���\�`S�5X�)]%�?ndR��-5��B�Yz��E�ڙ��b��+���/��������r\mb���R%��ݎ(��tJ;.o�nC�D�(R0Il�>���6޻�� -�����s_z�|�h�,��B[:����g�u(i��O�&9iG�~����2_]\��?��zn~��u�c1E|�OD)��~9�aE��B���9�Y�N�w�É�v��i-/[)�qʆn�Y��Őv\QjpRl�[����ͫ�{Z���՞Z�E"UN����^�{���y��������޿��x|�����$Z�V���g�6�����1�ニ_�c�^&M�����*�U�%��3�_���fo��9�YmO�s�W�53��c�r�1o�uʾ&���H�d��κ�T���U��/IO�ꃿ^�{���q�¾�����c�9��LߏJ��b֪������զV8>��77%'J���]SKV1E\�7f/�,�:���2���Z�yV��43��yV�'.�ȹf��*yf�}%����5߶&d5���X���-4�^��vV��P�"���>x���_��{���q���7�8#ҽ/��h��ڙ��7ܷ����x+-p���n_<�����wܞ�7�k��Y�Eǫ�B:1���im@q��}RG,gm�ᾅ�,��mL޸��J�q�󏝗�9, �\4 ��<��`����L�D�J��$Gg����S��V���"��$6b������I$)����3�,aR{�!O������'�H�0�/��m��cR�ҡ�^�_��_:w����D�;����w��?<x�a
R{�����Տ}�D�  �.�   @    �    �   �>    �   �    }�>   @�   ��   ��    }�>   @�   ��   ��    }�>   @�    }    �   @    �    �   �>    �^  @�   ��   ��    }�>   @�   ��   ��    }�>   @�    }    �   @    �    ڮ   `���    �   �>    �   �    }    �   @   ������$�'%�(    IEND�B`�
```

## thumbnail.png

```text
�PNG

   IHDR  �  �   �E�(   PLTE������������������������������������������������������������������������������������������������������������16;������������������������������49>���������������������hloBFK��������������녈����������VZ^{������LQU���������HLQjnq������EIN������Y]afimmpt��������������⹺���������듕�9>C�����谲����[_c���nruy|�=BF������w{~���������qtx���vy|JNS�����㥧�OSXdgk}�����������6;@��辿�SX\��݄�������͜�����?DHtx{������������_cg]ae���svy���aei��֣��QUZ-27��䢤������������ߟ��������;@E��������������������ܔ�����).3��ܙ�������������������������О����}�����ڧ����ާ��������{zyAAA�����ə��$)/��č������������������½�����������ٝ�����������������������ddd��ˊ�����ihh���ooo��Ҁ~ywwu���������ZZZ__^998���GGG555���srr���������VVU������lllLLL<<<}}}QQQ������������222 $(���***�>�B .`IDATx��	@gǿ8$�k:0@b&�� �@b%A�j�7XTj"�]�e�궫V�Q���mm7Zh]D+��Av9Įb-�x���}T�o.�R�Z�Կa2L&�o^����އL4l�4:�w�!�Ţѷ��!�* ����Ί���M�i�ν�|����.!GV���b*�#�H�B'�Խ�9�T��(��.^�E��m�ӑ!/�c�*���Dk� /{���?����m��w�M���:��x��}��1x4�D?/:��)�g�'�YYiѷz`�v���hE��zi���$��N�;mR}�_��^�W�m4\�hw�(#��K�*5G�QK�j́k�Ʀ��a���a"��_Et��3�W�f��,Nl)�Vqx�V�Z{���U~g��5L���#�6������7���/8�fߜv��X�~{˞���gi�#��V`X���:p����F�������S�v7�&�8ɂ�f���M;�߱�|Az^�@��m�O��;��Ω>��1	!�T!��8p��6�6a�;GB�(��5�2�54Xo��Ae���^<���|a���k�nZO/lp�qw,�T�B�m���ƅ�C���u3g��Y����*Pl�z��;e�͸3 w
}�&�`��*�.�	p�OwBhǝqs�z5 � ��$�՜KI�K������D���t�{�
I����B)*�Z�j��6��v���Bר�7�����g7�Ժ!qD�4�p�_;�u�`��i?�,�/@��[j[����	����޺��:P�@ �w�	p�$F;9��w�u����2�-Z�P&�� q�;�O�h%��sU{���T����:��A�`r�v�gs0SKHU`ݓN�͘�����̙3����!��|�Zo^�9֙7�vb�Sdq�f�Ŗ�;6Ժ^��s�Z�V�6��BO��2['�'֝Ƃ�L^<�������6�Q��r��}�n)Ƒ
�|�p9�R�ZUPRZ]��Q��sg^�X��L'�a���x5\)���tB�/�x�eh|�/r��{e}+���o��pZ��V8}V3�^��jd��e��+��+���ra+�ڤz�S�\?[��1��Gi��Uz���3ώR�ATl!���p0&f3 �=���j�TB��XW�W�WQ�W]�V����D6ہ 0�\��!j��TIu�u�&Y9��_�V��ȉ�.g~�h[�t�f��U��#�FL���z��RoH}��+wܮ6��v�dEӥ��i�Q�,��_���uF�U;�Y9=���hw��Ñ�R��aݬz;���
����*>w�hKRVjur�.����D��B.����c���V��Q��
(+/?��f��؊s�l�����~�V��;Ch.[fO\�B�?�3ɝ��r�}�͉�JK]�#W�M�_�t3]��w�H(���Y�W���w+����=ʒGs��F���~+w�=0QJ��3���H�B�� ��� ��J�Rb_JNq"�Ôl3ю����c$���Nk(P��~D 2+�	�Aȵ��ؑ�@ۭh2���&+�.�R��>-��;�y<�E?��Ď�@<�z����/V;Z<|�&ܻ��aޣ�=�Nm�ܰXB��%�@��	�TM
eoT椬yC� ���F���z�.�0��1�X��c�h�.1P*��Fv�E'npelݼuω�ݞ&���pr�j����h���)P��������v`����d������li�sdQ���u�/��z�}�D�z}���A�^�w.׌{W%U�����:!�@L@�dFN�1P��B�Ǳ��bC�f�0�>��t)K0�*PJ����$��B�T �ˎ�|/���6�V��A �
���Nv��	���y�>�^������O��ݽ}�-Ď��ʺ��i�b3�?�u�%���N�����p7뾃N�3����3Cm�R�`4��	j����s���+)��+M�ήؙ�gozE�Nh4H���ī%!��xI�^�p�H�h2:)ĄRm�ν���X��#TK���!A
`,  �|�,��-�]l���c���~�V�%��pT��mٗӾ�H��x�?=���o�?���x�&���w��͸���b���R�P�Y�ג
.�?���3%?;.??�,��x����V�Ƈ�x��_�N�8efJ���:u�:�H�r�B8:LB���b�R�] �J������n����/�R�;Z�z:�������<��Gc�y���2�RlƝ��|ڈ���p��^y6x��v��}rY9&��;�D{�H���"�`��5|�b���PeeQԁ����$,2!Rke'%$Rm���ח�/��i�g��/=�ti��xȩ���x(�p��x��!�����L��l>���lv"�i�Mtu�ϰ7����a�����������Y����xg=��(>��/��d�p�����y&�Y�a����ϬD�?��#�;pqRg��\��p��9��?�;���B��Rތ��ܩ9$�:�TD"ɖQ��vJ�D�IQY�R��T�eNN�J�VZ�£�� �P{}���:���n`f�A]|��x����uוu�3U��ݠ0�����	ߑ�ظ�!�.�ل�$ez�� ��<���(��K����˒���m},�ྈ?uwfܦ~:o�~fg�E�/|g,t��{Ѥ�k'����3/��,��s��Us���7,�E�����`����œ��4������e���l{�z>�`�Avр��n�SI`6"e��䂂�*;�6P�����V*�뷒��z�> Ǝo�:�o�	t
L�s�J��Ӫ3�{�_�3~��x�z�����9�;�i���2�C2��A����r1&��L2A��\��[�:��½d����GM�C��p��	vD�zY�xq�����]�p�Б�9Sf��-�����Y�>��}fD<?k�{˿}���������o}���Y3W�8��Y�^�������[�ޞ�⃯?��ϭ���peGYw&N���ڤ�4��Щ��F�j��������W��~��x�v���9��h+'��(HF�ag�吪L�%2�3�6xff� �Z��d�.�4�����\NF�=t\�.��S{J�0l��a�T�b�����]cK����<��ܽ�=�A�r���#�ݻug��ټ�����}m����C��_��_6i�lފ<�ټ��4�ϟ����/�\�Μ����~<r��}��_�4�w�X�%>;w�<�?��� �pw �A�c|&�%�1v�~�x�z~�hb]�DN��˶�p��Vj�|�? �nh,ok��VY0r.;߲"1P@�r�0�pgcL �Kȅ*)A��M)�r,*\��t��58.W�B�r��4L������]�Q�Pc�Z��F;��N��bg/�?��n���Lz��k�Κ�ޗ����~n6����/���|�p/���)3x�g�b��]�w��~���������o�����h�k����IC��W�Y��?l�M�3�ǝ�%0�\�$�����6��מ\r+b
�j��4�j^q��[�Z�So^��V�^�s�����В���iw��rs����r����������� ��F��+I��gF��E%{�e8F������)Õr�-��R���~���|��b�gP�0o���t����q�^��$��8���^�h�3�����������S|��S��_��"��콞'؂gzOOK��C-����4�Ad��	���Է�3�lM"J�{)�Xp�������6�쪷KM��|�;�O�q�|^5��i�W��~(Eg�l�u)��� 3��pN��:'���$y�L��$�-�%��U��T�q��.�Ɓ��J&ccB!��&ZQ�w�`�?��~ޖ��׾M�[��.~��g�{�	�}e��z��_}�y�}}��_��ͣu����,���׏�{�����Yk!���S7��*6����#j<���+�e�-/��B����e�w���C�[�]�O�@7.mA�ˑ��#-��(g���b\
w�y��^'�f����,����xD��lQlu\JEU��O0E�N��]���e�B٘ T���u�	מq�?��fzY:گm���ﯮ�;Z,�h�w@S>|�pɱ����#�1e��e��9ﮦ�p���;������3e�3���ZK]b���=���w����u�iُ3���	FWZ���K���ˬv�׺g�=���o>Z���J�J?5���:�ګ��B=R��B���q&g3�$IIC����O��%U���3�@.�������%�r�/�t����r��S��j��vK��NVm����������n���bi2�U8��]q�>�̈��|8����텗���b�o_���N�9~��	#h��E�N�����/�����y��'n�<K�8�Ǹ������Q�	%Zs��W��4� ���Q���G����?���&�MM��3[�Pé�n�憦��x+��)D8ҙ8�WU����)�Y���
cLFp�"6�+O:��k���>���'Rsv%(`��]HH �fw��W�m�Vt����O����;k�Q?��Lwg����W�,~u��.:ʒ���L��O�[l�����^���m�'�-��Ŀg����x?�׎;m���3V.��G�h՘W�{1�׮�g�6n%��ȇ��-�qBa��,�{>��z�����������Di�޽�t{O_̭�\Qt�x���'[�o�>s����ҵ�K5YB>�/�愜d����/U+�(�Sg��*JJw�H��V`L�c_N�N衁q����KS�^�U�\6ƁJY
x�@����?�����wFMZ�d��C��F�Gn+)�g��Ǒ֐��>�0y#b�7G�\=��W��]��p��nÇ���vĔ���O�����O#�	S(����jҿ�<�eK���W_����c�w\��Kk���6�{"!�~/�\��*�\�V[tnם��eT�n�Ʀ�Fi������su�bw���e��ʨ�(;g(����M��x�Ҩ�Ց�($8�|����zl�^��1)�U��$A_B�qE�9����O�@��@z�ə�;GP֣��;B���ܡs�XB)����Ng�_&z����������� m�+���M~i�9�b��?��W̚:gܻ��􇡧��Q�����n<�˟��/�P�u?4�/��kʗ�>�d�,�9�ݷ׻���O����=��衊No�Z��p ?�^�I�O"��AdGe#;m��#��E�o�@v�p��l�c�Y	I%mnyy��Cll��M芪�˫�Rv�%IR����GI�:2'�;���J%SN����{�M+����`��A 5,H�5F=�D�?(��?Z)q���O�A�mX7i��^�_�i��9=v2��й�}w^��o}��}�{�_�r������{<=~�ܠ�����~;m�h/���E<���}I���c��ϳ��K��?w�J[��������u7'���j9̍���RIe�H�^��FF*��E}g�R�H�s������H}�V/���d��P���w�pZrաCk������i{�+ʳ$$*�Iu9��� �/Z�+�jh��:�ե�,f�L��̃aFu@8�����������۾��r���l?��3j�xb��K�V��O�f��޷=v2�n����-Ő�~�q��G�g�<���-�#(�!8hJ_��#���7���p�O���+A���Uj� �u�D0N�;q�%ԑ2�ѐT]Q'��_x&i�p��*��$�,o�$%5<5moꖨ�c�B�@U �ʣ�J��I�2�\z��d����3E
�ۅw�|���\%)D^��K�E����m7����p_2f��-���!�,����F�f*r�0u�2o��ԭ���t�>����1F��c�ǌ�#�fz8z��L��Au]&�{���Ry�6TދC��¨:UY�����L!���	��)RbQ)�Օ���ه���&h�D2�R*1�j�����r�	�J��K�T��
��1R�拰N�ë�V�:��f�$LfTK/9�@`�zأ����nZ��o�#���{�3y��u��_F��*t|څ�Zw��wo,�z���;M�}��j�7�x�m>�Ѫ�>Qg㍮x�"�{Q�Df�t3�`ޟ2	�.`�$ȒlW'��L��d�ȯ:�W�!��e�L�S�=�ʓ��p=�ɳqi�q[�X> � ���jCQJz�Q%¹�����%)�
�S�Xg�ے�E8�H<���_���� ����/��wi����td��Ch��):r�B����۫���G��4�G�.߰��]�ξ�B뮜�S �f���|�r��~���A��ν�ϣ��Ⱥ�q�`6���1�u�.% \M�b�r6���9�Ea�M�:.)�T��akB��c���:���J���*� �u�ˌ2�A��s�l�����p%��`\��;?+o,V8,�yP�]��U�R�ԘE������7�5���@�k���#� t�p?1M��1
Z�4��4��\E���#Z]�
M+g	���ֽk�u�g�T���X�Zwh��J�\j�jcӓ3cX�_��j<p�� �ë
v���\%!O�`6 SA��<���Ȅ\��ʉ.!�*�a$ %{���k�RB��r?�7�e�ֱ#E��:EĬ�K���ć40lС���R�CP����Z3:������u�}�%{��טq�h(����q?�8-h��%hf�ȵ��葫��0��ĺ×k�JB�6=�n�Ƿ��Sw�}�Bl4x䚺��}��09)�c/R�8؄��Yv:߃ˇ���a0�Z�A����d5f4�!G���	쨺��\%U���x�I�P$�k�#��ѕ6�2J1�d�^���/���P���a�̊vg&��oj����~�aƽ�vaa�y9~u�*�k�ĺ?J뎨���;P�3�Mw��s=b«�R���8<�����6 �p;aUz��yh.�Q�8��(#�e��ud|&��p<22��p�q�����R�ׄ�3��_��/y�.3d4�꣝w��:���[��CՎ��Ug����r�?�S��ErinF�JH߽�Xw*�p� *�����'�{��n6�Mfn:��PM��q�",WPmRq.�����4(d�̕��$[�_d�B�	$�P�RC�C��B����=H�cWZQ8[��`bl ކm�C ^�I��镑!K�k���-U�HR H������{ʙq{充Q��z�U[��l�!g�+�ѐ����G�p�gq���N�O����d�/k�C�7 ��z�+��@�˺�i��Y�R�M�%0|�����=�}|��C��4��b�T(J��fKEZ�>e(8�l�i�H�68|S�s��%q.�L6���0��׹ܪ�}j�Z��p>A�Jʔ����c
&�#�B"�͆�=[�ݾ ReLDz��ƴ
�����vU��nje?}�
dݑ�ì*c�?^��7,D��j��t��-.6�Է^	�@�����#n��9^�
o��ǯ�k�6��~[!�u����-
�VSS��������MSx������Ltd�V��Y$�I� Q��Ćh���`"aT�jپ��,!��}���R��
ʢr�=0����;%g��gDBᇜ4�_�!_[���c�e�[T�t������o��t>O��di�y�J�c����i��-}ڥk����Y�=��-zq䋯ϙ3���QY��V�m>�"���E���X�2�7Zu�Y6	!�3c���Z����NC�3�ז=������@܁�y���1t�U�8mzP���
�Q�@Mj0��Ыr���@z�A��ۥ���={����1����]�r��=qL%��`ʹ�LƗ�z`�-�)EJ��Xu\~i~vrIJ]F0�J��7���-+���'���$Z��B{�;���t=�a��gg$^6�����L���]���1���FW�=ݷz8�#:���2���P�N1��Z*��Di�"	�Q�:���+��	N��"Ele\Ec}�$��8�߉;0]�^,gb�P.9���P��Σ*-U�#S��w�d��%�FT\(@+ZOYYo6:�[o��2���V;��=m���t���.�}���-o��������}���;��v��p$�_�;F�e�$)!4����K��ϕ��!�MX���yl�K�b� p�vAJ����p\ʕ�\#I��ᑒVi��KK�IF���J��=���Px�~�ta��چ�[�/٢kj���Xx�Վ;��'ĝ�o����f�& "�`�1	�Kq��RR��T��c��b3���nNO�!5�a�s�1����=y�̰��U�`�
%�k�vBU���3��)E���=�y%%����H�V J�*s����v��f	��v�x��^�A�'��N_y��ͻ�4�jF��4sW%�?�������r��0��@	�/ŝ�ʒ��e*:{ /'�loJi^N���T�:_�+bnLޙ�1�<T57�hW���+���/��U&����ﭪ�8|89;�19*S)�i�Z�Q`u�"�,O��k��/����Y�\Ϡm��Pa+2��Fg��o��'����`�IJj�/�]��-��ONΎ�KI�)HNIK�-�n,;&�q@�0��5y9ug!gƄ��'A��$�(�Yv�Tp�:����ҝiy��32���2t�G-�I��Ν���y�WO"Gt�!ȷ�+4�8DK�πu/gƼ�,�	��G%�����A��B�/��y�dgiʞ��;wB�o]]���4}O�Ti�m���Y�q�L[�5�"`vŝ�>6ugUQ��Q�+5�$��:)A�������H�C��5���JPz����O��-,l���7Њ�Z�iMl�m��=��8ф(�����	��F	w�@;X<))+J2 �� � �w�pWڮH�:A�QJ��"R�4<ogN�LePAw@^"�e��ٛ#�6xr.DA]p��$�v�g$)������%�2�"A���C�5��L�A���6��s����ѷ�A��߉��[����x�����uw��Y�f��	��G��hhYjg[��.��HP-*!�R!'!R���L܁$� ������RB���h������c0 �vR��*����偳)��A�H�k�ᜊ�{��5k�8u��k����m� 	���Y�u���%���e�-9�\�z�������f7��~֛W��L-d����J�͆��M��ٗ��]lg�ӨT*	�� 
OB/�������Lm���x V��P�Ɗ���$�@��=I�KI+�<�$gcT�S���#��K��
��"��:���8Bh��ݮ�R��Xa����4�ױLEt�����������^~u�3�G��.�����z�c�������R�Z	�T��)/�UI	(.bAb6@�ɰ�W/"l�ۙW��A�� �R�sg�!�!����lOŹ-\\$bC�;֓u��'���BE���5[t2��w�>���� h��T&j�� �v���M�G�]]��`-I��s��^����c���j��\���zĝ�<��o�Bgxo~F^�~��߰o�����3��_��cB��h�2�sv��Jt*��
��ԦMz�A]��r*��a�R��8o~QY	̈�Uc*�Z��0�.S(�_�����|�c���4(�@P��af�Vl7��U��n���{+w�VX��E�N��c�����.�~��?:
�(�����(��'��n뇾����3?{�;L��Ϛ��	��ɷ���IH&,�1p�.D�TW��^F&�TBn�)j�I�Co�sb׬�U��:pW�tRaq�����]�ه�p	"�<��D�J%�u$!�2ù���<ȡZ!����7v�w�a ��TK��[-�e��|�<�^kO ����^�M�a~3�6{3�����>�-���Bf��]��e�9j���˗��	uӕ�N�'���'/���ſ���q�a�B��a�$BC&��)���M"1�Cz��d����HK/ٓ��љ~ ��J�VU\�S�K?��1����E!��|w�R�	�q����!��V+DE5�|���7�|��G�"�n����/~r�j��۶�L�o�kp��۷O�j��so������х豐wG7Og�o��yp峾y��m���]^z���,υn��b�n������� �Ő���t��1����~=>�����.3D�2��� ��>���*5�F�Q�J��n�&;�<ܘ��a�1��b��%�F���EJ4">��麻p�s�j)DI2�[����6(dAjA�1m0�b���1)w���/ϲ7�mVϸ�Yg���]�Y�O[xn�������u�;q7?�xL1�b��/��`���<Z�|���4�:diI����>�����h��>9�v�_��N�]0x�F_�_q���n��'՜������q;��;P�H���q�ۙ�h�RuG~�JF�4��5G����D����v�'ߝN=.�cr���O�v�ׯ$�P�`
��x�y�!��l��씅��33�Õ]J�W������k'k������gX�#�uͿ�f��[�hj�j&ޝ֦�y,��ybk���YSAS�B�C
�jZ,Q_��E�}��sFN�b �G��pn�?g��ח�8u�j1�����s^��x��RH]�Y9yZ?�=P��?�`�&D �
I�1�@F�Y��V'�T�	�ش�q��p��ΎU��83��� �J��r8�A  s�s"���0��r��	W!ǻ��wpgB{H5f�Ci8�n���ƸB�e�#k�}CU��o<�e8Gw�0�wذ�\�D��7i>�|�Dh�]:y�����x�a�ړ�4�1�Hc�j4���Z���ɵ��Z}}Pp����P_�����y�~�*-z�}S@����%�_�#"�z�E[ؾ2j�|����}���m�2Nv�jN����uE2BȆD^��#|MT�]liIJ^YYF��a H'�d��E��l)��IO�]	�Ch!"�P�N ��0YbXz�ǹZ�G�z��a8֢�۰;\��-I-RF9�Km�0���l�zqQdL�QV���7�B��rv�g}��6�޶Jow�S�&t���=q���''�ЭV�&�z��������?r�p��ɲ�p�ma!�K7Ѱ�g���kf�i�А�pɜG}�N�>�KK�{N�������ɶ���w�8��ߙ�E��_�E��_x���o^>٥�hƻ���m�2�b=�l���Bl6NYZ�0*?'� 'W���QI�J{p�Ϧ�x(I�:�Q5�m���O��/��`�*�N�v�n`L` L)l
�޸�^�'�lۥiް�f �V�-5x�ѵV���Z'�ԁ�G�{�0�R��[/�Sg��mk�P����}��uȭ&bZ0��:q�0x:�S�c���0�>=bĳ��"��{qĈs>����G�SeZ_|��;�����`�@��P[׎;�MllMUC\Ԯ���5*�kg4���N�-O۹Q!�t��w�(h�	�
�	1���>�͹�CU�凞���k�ˍVTKeT��v������@�2����˧���N��qo������ͭ�ҩ1�Q߫���ֆ���y�̾��	����Y������੣���ǝN��~k�i�ڷ�Ad��nZ�U�{A/�cj��Μ"ٖ���(ȃ1
#��X:T��Dr����ʪQD�$(E��\	!Q+)��x�3���s���=��$��a���3:b��G̸�5��i�� �7�ܼN� �fܛOz�{{�S���+ͨ��w:��
c��͝��P��1�����~Q�ɣ,�n����w���:�=��z��������l��No��UƬ�2�]xyzi8�%i�p�M2���p&){�����%(��(�F�3�]��~�u�xE@J��?�QC�Qס��K�ȷa�o�E���������m�߲��|��Kmi:�������ŕȽ\�kWQ_�wܝG��b��BJ/���/×Q������_}=�6f�+��=qw���Q/Lr?��C`���"�Z����ݛ�컻��ZwN,'%;*2Ҙ��Q�1B|�.����ly(	��hp�	Uc���>&&Z����z����	�2b15{�5�y���q�|DB7ok8Ұm3�4�^, ��\�_���-�)�jX��ڋ7Z����ם��H��Ɠ+�ו�GN>ʡ�N7���N�����.��3��'�M��4��+>�+��:t����x�߶�}����������؋:���� �.�������y��o������jA��%�{�0-V�֥	�$��.6���odģ��lYBL�����@"�"c�R����e��Ws���b�����25�-5Ǐo�H�ݯԜ�	�nŕ�����߈��m:3��1f75�\Rpѹ^zC3�]ij̼�D�Z�ku�>￣M���<��X8z��oM��+�g8"�x��>?�1�y�����so}>�o���i�xv��1��ބ�?�p�z���#�ȸ;�T$���&Ҕ��������s�B!!ĺ�+�Q{�)�����B��Tt���j��ݭ��{?�H��	��:��2��p�<�1O��gj9��������_1�o+�4�9���#�O�����2}��9�7#z;�G�3r����}L���s6 8m�O|i�/��q��<�����X��=���.I�U��]I�p��b⡡��J%����CV����0i$x�2�4꒶D����0W�x�0��qoT��q����w�.��q2?|� �A��U��9���Uo�H�H��e����@��s���{
�0�(?yc���q���B�A����v�����DRY;��-�mE�q��+���K8|w�>�;N��`�s��#��q��I�,�JI�lJ�q>����L*yQy,9��R%�B����'��T��r��K2��_L��*R���w ��`vIO�ћ�xH5m&������p7Y�?����j�7���;n.� b�V[�Q(��JM*���bT}� ���%��L�L�%�2>���˸��IƐ�qQ
�/�;��K�1J��m��qp�L��eڄH�TM��Mß��O�[���;�n@h3[wH����� �H�$�2��*��1�� R�XY\U9��$��L�_FĂ����=U�Dܾ��ƌ8x��M�'RH)�`2U+��h�����~�Pp�~� �`��;_E�Lpf��8�9����%�$2�Q�7H�N�ʬ��{w�!1~$;<\ǵ�kt̘@���&���Hه��T�$�I�1&�F$���2�Djc�j���FJ$���	��A�ɺC�}�V�O�L���;!�ݔf�+�XQ联=u�	�D)����T�Ԝ��PB'�az$%��
~!�C=R�+Jy��qAL��v(oU ��J%�K10픈'�������wl%`p~��X���F�������e:�� �w�\�F"S�:�k���3����V��l}�GU	��A��3cΑoo4��q7��R�4�+4������[�6���/��j6�� �01���!��-ߛRwL*��D� �s�F�JZ��^U]VUV�]Q�����]��'�S��
n�"� ��c�`DM1�V���T������?#���1�Gz�{��oھc���2)�� ��` sD&�{�2/9e�F�Q-߅FR&�P�ĨR�f��gC�Ӽ����]���y�[4I�H��w
u�_|
zS�6�{vf�}6���S��u�Z7����p��Mz��xPH�e�	.�����n�KO�?���I$��R	��
�J�KZ�u���p.��ֈ����e���� W�ߗ�%sx�l�)ܱT��BG��t���_�B��"^���?�Op�w����znCy38����*����p��Fj��dR��0b �D ��e��C��rq��|�"�|��J�ٗ��e��ϧF�m���1B����@=U�_���4IHG��cy_jA����z9��q��U���3�x����=�	�w�&��='BJ�m�r�(�"--����CC ̦͒�8t�eۘ'�(��26��xx\rUY��o��|<���wO|ޯ�F�몷��P�f^9Ux��EWƛ�[.����3�q��n|W����S��)?��W
F��V��@�R/4�d�ć��	���J�*7n�e�dl��lzK͒�
6W#a�������C����#�k��F�` �1c��e���u��Wjv�w�|��o0���D?�k�vz�i��ݔw�g3�ϽI��U�'��*яZQ��F[�E*9�a!l�l�ު5RyGk�^3�\Qۃz(9y_R՞p%��p:���㙯���?7��s�~B�K�����cgV!d��l��vc:�u��f���y7��&Q��⍉,8��b��c�ӥ3ޗ'N�=LC��֍�`�Xg���m��
o.��eA��[7���մ�~�����#7�y�wn�����+�՞b��g�/ηha �rc�<�}m�u�'�?�\w�'㊬�:���p�4��R�U$d\��� @�k�(�C��غ�r��XH��p_�6���z����9�ߨK������,��55M7 �7���݀&�hi>�0�u�ĩIA�kkV��n4�ԏe!��������҉�O�hj:�C>��J���ŉ�ڦ��ҩ�G���8"�M�M۬��]x����|aK���ň���x�6�}�Hx��!��vA�D�x���T��,�5��4�Ҟ�� ��Z!�MNN[�S�@"	�TdU�%�\N�.��9r{��[��#+S�b�6N�q��w������������NGf�:���%��0�\0}����g^��`��Ѽ����*BW�3�4C�]�׵�N���
��h�
�Н։ht�D$�����m��O��䝩Y����ʹF��//Fh�����[PTU�[�yَ�o�UP$�|b���'�͆ 4�qr�<�n53zŽ���/}�\�����=�ci����S���c�z��Aa��v���J��L`��T2!�w�,A�k�ң؊��"9<��#���ɖ���g���=1~����� Ͳ����N�}O� ��}4Z|��po�>��h��#úrW�  �{} n�����"�c\ `J��` Z��j#�ɓ��� ��p�O��?��lT�<O/A&�#��U߂l/�\��9�9O���M�����lG��mѯ6o��sG��`��}q�ኢ�ZŦ�ga�x��м�J�K�eL6�Sɔ.֫3�Wht�ƺ��r�p��C���^Yl�|�x��qP�/��v�~)�ý?���&3�b��ˬ6�oC�� ��+W/�Xދ������9��jd�[ *\>�	?sx�J�ww
��p/��8���\:u�j2ӌ{���."Ɛ�Wk����]�C�&���{�f��$ŋ�O���w��҅a~��	��N�ՐU��w� ��I$���SrcH�Q8d^Q����XSe����Ynm��(�!wFL."c��[�� �Yr34H�T����J�,�],���)"� 5P
4Sɞ޳�9�R��xv��|�g�o���|��:p�w.��.ݞ�y��>{�ci?=nU��QB�I���i`��^
Z5�����>3ĽE�;�>�Jĝ�}�\�*PU�O���᮳�x�J�Y��������Qtw�����>��F�����:y�^���cref�/ ��w�rfF|Ȩ���Rť�-�G��=��L�Plτ?I��^y����SR��UsX^i�R��%-�5�sd@$՘�INʙ���7x�u<������5:��~��{�%�pc�S���V1dܹl'#���>��;�j��8��V����is�3�b�l�S�.H��X(Ėt���;�j�}�,�9����Z E���n1�
+��{+�������*��� R� ��b����,�	Ľ=���Vp��T��"�R�� Ԇp�ǋ�-�6ɀ"* m��9>33��?4st-�S����*��P��� ���G�>�i��� 33Cb�*�B�����c��f��σ_E~v�2�4U�a"�%��aC�,*H�g��Q�ʏ%aH
@�z�L
�7_�>�遟_�b�#2����_��L���B��𭪱��!>m�o��������]�?�d�;�����-�#Et��4EaC"b�u*
�Zy��w�3�m�+t��j�C�HC�� �� �%�q��2pm�Q);[�GS�t���<.��=�;J��� �H�Τ�����3��p�S�Z��~Ep���P�M[;�u�;�9(��EѦ��u�� �Pu����
��^Pu�UeUF׈A����I��R Ax��mI�%X UE��.Of ����e�V�Ɲ�<$i[1�]y�+dQ�<?$�����|���h�XT�@mR�vT�y�i�k)|����A��Ѽ����R)P�$�pw\xL
�gnY����v���ۻg���m_ ]��1�9.�'&�܁���އ^����;?��O��r�س��3@nY4_Y)��G� ������]G� �nu�r��(���Py�dEBvч�c�F�G�]g��[P�Gk�W��] ���x�N���<z��p6?l�:�B��Nw��©6ʙ/´_��B�X
u�\��-�jX�e�ئ� @���z_��=c�]{D�Q�$[C +��)�������R���y�@Vl�N�?��&�;�kk���W,���^���
iumx0�t]]��$������LG-�ť�:gq�Y8/�.���xϫK�����4����dd�g^^��O���ڳ�Ͽ����>��A7;>F�k�g��q���S/>���/�|��/���=��S�Gq02w���j��m��7lyP�����+Ih��y���9H����ZЧn�r����:ϕ$��K�	m�h.�UU/�}�Ɍaǹ�%��ݓ�E�H.���*��(M��PY��-i��UѼ�'�{=�T4x�A��"�a�x+��Ĵjw ��拁�ѧAZ�@�-��u�L�:�{� ԭ̋P-0�Ⱥ�ny�+ӗ����O�}��^?�ǿ�q��=戱g�����G�|�������Ϗk�WB�����8�w��o��$b:�NV%g%p٤ýy��ff���P�M	G{�M�Mŉ 9K3�I�D�=u9z�4R�:�Q�4fET���4��Ęb�����R�����h��}��\!T��Y�4D|Q�A��O��3ϼ��՜��so�k��������{����"n��������?}�%��a��%����Z��s9�b��?%��ǂ�&��0��<3=�. 0՟J�$�2?:�{��~�4/��� S3��ݶ!**�{����᎒4���z� �+�B���[� �F�\� j��`d= ��rU�LJ�Ч��gmB��
m������ K5�c��`rz���~e��.�}�$��ѽvL*	����M�<�����ړ��`�K�=FSb3�-q�Ŵ��W���Iuwz��*$�b�����m܎�9i�)�H�Ջ4�qfМ�sfhU�+7�,J	� ������;ƕ�U۴�%Fl�R���,%�`c�MC��J�5:�i�u��}r�#���ˋMS1��||�ν�Y:��6F�ǃ�d��}����<2�oi�wc���SϜ,Ѷ����w�_�*jf�͍�����i����-q���<X$��Pb��'껗,��	��ܥhд�����w��;��Ӡ,��i��Bʇipߤ�}iP8a��7�+�F�(b��|�����W/;>�s�N3�6��Փ���p���w�o�?p����>��h3�K,1�ֱ碦�D��*-R 9ʺ�D� Ĕ'���� ��x �lsV��j ��u?���T�&ǣx~��{!)5�
��6���!��ı,�^
X�>�;��K�޹���KQq��wEt	6Y� U	P�Uっ]�7ə���y��ŷp-��m��}�1LWjoDe>e��I��y�/�18�\>���G���>>M`�i2y�J��$5�4�E=Ut�������P�@Cp|fu�vĽ(-��@�&��:쓢��7�t����9��[�	~+��pߞ��*��sK��e)�)܅U�;R'���9�e�<`D�������z�� .'w9Z��-����I��j^�&	B��VZ�*��>`Rqf~�p���jX?�e}��stƍ�ls�l4��i�ۣ�����P���LK��1ǟ	G��g��I�;y�� 4�4�˷\p�̲�J+�؀���>y�6+ x{6,K�*� ���\��w�u��k�s�M)+\��]�}���02����11�k�� 4�m����˓��F�"y��\�B��HĽ^�[�R^��ٗ�Da*>K�_�6Y�~�-3m���fi��;��A�g�1w��bdb�f��S_���C��f+�&6+��EXr��?�;A��t�kqw���\g�oY�"Edr�$��*V��^' 5�
�#�MY:�M�E���%xd'��+"�4�$'�D���u�	uMT���-V�ad*Edz�;	����A�ᙊ���P1�R�?�dE
�\BR�����<e��p���'��m���s�R׎��ӷ�9q�����ێ��w`6�+_c�N�*OV��_5��H�+"A�4EF���FP�P��(m=r�qL�����a]T��Lۦ����të	]O�׬�499���-sq���m��\������-��^l��o����&W�)�8���ܐ��1r\=��v3 �޸���I�[<o���b�w̞�׸���K�����=~��k�s��u.)qu$��ԍ�B�jt���i)���ܯ��֛Ѽc�����~Ǹ�;q��������nF��	��W�����@�X�,a��2�KL�D,�b&-���3�
��:4��0�z%i�9v�|��u܃߿x���g�3fOW�n��@8VI�����y�㯨�<L�(�����?�.��/�h��1}�;��ӧz$�ۚ}�u��Ā�8�����[�1�Xy�������i/4��@�p51���rcD�g��Um��,�}I�����ƻ���&�\7 �w���Fq�郻�Nx����[��,��O�yz��F��
w��q�+������LLк���L��U]O�Q�;S8:k��+����"D�.'A�*V�xfX'R�&��ɕ�44�� �G핦��*U	�	���xa���)���7 
E	q�X@���2�X]҄u�M��B�R���H� x�H)��]����\�*G<�kn���`*$���F|��/�����KL���71����l��̬�a,T�pRG�ݪ���W! �� �ݥ�wS��D�k���GMBBk_��)Hl���GB7t�"�q�hW׾*]L���D}�g�}'�
m�8�ZWI����j���֙��evS����uk���n b;������@W_O���_J*�[oE�ou�%/��g|�n��߇�>�|�	���m��uL׉�-!@Ӊ�83:�@�3�P���뾠�!Z}^zt8v��u>�����X�^H��ĂRp�]A�鬄Ju#���âv�+��U@Uw]�	��RH��i]�zcw�?�IHmae�wV�Z[���X6��v��/10����d�q+6{|�ؒ����qb�@�gz8�c�^$����oHhU��uXJ@�/`na��E �����ytf�@�O�l0��`Ľ���]=�`��{_3	Rܚ]wk��P��oPj9E�|icw)��v�v_<~�?�����?;���v�LJ㧦vc�|爱�Ì餱bD�|w�<,�rT�]8�B�m Ц�c `0��y *�w����m�Ȏ���nu[K��
�'w�u+Xz�k�w�#�---?���_ ml��	@���x�--����t�������ґ���;���w����o?�jbzqfL'�]�t��̌�����*���g5�ղWe��}��g�S���>p��lO ���l?y�ʺ�n-i=�Bܕ#��jp���Q�w���=ɢ�Xv����K�־?�Dݬ��;g�C��𸛓�ی�$C�ӊB�XC���U��w3�V�U=qXهO�����:�ǞG_O!��m�@�;1�{�l�C Bg�2Jz��BG̥�PdZ�Qm�Bz8i�K�]x4@�M	���̥�>�
��>	�Ԙ��p0w��������w�ƤdY$.Ua��t���n�;��=�r`�6�2~9m�c����ZxX�t�:7���J�Z����kɱs<QG ]���-���T�t���{�pL J=%������E�gw���Њ�_�p�M黮��%�N $m�jJp��49��y�_Xw��S;_���]2c:� �@_�1�З�ǯ\�8�%��}���~HU��E$��ooV�n@kJKh�����{��J<(�/�F��zO��Aw����� �z�Rlk�u4a��6���Gs���%?��ɱ�dթ�O���/�@����n'��T׏]��K�ܫ�6}5e�?�y7?w���s��6��1�4��DשּׁU�e�Љ%�%ȚL�oU+��X��7��lG�Z,�e� e"���K6�e�!VƳ"4U$�$���h�MK��&���49b��*0J�T�{������l<�5Ń�H��ht���A�T�%�+t��_D�&�K�pB.7���=�d>>�\s���v���a:̶O`�;� Y�\�ӏ�>��,��S�����ϗc���)\"�$�!�I�i,��L���o�L�
�k�}g��;ʜ�f����=O3��1=t�v3��t�rM�mK�pײ�111+�a
Dz&Ơ��jɿ!��O1��H�5w��q�us��H<��lC����'����ݷ�Mظ��ڵ7�L���}�D�(<�N'�h�j���HT1�;A�'��м�4
w��ͥ|�ڷ�w	�Qo �"�0!z!��Zl�'d���v��PS�S��*��O9��h�k,����3g݀���믿熑�n�'�����F^~�m���l��|���,kOL�t�0G+��=��Z�����w�M"C���_�}Ⱥ��ԭ�'�qop)r�DR�[��\��U� ��=�v�#���u��cR��9��bȓ�K=�S&� n���Yw�����3���������o��樼�v���ֶ�g]L��t����sLb�v�p�
�%x0(�A�U4e�sz��3�\#�˶��`�I�#<Ye�4$~g����䗖�������a"��dh��5�(�z߸-�9�h�,����:��N86�4��.b���"�PrC��"�i~}bC���R��:n
v�/+U�a�i�D�����wkp�i wF{�y��{�>z��-��9؍f=�7�x����1o۞����c�;'K���n2��p�w���+�!܅f�����ͩ嫕PY�哕�p$GY��C0�9 ���B��h�������ʷms�I�� ��ETK�kR:���ˋ}"���X M5��Ykӱ���E��P-a��'a�>f���,��&�J�����g�u=�0�����-�̻�!ܹKc於���?\<���v1�a���\��,��Ŵgc�* �J�gn����q��������B�	���@D׆)*$4InL|«�y{�ư�P�~k�!I���`�k���%ټ�,��l���ugŗ�ʢ�]%	�˗�غ�>_���
w�S����qm-�z���
皕���d���W6����PE�I�凊�ӂ��5
`*�	�Z�;cdw{���e�������i;s&no1�ӎ��y1yl{m >&�ҁ�?.�i~y�;�����_P�ė��=Ά�}[) ğd���� C��6�LD�� *J+ �,>u�n�*7ӄ(�	���6+�&&������"n� L��,��ڑ" �y
!@ՊT�0�)57x�ծ,�YUT�<�*�)��=���C5����9Oڎ�;����]��v�z��^��xr�N���{��֞�F˘l.���3��1��e�U���o�w�����/2Vd��{�F_ (�Yw���� w}�뷻$Q�>PB�T��ސ�ΌM^�J0��ȸZMK.ޕ��!p�JTLʭŉE)MS�L�<qa�0�A�*ԏ%p8s����?Ԧe�4�1�7�@��&UzF��̙F�p����3�ؽ����<z��f�q��;�����֜��C�����77F�䄋�wö�0�w�W}�?��RQ���5�{�Ή�4'�xaDDm�T�j����o��s7R���pO�K�=ݦF|H��߰v�:�	����XV�����BR>�6�b�J�.�:ܣ�G	V,��6m�ǹ�G2T�^<E�C��z��,�Y�q��t2rs��;��G;�}�ٽ_ϵ{�I?�#�}�k��y76g�s���f�Ǝ��ƴ�p�}뎸�{�/v� W��M"_����Z�YO�������#B��}�l��.K\��,�[�M�>��д�ƥ!���E�.p�օ�@�V�a[%a���h�7�uW3q�[�V��p�-�J
x�?T�}��G�:�{�T�����F�p粍5Iʸ~Gv��tೃ~N��Zؾ���v}��&����L����C�?|��^��;�%���n�ď�;���漢�����o��Y�w&@mTa�\9vݺ2	���`��z��j�X�Z�����:��j���Q�#%� �!`Z���#�0jU��:Vm��Bj��ێ��Of�l��0������o_t�͖�	����W�!?���>�{��O]�;�2s0>_���A�y/���ʗ��{SL��/_�a6�����������X���q@�����kR��R������^ꇫ��f#��۟��'3+�1��`�j�F�'��~�apgA��//�$�e��f�k��t47{���Pe�	K�!X,�����T�m55��o��� V��0f�Wf����)ġ�70y��>��q��mEΙdw:u:�r��l�q��=�b�F�6����:�Ͷ 1q�\��J���R�m�l^D<�2(�+N�� ��O^��P�[G��7��B*B�����/'Mͷ��ʅ��y ʫ�ރf��!.���w�}[<�ⶫ ���W�w�V^|
}���� �'R�̸^j�Yg�����gĽ��� ��z�{ %���������nKWec�J��L�Գ��4��tvz�=����69������! '�i���q}8�;��fd咽�6��r&9Z�aQ��_�_	/Gwew+��Z����oq�w�^w咶%�.�3z��璟��Ë`2�e/\s�f���^���x�g�Y�₷ς��t߼��5��������y�_y�ۼ������Y�L"~�+<�� p�`�'��}�S�����7/�y�����o}����o��k/X�曹7C!�����kּpMn���Ah�� V�Ż�/p���o�^y����*Zw�q��*S���#����b����y���Y�cp�7k�E�i#�T�����ֱ��΅c*u�ho��AS��D 選�����J�?R4h����4ΤRxy`=��gj��(5���~O[#�&mm��p�4z<�w�*�)攞^�\�������c�Yyߚ�U�P��g�����U/^~�y2/{ˏ��gL��s�����n8���_^	��UW#8��{���\n羜˳�NEp�\��w�}�t�=�\������t�M�n�8��UP�Yp�3O�z��:Ї����.~.�ݟY��lյS�Mn��˥~�䙯?����߂K�*c+�Ĥ���=Mm6H�j�D�oX�e���R��	$;�Ln��q���UYLR))�����~&;Z�9�_��@�T>�ӡ�;�UU��w�L3���kt��L.��3�ow��Ơgp����S=�n�Ζ�`n);����̅��qѐ���4/U�Bә^�����k�S>�E����N�̵Ɍ�ˆd?&Q��.1E�=������t��N�E�2i9���n+�3�}Z�ˈ��腺�ɊT�rv�n���l���l^���O�� ������RA�j/�����ZEv��v8�㞠�*<"� u�؀q�7��HL�3�qҴ2�� �EF�4Z�-�.NK)�_������;�� �|>,�� �	Fp��XF`�<�wY�|���H�r��N�٭5kK��"HߵN���9��;]�ou�K��̔^FjFjjo�(�0"4�#K(����8x/��X��:�&3Ce&p��_�?�x1X~ߢ��f��[Ă*���!����D*��I5W�5Y6�e,9-�D,
�HEZS����c�+TQм�,wU���f%�ᐲ�k@�}*��}����Cy�ז���� ���tȆ��&A��j�3U�ֺ�f'Olu����[/U�ĄFD�F�N��7�?W(.��9o^��>d$�ߚ<q���x?"���1��L�`����\,�Y�bZ$�Rr:������]DH1Rm�� ���YG�������� �Χ|��gbW��Qi���2���&���2�Dl0x<q����g�j��oS|;��fǱJ�g�	E���`�u�,>޸G����K9��H�f-E��vǸ�A˖"�HOi����,�J�Қ���+$5����(Q[�&2�(*38@3	1]���_$������&	���25�|�k�������>J���A���7,R�n,g�>���v}��EÒQyy�\P(��;�qh2_����)9؟����jPJ%���k&1���Q[SSQ�Y[[�l��8��ͧ(ZN�h}v� ��z�Gc"�"��. 㼑��9>�����ZөA��=y|fł���++��D�j���y���[
;>.%"&���x/��T����!r������`�	���ul��)�G�a�4���3�b��@r�V�P��-ޡ
G�����Z�i˖�&-7��F#F��G����GQ�aq$őS�i#!d	�p0.���|�t=�_��Fq�� ol�Ci��_-�#�@*<PQR�ݦ�_�m�۷�����m�&�m_�hfH4�M�5�S4�u�q�?��&�|w�a���;-Ȑ}�Wk�]�,��Rխ�����)K��q����82�(j���1�L+3pp��� �/ L��R����o�/�9٪��e�i�H+��`*�&Jۯ�����,� X����g06f�_������M�F[�@�c�~�S?��m1{ƖD/ݖ:�|~:Ѽ:�J��=G"���&cg��I�''0����⤵E2ZN�Xd@�Z�-C�D��90�k��$_@bmo��v�mJ�#TXY&),,ˊ�D!��Qҿ�&�@�1V���*�����(�Ρ���f��;&.�*�w|��c�Oq!Kw]�t4��"�/�~&�x/Sc�L���d���UGW+�%�ᓸQJRs}#�b����)�/�CM0������������;xս���^g��,�PYb5XT�x���3���D�^
��S��@Y7܍�eo��[K!e��zǗ�Fw݃����%��!��OD�Yi��K�B�x�lqW�'�=�̓x���)�
����-[��U�@d4�`q����z�~�"ǁ%�MK���vy-�[���ݖvw�;j��9J���	j��Fwh�p�",cH`����<lFECE���z���KC��-�~mw6�1'p����Qp'N��Y7%�"���!��
�;�O��#��][�ip̗�p�E����-O(�޶��ͦ�I�?|���Z���F��ib��ʞ�+����(�'����eYf����\��ZSV^�n���z'�y�;�/�-��<��c�H�g�9�{ �9>�/ָ�&D$���,U&(Ҵ��1���*
��ЃA`g�>q��k��7�w��~�"���/���NL.��E�����s�/IN�=�H�0_�$�\J�oP
����,�������G������\����W�N�ir�E�|�\�	�g����<�bv������h�ګZ�R���|P����������ɗ�T��cC/�޹k]�b�Gޣ?�AJ����9Њ]�C�F�T�m�s?yQ1�	Ãm�ƒ�<�R��j6�P%Q�� �Di.�Ґ���[�wOFDf��̸��p�	�g�����B&�>i�.0���z���NѸJA�/N�z:����4��,�R����fd�V��F�˶��~��o��^���m�����ix�x���mkC^A�^���2r�"�e�)L��87.�ٟ�S�8pJE���}��3�C�.��(w��$	
���<v�S���R�O���͔���(w��������*�pP��%	������f�wg�<;v<}ˁ�'����_[7�I����LZ �Q��{EbB�D�a��C
r�X�P��*ن�rc�C�M�����u��h^��3D���"g���Cs�Z�˷{Mr)�����iUZ�����\�<d��hI�`�)И�>>u�{�J-,�Z96`���zw����џ?߻}��z���������&�4��̀�f5}����\O�'Ƞ"��z���`�./g�觝'X���o�Ӳ�qQ$&8����k����g���mlF�65�&�E�	�;ȗ��� Y0Ne0	e�LE�x2��Œ��<���_J{z��z���O�>��3��ce=�y8��s/�}��{���`Ѹ�sL�p����apH��>w�څ�.��t��goS��'�je���s�	D��
��}T ڀ�+- �{>�Ge��������=�1<(�y�����˗s�W����Gф�\� �HgF,�!��?����SQ��5�G�0�����7�u��S��d��G��ipz+%�)�R)�D!��/�a�����S�68�i&Ϗ,_�����ȁz-���?�D�
~�G�6G���m�}p��iH(�7V$Y���#�YR�yY.2��Ҫ�qo��E��x2Z���R�)�Pa(�s�~��ۉ�D)qgp@31�̽�|Ni��#����nc�Q1����v��p_y��à�6�`3��@{�`�ٌ����M:���r0�]�������|W�}�w<�ۦ��j��׫zn�� �kA���r�vWF��J_���^יc1D��\�� {���ī�E���c�˗`d��Bv���qν�F$�i���R������.f(F��K;��Kb����ށ�����(��_�&<�d2�QQ�d���6M�o�~��g�`�[ ў��P�7���Yqf�ja>z�����v��P���#A��Zh������'
'�r]�bqK��Rt�_�<(� �b��ד$�H&�ɘ��?~���Ν�p �D�E�_&PaF��/V�q�8�r�l4�����;^"�̝�~�-�/((|��>����9�g�k�kl�w������!� D�TYz��jݱ_� )SƬŭGb tdL����R�+��<�R�d��jk�H�r۸��u�,�j����h4��N��]�m<�ȸ����QScVY���k4Z
Cr���DGA*)���^BܧGs���\%$Ԗm�B�v�q �I�h��U���
ck�״�,۸�1O�ǃi�P�ށ,.����:
� 7'ȩ� `��ň��B�$L����(D�Z�%	�6���Z��>���&/<�9�ԙw��Tx�P���|����#��.Q� �����'����6�݄]bf�hn*g�2솮���#�CWkn*p r���˲6��b�4�56]WRAi{��jȶ5��T��D��s�9�A���A~ǈ�X�t��\�h�j�S�z�!�=Z���3�K�5cI��:��s���X��٬�����T-��Ϊ���,o�iN�P^RC�`ޓ�5Ns9	��d���+M��k��/��07fqoO�� B3�|�PU���rJ��x=��� ������!�"�G-w)%�$�ɫ��h��d���!��Y�F�~$��=����MN~���g��w]���*)�����JV��{��$��2&Y��/��Y#D[F9����)�����t�~�}p�r���*����c�v�̢�u|S�zPb�h������HQ��[��pE�z{y|�7	�>��mZ��O�x�>k3?���k8����%~�`��{��5�:!�&��ج�ڗCъ��]E�Nnz��X�D���w$(�妬>ބ��4��u�sM���`�u&�]1�v���Mq1��=��Ҫ5:-����wF	���S�"+Pd�E㎜	����컧7��q_*��ɨ��DI}�c�^����kￎ�
*��*R�|[w���������G��.ظ��9��S8�rV$�2�ܔ
�8^:��nC��� )��!���_��sAi�o��ͱ���?����
%���U�Dθ�
F��"��o���gu�����"�?����
K�⏷�U��^��p��Aޜ�P�����Kf�K��  �4�Zo�T �ah�ě�4�VG�z�ۺ�s�z*��}��@q�J��J����kx��^�<��(:*
�����y�$����dv9ôR�A��h�J�q�D&��p���i�ӿ����#!�Hp��e�v2��P�2��L8���!ƺ�&�iͰ0�b���Fٛ48�#i̷٪ Z����'���X*�@�p���r�~�յ�&��z ��US[JRqw|��&��v��vd:��p�÷6pak��'�9EHd<S@L/5Sn_�����tl�D_[o&@�q�e�?�"��[;&�'�4%_��F9������ q��ep�*��RC{�s�,�r=cw��[w~ q'���Go�@���H��54�T���W_�&�p*؇ؕ)Qxs]�Z�Ջ���.g����~����T����֐[��`� 6
�X8��q_&ݽ�Ar;��cM�{��w�Is<V1A�aOQ7���;��4�D���!�+=!������d�#{����Y�������-��dr���iW�Ùd�9���wi��:[��z���rC1K��n�1Wu:z���Ѯ\�%�L��/���}� qw��=3khI.g:�B���K��� �{�+��)��� �N���7�|w�D����M�;9�����G���&耋5!��e�q�M	Y��꫗�Q��,�V�����ܦ�Ľ��ŝ`Kp�;��*%��r�d����K����=����L��ՙ�֜/�'�qg�{s������o-���+	��,�9�'��w�4g���Y�oC�&l��.G(qw�eN�M���"�N �W����p�s��C�$	�Mp?Ƽ�ۦYT�x�e@��̰��~k1��lO<�N�s�zG�QaR�ho�</���hB��/���)��,M�l1�^��
gq���i+F܃�{��L �]]7p������ϔ,=���T��3�tѸc�59ŧu�9)���68ˁ[�t*@�G���=3�X�%ƽ<r�W� 8M[H�&�����ƌ`@�urw�\�tz�9� $��n��cM	 {�� �$������ pb��6_��>�� �G��#������?��FEJEa����eo�că'n|wM��75+C�6�崢�˅�_�����# �%�+�ey �{ۅQ)ݥ�K�{KNR�P}��� 7�_�;l�5�w�$�y�uG�%���ڦ�5Y�|-O�	�5������T�Q�oE����;)��-7[c�t|fV4��\QZ>]�_��G/h�6o�i��IuB�TEV3@yvF	��N:���\߼�bx�D����i�4'o<!ъ0>��Z$��75b��ޞ<w:$�M��=V��,��Y�`;P�&��/�C����u����bga<@lU����O e� �S�lSn�q�G�-.#V���h�0���C�íL5��5�����T�Ȍ$��5�m+Bg��x����(����2����g�MNTq�:��e5[�E�%E%r�N(3akMY��{����[2�.�˚ӝ5%��� {��;ɉ�kt W�x���N�wf��0	�w�;u;�)يMi85��w1"*�yJ�X��SO�<��J|�����J��.�}�p�k�]��kX�ҥ$yACYdz�1du��lsq��M�6�X��N=�S���-���;�3�ن�&�R��]���ht�k��(�5�3����y& 4Wv%�M�b�6CV������H9�����좢]�Gsx�j�m�Ĕ!��\���!�eN�(G.+�k�^��t�;���a���σHC{<�ܚ�m:N̊|�
�v�C E3iT���=���]��NI�=�	>b"��(�.J��ĩT麰��=w�V���w�<>�*��:&(���|%�<.�*x����B��y�@�H�bʼ�G^�p��Ml�:��F�U�
\l�ϓ��XV��\L�r��r~I�g�S`���UJrƐ��ߢ���cC<�z���c���s���N�=@-�rpч���w��p!���<��$b��]c�Z��,W�YA}{���4*�
�.Ý�w$r2d���Φ7��F���X�yWCߦ���#a~:�����w�xo"Օ�3\�ܰHVl�ފV�W���Dw֝Y��G�v��Dt�/�6Y�ė�ߖ1�Y��/�CM~�lU���M��8�,r��nÝ��?O:�eAY��8K���N#�t<�}�mq��]"�ȍ�gч!q�$l`q�KW�r�'��~��Oo<�"(B����;��������-��&�Yѫ}��n�lE8R�?���!->\�:yV��Ĩu��=T�yyb�$K��]+����K�·�]��a�ӫ��ԙW��xf��{�R�ȧJ�������|��q��О��x���p���BB)V�'�޼�%�d�}���^DI(2�Kr�"m�v�]t(?��o�\S����rIH#y
I� �(�,�  �2Ŋ��@AE���s��W���mk���jǧ����u�Ͻ� �J��-?���s�M���?���︺�M2�)Hw>1��jf�t���qfb\J ��h�!V���C�z�z]��(����I�B���O&!�$����>�5�����c7�#Ly@)�+5="w�Oj?P��W�9~.<6���!k�����S����68(�sa��@-+��S
��3K/"��3�� �?-x��^?��q��+�N�gh������|q[�VQJ��)c��;�?�.�\��8�����9s��r���&94g��I��>>R���c�$����8	dXq[��t�G�Q܇]�E��-�8���i���$��7W�aO��kx��[Gظ��K��������a%s���z������^��#��[�{��:�<>PJGq��i��xh6۾kv�W+�<QǱ�hu-
EB��ឺ��׿�ˡ����������x^�|I�v\�kVe�2�+; A{�Q�G5<�#���~VW����@̳*:o^�}Ke/S+��o�`F>��W߻�O���?m�9���Ӣ[���?]���[���u���������h�$��]����(�#H0tbֱY�6����/i��8� �B�_ɣS�q�����vUwJ:��3?���?�h;���_ھ�G����#?��ݱ_�ʱ�;����/������O��<�v�^&ށHs��)�����Љ�Fޙ�l�1�
@|��Fخ*%�Iy�~�O?\�*��K1|�;2#��H[��������z?��$(�ͧ���1�q�w\O�����_����*?o��M��Շ*J$ށ�;��q����`��舸��{zz�������~4棱�1D��H%�x�ٯT�+���/l�ư�Cw7��_�&�����Op�[��>�g�_|�|�Êc����V�񳟽��w����.e�ź�ӆ^�f^r���Gq1������~���,s4��{�V��}�,U�RQ³�
���d��X��1�qw~��� ��?�����w������}����W}O*W}~���S�~+_���vdb����c޷�d<|�i�C.��Z˻������Id��J�,��J�'Uʌ%�N�X�%��vݐlRw·�+�����	_��/�}��������N���;f���NX���ߩ7V���bvaV�/����ҏ/9�l��{I��M�a8���L"��R���}�Jj/9����)U+��-���O��������յ���_}��C�'��ŏ�ta��L�����8g�����Tk���I�}U�7�O��!���[w6�]�;�k���]�8��4�N3�?��Ɲ]mi.x��Nh�92��G�o^L��w�����/���x)�����~�l�{���E��`ΑC�GLx�xa�����Jkn)��/qIō�������o�[��ߔ�N�!k߀��׈���Y���h�D���gYBF����e�7rpg%��׏���?�J_�j�'%^y��-�\�w��<�ؐ�'��0�u�kcЛrȘ�	�x������8|���ڍ�T?m\M̰
����f|�[��i�ޑ�/��Y�+�!<��;<��wJ�Ym�c���.ǳO߼�m'��X�;2�*V��n5BpGJ�Q�I�s�e�Ʊ[<�X��!��4���՛4��6���&Y�gy�q�4�m|P�v��3}W[�9㌧��N�������j�@Hl��I��C����v#��[s�g6�l���2������|Yӡ���r9t�� r�{o�Y���mVtK�5��7�OV���m-.,��.����0��M�X��0�4��g��[�7�P4c�����8W��Y��d��S�wj�j�����ճI��mV�es�����җLjr��V�o�,���\���֤VKRE��[q�')�ै����;2sǄ����2!�����'{����>
��[f���%��Tם=��&�swg����Z�0L,���dS�)>����yK.�O���%/jN"e����U]�({$)�G�X��>:r1�1���v欝�i�I-�p�e�ӵ��=m3�WĥM��A��o�$f�,�>U�5�����kf��C���Pz��?Rx�޳����w����E�N��M�3�����V��~�ʕ�W/��W����}4�O�����J��Ju��>��
笾�<}]-��a��hX"]���_��ֺf�T7ą��q��6�o�͸���x�����{� �_��%|s9�rCR\���v�	�Z��$<$�\D�W���\�k�� .<.tq|�/�����n�˄Ex���������a��]�����.#��GP|~xA�@bI^�������°p���8$m��U���:m|YHx\@�	@m�p-�����$��}q�Q|��`p�Ȕ2��2�*�v�����		,�AmԖ��	�]A���-�qeN�
·d/��љ�/1l/����c���z7Gq讜�)h�?�Vy��.���q��F6r'��ڇ��{��מ����>���g��q|߾?�S}�����-��g���݉�يԦ+�%�J�B4,���w��aQ�tt�x_b���̅����_�U;�4�U[���\�C�ܒ
C��c�hpX�� 4�p��Oo�$>*)0 ,�*~�
>��.
+\�U�����Ia��Cc��Ի ��,�J�C����gD�UKmW�J0m%��Z���ע������fx�;=u^��Ш��F ���.
͈J�����G�el`9pQ�t�^ D����=P����^�Q�����akt��9�*�0#�l�eWe[\V�.(Hd?��e&��@�Y��7>��x��f��W���4��C,�`��~=��1���)o{������B�b5�6�ilJp'z��}_~��}����?�$d�S���7>z�:�o�g���v|���C{5�Ӝ'��rTRJ)�u�qw����A��^k��
��i�C]R�K���p�h�w�8TU��")�|3���1�g��X��廝��E��(��&���������V
�9q�}M�"w�]��*,�Wm���t�iA�4D̫�ǅ��O+$Er���$��e1 �[Cv���%�9��o�X�6 0��8�s& l�J���y!y���nz�]>X�g:�����фo�"�y�f���������]�P�Uz�*���A�bc��b�<���l ��I]��7����r�2\J�}��=㧙�L�o��@p��l ��ܻK�°��s�q�s�_=�&>�غ;��bm�~�G��?(��7��vߗ���A���e���G�y�*�T�{�I��_�7(/Ջ��5�����$���tg��O�إ#ӽ��]��#������;� Y^07e��	p|��,�4�n�Ir�gܫBt����e���cr�e��]��{�P�����wrg�&��іM�C�Ύ�6;��@O+)A�$�S��\��Jb �2W���-����nb`(NmIE7�^���"�'�"ͼ� qkf8�����k�UN�2q/o8`ad��pLw�Et���Ӥ�&ٗ|LQ-��.�,�ù̄u|t�ZU��U�4�U�OYo�7������R����S%O�h]�E���_ϐtd~�_�@��3�;_��R�%L��6B�'�BA�=��@�e�N<�@'j3���5�Qb�J0 �s��W�����5�a ѡa����Zp��1�O|˳c\�K찌SbPm]���\� ��44,wcqκ��uy;£�����X�`��$g$%�H�e<"��&�+���q��v��,&�.()� t�y~Zy�;<�i��ˣ�q�_�v�ڵU!�123�&-K��$�7"U�`��#�@�[��[쐴5u�uy)ݸ��s�q͟t��2>���楕�Ñ=�4�6΋<�UB'�Wzև��'��<��^i��C�S�<$��͡z@��3��-F�v�H�ĉ���r|SC9I~9	qb���C�^`>�����;�+qg�j�pĝ�wp�� �|9:�#�w�7y{�/�C�Ӑ�{y��H;�pH�����rx	�=�)�ƥw��-��4	�p���U4���sӗ���8���4y\A���s���qq�z8��n�v��>�61���}����{����\�iBO�6��t��C�#��-�����%w{p'�����غ�a�7�{���<o�nܷ����y�4.(Ь�F��S�/^;�T�T��q���`qW/F��/��X����
�)�.��K��0k��6L��At�7��=��Op�DV��Ɉ��ۺCb���Y�˼����m��M�Zqϭ�țX��]n��,�E13*+��7j��y-[��܉ 9m�xoc5h8 ����v%W��8�?�:�UuS��g��k#3�^�HW��g�%ہ�lX�k������K�� ���QS�`��{�^7���
'�͸�$-+r[i�����	,�;u3�`XE;�t�)���sd;y
Q������O"����:X���K�̢<2�H)�6�z"�3�ݸ;�;%P�4�sڜ�FCn�W2��ա�0�I_d{]ҳЊt��P�=�� ����b"�ݷH���=�O��=br� ����=%90�׊����
R4q�G;aщ���szp_�d�)�P�6�ݷl.r��;�g3�4]<�4%"��6�ވ� ҭE���1U�!�p΍���ɹ�P��`���7�釻[y�] �P���+߸�e�f;w���aM�5�~���V%���x�@Wbw=���W���B�#%�Ȃf'��n"��D��'
�ݓ��}�}nA�D�S�,3���U�Ȍ���f%,�k ���0�C��Ȇ��Q[C�r}u+�di��Ȗ�������}zd�����l��~�Ov���,w���ro������}KR?ܧ��J��4�m��ĝ]�n��D#]�����=�o��ZZ�%� !R�ʍp��7����1������Ӻ�����^\���&��:�et�^����J;��Дp�I	��]W�ݮ�]"�Y4�ff|PB�j�B"z�鍳��+q��Ńn�D�ŽY�R�b�<u����DAQ"���\\G5n�	���V��=U盈��M%q	�u�=��[���L|��:��g�JJ�2�#��veǅ��"��)�gp_��8E�w�EK璐������ �gW���kJJB��\�^�==��.`�����aCB�vGC��{���X���6���d|��j�/y��&�w��_W�yަ�{{p�bKɖ-!iQ;f���`�.`�.F���ބ��/2�TI�����U��.�
	����:��J6�tww,"Ӻ��������W�;�*�\n���,�\����=H�ՁaFu$��T��]�DZs���J���ɴ��_HФF��"��S,����Gy	F2�|"�؝�����z�ڤD] ���3���~�ˢ��a����!&@����X�=���S�L�i�s��<L�S���="4�<@^�)��Ƅ�g'͸���0����`X8Jٰ }���]���H��-$EV�hbLXvNr�%&�� a6���CF%v/�&U��n_�� 6@�<�< 1���Ӄ��WM*<׍���(Tvؚ�Le����VI��U�o½b)��8ݔ��*�2U�O��^5ݎ�����.�5���I����.Í<�8��w�e^Vu�D��H��z�s4�w���RJ&�����q�hvUqE�A�.I��՝��w��h<u~�P�v5n	d�ͅyc޿(��5Ym�=qd�����&�f!��,� v�>���#
�=�=���C��QӚ&�4:b��b_�{U�	<�*c_����<�Q�NJ�ʺ���H�ӬR��4?Կ�P�g�< 	��;/}��3O�9�-��۪ņ6�b��S�T�T�R�k	w4_���~�k�Z�[o��ŝ�6��m�`�~���j��,��w`��>��=?'&�Qq�}<���?Y�ĝ��<�6��լ�}*�� �^������5Ϥ��.���;��ˣ�����T���#w�)��b}���o�v�m�-���)ڍ٪+/��>����Z�է��]~�����֛7jj�7�����X!�d��R�IS��>��ÉГ�}�8�z��$�GH�{����>��>���I�mj�����)h�G�9�����cWN��q�s�@n_�*��˛�_i���g���yÁ�G�hBp�ڸ�C��=�/��=c������9e��[��O�?ub����L20�2�B����l�r����	���;�#�9��G��]9ݶ��֝fȢ�����(˿w�,�Q�߳���	F�l�~��fq�?��rc[�qGS=4ųI^����S`���H$S*�R�\I	�ꧧ_<x�����&!횸��4�?�y����vI��b[�m��w\���47�w�2���=j�yYnL��?l�b��$�	dr?I��k/|.�֝<�̗�4FqF5�#CzS&��;U��#5en.q�i�������ۭGU2J-��F��\.=q��-���n���4�z�Q�0�Ȑ^wW���Xǉ��s�ͤ�T��G-�>�%<�T!�KE8��Q�@�ƻV�G?]-Rܙ��P�k�Q�G�`�h=���ٶ��:�����������R�t\�%��y�1�LL�DR�[��ـ����ׇ�[���7��H���5gq�����ˮ���X<0�j^��c�*��¤�H)�НY~�'=�Rا�<u�F0��ۮ7&�����8��>��OY��<��5��:{�b!cB`�x����D�
�%$��2��ɧm<%�z]����^qR9t�K��\��������d�Q�8�3V�f�>E�;�=�C����c3Jc�.V16'3Y�y���%ԣOo)�T	���z��[ѐ�.���lg�s��}D
F�p �̊Bܱu�ll��ϖ���*���Z�u������k0E�����G�����\��W_ɆwӺ����)�hi�a�������!=�RO̗1�7�l϶�<����U��#�:	hd2C��1ēC$�F^�(䒇����Zp�J%����Ɠ�!�},O�կ
l��߰�{�?������02���Rf�fd�����+m����$��Ex��d�(�8�h�#"�
��IRϞo����Ǔ�$�+4>J�y�~g��0��5�'�PG�g#C���f���b�)K�x�
#w��bU��=���G--B���/�L��V�^o��_��r}i=���W��#G�o�8�k���]����ԃ�|����F���z�3���������sĆ���:F�z\�d"�i0��H8��P����Bm��dn����N�h�q�u���N�Y�`�7�����ZpS̩h�.���[.h;��6{�@_���C��� *�!1���!#R�tU�f�ۮn�����S����R�z^�:�j�k31�� �']U���z�~�X�w����N?�	>܉9�W��W�"��DF�@׺AT��&~���w���>��y�37�|w� .ԑka�I�"v���ƱH�ʫ�_Y�~����76�5�*ǈR�c�ش�TM55g��7��Ub(�_�,U�:O?���XF��z�4��	i���~|Cw�������bw4��i[>���O�-��2����C��4�@�gq;�pI	�E�������!�O�wR���i<{�k��c��>�x`d�>dK�]U�9��O��3�����G��n>����œMj�\���^�}�����-��Yi��4�y!OA��G[;��B�\�S�l��%"<㠗��Z����J�_b5�u����O8�����ft���	�w�qP`�qđ�>�E�@�L��t� i� ��w8B
Ux�ur�U���v����a��w��\���Y:Tܹ�n�n���g�<0p�.��ܞ@�i���닆�`���VY�]�Cp�5����k�A+��_4>��!��c���Q|��{�ß�rr0�.r�Xg4�hq�D)EH)�T,�����^ @n�;ܸ~��~��k7��_m+����������Z��R~�##�
()vN5�%�%
��ƃ�W���<y����O�i�N��r}�P�88	{e����?ֱd`0��yϞ-g�E�2���KA{������ kU~ʖ5��+»���#<*vcfʒ��qY��	����(�=^y�Q\��6����\b�n77!2er�\���Y�,q.��t���������5�$�$F�ݜ���gU82c��^~J�Fb�%�#&d�A�K^���R^0qC�W���dr��{���A| 5�U��Lu*Y�a��^*����O�-�N嫶k��TP'�vt�>��z���٣��V75ռj:z���ҝ2��#�v_5"H)�b�����r���c�;�7a6�\ y�c�ޥ�l�ǏM---�������d��ed@�\Ղ�9�;���$T�^U��9|���\�V]�kAzՂ�{u�k��h���kGr��M}p�߁淌8`�P���*��{$���E�E����3
�b �>��P��09��a��K�U�\cݥ'�
^ǯ.�Gl4�?��W����Sx��^�jg�:�'$�5,(L4�:\�oԨ��Qܵhv�2�T��u�zM�ٝ5�Wn?W��.�4�T�W�\<���f�jE��R�j:Z[:�q<R�t^)��"��T�W��ѭ���[�:;Oݼ�'"��ܿ���1��&����{� �KOl �-Q ]��(��
 0HJ/���u���Z�HR�S���k���%�+�j	�.�}p_�^�X�.�ْ�~����sr�-�Kt�i�L�p���j>�]�v<@�ւ�$"���K��훫���h�U�P�vH�@ܫ�F%��(��;� �K݀�� 0=l�@�K!n!ڥawm�3y�(��??v���-�isK'u@�Vd"�|u�5�J��!��\����@� +�"��7��exXf�N%��kZ�V�T�7[;�<�J��`1gp��]��)�4��>9����]�n}q/ȏ�#�n!��&4;l�ձ�jݽs�B�.��o�Z�:?ȝ[4Zw�nuB�ﴤJrK>����q���U�,�;B��Ҡ3!���f�e��'ѦQ݋��\��# (�w��v�D>1Ћ�2"�\�Y&�:�a��� QK6����(w�J�Q��~�	���W�dB⩄g�����8�(�(wJ_��lT�j� [m��"!YaR$S����r�t��֕?�`�����#vm��c���̒Y��B�:�����7�Y����$��������U �]���r	 ��L%O������wW������u��Q�e�ݷ��?3 ��ɓ7 MCnx���}|F��5M�ϝ�ik6V�|G.�D� �Y7r-sxZ��ʫ2py������� gw���ly(J�A	*�N5߸��x��h�T%�k�J��2�RJ*ġF{)O)n��-	�wY�(f��H�+��цF%�dR���Iv�u�h��D�������Ѡx=�J��&����'��
��J�-ۺ��s�S�]v@tw�@D����\ҿ��}�&�=~KG�ţ�Eּ����%.�wZӲ����瞛��z��G.$�G��=��g�-��IT����D��sX��×�`�(�q/�k�4�F�=� F�h���af�
ѾTœ_����ZkDBJ������*Ǡ��ey=|��_t<q���R���eQo�p�SE��Rt��I�j�X�R)~���� w}r�(��S�J��	3���ۺ��^��H�Xw��p��Y[8�u�����
�`JpO��O<�sC�3lE��^�F^��#��L�R�MG�����}|�v�]��& &!I�\�L���3Ór����V,9P��n���Iz�;];;\%��nу;��@>�o2۷��w�����N�<�B��Hw���h���~�� %�bt��I��*��^�S�Ō��O����	��P!ԈRDr�@��'�2��Er�_[�#l��ws2����Id�j�#�^���^���t�=��,Ȉ5өd �w�2x#�E	��r`ڙ��iXV��Qwz�/8GFU OY^)�t{���-	i����w��Cw�p)���-0*���x>@�i��%A�(7- ���+�� <�5qg�"n�˦�V79q����
�4��r��(��<{��i��ӷ�2:a,.�v�NJ��{�J,UP�B�����X�j�\Ls�	݅j%�mŒ�b���2U���0e켟�HA1���m�cۗS��5���i����P�`S	���Eg�H
ߊ�o
apw��6{�Ê�,���$�}O.|%�5i�vY���h�%�W�x��iG6���m��\�[��������fp��9i���_��{U$��岲������v;�y�:�Keq_�b�Y�El��i��ѕ`�(4��{9��d��B���u��U�PTKFfⷰ�۬a�"�?�5 �m�}��?�;Ь[+�1����	�6O.G����/b�U&bLMɆ���xB��d��ŗ����o���c�-�I)��8ЃF "�������hil�c~��J�T�D�v�cښ�,T��
M��L'���̟�+�fq�����9\�iu!ޙ��9�1��ۂ��,��//I�@6l&� w9�+a�V7�HE���8�|s�dM�i�'(��<srH�xw.X�^�YR���H�ŀ�}���?��toĝ(6��2<���M�'�%�pir�����l��9$#r;���%��=�)ƙuS���e��&���<�c��e�q)>232{��gp�<���u�p�&��<���.gc�ǚ�N�B ��=����K5�b`�I���w�zp��'�`����E��W{%����7_���Jgb�4U�������>j)N�&���K./��=bG1ڗ1);|1t���u�έ�� 8�3���<��LI+ ��J��<���b�r�3�~�B��8M_�k�8�>����Լ�3��'z Y~oݙ3�Sk��T���݆\��4����]��V�Y�p������R�E���
����L�MO�1aKm�֕�u�1��Vk���cW0otÎ� ����5g�M�
����X���ב�tk��|43�o�������M���b����~�R�@-PoϞ�|��Փ*�R�D,PJ%
���/�T���+5�J�\.�! ���2�rf�E���t)e�*��î-���a��l_�u�h���Nwe�3]KZ�PO�Βt&��B�}ұ�T�4���[����q�����Kh0��螋�)Mk:p��:h�-�l��%�i�%��ڋ�D��!�T�_��O؜�U��,�Z"��|�&{q��8(�PA�������q�b�ٕ�%Y9^��b��j�ҥV�ffw��:κ�h�Es�<�4M�5E��8��_�< 7(Ƃޛ�P�}����\=h�jJ�Dώ���=��L��9j{Wگ�Շ�;�ŝs�w��^*Q�"�+�>�� [$U���'�	��h��v�@�q��S�U/������ygK���*%��o�;��9�A�������a�ޭ���S!���r�kc
X6X��[7�`�w?'��Bu۱�~<JnO�"�B�9��G����>��<U�m�9�d��k-WZ[Z�_-Ew�����
Ep����_?n��^��}�^9�d��d'�Cm�Y�ě���a��̘��.��p^��O�7߿�"�j@����<ϳ�n<��q�J*�V�*��?|x���G�n������A���I����z��1M4��,�<�}u1��� ���1�A	�]�xM�E<��Ug����<��M�Ԣ[w��S�ߐ�ԕ�O�:���Y�R[�/��ԬT�v�o7�|b�m[w�Rb��ޘՐ����լc��w͑9����+�;�S)�}$U`6� �*���j<Jz�@��k���ȤZ� 8n��?.xz�����nd�2æ����^�h�}�٪�j��N������c�Vc�L�J(��S�Ԁ�{���"�ފSU�T��k�[�k�ޥ2J��4�"�j��+GK�~B÷Z:R���=}���Pd�Q�?<�pK��&�R=�9u�M���׿~;�]�Og(Z��i��[
Jd��:J:,)(���'��^���m�)�������u'=?������#����t�������z�$}�\�ۭ)Lg��RB�јW�o�޼��y)��B!~mH��9gef����'�b�q�ᾔ¡vs�cK>��!�Q�?P�pKӫ�?1ӰD:��N�BƓw�-��h��_mi=�vy�l{J��4y��э;eU_�⼟'��غ��#�� $�ˡ	죸���Y�e�իG��j��Kݺ�!S���d��n76�<<i.�I()O"�w�2����-�Im���9�]l~ǖ����A0���.�]5z�g�5?/������L.^L�S��5��]�`���%�ݼ{�>=����������>�}������(����ܩ�-Or�T�2|�>��/6,EO=1u����E
S�q|�w����ŝ������R3\�)y���y^C���b�d�o��;�l0c}P#vk9�S �ݺ�]��gD�1�R����q�Cb���0U�C��'�?Y����ق/̘3��덉[�(�@7(zޢƝ4(�(g���9�n�F��z���j����$U j�����X	qQ��x�q���$��;��2�D"���2~OO��z��#�s�֝�nf;��x
M�Q���K��������)�����ܔ0�~}$���}�ݯ?xJft�	�Vc��j�X1V$R��1׷�e)O�#�J�y�O�zx�A�I��@�Ϣ̭��O�{�]�^�u�C6��|p�>����ǵ�$Fo�w��i�gy ��%���Nv '�q�ٴ�Rq?�?��-�=.m@ܿ�'x$�N���@t��u��`�`��d�]&�x�H�ƤJ{��c��p�� 3�t�g����G_\�9��~�6����u�1��nqzB�
#`v�c ���544ܻD��,c��*��������ol@%�ؑ�}�Π`�ao�B_�b�7�S��X#x����ݽ������:=����;3nӅ3hfo�0��T�I���#1��~w�8-�����fg�M��'��$��"uS4�����n��h�4�?�����Q�W�[>O�u�J��殞���;9��y�u?ـ�iܭ����Ʈi�6����q!"���=��aЗEN\H7��[w �}�Ⲽ|Kh��`bx�6����ˢ>�½�El����]�c�iX��V����U�E���{Ѿ��y�^��Sv�33���L�x������Ԧ���xoJZ�Kp�|@�[���lji>QJ���sܥh�[Zs��Õ=Ƒ�Vb\D߶����g�Y�l�������>�?ĝ��f{�d.XS��n܃�/��*r�9���lO�븧���^��g�����kW��p=����1�^���ĊKC��L���FO���ﶉ�`.۠�=�F���Vɛ`ZUi�|'f�ŭieN�)���� �w�>�#���)[QT�,& ��i��c�{�6�fp�z�[d`��}�G��-�O��*�?o݅�)�T�y��IIOj$.�d+7�X�65�6�Z�}m���;X&.s���>߁��o����N��s��^^P�X`8,��l�'v熯}��iݸ�u�%N�*�����T�gGR�{��;pt*���/2�T/�E��F�]8���Ơ]͌�>���|�$bal^�2�{rJn�{�X��>7��[�v����W��P��p�v��r��]:X�: �[�������  3�k�a�S`ndr�	�거� �C����JK�=k{{��u�V0��=(�xO ���	1A��,a��Gpw��]q��a�@��σ���J�ꎖ	���k�M�/?q������_}�M��ݴ'%<0����{o��%�,<�3os�%�����{E��ތ{�=���YW�{p�����Tl
]���
)���t�>�q9�'���Y7z\���ڳ&!�"���<��r���)=�M`Z����G��9eKRX��4���}�(�HD$���C��#�Ο������Z�E�w�y�x{Mԥ�
��Y$����jAdmBf��P7|[��gfn	p"n�_��Y���� �O�#3�߅���xPw��A�Ei����/�S�����{��==]��l�Sȹ�3������b�L��:�0~�p�IHB
�@�$YL�"d!(PY��bA@[�ҲSqCQ�(
b� ����LݭJU��8~���c�?�z�\��@UpB��7ｑ_�{��J���Ef5�,�Te{^�:_ ��?*�;gwja<ݧýi/�j�Dt�R����;5�E㞡?\[]}�8��a��)ݳ�
8��4�m�{B[B�j���y��Zu����l�>��oN��T���\p�wmST�ZO�ɶb�0)��i�,��H(qp)Eo�� ��6}gdu��x�X�ު����*3J���))��Z_��U����.O�Շ�aUU]��Y �١������"�_rt��]�}����ʰ�͗la��<}���kXv8n�0���͊�n<=+��^�b�.�N��J @eX�N·v���@ʁ�����tf�T��_�w}�P����qЦ�P�����^.wGw8^~Λ5��E��(�ʇ|of����5�mX����[��~ŭ!C�j9���s��0��M��; ����+�Ҩ<-��}���&	0�[�WM�)�Nv]X��@V��W_��6��%VPF���� ^]Q bϑO����� ��C���kU�!y@piXV�\��}\����C&F��W�T������m�861�5�f����ً�7�������g3_�1����yik�9a����3'.��6å����-.4���6��T�ip��]h��l(�~���b�$���ߩ>j5�6��z#��G�9���e����:�����m�i����X��B�B��`�P��S�acXV
#��eU%�y"�;k:�S�c7lc�+,�U�V��V֘������{dZ,`�Ӟ�켼����_����#�{ik�������q��w��{����d�:�<A� �5�r�t<�+��޹u��A�S��͓ӗE�wsKT�Ok]]�&���Q�1�Y����`�)���]����6��G�T�!�=�V
`�Q��*7{s��4��d��ߝ��\v�F��f�{�9�S)�e��_����ԭ2ǽ�G�k:� ��v���j47��r�{T5��tZ�
Օ�1w����&>��|�Gƪ�Sm������aћ5�7�=4�Hŕ"[|Jȏ��*XTe�Ruw��L�v0�=<}3�$��R�����k|��,Wwww���o��NȔ�\���kS��6�}�u���W�]7�{y�2Z�T&T��ݹh����f��3���j���w�6� ѐ��M�=��	ʄ�z3w%��Ӹ�J�T���ce���ݽ�V�H�J�h�{�(�tݝn�"[<��ӛ�����0�2�/�,���T�;��Xy�g�eY�Z���e I�w�K-ΎV&l&�&�Q^���k6GG㏠,+� �\�tb�р ;����/�}�#F�Y$3�G�}7�n	g�d">ީ�	ܝ��?��+9���=�>���)pǵ9���h�����P���ن`�x-��aѸ���u��5W^�2s���x��K+KR���
"�O�N�;�r�\9�D��%�7:#�1���Y�D���p�,��y`a�8�n��LxI����f��٭�����tn��3����UFC������Xt�nݽ��N�Ģ�*'���c���ŝ�0���.M�E�D��4y���҂��Np?!�I��v�gڅ����ݴE$Z�ʗ�b�W#�.�zr����c�e¯�y|g������K����Аf���I�29��NQ����iц� �����5c��mr����u�- �7�^�k^�F�vb�^�����Z�wD'�!�-��Qy �1�� ZҪ �)ܛ� .{�
�q_�S`�^1mt�M#ˡ}�zL9�{ak0�6���(h)\�۸�)����94�Q]_���}ϱ.���Cu�� �!I��7���g�\�}����*��lr�Z�օ���`A-BaC�	�W�WO�2�پ��Gx|E�<�q_*�o�>���`�𙞞˿�u��Hw���GB��}��g��pHGH��pg����9��X�gw�fĥb��$����}�چ֫��m�����bw>Y�J�$f�R��M���@���Tks�S��<�?��U����5p|�4W �[�u%�W l�6��C����������[f�=(۰=#�hE��>��ѽ�9�tھ k���3b���c��O��:U)$V'��ᶸ�,������AƶoƲ�~u�=:/������c���V1�����G�22����O�:"!�_p_�0tH�u���z���q�{��:UFl�,#s�����.���n�0Odb��	'�����R??��;F�^0�+��p�ۇR!O�����}{;N�o���s���lۮ��ɏ�&������^ qum��+3m�@��>X���p?�4�6S~	m7�S��3��~�/1w����!���p/������s ������>�C::[������hʩ)i6�l��o�ݡ�"�&���	���9�ѽ}�2����M�ᓓ]E���)�S���W� @�
���)����j����c1�ck�(�/�2+��-w#�б�=tw�c|Nͱ��X+���KU�8��i�|b��>������C3�p�TD��<�{G&&2E"� D�_�	�h�!��2�?
!3���-l��;�z�\���x�c����;�n\�æ?�x��Sm�a�I
A���[U���aO.�R��ṏESPY�	�V�T���T�Dv�KL��,H�4���חE?��fc�)�a9��u6�}��x�)�NY�,X��P`�������F&U���[M��w��Z|�n_d���)�9ڹ�E�^Jm�>o_|�C�yk���OO��T%E���I�E��bu>%�=0�{������yS���_pK�ʳ���|�6�U�2?�꠱�[UF�F�y���5�!��Tp�+#�R�lSȂ=���"#w��%�����FV�E�~BV���[�[�\?��?`�:;S&D��W��g��!Yȃ'*�l����p�	�|Iȝ���B����E~�ו�<c�NM����i�ݟ��z�ߝ~�&ifsw�����S&�<�=�ɼO�e~`�]���ͪ1�U�) c[�Đ,��6?�g��)���x����c���lv?�I��J�vl�Dbt�`KdKg� L�����=O��@/s�N�#���DE�x.�Vr_4�Yp"xS���"��H�������\���0�����ag�y�'��G�'�d*���E���R��/I����wpV���U�5mG7j蝚4-�����"	[��˙
���ɰT(p%L�5^�ߝ,�'�G����X�s�3=�O�E�HLd������w]�fZea3���J��ھ�����=	q�+�r�����L,�reL�����Jr���	��"��L$d��>���a>OR!md3�[:�aM��Zp��N����_�����~�y�M���W�Dc[�FS1�X(��ԩhL��c��L�f����u�>8��%q�AY��ˆ��[eE<��{��-��lٱ�� w.��.�B�V�3��l�*D��5,��d9�K'�[�T}��}�\T��O|�����+�S�E|,�(b�㑁���l&���0��8�������ps�=o�T�w�<��iӏ+���.`K�����ʰV�g�| 4�\��0qq����$���L"6���}⏛B�	oNq��eX������v��l�,]l�bӮuH;j��o��r�q��M��E'�_�p��9�2B���ۧ.�p�!��H���x���c���o���"��%.^��$�l�
�r���F�_��g���-����u-���c�V��Aw�-��	,'wSAQ��֩�|?�\2����՞���<4X+�X���2CZnę�w,1����o���"8�����_��LΟ+ܹtx�J�o��ql��@&f���?f�G���)91F��o���"<�a;$�λ����
�w������tb��=}�w�xR��ʘ��|��ҷ?]��S����?�N�>��/�>�X ����^�Z�U*�Ieܯ�n%�qFܙ/&'wa�����6�N]��ӱ)��c�Dl������?����?��_�?9i��p������~8Y@�����'�y[������|���s�"��-�J��n1�2�@1'����E\o&��ӑ�_���0�������)p��O?|������ځ�$X�I��S�3�4��QS�5ݔ�B�oO�\������E2��=s���m��������C�uT0qɱ�$��FK6	ҝ�L^��cS������+<���M�QÝ�X�����*bʹ������Pߙ�P`����9�YgPo_ˡp��ih�a��L���wTF~qc��!�z�a�@�W��v��TA���Dp�Q�m�����At继����ϖ8�z��;gW:bW1S,ƞ���;�1ﺢ�������e�vV�P�I5�$eW�}����se�����)4ɟL�ZQw ���D	<��^:�Ao��e%��y@�?�dh����9��W��N3៨���xm�*�|* �ɹ��c�ϯ����B$�Q��t�����eb�t��J�]�����o_�=�}����L��|fJ�ߵ�p%�H:z`p�]af�;I4&�/����H�2��;���V��|�w����${�e�<<�Z�'-�����q�O)���罧eo�d5,͗�y.���lh<d�����e�I�;��0 ��L����Ը�\�/b0�	9���B,I�s���t��3>DG���u�����x*�q�1|�&�&�oH探f�̀չR��j]X����0]�a/|r�KUs�.,� 3���uY���n��,���ڟ�ץ�U�y��NU�ּp�-PT���pO{Y�)�M-?��OR�����`@�l�cvO��R(���R�&2ڧ�b?�jJ�7L��SeTw%y���0ȾT�|c�F`A-���8a�'��.�};,�
��̗���������$�'7�xxWѱm`p�;�ORw>��nc�B�����/ΌW}��LD�>"�Đ���/)٫ZO������\���5jJ�
X`�A����۰H���A�� Oû%�
����3�ء��p8��-�`c����PN���{�=9xUN��-ini1i� ���+<Q��N}]D|��Cv��,
�	n�,�G�,�E��7�;?���C����J� ������������#_�sܢ8x���B�l��*z>w7�;f��}4@}���nQS�U�tncpuV�v
��7��^����٣Y����H�6����#�W����4�P��1pv7ia,��$��f�{��6�@߼��� @�g�6�S �jc�!s���p�����ϞI�G���r��XC�Ȑ�L[�:�j�`A����ce�{ꉌ)�=�9���h��O��&��J��_çn����=2]��c��t����	wj��Gi= Bی�#s*���jgc��I�W�W[AP`4�,�Jb��J��U��i �I��t����f��!bt��� ��VH�n��O����>�z�V���5����[�+5�p�T�X�ݞ��
��_C�R�|�p�=��ge*���d�C�|LkfnX���]X�I�/���)pww������7ouw�*��c������/�E
!3S�f������7T���.R�kɺ/�GÕ��=�� �xD�/Κh@Y-�
�*�s ϧ�wD�ڰ��[R6��Q��D3��:J�^�V�JS�u�-��%v0��Y ��9���U��L�{�����>����_��9�b2��mGG�Æ�8�@Y����
�݅E�"ٖ��=l1���rg�{jH�Op'��\���<��J�)2��#�+�B���S��l)韑0o-��sW��5q�~�}<��Y���Hs�R��rҎ�+	���y���\֞+����� <�_h�b1�����7��lp�p�����]�D��s Yi��v޾]��O����Z-۩-�����=�f����8�G�z��^��4�b��q�~�����t_dJ2���+3\>�'��9�x����Z�srb��S����m�GB\Wn��xd[�ӛ�>���!�*��D���~r�W�Ow�q���Nn���\�v|I���jcVCjj`��(0 ~7����ۓ��I@��=#�e��R�c�>���k�hU{L�ԸӶ���Ϧ��?�Խ���.�[�yh�2���X�q���xWc����ĚWy���+Z Q�I�r��XP���7��D��n^?sD,����g��q2_��R���{��\��3�+._�Ĺ�K�W21v3W
����S_)2;2E<� s+��wM����y��.�|M�qO
L�� �o�p�ڧ��\v�'X��?�*cG* e��OAe�6Ù�W���&*3Tx�3��s�Un|)�x�"/���g�X��"�'\�^���+3���=�qOZ�77�1W8�R�9ܫ4G�c��x���w7Z�*�q�Q���(����O/�����
2UuF�ɭQ���a���;�������_�~���+l��Wr��Gv�;����Bdr����+ �R�L�%�pi�{�����kg}�^T�D�z�jm�}6f8�uF �v�a�����v�<m�j�x��>E]V;�6S'���i�Hu|3B.ȱ��FLc��_�,��������Tf�`TJڊ������=��\��T��� �
�X ��͹Z�ռ�e,�"v�?��H��m�@��$��q�dL?�|�	1[�#����|�I��tM�����vmrW��:ڤ�(���tR���v��{[��'�܎���|�Ůu�֝�}עEs�{pZ�	�����sI�gE�.9٨s��[uFc�~{�=��R�Cu�@�w[! �ߙ���7'�������dT����$��ʲ���fX�_H�7=n��6O�;�V�C�󋻂)��j>�ب�����б}�Ɋ޿���0���.Z��}�����hc�VY�E.�c���c�SY��îo�q����Y�x����3"���oӢy�&.f��)됂����\�]v_�d	�ݙ6�+��H�f|!�n���u�.X�Ễv���%�N�ܵa��W�(�_�"����2�_]D`T�٤�m�Ԅ��\�%�FW[Q�1�g�$�jCaY`��=�E�,�J����Q��og^� /t/'r��_�MF��u�g�U*eI`Dv�5���4�(�,;��|h����FV���������\UH��(�����`(�:p+�8|PsL�7k^�2�n"���s�i�
����[
���H��V/�k�]��h���ک�u2%Ѩ��d�2�s�,��g\�"�`��I)��q�0�!��=`Q��'Ω�w)��uck���K��|�{����s���#��)�ڽ���+��ck-����!��	eku�DbE��$���+�GZ)sR��P}�QȖj؊$J��S�*�ж����J	�8Q��]�J"�G�*���\q���}NVnd7�e��e �K�{���V�G������W��8c�褸,̚ơm]�BDk����*���U���2�G�7��.�hzEVܨ�l��,�U��,֍Y��b��7窘�T��zZ�<.fEvF�����!�CKDѝ��<�����p�Ar��/���{
��H6lߞW")�(	Wb��%V�����-U���UKl���\�C�I��.�3𩒺�ƦC�����T�La�f�9U~����b�w��i!�a�5L����1���q�)1����0E�6�|����0E������9h�V�l��)�������h�!J���o�s�����O?M0I
K$J:d��F7ʱ���ʬ\CGH2I��&:0����9G,�ܸ}��ul���h��x@�T�����㌫�EDde�+�5�"�2&$#|׭;���,�B�)
ܕ&J����+�*�0�dҊ�>fb��s[�\p��|���M��"u_��C}�!�d�����o�@�.8R���W��G3��t�	���+���9�b�[ht5k)�]��Q䘱3��:�]�����������z��`f9(��i����[�2�[��7��/��p�{�Q.�nKCwS	��c�EiʪK��.����֪Z��ׂ�a�jz<���l��LԾ8m������}s��vWe�G��`����A'���^��u�B�D�4���g0�6�7�	���.zr�y�v�m����V�0{�k�����=����~j-�U�M��2���;U�-Im���[7�Ÿ�F�o&���J�R�u6�����E��X�Ď���Gg����<�%fWw���~P����#��C?�`I����o�rHsIR����\�w�(�1y��R�������[�� �m���r���<Ѹ�̖�h�%joٞ�pv2F���{nF�j���7�x">?nwBO�b��q>�?}�o~\WzV�}n��Nx����Ͱ�����zN{Z[�d�4SG�6T(�ؤ�*2��w\𿋸x$V�*�AL���<�%*oݾ�|�JF��=�m2�֪^=���5,�c�Sk�XWd��%�QQ,t�R_�k�h��~pzz�`�_wC����?÷�+l�}i��gQln��\�C��z�M���83�� x�q��-�hݦ���)�����L8�KT��-*G{zcTΊ�'ᮑN�;���q��?��Zt�<���� cx-���];�c�Ioc�R!���q���6�ѠŝKfq��Aw_��E���k���B�#3:�.�jƂ�'���\���D��� �����j{{��]��v�:t|��������CU�};z]�`.2�������}
�T��Kfq���'w�4Ze�D�[�v�j�Iq�_�I��QS/��fy<��m6���yA�_= �U����m�{�Ǯ�{�������_ԕ���"Oˡ�:�DQZ�+&͆+sZ�5��z��1؉Y�/wA�����������bq8�e��?U�,L���l�H}��O�+�[`�L\ m� ����NВ h$��A��
�u)�����[�<��D�����_��		�g*��,�˶i��8���H1�P��d�4Rj��*���z���x���`��#�'QI6����R��4�1i9��lf;��Pb6�I��\���N��h��Z�,��A�D d�F�FEw|�P�C/�H���&�@�Es�-1k&�HIaRSyS)b�q�Aץ5���VdJ�Eu��F���ɨ��FB�oB, �4���3��9��Ǉ`� ZSp/m۳m��n�<ܙ�k̔�ꠝ��B|pU��N�]�>�^����Gj��H�ӈ��*%7�pg����BX���O�qX�awb�3c��[������3��]u<F'��aGR޺xy8#����0�B6:ow��YN�7�Rq��P�d�n�i�;I���h���������kK/�Z��7�e�; >G��;�!6�{�x��6�9�h|w���f�ܑm��%y��	�'�7a���Օ}Q#���Q�!�p���_�x���y(;��� ���}-�\�c��e �,3�0Χ������
�� �������à�@Ѹ��	���]�����h�5�xƄ���\��DC�<|<��kX�����{�F.J������}Yx���v ��Epƨ�M�*����7F�9�u�i�+��2)���?;~���{>q�s 3a�u�Ӓ��>%2��E�rN�X]\�G�]��#�g���aG�V�OD�=ڼӓ�5��hv�J�"�B�u��;��r�y:���ċ^_jP_���6��g�4Ι{-�w�����׆�y��K|pi:���"�$ܸ$�Yn޳���.�2���یR���]�ظG&����e*���%�b�ĝ�vANݼK�*|�)/�co��9�����_F�X��7�3Kp�
czb`�/����K��⭛�����w?��/��W�bs3O��}�;�|.��:0ܿ|j�ʧF�Z���?v�8��M�f����=:囉�[7@pDи;5�)��1�<`�}H ���ys�l������$�&@�	�(�sb�e�\�ڨ�8~ֲ	�JŤ��Skʫ��J�eX 1R��$<�4��h�u� $BlPh��dt�V�T���Q�83��g���<w7Ȣ�@SQ����e�g/�.g7�J�R�i�����F�m)#�/�,7����j!��zZ���>G�� p��hѨ��6�;�Ll�x$Q�/p/h>�)ꂕs��>���Gs�����=���Y1�X����XȈ&:�&kBM��E�!p���n�r�Wϼ���W߲k���=;�fV�~K�C�!�[Ÿ#�H����$�;�N%�)<Eᜆw8;��s��ĩd�]~�)�,�[��@S���^����\ is�R���!`����6p�^ ����d��5j�t>�i!�=U��n�݇�n%��]�����T�x�?�]Ѐ��FUtҾ��:��f�oz5(��N��v�^�Д����n�tѫp�����w[�ZXؼ�0�Ω��0�4�3Z�im�a�m�2W�wbT50�U�˃��C��@_���]� ݾ�2�ܧM�"�F|�I��A;;�Y*�޶�V�<�o��U��}�N
�E*� рO��H�<�t끗^�̎���y���D��ͷ�>�Ю��]��d�į����0����w�yyL��	`aƝf2sMǱs)R���X֙g��<�8Y����v�]�<%�{ '<M&�7T�����X��NBe?pla���曌���L ���G�:��/��+a��)���.���0��@��d�ʃ\1(J� �b��;rH*z�G�[�R����;9�wf@*�dU�\1�}:+�̌*���
ّR�ÆQݞ���<z,R�n����M#� ��8{��mR��y���� N����ؠ��>���
��eM��TY����w��r��l+��ͽ�p[ 6H�x�c�q��ť���Wn����w������g����nޱ{�'�ĵ��`
%^�՘�y��K�{�%�M����K��I(���B�m��nU����~�h=W%�6z�U^��S �����s�}�qN�4�g\ #méL�B[�S/�v�wx123P�e�frZ9oκpo����˖q?Q^�a뱦�QLgI'	���XK��jt�1$�#��e]��+��3M��U�+�M�R�)
���l�4�L�H�ǝ��I$}: ]Qh,P��FN xF��Y�%��pP&)��A��P6�w"�B��_GA�� h�Qs̅��S
�O� @C,#�1%1��$9�3���yl�.�<1�,�N9r�:��'��{��4!��0�u�e�a�ܝ`�}{�����/��q�"����s��w����)�����$׻&���rVT��P��0�`@�P��T��OdӠ)��U٢�R�6wJ�EmV��{RMӧR�4�m���]�u�N���!aԁ`/@k� �&���2�a6�ɠ+�0GJ��U�2��"��U�k|�2���"h�<�߂�Zֳ�Q���E��z�c��md1�W3Cc=�*�V[J��sUs�S�۽!ܽ%������q �֐P�GJ>g/�F�kvq:6viqq�⦷����vn:ySxp�eL�N���9��v̍�r������������
(�ǐ�^�ct���`ƀ�H���~xB�`:���Yᨡ���"'@����I���1-W�}��0���Y���]��;�	)�;Z���6W���*�e��;�p>)y����Y�4Sfs���R�;H�%�UU���9P�`1����T�w|�I��m>��(p�g��i= �x}8��z�M�poM��z�����M�vf� ����J�Tvt���.�~���i1��Gfgw����6E���aY̐[��m9�2M�y�ܾ�[Z�v�?���;�>��z4�.	��<0Q���ZgI�ɉ����qW@���ެ}E�U*ռ`�4�%[�f"��"����˸��=i��w���-���!ύM¨�ո���2k'��ʏ�*Q�4{�<+�o^���6kF��ivT�(I�:p϶����{%��wC)W�{��g��{���C���+�o��gD�g�DO����=��~���ӱG�����}���7l޴-jsp�r�u�{��������n?�+����9w��{�C�.r�ֻS1x��0k�~tw��������3�F�s��)ƽq�ɵpg�jՑY��&���nv�Nਥ��	��~��i5�������f��=-���f3W�
�G;�w�y�Я.��w���N�@wR/���j�A1�X0i�*pV'B�kx����+5�;�j�6��=�������+x��W��޵y�w����1|a7��|9*1��D��q�5X"�����K�k�.�vg��������;ȭ) ��sc�k}��v~��n�ҩ$�;�c�콽/���;E�Iƞ������x>���)�ڽy�.��ن�tMk��({J:�W����,��ϯ�Ab�$�wk
��e������Kohe�fl����ݣqa0�W�B"�e�Y�� '���!��R��b,�������?�L�	Q;��{3�mEmX��S�<�u��c)u)q�Ȍ3=��:z����M����56�S%��2u�q�Яc'�ʪ��k��K��P��(�#k��R�s������L�����f(i*��e-E'K"3bܟ.jڧ�&i�Vp�m��1tp�~�*��V��؇�B�@J���|3�p
�t�S�B֬TO������=�biD�ϧ�$�CM�?��k��[l1��� l���޾H�x������b˶țn�ܹiKpG��+*�k1���W�����;Ǣ梅�����tb��ߠ$��ϟY��wX���-,�oPb��gt� ���W�mc@x�P��������U�V�~����r�{I��q���@��/����b"��ͻ����]��Y���ݭ���HΚP�7�e^]sZ�OOD�2�Y�!�zh���UN���3��L�`�xނ�gϬ���<�W5B�&�L��U�&���@�����13(��'�<�E{W��F#w�A
�Z��^�J#� "Z]h�Swt�s�AJܵ#��}:q��7<��{��t��a�����
\uU�yt�b%>�|�q�M�*�D�����E���xtz��5�32b����X�n�q�Z�Y��tTX�tw���=���+!�T@��֡�U���H{��h-?�}�N|�+�7 ߧ�ٍs�q���?H�4���]��a���m����١VS��_�;�u߸���6|V*ЪLr�S���[��NX��J�Ddٛ�Z��يB�Oms2P�����,2;ޤ&��x��`��:����O��.4��.�έf@�e)?In$�e�)�e�9���ag4Ȓ`ct��q�VWY��L��釿�歄�.Ӷm���+���,f�ھ�)ޝ���?�$�1�L&c�P��I��W�ET)�:�	��n�eq�ja��(��t&d��H |#���Gb�����y⢸S�q{��`���/K�H</��x�Iq���fR���m�Np��>�_}��o|]T�&\�'�'��q�~����b����KT}�F�ghQ�bU{i� �BA���D�Q$q�/F�)S��!NJ<C�+����W����W�8�q{~�-t-���OM����jy���ҔM��t��x{�W�|_�����nڜ���D��k�n�Q�}��iϻ�QA��*H��Oڎ��)�%����śn���곏�ٙ��GE��+������n��̨�d}�?��H�))�����N�>����zՍ�"	�aŽ�s�m�)Hj�-��Z���$���O���1���KU?���oᆩ�#6�^��#K��i��e	�7X�����=v)��ً�o}���ODm�E��f�w�������/���ѻo'�_{��^~�ꛣP�"#ü�A����%'�����8�/^�Bp_\�5��#����	w#�[� �a�?����M�_�����ޙ�5��q��$7�e)L(L4l*;�hJB�f��%�E(� �) "k��8����X��O;K;3�L;���ǧ��~m��K?�=�,Ac4�a�����&����//�=����	*�?�?'�ĸn�ի!?��W��:��vs��������pG�%w�3w�^ߎ��r0�,
p$�?��>��K+`;��ћ��=�w���ꮄ~�}���]�Hm��=8N�;�Q��������_}��r����B���3Q�m���{$p����du�u���>}�����/ �q���۸o�9����s���r����t�������H���Iרk9[w���w������a����y8}n�v�#�����w�+���;����ʳ���N�7b)[�R�)�7%JSO�B{��*������Y������¤��g�����3c�}��IqQ%����F��
s�"�F�Վ��[����)
�H����zt�>��[������p?�vq��� �6Z7��7	���Ƕ�3Sԓ��Z~�����G�i%��j���~��E����RS4<� L���]�X��_�������Hf����v�+��y��{S�S��JA���G�J7^���ߝv
�q֧�����w�����܈�Z����.<*���y�@�Xh���s�Ǣg��ӏ>ߏkl؁�}�;�o�!b�q'r��>e�`�,,��+,�����n�!��!�(�������u�`wF�8��;�^�I��������@Q,$�8�www�߿�ٕ�W�Ut�����o0��ǻ�����bd���͵�f��L�����a��;<����yÐ�����,�`U�����7K��kR,������Rvqv�e�w+�ߪ���I���)�x���=L��yL������G.;����^2�����	:Lhw��J(>��%"�|NDxx^��E	xb����Z��ϋ��;�<�Ǘ�?+f�.G��x%#�^pp^xx��Ē#��^\��8��õ��dBAtW�- :8��cZH	��^yB�Jb�Ҿ�`����<�&.i/V���I������y��>��5�Ӛܕ�#���%��y�8R��&'1�	��Fx���s�����
�[ ���#����
�'
u����H�;9x�/i�A����������]~�����x� �dx%�A�]Į�0����L���(4��ke��Ph�#�2m_y��)Y6*Gz!&y
����b� �G�+�hK�e� ���)�L;��/���+פ>�4(u��_�ĥ��ul�w�X��6$�����}��.�J
�^UB��o&�8���͍�.p��Jd�5z���<c{oA�H�"�3����=��ܳ����g�����am��f�$@Wr�!Y�H)�j��#�\��w Lh�;Geu�"��5���j9٨�(�[���1��\�_Q� ��$��c� Y�����g?}�C����o,7��N���Klg^���o��L���\�--J;L�RC���J�¤Pf`��YmP(��J����\L�0�������e*�� >W[bP�kk2��W+I�J�.t. HeNpi,��`�g7�`wt.�MAxgI��:�4 ~ʴ4IaH���a]? �E�mP4IG�{;�ԑ�T$���cWWu��@���=#I.W��)<�y��R�AYl��{�R!��(�MVDFj-0<6BL�
E�4A١0U�$�Cpw6@��F�ߔM�{�L +��� e=�hM�pWu3��N�AQ�,��6������Yp�����r�W_~�}�}�3Ke�/�;���Kw����$��(1�D�%	7 �:U���!p&㉿��=��[/��%���8��N�K� �6�4+���P 3���Ɲ@�K.,m�HkP�W��g5F	��S�����V�+�ė����J������5I7 بi`\Ė�CH���G��i/�ee;A^�L�"���	��@_��⮌�s ���ߝ�רE"�����+k��b��S�iX�������_�w��	@2Rܱ�"6����n���,&2���Y�5
��4!X� �������^�r����n���������ۘ�<��.�&�
1C1e�p{Q �P@����@7��)�:�=�QF8Q,NP�F�UF,q����'<«x��?F~Yƪ�{�X��d��ݕwʺ��ʆ+X�Y&	`�f2yhl]JZ�눜cp/PM�Ŭ�9��Fw�k�Զ�K(�13`C�ן@aY�%b��I�9�$�v$3a�Y�\ �`~p04uV�H�2@R�Q���Xt�v���V���JR�������p���r��6�� ��jOq�r6qG�=<?��S�#��6�N�^z�%w�S/_$~y H��q�jH"���1�OR�M#1|�)_�w���w_��觌&��P0���x4�lx�F�I�e������wO�T*�	���Р2�L�����&0��lYq �M$��}4VY���k��E���L�̍��q�2m��K1;چ�J�� (����:8�����e���\��"T0��5w��
�������*J�tg*���w�1�ct�]
c�c��m�̸����_���)�<�۩/��D������
�ٕ(p8���h��uj+m׶��^�̗w�5�ڲ��;��r٪�����(��z8w���k�c%ce���e����	)mq���.р���{�l^�����YRVY{G��,��7��Q�Kj�Ơ�z����2��(3��-|<�˖��t�L?i�X�&������?��/��w�J�����!!/_�BSf���b�*�	!-j��s I���ú0�4n���ސT��M�d-ԕ0��q_|���=|��3,qn{Fl�2��þ�8>g&���7W��6��;bS��38�Z��Ë(���^��O	_�� ��Q��;a��N=�߽J����%,-k��yX Ko�rpO,靐����%�q5����p�����Ġ��(������xڞ6��#O/�}��
��N�P���9��0�abB��WD@s��:� �l0�� ĺ��*�i  |��)�݅�z⩚�K�**�fxFA�ʘ�P�F@ޜ 8I���>+���}@*Ws!b<[񀿻l0�-�����5D�YUu�"�1{]�[*I��NE"79��N#-`�2x2� �:�<)�:S�±Ic�v��ނm-&���뤤u�5��w7O����|<����q��}����z��~���I��ϓ�Qw�p	=_?v�^�I�*\�&�ð�|5g��GtMTJ��Jn�m2�GĔ�'� ww�%�c
����K�����j��E�)���7O�\��?��:�=����;`��, D�a�m��qԘ��j�H�<[��4�$a9Z�G�t�H�L;�7%U��-oL�s�"��N1�g֪�"
��d�����p`���
�QyVF�RW���yl'������@��A@\}u�S�Yk���x�s�a~����+��Lk(8i�@w�0sV�N����|i��5�$B��n�߽�Dϋh����]���D�&^��sv������������Cϐ�'3ì�B�G��t�p�mzUĲ6����B�[�JnO�%��M������=q��]����� Ǧ�4���@��L�uu%�1$7~��]5���He�����I	��~�{r���gw�����Գ���UR.��٣�vyc� ��΍��Mά,���}��w/'��A��ioIk%����$�iŞ=#����]�iPމ'��a>�q�1���;��Z.^I�R�hHOPi��J�L�n�w���O�9jƽ!s�߽EQ\WW���C�;�Y@ik��SՄm.6��xp�v�B��pvw�޻����O�s`�~\�c�����}�.ҵ��7^Q�:>6�(W� �<bۺ���K"�$S��Fa�0y�0� �ڮs�s&�I��ͦ*�����\~k�X��1�^?b�=\�P4-��ȇ�7:mLf�� ��u$����E9��x�Ttʕ�\	��6T;L����OƓS�o��ԋ����T>$~\�B��� �3�@�i�Ih����Oį�~��P�f iL��|�XS�ڌm֒L�t+�guE|��:�ss �79��vc�
L� Z� P��:~k��U�tȇ�\��'�ȝqb�nh3)�3sE]���cd���(w4>uw�@���p�<��m?�g|Ϙ��=w�nx����ROjxM��Ai\>nIf�{��4�~��zC�a�k.���3���|��sH�t�{�>��'.]��� vМ�k7����+��Y�z+(f�?n�FꀲxD�K����X9`� �:��zR��8�=cjR8���k�5Y�����՝��Gy�Ѫ�G�/=Ԉ�΋e��-�C-��8�-q�v��������������!!{p��pG�1��"�7)�ܜfts<���f�q�Kڤ�l���O�M1y�2�qs�d�rq;q��7^���hٍ�Fw_?ߨ�;�I�����݇�#[͚צ<-��~Y݅|�������{<\�zr~�Wo|~��M���w�g���rvP�X��[[w��cVz��ik��bB{yN���Qڱ����c�<�?�����pR��_�w��f��	�(�a9T��ߝ��XB��������<�|�c���˕_{�}�!wgO�'���:;*dl.�����Fw��\�:�z��~�C���W_�t;�������N"2��4��k�ӧO{x�b�~�l������&8D����.{���?p����r`����s��������~D�l�ޣ��q�mmZ�o#�����F���_��y����ǁ=�	�O@��D~�13>>�����61�9i>��^����Ç>��H�g�>����u7����6�����?�����럾��>7���ݜm &y�2���\�����辭͌�E3�.�8�ڻ��������m����r��P/��a�����67�{q?u��O=��[o� ���Ocw�A���j�����~�a���Nj�:�P�����;��G!�>!�l��}�������iw2/�}������>���ﴟ��w�g��(��+�l�����>��ߴU��1[��D`��8��{��7^��˘���q9����g��{�埽{�������U��l��ݽTAr��Ҹ|�3��� Oɤ�·�H�����(>�����4��\#����{�����}v���o�Ν�1~?�O���/_�r�DZ��3�d��(����h���I�^+JO_�:j�d0k����j�7R~������Q��,q�Vp�M�P�Y���ݙ\�TQ'=}�v��/��_LK0\����l7� u�g�<�ť��#��9�$#e��n����y��U-�HQ��@�)}�vS|IE�e����j#)E�]�S³j�Y�Z�6���3q�� ����Q3�G����Ϗ���C��z~���ť �}���/���ٍ�y'�s�df*��g�#Q4o��,�{�>�OQ��]�wpҩ
M��l1�sA@�F�`���^1ޭʑ�L2s;ʼ�#f#H���|~7&�W�"������JDG��l�������_�=����Aw�.�В��<^�Z��Z�Z�~]bm�Za�sY��Iv�`愥	���֪	=3����}��}���Ǟ��=fl�Q�� �K������##w}��>x���~�wc2����I�8�wF�6-��Y*П����s1x�cxU�
�Ы���\�����a�cG�UG������c7���D�~�J�+��#��I<��ǃB�V���v��Qy��K4�*UEb~sj�H�Z�ѽ&.]_U�@��y�mm�ă��""�*w-�R���d#M���׬ק,��� ux6r�K��VU�B�(Vt3׮�\����L�19�B��-���*�D����ҝsz}�����R��q��m �K�j,���9}�zɉ~3�T������'� K2��wJ�Q�%w�O�����Eܿz��w{�>��������^��"c�6+��I��U��7:U��Ɋt�;�[�{�e���P��
� ������`r��0��l`"�0S�Zخ�(�n�&�Ы��5���J·��]w�I��0Զ�%�	��] qrq|_aa�)�&��C��ݍ�"
�l�dI뚓/���L�vD�fs����ٚ����@S���PUԓ��ݪ鈡��v��FqSf2C{�o����y���n�����Ǔd�e����~<?C>c��TY6��b��_\�U7�?��<1n]L(Ckq�T[�=/��8@��;���s�����>~��!�w_�z���WO��Y����ȉ 6i�Ȑ�\^�Jf҆�ŢD]G=����GJS��C�Jy:1a�S�X�t%&v]��(�.�(��"��E�����J��rzbBQY
��E�#��[��M�CN`��s3��DU=�H'��7�%��gt\P���r�LyQBiQ,P��5��gW3����Pz�i��~FjSF��q,	�֝L�.q��Y^d�4� 'ہ;�n%t�zu5�"s���E�f�k��1�|fP��4��r��d%��ؤK\�,�`A�|9PC�3����<cd��|��������e|y��4)C �92���.^K��J۱#--��̛o����O_����Nﴍ;��.{Wq�M���S�"8�%�<�
h����ޗ! ���U�X�O7dp��{y�%�)oRz�hme"镁��߽qB���B�cL�]������-(鏵����jc*3̔1�{�v�,@zRC�GJ7��
���[�{�rw
n�ji�v��
`��=~L�H'QS�@ЗLj;�;�j�Y���!`q5II.L��,d�0�STs��ƪ�;�}w*�LX1�.�� �4�h�����9|�����Vք4��d�R=���v���o�����?=r�]��y���qǇ=���K֭���5�EĽfFCA���"2_���s�g�d���l�|��5�#���2�7�s��h��5_A�J�	1�u��
��ٵ\c��um��
���L��3S�!���6=8��b�-�S%m�Rk	�8A% Sr:`rT-�@�,+%v��H���ߋ�[�h���WB�%}X7(�/᱂��e�|j�1-KaK`���;Vi+����/q�<�^w���cN-P����螙���G!�s|=p���_��G�}�k�_����;��?e��2�Y3�NNb!30U�*E�4��E`i�*"�ѫ��x�d��$K:� <h��;�%g[Z����}���wo�[��Gf����3�����YYYҺ�|��T"X���Ϝ�f��E.���BI#%�#rdşT��"���r�p/�60K*�
�� Ub����X`=�ߝe��^`�LMmj�p-�ݙ,�_��M�J�Ȏ9�����>h똳��kAiw?��W_��G��=}��ݶpG�`pG�Cr0����ǽ.�bpO�n�.�/&׊�;K��Ū��yÚ��8y����'�w�i��|g̹{pn�$�=ܢ�C&�=R��R�2��w�b�Ԧ>|_���I��*��+�������X
�k�W���&�����������'������7E�WH�ᙳe��w�]��>���o|����df����M�O� �|!�	�dl���7�r�|���@��U�Yi���)
��z����n�
'��C5%�����bc��fE2�(�ĝ��%�4�l/� �S��O�EG� ��H:ZV��;�j�֢�%��ڣuA�L'�Q�M�[��&���N����,��i���5\��'��]�����?�܁���AQ�^y�7�}�8���<�g�;>��b-9�������^]r3�	<�OT�m��G4���pH1F�U�j�� ���v�"� Цe
�k�h�JQ7�GK|�4�t ��P@Y�ΟJ
��x�ܩ�	��
��X���9���&���U��"|��s����g���0k�}:��/1�Ֆ=6n�U�5����/�U���}$&w����t���s��+�x�o'�vsG�����.�Vә�|�+v�79�BuGV|Ayv%ZA�Fyb�~\jbA�X�Ҭd3��ӫ������i�<�΋OU��-7���63��*3�c� ��1!l���, Ɋ�_7�GnTtc�L���+���QM��E'�5�>2V����ζ}g�%��GWq�@-Oj�S¤ �>U�WO�' L��٣��̸WaO=46g� 酏�cyVq..Sy�)��2��{l�qF�7�ߙ(�f�������� M5���ϜUj<��@]_�$�Li
$ Me+�w�ԫ�Nth�^0��N�2��û||�^y���{w?�I�T�3�!��ݻ4_�$�p7w2�Y��zE��r��fCCaY���#p?�pV�?�*K
TP�����������!�Kl�- a2����wJ��sp�L��M����n^��w,,g�-��|�%� 7��cW��-	Y�).���[��p�o&]�+M�"���N�4_��@C�|��;�z~ �	qg]�i/�mZ₸~8p~dwa�o��NK#C��Gi�u�����������??t������>�ػ�L�~�u.��X��"�wNO�M�ŒAN��:]U�Pt�9V��oΙ'R/��^�hI�.>�9�<��NWp#q�^�Č�9��؉�Z�h._�0�%
`:Us|}��U��N�ʈ�h��	����qL���@��:��G�:#���I/h���h��f6�N����i��*b b�q��� ��xJ��J�@���Z��sb>�͏���04_���[��+"E
{��}Z����z��Y�,��t�1B<�n�c%�\*��ύ��C�^�(����J��.��߉�����u���qz�nmw���������)_����i�����#�ҭ=��7�p"���3#�֎X�O�-�ե�� �"�6���������P��&씅	�e#�Y6��<rW� +����;eQ4�)�>P%��atٳV������H��5��]_���<�_���{��l F1�{�:�X�Hh��oR��f�ik�]����Ȏ'�݃�IE�L�7�(̮��f��U�?�N�&��I�!��]�_���#!�w�>�c�}۸�H���m��`��9�(�M�4+�)b���k��zڟ�~����?�?�����߽�#<\w�?~�6�w�����Ek�_�śqV���}D��3K�����c�E;yŉ�0�����z\���>�<u"�ד�y��"���ݻ=p�1���������3#tZ��ږ-9w>�������n����z��ׯ_�����cv�l�3�g�n_��?_wj�w�r,�\�@D����D�������<e����-܏���=M���f�	p��&�#��~��w���Gt���砏/���&��3$�_�l�a۸o5��D�� ag�p�6;�w���>쓾�~>�l���z�'*���辭-�;0�S;vDyr
B_�w�����A;m�����v��6���R��w�]�`�����_}~bb���6>x��k�mm�Wĺu&(����?{��O=�N���`?&����mܷ�upg�����b�	:����}�w�o�����ќ{.s6�!䷃�ӕ��+~��0�v������|�/�|�;_6;�琍��"�t�Aﱨ���r`Ӌ�M�}^��X1|�;��qb�(
����I� �W?z����	W���A�Vm�͸���+�D�6�T¦�
�nZ5����]!ژ����3�p��t����9�������ᑓ�/G����Vh��*���߉�;����VW��p�X�oO09�Z�^抿G
ygQ ;v��^:r�'_����}z���C�V�`rw��o�"�ߋ~w��沈�i�V�A'+�Tf
໒�#�2v��(����/������{_~x��	Wۃخ�I���[��Ϊ��B���m	�#�⮛�A������ǉŧ�4�f��+>!Q��G]���_���\�^a�h�#�����p�(j�6�l��![��f���
����d&�@�|�j���^1��7��X)�T=�h��-����
	����k!}=?|�W�y���s��g���Ll�}K��,�ק�Y���9�~졙+��f��oϯ��V1�>�S"��x�i �	�;��~q-��~��o����o��;�	�_����qW_�ۻ���un|f��,�ƍ�-�:Ñ���|Kl����[s4Ppn��ꦢ ����Y�����i\���̏�U�i�Y�"V�K](5*0�~�����>���E�b.�~�@W5>3S_!�"Z��ۆ� �[�g�b)�X�i��#ǵ-g2�@�����F�+�.%Nߌo�IŒ�i�P�pExp�(&T�3�.��I���~�֗���Iߠ�A6r��Ǐ<E���l���m��������l讫.��B\���%ɭl����ĭ=a��R8\u�J�, �
TT�u���$��I����f�D ���󁭭�Xo(K��4�c)�⳴ݚ��'p��b�T2�hR/V\=�H�� �B���)+�i�ܐ�-��E�@�[�mh��Ȫ�����[@�":�uZ�<�O�kM�6['�B�(��ø�?��A�#����>�~2(���GD��/���)���s���]UV5I���,
�Z.�蝫֎���]�����J�% �|�ȥ9"�wΐ0>V<4��ۑ]�V)�K��&��U|�.pF��4�5:]s3`D5]��,��5�PcFzʱ�J�`���Y��je�Do����ڨ�s)U��)����mK�EM ���<� �	���{�j�� ��GSzƕy۸[��NQwo���⠧���=�#?����>�<�˪�u�����.g|�а�_����ر�'2Y��)k&�@�����dJ�*i �=F�����@쭾\ ed� x)/���^�;��@�֞0I����%@5�h�D*�]�t@Ĉt��p<`���X�(Џ�[A�1��4\ '��C|��	���\f-��)�b~@I� bZG��}���%ly�4`��3 /?x�a7���z������~h�x���|����Oy��������������Y[ �[X�f&�����]aV���ғ�Uk�(� X,�����s
�
�h��ć 5�B�p�k ����c^�3��H,�-^�b��4��h�>&����m��E�	P=�C��+N�æ`�C��8�{{Syh,��3���H�H���] �QEUJ��2w&3F眗q�zΉ�{��<<=qux��ӟ�������ø��B@V����<����f�A�*���;3K8�ԟ��t��$hcͦ�Z0���3�C����{^�}��c�W�ɴZ���7x	��C�'Yǔ���4������akMŊ�}F1w��nhW������������L�����ޙ>�U�a�M�����@�D0M�M �i�)�Y%�����D���
��l�V�.�R�:jE�S�+�}��C���?��{K���3���9��yzι�<�-R��ME�Fȥ|�("b��o��#r�(��)�2Ǝ7�"�0`�O
���$C�j�Ne��>qz��=��=��vϡ��)ܩ����Y]sc�F�u�cXCvc'0��9}�9`��.:�iz	q�k��l����3x���1]$���izouXW	�j��﯋�����*�����0B����~��3#�wl��w���8u[�j��<��X�C ��]�;���?�qx S�F ��hK�	�`�x�TՙF8HA�l�?I�Ne�`D!u�U�8��������mLUsJ*��j3ٻW ��Ҏ\���"M��?���!����)-�8�
��]<���f���??x�F��W��/|���
��*M�}7���U�NL���TdfS��{M�-�s4�sAqf���>�y���25��'�pW_�b	�bl�}�\CI1W�Ѹ�� ����o�5s%���} oٓ��{v�a	��Ʀ��p��6e'��6�~=Y�f��q��#�Ǻ:{V��~��.�����QD���M��yU|p��)��_��S�'�}7q"��� a���:n�hR�[Z73��}�\*mt�������"��n|f)����|�7lN�[Y�n ���R���gW�z{$�6T%�ͳ�@��m�Ϯ8��$��f���н�����2N�f&�����C��Wf�� wD�.�mF�]�>;3�o.(-��>S�y) �̖M֟�3�ױb6d{"7�@���Ԥ�����K�"~8������R�l�Dp�2�Ax&���q�T_�-� �~H7u.����{^}0�K,���u��Z��Ҁ.��Y�c&"�豻��\�lJ:��^+�t��K��{��씬,��
 >�諟�M�ƌ���w�;� u�-t��:c}~� @I=�ci�����s��"	@�Q���1ӓXr�!�\R��8���K�ε�_�yq����L-���9{�|�"�<A�����\1��	7O]ÝP��F��򞗖;�o&�q�D���;p]���N ���G�%����q
�<F*��$���9oh#+�,�o%�!H�\T��!�/R;��	b`e�ڡ8{�A�\�vxO@d
@���]W���0 -RBN~��o2�_.�<_4��X����dl[�̓v��E�^��IƦΫ�"Q�0�/ߟ���5"1S^{�>��q��a����չ�v�|b\��7:��6�t����-�	?�mhc`��n�vg&�P�e�F���DR̒ʯ~}��{��|�XT+X_���u��;������#����&AQ����R��G���];���}08�7^YS��'�c2�Lf���?�Wh0M�F�N܁ �[�a�$��M�4N��y������"L�_Y������+��	q=F������EL�P������0�
x���f���k68�<������
�O=���!G~|��Ms���D��.|&�&pUR&w�q��pb�fa�.��!��k�w���y\�yP$���}��̲��47���>/_�X���ťw��M��Q$ֽ36xq�!7qW.Ǫ��!��f���o�y�o����|��yR1_.���ҎB���BO}���N�[�{�r��&>��W��}�ĝ���U�	�^���Pŗ
�ER���S�$tr읛v̋��	�-��%�y�F��y��	�����r&S���_||Z%J�b.sc�N^CB����^ܽ���'5�l`������WȔ���4L��܋O�ƭp��pi����W�(�;�=j�O�C�����F�a��ȧ�*�7'������G�$�J.��R�+�N蹘br�05u��`��s�y�S�VTrvqL��}��ٟ�#J��^}�ңr�S�6y4��m�!!��A҈��bx�ժ<w���S55r!�?`�X,��|��;[�~�S���&г|f�� 6ܻA Q�f�o]������.Z��=8-Ł����j��/���#�?ŝN#�����呸��Q��(�"��]BW$��O�*�p������l@8�z���w��-q�J@�=��F��c~�z������B��%q�=�x����W���w_x����-��	U���޲װZ8}�����^���{��MW+zX�V��}�C��X>����~���R����ԫ/ZD���a�������>�&w��� g5}V���՛�E�;q��D��Ԟ\.�%�>��;��x�i[�3��X�3��{q�ٸQa��T�R*���r���7>�HE[��H��`w�x�B�w�M&ф�-}��Eиo�E���������Rk�;[��q��-�NY�r�}gO��݊Z��	Ã�5=5*�f~>bW���O���h��=ܙ��s��(�. .����u܉���Y�����'�W�Wq'Vq_�zc�[}C���� \p'\p'�����-���yWRq�<��G!�%U����J���p�����i-?D��'L����i�Ə�[�݇%����%�u,=����.o2�J�bC�W�l��G��]� :�Z�3��\����=�2�y� �֎�D�ϰإ�Z�y�Z�&�#z�׶�����ޮ �qW�K(��l~@問�_� �x��Kc&�d\KC����3��*{����j�xWci3k1&�~k�a8qV^�ؘ�r��h��v4�(�	ñ;��k�P!����Ko���-q��~��!�����|�ɘ���ł��[��2RNT����:���<v�hi��"��i?��oklϴ$NѸ���E���0�Z�&�#��il(�h�+5><՝�0��|8�����яa|]���}O��s��-��(�X����m��m�d��N�c$�y �t�܏���{������%��K�����>�b�H�ݡ9�튺r����Xe*��K���"�3Å�_x�G�[f�_��!�5�|<�w�Gd����1V��������.��ƬhE��9ӇԲ���%	 tWW@\�C�ZVU��� �{��;)�-��h�N��%<�N�E�ZΜ�k�Ha+o/�m��f_��@�R{�0�{t���}6f xe�ē�8��؉�w�4ؓ�ʯK�9Lz<?�8��%���8����$���q��u��;���4K0;V��3�wp���o�zU��)�
��y�.A���o������/��3k=�t��-�,����:6� V�-�
� ���uY2��t��hf]ll���d�i�͸�.���&C�ƦQ-ևpl��� ��T?Q0����*��4�h:���x��S��O䓎M��i� oYGX�9�����l�H� V��c�*ǁƽ��Lp`�T��wr0���j�|&��7\s��K�4|�����~!�y�r�q/6P�R�<T�,˒����s}y��M4��5̡���*mg���pPN�=�� �r~�*���p�,N?�9ZtlĢ���Yj���TAiIj�.���o���wl�݁�K��Ovuj��U{�"#��ڻHE��� ����Qm[4��`����t��D���Ľ��@ֱT}���{��w_�-�OU	��T��Ço��a�[���򥸖�1�W�;(���v�����11�1���y�)��ͱ��}��bb�!���zj�8^y3�Ǫ�cH�F�>�?'q���[�t�Ž?�2�������T��{�D�G�� q/�"�!�
����9q�������M��;븘��3W
q�^88���va����?�Q%p�[��ű�jW�=b��fm鳓�w�)`��gҭ�<��e��L.fd>�ֻw�	,5^<��=q'�g${�$�bk�dk��Mqg3���+.Eܢw�o!#i��h�㒰(�cM�yf#dܝF��؀�8^o��]�X�� �:wl!��iw�nm����ڡ���v�D-,,\��<��C�Kأ�ꋏ5�p���TU���	�n��l'�!� ��b�x�a�<`%�	Ұ1���H��Ɖ�i��?����3`t�5P2{S�	^U�֎�~���[��볰��K����<�|:��e'SG%ռ�{w��z~3���iNjY�ݱwfi�uN�u͑$R�Z�ؑwqG��ig����p��^��\�ָĠ�<����ܩ�ex��� dO��#���C�2"��sH�����;�'����4�'�ݕ��ʱ�سbm�`0��zy��im�xee��*�`�M"���d���N�4SA	�ҋ�E�h��N��n��m�M�6��G��~f:sQ�n(0��ĽAojP�$�0����nܸQ��D�.5S=���N׊��[�p����1�5�>��@�S�pX��4�Z�M�v[��5�ݏv������{�����}}d�o�臋�}z�}�t.�G�+m��u�8��=��v��.t^� �?G���� ��i^91xU�7ǽ�Zs��9�v�C�Tַ���S�Z�cd6�M?^쩇)�O^k�"%�q �L6��X\�-1���-Qoo6Y0 ��y�,�F�aN���~�ꍨ�����&+�����/�x�Q�Τ����=q�����đw?�{��> �Q�״M^�����!`Ǖ���Ld,eb�#��Ķ)SVd�fKN��aC�pL�@@bǽm��Q|/1����N�=�]V�g @��SS�~l�2�KA8^�F��L8����@�٘ns�ͧ��M=l\�V&�-�2M�%�A<!-˖�fI� �`���E�*R�I���GrڬY�Rlj�, ��l��l3Mb;�,s�����9F�(���B!�{�o���`���g/}����U��+=���I���^e� |#cq8���s޳HK�o����7�M�Y�S	��=yů�{��Bov�j� ���Bk����Y��̈́%d���Z{$�N���^���m&%!�l������T}k�e�$T;��]a�7p���V�����	Ⱦ�I#O���&�����|E��C��b0h��o�u����=��'�_gSWp�� �B�V��i�����B�5��fZ��v�(���O����\�G��-X+��ݝ}��.L�t��r�r<��r����xG�<(����7�}w(�{(S幸{�Sn�6� �5��ş�勗�fJ�U�[�^�g9��{�������j��r�!��Y�ܥ�zS(���r���	�Gv�2����zq�0�����{"���y̙�|��'���r�@��j��=>Փ.yq��ۅ�qC�epH|�*��/}/�4�R�An�����ĉ�G���q����տ����������    IEND�B`�
```

## wms-example-crs.md

```md
---
layout: tutorial_frame
title: WMS CRS Example
---
<script type="module">
	import {LeafletMap, EPSG4326, WMSTileLayer} from 'leaflet';

	const map = new LeafletMap('map', {
		center: [0, 0],
		zoom: 1,
		crs: EPSG4326
	});

	const wmsLayer = new WMSTileLayer('http://ows.mundialis.de/services/service?', {
		layers: 'TOPO-OSM-WMS'
	}).addTo(map);
</script>
```

## wms-example1.md

```md
---
layout: tutorial_frame
title: WMS Example 1
---
<script type="module">
	import {LeafletMap, CRS, WMSTileLayer} from 'leaflet';

	const map = new LeafletMap('map', {
		center: [-17, -67],
		zoom: 3
	});

	const wmsLayer = new WMSTileLayer('http://ows.mundialis.de/services/service?', {
		layers: 'TOPO-OSM-WMS'
	}).addTo(map);
</script>
```

## wms-example2.md

```md
---
layout: tutorial_frame
title: WMS Example 2
---
<script type="module">
	import {LeafletMap, CRS, WMSTileLayer} from 'leaflet';

	const map = new LeafletMap('map', {
		center: [-17, -67],
		zoom: 3
	});

	const wmsLayer = new WMSTileLayer('http://ows.mundialis.de/services/service?', {
		layers: 'SRTM30-Colored-Hillshade'
	}).addTo(map);
</script>
```

## wms-example3.md

```md
---
layout: tutorial_frame
title: WMS Example 3
---
<script type="module">
	import {LeafletMap, CRS, WMSTileLayer, LayersControl} from 'leaflet';

	const map = new LeafletMap('map', {
		center: [-17, -67],
		zoom: 3
	});

	const basemaps = {
		Topography: new WMSTileLayer('http://ows.mundialis.de/services/service?', {
			layers: 'TOPO-WMS'
		}),

		Places: new WMSTileLayer('http://ows.mundialis.de/services/service?', {
			layers: 'OSM-Overlay-WMS'
		}),

		'Topography, then places': new WMSTileLayer('http://ows.mundialis.de/services/service?', {
			layers: 'TOPO-WMS,OSM-Overlay-WMS'
		}),

		'Places, then topography': new WMSTileLayer('http://ows.mundialis.de/services/service?', {
			layers: 'OSM-Overlay-WMS,TOPO-WMS'
		})
	};

	const layerControl = new LayersControl(basemaps, {}, {collapsed: false}).addTo(map);

	basemaps.Topography.addTo(map);
</script>
```
