# 7_2_1_situation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/7_2_1_situation.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,jquery"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <script type="text/javascript" src="../libs/layui/layui.js"></script>
    <script type="text/javascript" src="../libs/plot/KQPlot-new.js"></script>
    <script type="text/javascript" src="../js/publicButtonFun-new.js"></script>
    <script type="text/javascript" src="../libs/x2js/x2js.min.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/layui/css/layui.css"/>
    <link rel="stylesheet" href="../css/plotting.css"/>
</head>
<body onload="onload()">
    <div id="map"></div>
    <div class="layui-row layui-col-space15 container">
        <div class="layui-col-md12">
            <div class="layui-tab layui-tab-brief" lay-filter="docDemoTabBrief">
                <ul class="layui-tab-title">
                    <li class="layui-this">态势管理</li>
                </ul>
                <div class="layui-tab-content">
                    <!-- 态势管理 -->
                    <div class="layui-tab-item tsItem layui-show">
                        <ul id="tsLi"></ul>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <div style="position:absolute;top:5px;right: 53px;z-index: 9999;">
        <button onclick="startEdit()" class="layui-btn">选择</bottom>
        <button onclick="multipleSelect()" class="layui-btn">拉框多选</bottom>
        <button onclick="controlPointEdit()" class="layui-btn">节点编辑</bottom>
        <button onclick="boundPointEdit()" class="layui-btn">范围编辑</bottom>
        <button onclick="openEditPlotWindow()" class="layui-btn">属性编辑</bottom>
        <button onclick="clearSelectPlot()" class="layui-btn">删除选中绘制</bottom>
        <button onclick="clearAllLayerGroup()" class="layui-btn">删除所有绘制</bottom>
    </div>
    <!-- 属性编辑 -->
    <div id="attrEdit"></div>
<script type="text/javascript">
    let tsLi = document.getElementById("tsLi");
    var layer = null;
    var form = null;
    var colorpicker = null;
    var selectPlot = null;
    var style = {
        fillType: 'linear', // 渐变类型
        startColor: 'rgba(255, 0, 0, 1)', // 开始颜色
        startOpacity: 1,
        stopColor: 'rgba(0, 255, 0, 1)', // 结束颜色
        stopOpacity: 1
    };
    function onload() {
        window.Plot = new KQPlot.default();

        mapLoad();// 地图服务
        getList();// 获取列表加载li;
        Plot.on('edit', onSelectEdit);
        Plot.on('size', onSize);
        Plot.on('rotate', onRotate);
        Plot.on('editend', onEdit);
        layui.use(['colorpicker', 'form', 'element'], function(){
            layer = layui.layer;
            form = layui.form;
            colorpicker = layui.colorpicker;
        })
    }
    // 态势li点击
    function clickLi(id, index){
        let lis = tsLi.getElementsByTagName("li");
        for(let i = 0; i < lis.length; i++){
            if(Number(lis[i].id) === index){
                lis[i].style.backgroundColor='rgb(151 151 151)';
            } else {
                lis[i].style.backgroundColor='';
            }
        }
        getProject(id);
    }
    function openEditPlotWindow() {
        showAttrPage(colorpicker, form);
    }
    function onEdit () {
        selectPlot = null;
    }
</script>
</body>
</html>
```

