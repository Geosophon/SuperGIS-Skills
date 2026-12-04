# 密钥

天地图 tk、高德 key、百度 ak、腾讯 key、Mapbox token、Cesium ion token、ArcGIS apiKey、Google key、四维图新 AK 都由运行环境注入。

- 不把密钥写进源码、技能包或仓库。
- 示例里的 `YOUR_TOKEN` 保持为占位符，让当前项目换成它已有的环境变量或构建时配置。
- 使用前确认控制台里的域名白名单包含当前页面来源。

内网地址同样不写进仓库。官方案例里的服务根主机换成下面这些占位名，接到项目时再换成该项目能访问的地址：

- `YOUR_MAPGIS_HOST`：MapGIS igs / GeoServer
- `YOUR_SUPERMAP_HOST`、`YOUR_SUPERMAP_HOST_2`、`YOUR_SUPERMAP_HOST_3`：SuperMap iServer
- `YOUR_GIS_HOST`、`YOUR_GIS_HOST_2`、`YOUR_GIS_HOST_3`
- `YOUR_KQGIS_HOST`：苍穹 KQGIS，含示例站点

路径里的图层名仍是官方案例的数据集名称，只说明调用方式，不代表可访问的内网服务。
