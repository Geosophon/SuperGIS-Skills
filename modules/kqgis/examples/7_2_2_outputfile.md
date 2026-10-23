# 7_2_2_outputfile

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/7_2_2_outputfile.html`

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
    <script type="text/javascript" src="../libs/fileSaver/FileSaver.js"></script>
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
        <button type="button" class="layui-btn" id="upload">
            <i class="layui-icon">&#xe67c;</i>输入文件
        </button>
        <button onclick="outputFile()" class="layui-btn">
            <i class="layui-icon">&#xe601;</i>输出文件
        </bottom>
    </div>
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
        layui.use(['layer', 'colorpicker', 'form', 'tree', 'element', 'upload'], function(){
            var tree = layui.tree;
            var upload = layui.upload;
            //渲染
            var inst1 = tree.render({
                elem: '#testTree',  //绑定元素
                onlyIconControl: false,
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
            upload.render({
                elem: '#upload', //绑定元素
                url: '/',
                accept: 'file',
                auto: false, //选择文件后不自动上传
                choose: function (obj) {
                    obj.preview(function(index, file, result){ // 预读本地文件
                        inputFile(index, file, result);
                    });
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
    function setDiv(item) {
        let div = '<div class="bhConter" title=' + "'" + item.name + "'" + ' onclick="startDrawByName(' + "'" + item.name + "'" + ', ' + item.id + ')"><div class="bhImg"><img src=' + item.src + ' /></div><div class="bhName">' + item.name + '</div></div>';
        return div;
    }
    function onEditnd () {
        selectPlot = null;
    }
    // 输入文件
    function inputFile (index, file, result) {
        let type = file.name.substring(file.name.lastIndexOf('.') + 1);
        if (type !== 'json') {
            layer.msg('只能选择上传json文件', {icon: 2});
            return false;
        }
        let str = result.replace('data:application/json;base64,', '');
        let plotData = JSON.parse(decodeURIComponent(escape(window.atob(str))));
        console.log(plotData);
        plotData.map(m => {
            let plots = m.plots;
            plots.map(i => {
                let fill = 'N';
                if (i.updateAtt.Name === '分队战斗2' || i.updateAtt.Name === '分队战斗4') {
                    fill = 'Y';
                }
                let xml = '';
                if (i.updateAtt.Name === '文本') {
                    xml = '<StyleItem TypeID="100"><Text Name="文本" AliasName="文本" Color="4278190080" Units="1" Mask="-0.265" Degree="0" FontSize="12" PivotX="0.5" PivotY="0.5" Value="文本" Width="60" Height="16" m="N" md="0"/></StyleItem>';
                } else if (i.updateAtt.Name === '文本框') {
                    xml = '<StyleItem TypeID="101">' +
                            '<Irregular Name="' + i.updateAtt.Name + '" AliasName="' + i.updateAtt.Name + '" Color="4294901760" Units="1" StrokeColor="4294901760" StrokeWidth="0.5" PenStyle="1" Parts="0" Degree="0" Fill="' + fill + '">' +
                                '<DecorateStyle TypeID="100"><Text Name="文本" AliasName="" Color="4278190080" Units="1" Mask="-0.265" Degree="0" FontSize="12" PivotX="0.5" PivotY="0.5" Value="文本" Width="60" Height="16" m="N" md="0"/></DecorateStyle>' +
                            '</Irregular>' +
                        '</StyleItem>';
                } else if (i.updateAtt.Name === '海军') {
                    xml = '<StyleItem TypeID="19">' +
                            '<GraphicPoint Name="海军" AliasName="01010200" Color="4278190080" Units="1" Mask="-0.265" OffsetX="0" OffsetY="0" OffsetZ="0" Degree="0" Width="17.8217" Height="17.5093" Depth="0" PivotX="0.5" PivotY="0.5" PivotZ="0" m="N" md="0" mot_h="1" mov_rel_h="0" mov_abs_h="0" mot_v="1" mov_rel_v="0" mov_abs_v="0" vectortype="1" vectorpath="file://style/01单位与人员.db" vectoruuid="{e265daf5-2795-4554-9371-3da3a07177b4}" StrokeColor="4294901760" StrokeWidth="0.5" Cap="512" Join="8192" PenStyle="1" FillColor="4294901760" FillStyle="0" GradientType="0" StartGradientColor="4278190080" EndGradientColor="4294967295" GradientDegree="0" GradientRatio="0" scaleWithStyle="Y" vecSvgStr="JTNDc3ZnJTIwdmlld0JveCUzRCUyMjAlMjAwJTIwMTMuMiUyMDE4JTIyJTIweG1sbnMlM0QlMjJodHRwJTNBJTJGJTJGd3d3LnczLm9yZyUyRjIwMDAlMkZzdmclMjIlMjB1bml0JTNEJTIyMSUyMiUyMHZlcnNpb24lM0QlMjIxLjElMjIlMjBoZWlnaHQlM0QlMjIxOCUyMiUyMHdpZHRoJTNEJTIyMTMuMiUyMiUzRSUzQ2xpbmUlMjB4MiUzRCUyMjYuNTg5NiUyMiUyMGZpbGxfbG9jayUzRCUyMnR5cGUlM0EwJTNCY29sb3IlM0EwJTIyJTIwc3R5bGUlM0QlMjJzdHJva2UlM0ElMjByZ2IoMjU1JTJDJTIwMCUyQyUyMDApJTNCJTIwc3Ryb2tlLXdpZHRoJTNBJTIwMC41JTNCJTIwc3Ryb2tlLWRhc2hvZmZzZXQlM0ElMjAwJTNCJTIwc3Ryb2tlLWxpbmVjYXAlM0ElMjBpbml0aWFsJTNCJTIwc3Ryb2tlLWxpbmVqb2luJTNBJTIwbWl0ZXIlM0IlMjBzdHJva2UtZGFzaGFycmF5JTNBJTIwbm9uZSUzQiUyMiUyMHgxJTNEJTIyNi41NDUxJTIyJTIweTIlM0QlMjIxNi42OTMyJTIyJTIwc3Ryb2tlX2xvY2slM0QlMjJjb2xvciUzQTAlM0J3aWR0aCUzQTAlM0JwZW4lM0EwJTNCY2FwJTNBMCUzQmpvaW4lM0EwJTNCbWl0ZXIlM0EwJTIyJTIweTElM0QlMjIwLjY2OTklMjIlMjBleHRlbnNpb24lM0QlMjIlMjIlM0UlM0MlMkZsaW5lJTNFJTNDbGluZSUyMHgyJTNEJTIyMC42Njk5JTIyJTIwZmlsbF9sb2NrJTNEJTIydHlwZSUzQTAlM0Jjb2xvciUzQTAlMjIlMjBzdHlsZSUzRCUyMnN0cm9rZSUzQSUyMHJnYigyNTUlMkMlMjAwJTJDJTIwMCklM0IlMjBzdHJva2Utd2lkdGglM0ElMjAwLjUlM0IlMjBzdHJva2UtZGFzaG9mZnNldCUzQSUyMDAlM0IlMjBzdHJva2UtbGluZWNhcCUzQSUyMGluaXRpYWwlM0IlMjBzdHJva2UtbGluZWpvaW4lM0ElMjBtaXRlciUzQiUyMHN0cm9rZS1kYXNoYXJyYXklM0ElMjBub25lJTNCJTIyJTIweDElM0QlMjI2LjU1OTclMjIlMjB5MiUzRCUyMjMlMjIlMjBzdHJva2VfbG9jayUzRCUyMmNvbG9yJTNBMCUzQndpZHRoJTNBMCUzQnBlbiUzQTAlM0JjYXAlM0EwJTNCam9pbiUzQTAlM0JtaXRlciUzQTAlMjIlMjB5MSUzRCUyMjUuOTQ0MyUyMiUyMGV4dGVuc2lvbiUzRCUyMiUyMiUzRSUzQyUyRmxpbmUlM0UlM0NsaW5lJTIweDIlM0QlMjIxMi41Mjk5JTIyJTIwZmlsbF9sb2NrJTNEJTIydHlwZSUzQTAlM0Jjb2xvciUzQTAlMjIlMjBzdHlsZSUzRCUyMnN0cm9rZSUzQSUyMHJnYigyNTUlMkMlMjAwJTJDJTIwMCklM0IlMjBzdHJva2Utd2lkdGglM0ElMjAwLjUlM0IlMjBzdHJva2UtZGFzaG9mZnNldCUzQSUyMDAlM0IlMjBzdHJva2UtbGluZWNhcCUzQSUyMGluaXRpYWwlM0IlMjBzdHJva2UtbGluZWpvaW4lM0ElMjBtaXRlciUzQiUyMHN0cm9rZS1kYXNoYXJyYXklM0ElMjBub25lJTNCJTIyJTIweDElM0QlMjI2LjU4NzglMjIlMjB5MiUzRCUyMjMlMjIlMjBzdHJva2VfbG9jayUzRCUyMmNvbG9yJTNBMCUzQndpZHRoJTNBMCUzQnBlbiUzQTAlM0JjYXAlM0EwJTNCam9pbiUzQTAlM0JtaXRlciUzQTAlMjIlMjB5MSUzRCUyMjUuOTM4OCUyMiUyMGV4dGVuc2lvbiUzRCUyMiUyMiUzRSUzQyUyRmxpbmUlM0UlM0MlMkZzdmclM0U=" TypeID="19" cataTreeName="0101军兵种、专业兵" svgBHDM="01010200">' +
                            '</GraphicPoint>' +
                        '</StyleItem>';
                } else {
                    xml = '<StyleItem TypeID="99"><Irregular Name="' + i.updateAtt.Name + '" AliasName="' + i.updateAtt.Name + '" Color="4294901760" Units="1" StrokeColor="4294901760" StrokeWidth="0.5" PenStyle="1" Parts="0" Fill="' + fill + '"/></StyleItem>';
                }
                let x2js = new X2JS();
                let styleItem = x2js.xml2js(xml);
                let style = styleItem.StyleItem;
                i.styleItem = style;
            });
        });
        Plot.addPlotFormatDataToMap(plotData); // 解析绘制地图
    }
    // 输出文件
    function outputFile () {
        let plotData = Plot.getPlotFormatData();
        if (plotData.length > 0) {
            const data = JSON.stringify(plotData);
            const blob = new Blob([data], {type: ''});
            saveAs(blob, '符号.json');
            layer.msg('导出成功', {icon: 6});
        } else {
            layer.msg('先绘制符号', {icon: 2});
        }
    }
</script>
</body>
</html>
```

