# iClient-JavaScript/examples/component/templates.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/component/templates.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <meta http-equiv="X-UA-Compatible" content="IE=edge" />
        <title data-i18n="resources.title_examplesComponent"></title>
        <link rel="shortcut icon" type="image/x-icon" href="../img/favicon.ico" />
        <meta content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no" name="viewport" />
        <script
            type="text/javascript"
            include="jquery,bootstrap,template,admin-lte,jquery.scrollto,i18n,lazyload,theme"
            src="../js/include-web.js"
        ></script>
        <link rel="stylesheet" href="../css/common.css" />
        <link rel="stylesheet" href="../css/header.css" />
        <link rel="stylesheet" href="../css/sideBar.css" />
        <link rel="stylesheet" href="../css/examples.css" />
        <script type="text/javascript" src="../js/utils.js"></script>
    </head>
    <body class="hold-transition skin-blue sidebar-mini" data-spy="scroll" data-target="#scrollSpy">
        <!-- ./wrapper -->
        <div class="wrapper"></div>
        <script>
            $('.wrapper').load('../template/example.html', function() {
                var navigation = {
                    nav: {
                        title: window.versionName,
                        path: '../../web/',
                        isLocal: window.isLocal
                    }
                };
                utils.loadTemplate('.icl-header', '../template/header.html', navigation);
                $body = $('body');
                $body.append("<script type='text/javascript' src='../openlayers/config.js'><\/script>");
                $body.append("<script type='text/javascript' src='../leaflet/config.js'><\/script>");
                $body.append("<script type='text/javascript' src='../classic/config.js'><\/script>");
                $body.append("<script type='text/javascript' src='../mapboxgl/config.js'><\/script>");
                $body.append("<script type='text/javascript' src='../maplibregl/config.js'><\/script>");
                $body.append("<script type='text/javascript' src='./config.js'><\/script>");
                $body.append("<script type='text/javascript' src='./templateConfig.js'><\/script>");
                $body.append("<script type='text/javascript' src='../js/localization.js'><\/script>");
                $body.append("<script type='text/javascript' src='../js/common.js'><\/script>");
                $body.append("<script type='text/javascript' src='../js/sidebar.js'><\/script>");
                $body.append("<script type='text/javascript' src='../js/example.js'><\/script>");
                utils.loadTemplate('.icl-footer', '../template/footer.html', navigation);
            });
        </script>
        <!-- ./wrapper end-->
    </body>
</html>
```
