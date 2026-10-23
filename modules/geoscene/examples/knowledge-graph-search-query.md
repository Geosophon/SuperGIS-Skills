# 搜索和查询知识图谱服务

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/knowledge-graph/search-query/`

## 片段 1

```javascript
// define the search terms
    const search = new StreamingSearch({
        searchQuery: "solar",
        typeCategoryFilter: "both",
        // optional parameters
        returnSearchContext: false,
        start: 1, //start at the first record
        num: 200, //return 200 records.
        namedTypesFilter: ["Company", "Supplier", "Part"],
        globalIdsFilter: ["aiw-924", "esj-856", "snh-571", "hnk-9751", "pyo-7884", "hjl-2541"]
    });

    // search the knowledge graph
    KnowledgeGraphModule.executeSearchStreaming(
    // knowledge graph resources
    knowledgeGraph,
    // search parameters
    search
    ).then((streamingSearchResult) => {
        // the result of a streaming search is a readableStream which must be read to access the data.
        readStream(streamingSearchResult);
    });
```


## 片段 2

```javascript
// select all Supplier's that are in the Washington DC area and the parts that they buy
    const query = `MATCH (s:Supplier)-[:buys_part]-(p:Part)
        esri.graph.ST_Intersects($geom, s.geometry)
        RETURN s,p`;

    KnowledgeGraphModule.executeQueryStreaming(knowledgeGraph, {
        openCypherQuery: query,
        bindParameters: {
            //bounding box around an area
            geom: new Polygon({
                rings: [
                    [
                    [38, -78],
                    [39, -78],
                    [39, -76],
                    [-38, -76],
                    [-38, -78]
                    ]
                ]
            })
        }
    }).then((streamingQueryResult) => {
        // the result of a streaming query is a readableStream which must be read to access the data.
        readStream(streamingQueryResult);
    });
```


## 片段 3

```javascript
// a function to read the stream returned from the search
    const readStream = async (streamingQueryResult) => {
        let time = Date.now();
        let reader = streamingQueryResult.resultRowsStream.getReader();
        try {
            while (true) {
                const { done, value } = await reader.read();
                if (done) {
                    console.log(`Stream completed and closed: ${(Date.now() - time) / 1000} seconds`, value);
                    break;
                }
                // begin working with the data from the returned chunk immediately.
                // list the parts bought by each supplier
                let supplierParts = [];

                // each element of the result array will contain one supplier and one part it buys
                for (let v in value){
                    let supplier = value[v][0].properties.Name
                    let part = value [v][1].properties.Name
                    if(!(supplier in supplierParts)){
                        supplierParts[supplier] = [];
                    }

                    // collect parts by supplier that buys them
                    supplierParts[supplier].push(part);
                }
                // make a table that lists the suppliers and the parts they buy
                let table = document.getElementById('supplierTableBody');
                for (let supplier in supplierParts){
                    table.appendChild(`<tr><td>${supplier}</td><td>${supplierParts.supplier.join(', ')}</td>`);
                }
                // Entities that have geometry can be drawn on the map
                addToMap(value);
            // Since
            }
        // if there is an error in returning the stream or the stream is aborted
        } catch (err) {
            if (err.name === "AbortError") {
                console.log("Request aborted as expected");
            } else {
                throw err;
            }
        }
    };

    // function to add entities with geometry to a map
    function addToMap(records) {
        let features = [];
        //extract the geometry from the returned results and add it to a feature layer
        for (let i = 0; i < records.length; i++) {
            let item = records[i][0];
            let props = item.properties;
            // if the returned item contains geometry,
            //extract the geometry information to create features
            if ("shape" in props) {
                features.push({
                    geometry: {
                        type: props.shape.type,
                        x: props.shape.longitude,
                        y: props.shape.latitude
                    },
                    attributes: props
                });
            }
        }

        // create feature layer
        let featureLayer = new FeatureLayer({
            source: features,
            renderer: {
                type: "unique-value", // autocasts as new UniqueValueRenderer()
                defaultSymbol: {
                    type: "simple-marker", // autocasts as new SimpleMarkerSymbol()
                    size: 2,
                    color: "#009816",
                    outline: null
                }
            }
        });
        map.add(featureLayer);
    }
```

