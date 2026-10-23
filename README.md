# SuperGIS Skills

地图与地理可视化的 Agent Skill。一份技能覆盖 21 个库、6262 条官方案例。代理点名哪个库，就按该库的示例写完整代码，不换成另一家的 API。

仓库：[github.com/OpenCesium/SuperGIS-Skills](https://github.com/OpenCesium/SuperGIS-Skills)

开发者微信：`trampjwl`

## 调用

技能名是 `supergis`。对话里点名库，例如：

```text
调用 supergis 的 mapbox 模块
```

`SKILL.md` 把请求分到 `modules/<库>/index.md`。索引中的每一条对应官方案例目录中的一条，示例文件里是完整写法。密钥使用占位符，不写入真实 token。Mapbox 只收录公开示例，不包含引擎源码。

## 安装

克隆或下载本仓库，把整个目录放到代理扫描技能的位置。文件夹名必须是 `SuperGIS-Skills`，并且 `SKILL.md` 就在这一层，不要再套一层目录。

多数代理认这两处：

```text
<项目>/.agents/skills/SuperGIS-Skills/
~/.agents/skills/SuperGIS-Skills/
```

只认自家目录的代理，把同一个文件夹复制过去，不要改内容。常见位置有 `.claude/skills/`、`.cursor/skills/`、`.github/skills/`、`.gemini/skills/`、`.cline/skills/`、`.opencode/skills/`、`.windsurf/skills/`，以及这些名字在用户主目录下的对应位置。

## 库

| 库 | 示例 | 库 | 示例 |
| --- | ---: | --- | ---: |
| OpenLayers | 286 | Cesium | 310 |
| Leaflet | 15 | MapLibre | 141 |
| Mapbox | 168 | maptalks | 416 |
| SuperMap | 1733 | MapGIS | 706 |
| ArcGIS | 412 | GeoScene | 52 |
| 高德 | 186 | 百度 | 234 |
| 腾讯 | 59 | 天地图 | 122 |
| 苍穹 KQGIS | 218 | 四维图新 | 37 |
| Google Maps | 202 | Three.js | 616 |
| deck.gl | 94 | AntV L7 | 103 |
| MapV | 152 | | |

