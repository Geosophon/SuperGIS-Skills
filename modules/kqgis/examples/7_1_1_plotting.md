# 7_1_1_plotting

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/7_1_1_plotting.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
	<script type="text/javascript" src="../libs/kqwebclient/leaflet/3rd_libs/leaflet/leaflet-src.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <script type="text/javascript" src="../libs/layui/layui.js"></script>
    <script type="text/javascript" src="../libs/plot/KQPlot.js"></script>
    <script type="text/javascript" src="../libs/x2js/x2js.min.js"></script>
    <script type="text/javascript" src="../js/publicButtonFun.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/layui/css/layui.css"/>
    <link rel="stylesheet" href="../css/plotting.css"/>
</head>
<body onload="onload()">
    <!-- 地图 -->
    <div id="map"></div>
    <!-- 目录和png图片 -->
    <div class="layui-row layui-col-space15 container">
        <div class="layui-col-md12">
            <div class="layui-tab layui-tab-brief" lay-filter="docDemoTabBrief">
                <ul class="layui-tab-title">
                    <li class="layui-this">军事标绘</li>
                </ul>
                <div class="layui-tab-content">
                    <!-- 军事标绘 -->
                    <div class="layui-tab-item layui-show">
                        <div class="layui-panel">
                            <div id="testTree"></div>
                        </div>
                        <div class="layui-panel">
                            <div id="bhPng" class="clear"></div>
                            <div id="bhPng2" class="clear"></div>
                            <div id="bhPng3" class="clear">
                                <div class="bhConter" onclick="startDrawPoint()">
                                    <div class="bhImg">
                                        <img src="../images/plot/hj.png" />
                                    </div>
                                    <div class="bhName">测试</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <!-- 按钮组 -->
    <div style="position:absolute;top:5px;right: 53px;z-index: 9999;">
        <button onclick="startEdit()" class="layui-btn">选择</bottom>
        <button onclick="multipleSelect()" class="layui-btn">拉框多选</bottom>
        <button onclick="controlPointEdit()" class="layui-btn">节点编辑</bottom>
        <button onclick="boundPointEdit()" class="layui-btn">范围编辑</bottom>
        <button onclick="openEditPlotWindow()" class="layui-btn">属性编辑</bottom>
        <!-- <button onclick="saveSituation()" class="layui-btn">保存态势</bottom> -->
        <button onclick="clearSelectPlot()" class="layui-btn">删除选中绘制</bottom>
        <button onclick="clearAllLayerGroup()" class="layui-btn">删除所有绘制</bottom>
    </div>
    <!-- 属性编辑 -->
    <div id="attrEdit"></div>
<script type="text/javascript">
    let bhpng = document.getElementById("bhPng");
    let bhpng2 = document.getElementById("bhPng2");
    let bhpng3 = document.getElementById("bhPng3");
    let bhId = null;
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
        mapLoad(); // 加载地图方法
        Plot.on('creatend', onCreatend);
        Plot.on('edit', onSelectEdit);
        Plot.on('size', onSize);
        Plot.on('rotate', onRotate);
        Plot.on('editend', onEditnd);
        // 渲染目录树结构
        layui.use(['layer', 'colorpicker', 'form', 'tree', 'element'], function(){
            var tree = layui.tree;
            //渲染
            var inst1 = tree.render({
                elem: '#testTree',  //绑定元素
                onlyIconControl: true,
                showLine: true,
                text: {
                    defaultNodeName: '未命名', //节点默认名称
                    none: '无数据' //数据为空时的提示文本
                },
                data: treeData,
                click: function(obj){
                    document.getElementById('testTree').getElementsByClassName('layui-tree-entry')[1].style.background = '';
                    document.getElementById('testTree').getElementsByClassName('layui-tree-entry')[3].style.background = '';
                    document.getElementById('testTree').getElementsByClassName('layui-tree-entry')[5].style.background = '';
                    if (obj.data.title === '图元标号' && obj.data.children === undefined) {
                        bhpng.style.display = 'block';
                        bhpng2.style.display = 'none';
                        bhpng3.style.display = 'none';
                        document.getElementById('testTree').getElementsByClassName('layui-tree-entry')[3].style.background = '#929292';
                    } else if (obj.data.title === '非规则标号' && obj.data.children === undefined){
                        bhpng.style.display = 'none';
                        bhpng2.style.display = 'block';
                        bhpng3.style.display = 'none';
                        document.getElementById('testTree').getElementsByClassName('layui-tree-entry')[5].style.background = '#929292';
                    } else if (obj.data.title === '点符号' && obj.data.children === undefined) {
                        bhpng.style.display = 'none';
                        bhpng2.style.display = 'none';
                        bhpng3.style.display = 'block';
                        document.getElementById('testTree').getElementsByClassName('layui-tree-entry')[1].style.background = '#929292';
                    }
                }
            });
            layer = layui.layer;
            form = layui.form;
            colorpicker = layui.colorpicker;
        });
        // 标号
        let html = '';
        let html2 = '';
        let html3 = '';
        for(let i = 0; i < bhpngData.length; i++){
            html += setDiv(bhpngData[i])
        }
        for(let i = 0; i < bhpng2Data.length; i++){
            html2 += setDiv(bhpng2Data[i])
        }
        bhpng.innerHTML = html;
        bhpng2.innerHTML = html2;
    }
    // 属性编辑
    function openEditPlotWindow() {
        showAttrPage(colorpicker, form);
    }
    function setDiv(item) {
        let div = '<div class="bhConter" title=' + "'" + item.name + "'" + ' onclick="startDrawByName(' + "'" + item.name + "'" + ', ' + item.id + ')"><div class="bhImg"><img src=' + item.src + ' /></div><div class="bhName">' + item.name + '</div></div>';
        return div;
    }
    function onEditnd () {
        selectPlot = null;
    }
</script>
</body>
</html>
```

