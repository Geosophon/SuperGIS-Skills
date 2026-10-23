# iClient-JavaScript/examples/component/components_compare_vue.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/component/components_compare_vue.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入 
* vue-iclient (https://github.com/SuperMap/vue-iclient)
* mapbox-gl-enhance (https://iclient.supermap.io/web/libs/mapbox-gl-js-enhance/1.12.1-13/mapbox-gl-enhance.js)
*********************************************************************-->
<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <title data-i18n='resources.title_componentsCompare_Vue'></title>
    <script type="text/javascript" include="vue" src="../js/include-web.js"></script>
    <script include="iclient-mapboxgl-vue,mapbox-gl-enhance"
        src="../../dist/mapboxgl/include-mapboxgl.js"></script>
    <style>
        #main {
            margin: 0 auto;
            width: 100%;
            height: 100%;
        }

        .compare-title {
            position: absolute;
            top: 20px;
            left: 12%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            width: 74%;
            z-index: 100;
        }

        .compare-title .sm-component-border {
            width: 334px;
            height: 48px;
        }
    </style>
</head>

<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
    <div id="main">
        <div class="compare-title">
            <sm-border type="border6">
                <sm-text v-bind="textProps" title="全球疫情累积确诊">
                </sm-text>
            </sm-border>
            <sm-border type="border6">
                <sm-text v-bind="textProps" title="全球疫情累积发病率">
                </sm-text>
            </sm-border>
        </div>
        <sm-compare :before-map-options="beforeMapOptions" :after-map-options="afterMapOptions"></sm-compare>
        <!-- <sm-compare>
            <sm-web-map slot="beforeMap" target="beforeMap" server-url="https://www.supermapol.com/" @load="load"
                :map-id="2134374143">
            </sm-web-map>
            <sm-web-map slot="afterMap" target="afterMap" server-url="https://www.supermapol.com/"
                :map-id="1127786844">
            </sm-web-map>
        </sm-compare> -->
    </div>

    <script>
        new Vue({
            el: '#main',
            data() {
                return {
                    beforeMapOptions: {
                        target: 'beforeMap',
                        serverUrl: 'https://www.supermapol.com',
                        mapId: 2134374143,
                        mapOptions: {
                            center: [-39.9535, 38.0542],
                            zoom: 2.44

                        },
                        legendControl: {
                            background: "rgba(0,0,0,0.3)",
                            textColor: "#fff",
                            show: true,
                            position: "bottom-left",
                            layerNames: ["0315countrycenternpc"],
                            mode: "simple"
                        }
                    },
                    afterMapOptions: {
                        target: 'afterMap',
                        serverUrl: 'https://www.supermapol.com/',
                        mapId: 1127786844,
                        mapOptions: {
                            center: [-39.9535, 38.0542],
                            zoom: 2.44

                        },
                        legendControl: {
                            background: "rgba(0,0,0,0.3)",
                            textColor: "#fff",
                            show: true,
                            position: "bottom-right",
                            layerNames: ["0315contryregion"],
                            mode: "simple"
                        }
                    },
                    textProps: {
                        textColor: "#fff",
                        background: "rgba(0,0,0,0)",
                        fontStyle: {
                            fontSize: '27px',
                            lineHeight: 1.5,
                            fontWeight: "normal",
                            justifyContent: "center",
                            textIndent: 0,
                            fontFamily: "微软雅黑",
                        }
                    }
                };
            }
        })

    </script>
</body>

</html>
```
